---
title: "Compare simulations"
description: "The compare endpoint lines up two to four simulations and reports how their results and their configurations differ. This page describes the request and..."
---

The compare endpoint lines up two to four simulations and reports how their results and their configurations differ. This page describes the request and how to read the comparison.

`POST /api/v1/simulations/compare` returns the comparison directly in its response body, as JSON. Unlike computed results, there's no download link.

## Request

```bash
curl -s -X POST "https://api.scalacomputing.com/api/v1/simulations/compare" \
  -H "Authorization: Bearer $SCALA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "simulationIds": ["sim_3K9VG9B0TZrUrvmv9lfDopnDAMF", "sim_3K9VH2Q7XnYb1TmKc0aRfWpLsE4"],
    "tier": "all"
  }'
```

| Field | Required | Meaning |
|---|---|---|
| `simulationIds` | Yes | Two to four simulation IDs, each listed once. The first is the baseline the others are compared with. |
| `tier` | Yes | `all`, `ssw`, `fsw`, `rsw` or `nic`. It applies to the network and PFC summaries. The performance summary always covers every tier. |

## What's compared

Each simulation's comparison uses three [summaries](./summary.md):

- `nd-stats`, the network summary;
- `pfc`, the PFC summary;
- `perf`, the performance summary.

Transport, switch buffer and Chakra workload summaries aren't part of a comparison. Request those per simulation with [computed results](./computed-results.md).

## Response

An abbreviated example: each summary shows only the field its delta reads, and each list holds one entry.

```json
{
  "simulations": [
    { "simulationId": "sim_3K9VG9B0TZrUrvmv9lfDopnDAMF", "summaryByMetric": { "nd-stats": { "network": { "dropRate": 0.0012 } }, "pfc": { }, "perf": { } } },
    { "simulationId": "sim_3K9VH2Q7XnYb1TmKc0aRfWpLsE4", "summaryByMetric": { "nd-stats": { "network": { "dropRate": 0.0003 } }, "pfc": { }, "perf": { } } }
  ],
  "deltas": [
    {
      "metric": "nd-stats",
      "fieldPath": "network.dropRate",
      "baseline": 0.0012,
      "comparisonValues": [0.0003],
      "percentChange": [-75.0]
    }
  ],
  "diffContext": {
    "changedParams": [
      { "path": "components[0].typedParameters.EcnHandler.MinThreshold.value", "baselineValue": 0.2, "comparisonValues": [0.1] }
    ],
    "heldConstant": ["topology.type"]
  },
  "confidence": "singleChange"
}
```

### `simulations`

One entry per simulation, in request order. `summaryByMetric` maps each metric name to that simulation's full summary, the same document a [summary request](./summary.md) returns. A metric the simulation has no data for is left out of its map.

### `deltas`

One entry for each numeric field that appears in any simulation's summaries, sorted by `metric`, then `fieldPath`.

| Field | Meaning |
|---|---|
| `metric` | The summary the field belongs to |
| `fieldPath` | The field's path in that summary. Object keys are joined with `.`, and array positions are written `[i]`. Map keys, such as tier names in `byTier`, are path segments too, as in `network.byTier.rsw.dropRate`. |
| `baseline` | The baseline simulation's value, or `null` when it has none |
| `comparisonValues` | Each other simulation's value, in request order, or `null` where it has none |
| `percentChange` | (value − baseline) ÷ baseline × 100 for each other simulation. `null` when either value is missing or the baseline is `0`. |

### `diffContext`

`diffContext` compares the configurations the simulations ran with, setting by setting.

| Field | Meaning |
|---|---|
| `changedParams` | One entry per setting whose value differs between the simulations. `path` names the setting, `baselineValue` gives the baseline's value, and `comparisonValues` gives each other simulation's value in request order. |
| `heldConstant` | The paths of the settings every simulation shares |

A setting is one leaf of the configuration document. Its `path` joins object keys with `.` and writes array positions as `[i]`, the same way `deltas` does. Each value is a single string, number, boolean or `null`, and `null` also stands for a setting that's absent from that configuration. Both lists are sorted by path.

A configuration's ID, version, timestamps, workspace, name and status describe the configuration rather than the simulation. They appear in neither list.

### `confidence`

`confidence` says how safely you can credit the result differences to the configuration differences:

| Value | Meaning |
|---|---|
| `singleChange` | One setting differs, or none does. With one, it's the only configuration difference a result difference can come from. With none, the configurations match, and any result difference has another cause. |
| `multipleChanges` | Several settings differ. A result difference could come from any of them. |
| `incomparable` | The topologies differ in structure: their type, tiers or components. Field-by-field deltas between different networks have no clear meaning. |

`confidence` looks at the configurations only. A platform release can also change results: on the optimized execution path, a simulation runs the models built into the simulator software, whatever versions its configuration names. Compare runs from the same platform release before you credit a difference to a setting.

## Errors

| Status | Cause |
|---|---|
| `400` | The body is malformed, has fewer than two or more than four IDs, repeats an ID, has an ID in the wrong format, or names an unknown tier. |
| `404` | One of the simulations doesn't exist, or its workspace has been deleted. The response doesn't say which simulation. |
| `415` | The request has no `Content-Type: application/json` header. |
| `413` | One of the summaries is too large to compute in one request. Retrying returns `413` again. |
| `500` | The comparison couldn't be computed. |
| `503` | The platform is busy computing other results. Retry with backoff. |
| `504` | Computing a summary took longer than the platform allows. Retry. |
