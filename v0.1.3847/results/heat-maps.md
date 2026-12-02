---
title: "Heat-map results"
description: "Three modes return a grid over simulation time, ready to draw as a heat map. This page describes the documents they return and how to read each cell."
---

Three modes return a grid over simulation time, ready to draw as a heat map. This page describes the documents they return and how to read each cell.

| `mode` | `metric` | Rows of the heat map | A cell holds |
|---|---|---|---|
| [`utilizationBins`](#link-utilization) | `nd-stats` | Ten link-utilization bands | Interfaces in the band |
| [`uplinkFairness`](#uplink-fairness) | `nd-stats` | Fabric and rack switches | How evenly the switch spread its traffic over its uplinks |
| [`completionTimeBins`](#completion-time) | `perf` | Completion-time bands | Completions in the band |

All three documents share a layout:

- `columns` is the time axis, in ascending simulation time.
- `cells` holds the values, each tagged with its column's `timeSec` and its row.
- A long run is grouped into fewer, wider columns, so a document stays a fixed size.

[Request computed results](./computed-results.md) covers the request, its filters and its errors. The examples on this page use `fetch_result` from [A Python helper](./computed-results.md#a-python-helper), with `sim_id` set to your simulation's ID.

## Link utilization

`mode=utilizationBins` counts, at each moment, how many interfaces ran in each band of link utilization. It reads the `tx_link_percent_util` and `rx_link_percent_util` columns of the [`nd-stats`](../simulation-output-files.md#network-device-statistics-nd-stats) record. The `tier`, `nicType` and `uldl` filters apply.

```python
bins, ignored = fetch_result(sim_id, "nd-stats", mode="utilizationBins", tier="fsw", nicType="scaleOut")
```

### Scopes

The platform sorts every interface into a scope: its NIC class, its tier and its link direction. A request sums the scopes its filters select. Omit a filter to merge everything it would have chosen between.

| Field | Meaning |
|---|---|
| `tier`, `nicType`, `uldl` | The request's filters. `nicType` and `uldl` are absent when the request didn't set them. |
| `scopesMerged` | The scopes summed, each a `nicType`, `tier` and `uldl`. Empty when the filters match nothing. |
| `unclassifiedRows` | Rows that fit no scope, for example a row with a missing tier value or no direction. They're counted in no band. |
| `totalRowsProcessed` | Every row read. |
| `sourceFiles` | The record files read, by file name. |

When the filters match no scope, the document still has the run's full time axis, with every cell `0`.

### Bands

`binEdgesPct` holds eleven edges: `0, 10, 20, …, 90, 100`. They define ten bands:

- Each band includes its lower edge and excludes its upper edge.
- The last band, `90` to `100`, has no upper limit. A sample at or above 100% falls in it, since recorded utilization can round to just above 100%.
- A sample that's negative, not finite or missing falls in no band. It's counted in `invalidSamples`.

### Columns and cells

Each entry in `columns` has:

| Field | Meaning |
|---|---|
| `timeSec` | The simulation time of the column's first report, in seconds |
| `ticks` | How many report times the column covers. `1` unless the run was grouped. |
| `rows` | The record rows of the selected scopes in this column, per direction |

A run with up to 1,024 report times has one column per report time. A longer run groups consecutive report times into columns of ceil(T ÷ 1,024) report times each, where T is the number of report times.

`cells` is dense: one cell for every column, band and direction, so 20 cells per column. They're sorted by `txrx` (`tx` first), then `timeSec`, then `binLowerPct`. A `0` is a real zero.

| Field | Meaning |
|---|---|
| `timeSec` | The column's `timeSec` |
| `binLowerPct` | The band's lower edge |
| `txrx` | `tx` for transmit utilization, `rx` for receive |
| `interfaces` | Interfaces in the band, averaged over the column's report times |

### Read a cell as a share

The web app colors each cell by the share of interfaces in its band. To compute the same share, use the column's `ticks` and `rows`:

share = round(`interfaces` × `ticks`) ÷ `rows`

Use `0` when `rows` is `0`. A column's shares add up to 1 at most; invalid samples account for any shortfall.

```python
columns = {c["timeSec"]: c for c in bins["columns"]}
grid = {}
for cell in bins["cells"]:
    if cell["txrx"] != "tx":
        continue
    column = columns[cell["timeSec"]]
    share = round(cell["interfaces"] * column["ticks"]) / column["rows"] if column["rows"] else 0
    grid[(cell["timeSec"], cell["binLowerPct"])] = share
```

### Run-wide statistics

`tx` and `rx` describe each direction over the whole run:

| Field | Meaning |
|---|---|
| `meanPct` | Mean utilization over every valid sample, or `null` when there is none |
| `maxPct` | The largest valid sample, or `null` when there is none |
| `runCounts` | Valid samples per band over the whole run, ten numbers, without grouping |
| `invalidSamples` | Samples counted in no band |

### Limits

A run with more than 1,024 `nd-stats` record files returns `413`. A run with more than 600,000 report times can also return `413`, unless the platform has already computed its result.

## Uplink fairness

`mode=uplinkFairness` measures, for each fabric and rack switch, how evenly the switch spread the bytes it sent upward across its uplinks. It reads the uplink rows of the [`nd-stats`](../simulation-output-files.md#network-device-statistics-nd-stats) record, using `interval_bytes_tx_MB` for bytes. Only the `tier` filter applies: `all` covers fabric and rack switches together; `fsw` or `rsw` selects one tier; `ssw` and `nic` match no switch.

```python
fairness, ignored = fetch_result(sim_id, "nd-stats", mode="uplinkFairness", tier="rsw")
```

### Jain's fairness index

Each cell holds Jain's fairness index over the switch's uplinks:

J = (Σ xᵢ)² ÷ (n × Σ xᵢ²)

Here xᵢ is the bytes uplink i sent in the column, and n is the switch's number of uplinks.

- J is 1 when every uplink sent the same bytes.
- J is 1/n when one uplink sent them all.

Rounding can put an evenly loaded cell a hair above 1, such as `1.0000000000000002`. Accept any value up to 1 + 10⁻⁸.

### Switches

`switches` holds the heat map's rows: switches with two or more uplinks, at most 64 of them. They're ordered by `weightedFairnessIndex`, least fair first. Ties are broken by switch name, then node ID, and switches with a `null` index come last.

| Field | Meaning |
|---|---|
| `rowKey` | The row's label, unique in the document. Usually the switch's name; ` (node N)` is added when two switches would share a label. |
| `nodeId` | The switch's node ID |
| `switchName` | The switch's component name, or `null` |
| `tier` | `fsw` or `rsw` |
| `uplinks` | The uplinks the switch reported over the run |
| `weightedFairnessIndex` | The mean of the switch's cell indices, each weighted by the cell's bytes. `null` when its uplinks never carried traffic in a usable report. |
| `runFairnessIndex` | Jain's index over each uplink's bytes for the whole run. `null` when `weightedFairnessIndex` is. |
| `txMB` | Bytes the uplinks sent over the usable reports, in MB |
| `usableTicks` | Report times at which every uplink reported a valid sample |
| `partialTicks` | Report times at which some uplink didn't report, and no sample was invalid. Only report times at which the switch reported at least one uplink count. |
| `invalidTicks` | Report times at which some sample was invalid. Only report times at which the switch reported at least one uplink count. |
| `missingSamples` | Uplink reports missing from the partial and invalid report times |

Only usable report times count toward the index. A report time where some uplink is missing or invalid would make the split look uneven when it isn't.

`switchesMatched` counts the switches with two or more uplinks at the requested tier, and `switchesOmitted` the ones beyond the 64 served. `singleUplinkSwitches` counts switches with one uplink, which have no split to measure and get no row.

### Columns and cells

`columns` holds `timeSec` and `ticks` for each column. The document holds at most 20,480 cells, so the column count depends on the number of rows: up to 1,024 columns, or 20,480 ÷ rows when that's fewer. With 64 rows, that's 320 columns. The rows counted here are every switch in the run with two or more uplinks, up to 64, whatever `tier` you request. So a request for one tier can return fewer rows on the same columns.

`cells` is sparse. It holds one cell per switch and column that had at least one usable report time and some uplink traffic, in row order, then by `timeSec`. An absent cell means no usable report or no uplink traffic, not necessarily an idle switch.

| Field | Meaning |
|---|---|
| `timeSec` | The column's `timeSec` |
| `nodeId`, `rowKey` | The switch |
| `fairnessIndex` | Jain's index over the uplinks' bytes in this column |
| `txMB` | The uplinks' bytes in this column, in MB |
| `meanUtilPct` | The uplinks' mean transmit utilization in this column, in percent |
| `usableTicks` | The column's report times that the cell's values cover |

### Row counters

| Field | Meaning |
|---|---|
| `uplinkRows` | Switch uplink rows, over every tier |
| `outOfScopeRows` | Rows that aren't switch uplinks: downlinks, spine, NIC and host rows |
| `unclassifiedRows` | Rows that couldn't be classified, for example with no node ID or no direction |
| `invalidSamples` | Uplink samples with no value, or with a value other than `0` outside the normal range of a 32-bit float, about 1.2 × 10⁻³⁸ to 3.4 × 10³⁸. That covers negative and non-finite values. Each makes its report time invalid for its switch. |
| `sourceFiles` | The record files read, each named without its `.csv` or `.parquet` extension |

### Limits

A run with too many report times, record files or uplink samples for one computation returns `413`.

## Completion time

`mode=completionTimeBins` counts completions by how long they took and when they finished. It reads the [`perf`](../simulation-output-files.md#performance-metrics-perf) record: `perf_metric_usec` for the duration and `sim_time_sec` for when the completion finished. The `tier`, `nodeId`, `metricName` and `application` filters apply.

`perf` rows are recorded at hosts. So `tier=all` and `tier=nic` select every row, and a switch tier selects none. Chakra transfers aren't binned: a request with `metric=chakra-perf` returns `404`.

```python
completions, ignored = fetch_result(sim_id, "perf", mode="completionTimeBins")
```

### Bands

Duration bands follow the R20 series of preferred numbers: 20 bands per decade, from 0.001 µs to 10¹⁰ µs. There's also a band below 0.001 µs and an open band from 10¹⁰ µs up.

The heat map holds at most 48 bands. The platform serves the finest series whose bands fit, trying each in turn from the top of this table:

| `servedSeries` | Bands per decade |
|---|---|
| `r20` | 20 |
| `r10` | 10 |
| `r5` | 5 |
| `decade` | 1 |

Each coarser series nests in R20, so a merged band's edges are R20 edges.

| Field | Meaning |
|---|---|
| `servedSeries` | The series the platform chose, or `null` when there's no completion |
| `bins` | The bands, ascending. Each has `lowerUsec` (inclusive), `upperUsec` (exclusive, or `null` for the open top band) and `completions` over the whole run. |

### Columns and cells

| Field | Meaning |
|---|---|
| `columnWidthSec` | The width of every column, a power of two in seconds, or `null` when there's no completion |
| `columns` | The time axis. Each has `timeSec`, a whole multiple of `columnWidthSec`, and `completions` in that column. |
| `cells` | Dense: one cell for every column and band, sorted by `timeSec` then `binLowerUsec`. Each has `timeSec`, `binLowerUsec` and `completions`. A `0` is a real zero. |

A completion falls in the column [c × w, (c + 1) × w), where w is `columnWidthSec` and c = floor(t ÷ w) for its finish time t. The platform picks the narrowest power-of-two width, no narrower than 2⁻²⁰ s (about 1 µs), that keeps the document within 1,024 columns and 20,480 cells.

The counts are exact integers. Any split of the record files gives the same document.

A `perf` record file that lacks a column the count needs is skipped. It's left out of `sourceFiles`, and adds nothing to `completions` or `invalidRows`. To find skipped files, compare `sourceFiles` with the `perf` files in the [file listing](./download-files.md). When every file is skipped, the request fails.

### Totals and filters

| Field | Meaning |
|---|---|
| `completions` | The completions counted: the sum of every cell |
| `invalidRows` | Rows the filters select whose duration or time is missing, negative or not finite, or whose time is 2³³ s or later. They're counted in no cell. |
| `totalRowsProcessed` | Every row read, filtered out or not |
| `sourceFiles` | The record files counted, each named without its `.csv` or `.parquet` extension. A skipped file isn't listed. |
| `nodeId`, `metricName`, `application` | The filters applied, sorted, with duplicates removed. Absent when the request didn't set them. |

A request that selects no valid completion returns empty `bins`, `columns` and `cells`, `completions` `0`, and `null` for `servedSeries` and `columnWidthSec`.
