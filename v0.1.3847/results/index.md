---
title: "Simulation results"
description: "A simulation's results are available as raw record files, as results the platform computes from them, and as comparisons between simulations. This section..."
---

A simulation's results are available as raw record files, as results the platform computes from them, and as comparisons between simulations. This section shows how to get each one and how to read it.

The same results drive the charts in the Scala web app. Everything a chart shows, you can request through the API.

## Three ways to get results

| You want | Use | Returns |
|---|---|---|
| Every value the simulator recorded | [Record files](./download-files.md): `GET /api/v1/simulations/{sim_id}/results` | Links to CSV, Parquet, JSON and other files |
| Statistics, time series, heat maps or port rankings, without processing the files yourself | [Computed results](./computed-results.md): `GET /api/v1/simulations/{sim_id}/results/data` | A link to a compressed JSON document |
| How two to four simulations differ | [Comparison](./compare.md): `POST /api/v1/simulations/compare` | JSON, in the response |

Every request to these endpoints needs a token, as [Authentication](../authentication.md) describes. A download link carries its own permission, so fetch it without your token.

## Formats

| Result | Format |
|---|---|
| Record files | CSV, usually one file per record per simulator process. Also JSON reports, logs and, when turned on, packet captures. [Simulation output files](../simulation-output-files.md) describes each record's columns. |
| Converted record files | Parquet, when the platform has converted a record completely. [CSV or Parquet](./download-files.md#csv-or-parquet) compares the two. |
| Computed results | JSON compressed with zstd, behind a download link. The JSON's shape depends on the `mode` you request. |
| Comparisons | JSON, in the response body |

Download links last 15 minutes. Request the endpoint again for a fresh one.

## Computed results

`GET /api/v1/simulations/{sim_id}/results/data` takes a `metric`, which names the record to compute from, and a `mode`, which names the kind of result:

| `mode` | What you get | Read it with |
|---|---|---|
| `summary` | Whole-run statistics for one metric | [Summary results](./summary.md) |
| `timeSeries` | Values over simulation time | [Time-series results](./time-series.md) |
| `utilizationBins`, `uplinkFairness`, `completionTimeBins` | Grids over simulation time, for heat maps | [Heat-map results](./heat-maps.md) |
| `topPorts` | The ports where congestion hit hardest | [Top ports](./top-ports.md) |

[Request computed results](./computed-results.md) explains the request, its filters, its errors and its limits.

## When results are ready

- **While a simulation runs**, it has no record files yet. The platform copies the files the simulator wrote after the simulator finishes, and the status can still read `running` while it does.
  - One exception is on the optimized execution path. When the simulator finished but its output couldn't be delivered, the platform runs the simulation again. That happens when copying the files fails or runs out of time, a required output file is missing, the run's final record can't be saved, or the copied output turns out to be missing or empty.
  - The files an earlier attempt copied stay listed. Until the new attempt starts running, the status reads `provisioning`.
  - By default, the platform runs a simulation again at most twice. If the last attempt fails too, the simulation ends `failed`, and its results settle on the files its attempts copied.
- **After it ends**, files can still arrive for a while. Computed results cover the files listed so far.
- **60 minutes after it ends** with status `completed`, `failed` or `terminated`, its results are settled. A summary or time series for a metric with no data then returns an empty result instead of `404`.

[When results are available](./computed-results.md#when-results-are-available) gives the details.

## The web app's charts

The web app's results view groups its charts into up to five tabs:

| Tab | What it covers |
|---|---|
| **Summary** | Headline network, PFC and workload figures. On a completed run, the per-tier tables, throughput over time and the worst ports. |
| **Throughput & utilization** | Link utilization, throughput and uplink fairness |
| **Congestion & drops** | Drops, PFC, ECN, head-of-line blocking and switch buffers |
| **Transport** | The RoCE or UET transport of the run's NICs. Shown when the run's configuration turns on transport statistics. |
| **Workload performance** | Completion times, collectives and workload progress. Shown when a workload summary request succeeds, which a settled run's can do with no data. |

[Charts in the web app](./chart-catalog.md) lists every chart, the request behind it, and how to read it.

## Examples

[Analyze simulation results](../examples/analyze-results.md) walks through a complete analysis: listing a run's files, reading its summary, plotting its throughput and utilization, finding its worst ports, and comparing it with a variant.
