---
title: "Request computed results"
description: "The platform computes summaries, time series, heat maps and port rankings from a simulation's record files. This page shows how to request them and how to..."
---

The platform computes summaries, time series, heat maps and port rankings from a simulation's record files. This page shows how to request them and how to filter them.

You request every computed result from one endpoint, `GET /api/v1/simulations/{sim_id}/results/data`. Two query parameters choose what you get:

- `metric` names the record the result is computed from.
- `mode` names the kind of result.

Other parameters narrow the result to part of the network. The [Simulations API reference](../api-reference/simulations.md) lists the same parameters in reference form.

## How a request works

A request returns a small JSON envelope, not the result itself. The envelope's `file.downloadUrl` links to the result: a JSON document compressed with zstd.

In the examples, replace `{sim_id}` with your simulation's ID.

```bash
curl -s "https://api.scalacomputing.com/api/v1/simulations/{sim_id}/results/data?metric=nd-stats&mode=summary" \
  -H "Authorization: Bearer $SCALA_API_TOKEN"
```

```json
{
  "simulationId": "sim_3K9VG9B0TZrUrvmv9lfDopnDAMF",
  "metric": "nd-stats",
  "mode": "summary",
  "tier": "all",
  "file": {
    "name": "nd-stats-all-summary.json.zst",
    "size": 1843,
    "contentType": "application/zstd",
    "downloadUrl": "https://...",
    "expiresAt": "2026-11-24T16:05:00Z"
  },
  "metadata": {
    "cached": false,
    "computedAt": "2026-11-24T15:50:00Z",
    "rowsProcessed": 1204800,
    "computeTimeMs": 2140
  }
}
```

| Field | Meaning |
|---|---|
| `simulationId`, `metric`, `mode`, `tier` | The request this envelope answers. |
| `file.downloadUrl` | A link to the compressed result document. It works for 15 minutes, until `file.expiresAt`. Request the endpoint again for a new link. |
| `file.size` | The compressed document's size in bytes. |
| `file.contentType` | Always `application/zstd`. |
| `metadata.cached` | `true` when the platform had already computed this result and served it again. |
| `metadata.computedAt` | When the stored result was written. A cached result keeps the time it was first stored. Omitted when no stored result backs the response, or when storage reports no write time for it. |
| `metadata.rowsProcessed`, `metadata.computeTimeMs` | The rows read and the time taken. Present only when this request computed the result, and omitted when the value is `0`. |

To get the result, download the link and decompress it:

```bash
URL=$(curl -s "https://api.scalacomputing.com/api/v1/simulations/{sim_id}/results/data?metric=nd-stats&mode=summary" \
  -H "Authorization: Bearer $SCALA_API_TOKEN" | jq -r '.file.downloadUrl')
curl -s "$URL" | zstd -d > nd-stats-summary.json
```

Don't send your `Authorization` header to the download link. The link carries its own permission.

### A Python helper

The examples on the results pages use this helper. It requests the envelope, downloads and decompresses the document, and reports any parameter the platform ignored. It needs the `requests` and `zstandard` packages, and reads your API base URL from `API_BASE`, as set in the [Quickstart](../examples/quickstart.md#setup), or uses the production URL when that's unset.

```python
import json
import os
import time

import requests
import zstandard

BASE_URL = os.environ.get("API_BASE", "https://api.scalacomputing.com/api/v1").rstrip("/")
TOKEN = os.environ["SCALA_API_TOKEN"]


class NotReady(Exception):
    """A 404: no such simulation, or no result for this metric and mode yet. See Errors."""


def fetch_result(sim_id, metric, mode="summary", attempts=5, **params):
    """Return (document, ignored_params) for one computed result."""
    query = {"metric": metric, "mode": mode}
    for name, value in params.items():
        query[name] = ",".join(map(str, value)) if isinstance(value, (list, tuple)) else value

    for attempt in range(attempts):
        response = requests.get(
            f"{BASE_URL}/simulations/{sim_id}/results/data",
            params=query,
            headers={"Authorization": f"Bearer {TOKEN}"},
            timeout=300,
        )
        if response.status_code in (503, 504) and attempt + 1 < attempts:
            time.sleep(2 ** attempt)
            continue
        if response.status_code == 404:
            raise NotReady(response.json()["error"]["message"])
        response.raise_for_status()
        break

    envelope = response.json()
    ignored = response.headers.get("X-Ignored-Params")
    ignored = ignored.split(",") if ignored else []

    download = requests.get(envelope["file"]["downloadUrl"], timeout=300)
    download.raise_for_status()
    raw = zstandard.ZstdDecompressor().decompressobj().decompress(download.content)
    return json.loads(raw), ignored
```

## Choose a metric and a mode

`metric` is required. Each metric is computed from the record the table names, and serves some modes. `topPorts` also reads the PFC and transport records, as [Top ports](./top-ports.md#what-it-reads) describes.

| `metric` | Computed from | `summary` | `timeSeries` | Other modes |
|---|---|---|---|---|
| `nd-stats` | [`nd-stats`](../simulation-output-files.md#network-device-statistics-nd-stats) | Yes | Yes | `utilizationBins`, `uplinkFairness`, `topPorts` |
| `pfc` | [`ecn-pfc-stats`](../simulation-output-files.md#ecn-and-pfc-statistics-ecn-pfc-stats) | Yes | Yes | |
| `perf` | [`perf`](../simulation-output-files.md#performance-metrics-perf) | Yes | | `completionTimeBins` |
| `uet-transport-stats` | [`uet-transport-stats`](../models/scala-uet-nic/records.md#uet-transport-stats) | Yes | Yes | |
| `roce-transport-stats` | [`roce-transport-stats`](../simulation-output-files.md#roce-transport-statistics-roce-transport-stats) | Yes | Yes | |
| `scala-switch-agg-buff-stats` | [`scala-switch-agg-buff-stats`](../simulation-output-files.md#switch-buffer-statistics-scala-switch-agg-buff-stats) | Yes | Yes | |
| `ranks` | [`chakra-completion-stats`](../models/chakra-workload/records.md#rank-completion) | Yes | | |
| `chakra-perf` | [`chakra-perf`](../models/chakra-workload/records.md#transfers) | Yes | | |
| `collectives` | [`chakra-comm-collective-percentiles-stats`](../models/chakra-workload/records.md#collectives) | Yes | | |
| `cdf` | [`chakra-cdf`](../models/chakra-workload/records.md#rank-completion) | Yes | | |

`mode` defaults to `summary`. Each mode returns a different document:

| `mode` | What you get | Served for | Document |
|---|---|---|---|
| `summary` | Whole-run statistics | Every metric in the table above | [Summary results](./summary.md) |
| `timeSeries` | Values over simulation time | `nd-stats`, `pfc`, `uet-transport-stats`, `roce-transport-stats`, `scala-switch-agg-buff-stats` | [Time-series results](./time-series.md) |
| `utilizationBins` | Interfaces per link-utilization band, over time | `nd-stats` | [Heat-map results](./heat-maps.md#link-utilization) |
| `uplinkFairness` | How evenly each switch spreads traffic over its uplinks, over time | `nd-stats` | [Heat-map results](./heat-maps.md#uplink-fairness) |
| `completionTimeBins` | Completions per duration band, over time | `perf` | [Heat-map results](./heat-maps.md#completion-time) |
| `topPorts` | The ports with the worst drops, PFC, ECN, utilization and round-trip time | `nd-stats` | [Top ports](./top-ports.md) |

A metric and mode the table doesn't pair are refused:

- `utilizationBins`, `uplinkFairness` or `topPorts` with any metric but `nd-stats`, or `completionTimeBins` with any metric but `perf` or `chakra-perf`, returns `400` with the error code `UNSUPPORTED_COMBINATION`. This answer is permanent, so don't retry it.
- `completionTimeBins` with `chakra-perf` returns `404`. That shape doesn't bin Chakra transfers.
- `timeSeries` with a metric that has no time series returns `501` with the error code `NOT_IMPLEMENTED`.

Two published values are reserved:

- `mode=sampled` returns `501` for every metric.
- `metric=rank-analysis` returns `501` with `summary`, `timeSeries` and `sampled`. With the other modes it returns `400` `UNSUPPORTED_COMBINATION`, like any metric those modes don't serve.

## Choose a tier

`tier` limits the result to one tier of the network. It defaults to `all`.

| `tier` | Selects |
|---|---|
| `all` | Every tier |
| `ssw` | Spine switches |
| `fsw` | Fabric switches |
| `rsw` | Rack switches |
| `nic` | NICs |

The [network tiers](../simulation-output-files.md#network-tiers) section describes how a record's rows map to these tiers. With `tier=all`, the `nd-stats` and `pfc` summaries also break their totals down by tier.

## Filter the result

The filter parameters below narrow a result further. Each one applies to some modes and metrics only; the next section lists which.

| Parameter | Values | Limits |
|---|---|---|
| `nodeId` | Node ids, comma-separated, for example `nodeId=3,7,12` | 1 to 100 integers, each 0 or more |
| `ifid` | Interface ids, comma-separated | 1 to 100 integers, each 0 or more |
| `nicType` | `scaleOut` or `scaleUp` | One value |
| `uldl` | `ul` for uplinks or `dl` for downlinks | One value |
| `priority` | PFC priorities, comma-separated | 1 to 8 integers from 0 to 7 |
| `metricName` | `perf` metric names, comma-separated | 1 to 20 names, each 1 to 256 characters, with no comma inside a name |
| `application` | `perf` application names, comma-separated | 1 to 20 names, each 1 to 256 characters, with no comma inside a name |
| `portsPerRanking` | How many ports each `topPorts` ranking holds | An integer from 3 to 10. Defaults to 5. |
| `preset` | `balanced`, `straggler`, `network` or `computeNetwork` | Reserved. Defaults to `balanced`. |
| `tolerance` | A number | Reserved. From 0 to 5. Defaults to 0. |
| `outlierThreshold` | A number | Reserved. From 0.01 to 1. Defaults to 0.10. |

To leave a filter off, omit the parameter. An empty value, such as `nodeId=`, returns `400`. `portsPerRanking` is the one exception: outside `topPorts` it's ignored whatever its value, as [Check that your filters were applied](#check-that-your-filters-were-applied) describes.

A list matches any of its values. When you send several filters, a row must match all of them: `nodeId=3,7&ifid=1,2` keeps interfaces 1 and 2 of nodes 3 and 7.

`preset`, `tolerance` and `outlierThreshold` are reserved for a rank analysis that isn't available yet. The platform still checks them on every request: a value out of range returns `400`, and a valid one is listed in `X-Ignored-Params`, except with `metric=rank-analysis`.

Check each parameter name against this page. The platform ignores a name it doesn't recognize, such as a misspelled `nodeIds`: the request succeeds unfiltered, and the name isn't listed in `X-Ignored-Params`.

The web app's charts use `tier`, `nicType` and `uldl` only. The other filters are available to API clients.

### Which filters apply

| `mode` | `metric` | Parameters that apply |
|---|---|---|
| `summary` | `nd-stats`, `pfc`, `uet-transport-stats`, `roce-transport-stats`, `scala-switch-agg-buff-stats` | `tier` |
| `summary` | `perf`, `chakra-perf` | `tier`, as described below |
| `summary` | `ranks`, `collectives`, `cdf` | None. The summary covers the whole run, whatever `tier` you send. |
| `timeSeries` | `nd-stats` | `tier`, `nodeId`, `ifid`, `nicType`, `uldl` |
| `timeSeries` | `pfc` | `tier`, `nodeId`, `ifid`, `priority`, `uldl` |
| `timeSeries` | `uet-transport-stats`, `roce-transport-stats`, `scala-switch-agg-buff-stats` | `tier` |
| `utilizationBins` | `nd-stats` | `tier`, `nicType`, `uldl` |
| `uplinkFairness` | `nd-stats` | `tier` |
| `completionTimeBins` | `perf` | `tier`, `nodeId`, `metricName`, `application` |
| `topPorts` | `nd-stats` | `tier`, `portsPerRanking` |

Every `perf` and `chakra-perf` completion is recorded at a host. So for those summaries, `all` and `nic` cover every completion, and a switch tier (`ssw`, `fsw` or `rsw`) returns a `performance` projection of zeros. Transport summaries follow the same rule: a switch tier selects no NIC.

### Check that your filters were applied

The platform checks the value of every parameter it recognizes, and applies only the ones that fit the request's mode and metric. `portsPerRanking` is the exception: it's checked only with `mode=topPorts&metric=nd-stats`, and ignored elsewhere whatever its value.

When it ignores a parameter, the response carries an `X-Ignored-Params` header. The header lists the ignored parameters in alphabetical order, separated by commas. It's absent when nothing was ignored.

The header never lists two kinds of parameter:

- `tier`, even where it has no effect, such as on a `ranks` summary. Check `tier` against [Which filters apply](#which-filters-apply).
- `preset`, `tolerance` and `outlierThreshold` on a `metric=rank-analysis` request.

```bash
curl -s -D - -o /dev/null \
  "https://api.scalacomputing.com/api/v1/simulations/{sim_id}/results/data?metric=nd-stats&mode=summary&uldl=ul" \
  -H "Authorization: Bearer $SCALA_API_TOKEN" | grep -i x-ignored-params
```

```
x-ignored-params: uldl
```

Here `uldl` was ignored, because a summary applies `tier` only. Check this header whenever you filter a result.

## When results are available

You can request computed results before a simulation's results are settled. The result covers the record files listed so far, and later requests can return a different result as more files arrive. Record files are listed only after the simulator finishes. When the platform runs a simulation again, the files an earlier attempt copied stay listed through the next attempt, and they stay with a simulation that ends `failed` after its last attempt ([When results are ready](./index.md#when-results-are-ready)).

A simulation's results are settled when two things are true:

- Its status is `completed`, `failed` or `terminated`.
- It finished at least 60 minutes ago.

How a request answers depends on whether the simulation has data for the metric:

| Situation | `summary` and `timeSeries` | `utilizationBins`, `uplinkFairness`, `completionTimeBins`, `topPorts` |
|---|---|---|
| The metric has data | `200` | `200` |
| No data yet, and the run isn't settled | `404`. Try again later. | `404` |
| No data, and the run is settled | `200` with an empty document: `totalRowsProcessed` is `0` | `404` |
| The simulation's status is `invalid` | `404` | `404` |

An empty summary leaves out every projection. The one exception is a `completed` run whose PFC record holds a header only: its `pfc` projection is present, with all five totals `0`.

For `utilizationBins`, `uplinkFairness`, `topPorts`, and `completionTimeBins` with `perf`, a `404` for a simulation that exists, and whose status isn't `invalid`, means it has no record file for the metric. `completionTimeBins` with `chakra-perf` always returns `404`. Record files that hold a header only still return `200`, with a document that covers no report times: a `utilizationBins` document, for example, has empty `columns` and `cells`. Check for that before you plot one.

## Errors

An error response has this body:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid tier: expected one of: all, ssw, fsw, rsw, nic, got 'spine'"
  }
}
```

| Status | `error.code` | Cause | What to do |
|---|---|---|---|
| `400` | `VALIDATION_ERROR` | A parameter's value isn't allowed: out of range, or not one of the listed values. The message names the parameter, its allowed values and the value you sent. | Fix the request. |
| `400` | `UNSUPPORTED_COMBINATION` | The mode isn't offered for the metric. | Change the mode or the metric. Don't retry. |
| `404` | `NOT_FOUND` | The simulation doesn't exist, or has no data for the metric yet. | Check the ID. If the run isn't settled, try again later. |
| `413` | `PAYLOAD_TOO_LARGE` | The result is larger than the platform computes in one request. The message names the limit. | Retrying the same request returns `413` again. Narrowing it with filters doesn't help, because the limits measure the record files the request reads before any filter applies: the row limit counts every row in them. Use the [record files](./download-files.md) instead. |
| `500` | `INTERNAL_ERROR` | The platform couldn't compute the result, for example because a record file is malformed. | Contact Scala support with the simulation ID. |
| `501` | `NOT_IMPLEMENTED` | A reserved value: `mode=sampled`, `metric=rank-analysis`, or a time series for a metric that has none. | Don't retry. |
| `503` | `SERVICE_UNAVAILABLE` | Usually a temporary fault while reading the record files. | Retry with backoff, a few times at most. |
| `504` | `GATEWAY_TIMEOUT` | The computation took longer than the platform allows. | Retry. |

A `501` response also carries `X-Ignored-Params` when you sent parameters it wouldn't apply. So does a `400` with `UNSUPPORTED_COMBINATION`.

## Limits

- **Time series.** Above 10,000 report times, a time series is downsampled. [Time-series results](./time-series.md#downsampling) explains what's kept.
- **Heat maps.** Long runs are grouped into fewer time columns. Each [heat-map document](./heat-maps.md) says how many report times each column covers.
- **Size.** Every mode has limits on the rows, files and memory one computation can use. A request over a limit returns `413`.
- **Download links.** A link from `file.downloadUrl` expires 15 minutes after the response. A download that has started finishes even if the link expires meanwhile.
