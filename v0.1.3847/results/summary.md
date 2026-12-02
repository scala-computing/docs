---
title: "Summary results"
description: "A summary reduces a whole run to a few numbers per metric. This page describes the document mode=summary returns and how each of its values is computed."
---

A summary reduces a whole run to a few numbers per metric. This page describes the document `mode=summary` returns and how each of its values is computed.

Request a summary with `mode=summary`, or with no `mode` at all, and any metric in the [metric table](./computed-results.md#choose-a-metric-and-a-mode). A summary applies the `tier` filter only, and not for every metric: [Which filters apply](./computed-results.md#which-filters-apply) gives the details.

The examples on this page use `fetch_result` from [A Python helper](./computed-results.md#a-python-helper), with `sim_id` set to your simulation's ID.

```python
summary, ignored = fetch_result(sim_id, "nd-stats")
network = summary.get("network")  # absent from an empty summary
if network is not None:
    print(network["dropRate"])
```

## The document

An abbreviated example, with the `network` projection left empty:

```json
{
  "simulationId": "sim_3K9VG9B0TZrUrvmv9lfDopnDAMF",
  "metric": "nd-stats",
  "tier": "all",
  "computedAt": "2026-11-24T15:50:00Z",
  "sourceFiles": [".../sim_3K9VG9B0TZrUrvmv9lfDopnDAMF-nd-stats-0.csv"],
  "totalRowsProcessed": 1204800,
  "network": { }
}
```

| Field | Meaning |
|---|---|
| `simulationId`, `metric`, `tier` | The request this summary answers. |
| `computedAt` | When the summary was computed. |
| `sourceFiles` | The record files listed for the metric, as full storage keys, sorted. Each key ends with the file's `name` from the [file listing](./download-files.md); the example shortens the rest to `...`. |
| `totalRowsProcessed` | The rows read from those files. `0` means the run has no data for this metric. |

If some of the record files can't be parsed, for example because one lacks a required column, the platform skips them and computes from the rest. A skipped file still appears in `sourceFiles`. The request fails only when no file can be parsed.

The document then holds one projection, named for the metric:

| `metric` | Projection |
|---|---|
| `nd-stats` | [`network`](#network) |
| `perf`, `chakra-perf` | [`performance`](#performance) |
| `pfc` | [`pfc`](#pfc) |
| `ranks` | [`ranks`](#ranks) |
| `collectives` | [`collectives`](#collectives) |
| `cdf` | [`cdf`](#cdf) |
| `uet-transport-stats`, `roce-transport-stats` | [`transport`](#transport) |
| `scala-switch-agg-buff-stats` | [`bufferPools`](#buffer-pools) |

The other projections are left out of the document, not sent as `null`. A settled run with no data for the metric has no projection at all, and `totalRowsProcessed` is `0`. [When results are available](./computed-results.md#when-results-are-available) describes the one exception.

## Percentiles

Wherever this page gives a percentile without naming another method, it's computed the same way:

1. Sort the samples.
2. For percentile p, between 0 and 1, take position p × (n − 1) in the sorted list, counting from 0.
3. When that position falls between two samples, interpolate linearly between them.

With one sample, every percentile is that sample. With none, it's `0`.

## Network

The `network` projection summarizes the [`nd-stats`](../simulation-output-files.md#network-device-statistics-nd-stats) record.

| Field | Unit | Value |
|---|---|---|
| `totalPacketsTx` | packets | Packets transmitted over the run |
| `totalPacketsRx` | packets | Packets received over the run |
| `totalPackets` | packets | `totalPacketsTx` + `totalPacketsRx` |
| `totalBytesTxGb` | GB | Bytes transmitted over the run |
| `totalBytesRxGb` | GB | Bytes received over the run |
| `totalTxDrops` | packets | Transmit-side drops over the run |
| `totalRxDrops` | packets | Receive-side drops over the run |
| `dropRate` | ratio | (`totalTxDrops` + `totalRxDrops`) ÷ `totalPackets`, or `0` when no packet moved |
| `throughput` | Gbps | Throughput statistics, described below |
| `linkUtilization` | % | Link utilization statistics, described below |
| `linkCapacityGbps` | Gbps | An estimate of the fastest link's line rate, or `null` |
| `simTimeSec` | s | The latest simulation time in the record. `null` in a summary computed before the platform reported this field. |
| `byTier` | | Per-tier figures, described below. Present only when `tier=all`. |

How the figures are computed:

- **Run totals.** The packet, byte and drop totals add up the record's cumulative counters, over every interface that reported at the run's last report time.
- **`throughput`** holds `avgGbps`, `minGbps`, `maxGbps`, `p50Gbps`, `p95Gbps` and `p99Gbps`. They're taken over every transmit and receive rate sample of every interface at every report time, pooled together. Samples of `0` are left out, so idle interfaces don't pull the figures down. With no traffic, every field is `0`.
- **`linkUtilization`** holds `avgPercent`, `maxPercent`, `p95Percent` and `p99Percent`. They're taken over every transmit and receive utilization sample, zeros included.
- **`linkCapacityGbps`** is the largest rate ÷ (utilization ÷ 100) over the samples whose utilization is above 0% and at most 100%. It's `null` when no sample qualifies, as on a run that carried no traffic.
- **`byTier`** maps each tier's name (`ssw`, `fsw`, `rsw`, `nic`) to an object holding that name as `tier`, and `totalPackets`, `totalDrops`, `dropRate` and `throughput`, computed as above over that tier's interfaces. A tier's totals are taken at that tier's own last report time. A tier with no interfaces has no entry.

The totals and statistics include scale-up interfaces, when the run records them.

## Performance

The `performance` projection summarizes the [`perf`](../simulation-output-files.md#performance-metrics-perf) record, or the [`chakra-perf`](../models/chakra-workload/records.md#transfers) record for `metric=chakra-perf`. It reads two columns: `metric_name` and `perf_metric_usec`.

| Field | Unit | Value |
|---|---|---|
| `count` | samples | The number of samples |
| `avgLatencyUsec` | µs | Mean of every sample |
| `p50LatencyUsec`, `p95LatencyUsec`, `p99LatencyUsec`, `p999LatencyUsec` | µs | Percentiles of every sample |
| `maxLatencyUsec` | µs | The largest sample |
| `avgLatencyFormatted` | | `avgLatencyUsec` as text with a unit, such as `1.234ms` |
| `byMetric` | | The same statistics per `metric_name`, described below |

`byMetric` maps each metric name to an object with `metricName`, `count`, `average`, `p50`, `p95`, `p99`, `p999`, `p100` (the largest sample) and `unit`. `unit` is always `μs`. Its percentiles interpolate linearly between the two nearest samples, which can differ from the overall figures in the last digit.

## PFC

The `pfc` projection summarizes the [`ecn-pfc-stats`](../simulation-output-files.md#ecn-and-pfc-statistics-ecn-pfc-stats) record.

| Field | Unit | Value |
|---|---|---|
| `totalXoffTx` | frames | Pause (XOFF) frames sent over the run |
| `totalXoffRx` | frames | Pause (XOFF) frames received over the run |
| `totalXonTx` | frames | Resume (XON) frames sent over the run |
| `totalXonRx` | frames | Resume (XON) frames received over the run |
| `totalTimePausedUsec` | µs | Time paused, summed over every interface and priority |
| `byTier` | | The same totals per tier and direction. Present only when `tier=all`. |

The totals add up the record's cumulative counters at the run's last report time. `totalTimePausedUsec` can be fractional.

`byTier` keys join the tier and the link direction with a hyphen, such as `rsw-ul` or `fsw-dl`. Each entry has `tier`, `direction`, `xoffTx`, `xoffRx`, `xonTx`, `xonRx` and `timePausedUsec`.

Rows whose tier is missing or isn't one of the four network tiers, such as host rows, go in their direction's `all` entry: `all-ul` or `all-dl`. A row with no direction uses `unknown`, as in `rsw-unknown`.

An interface and priority appear in the PFC record only after one of their counters first changes, so a quiet run can have few rows.

## Ranks

The `ranks` projection lists each rank of a Chakra workload, from the [`chakra-completion-stats`](../models/chakra-workload/records.md#rank-completion) record. Unlike the other projections, it keeps one record per rank rather than reducing them.

| Field | Value |
|---|---|
| `rankCount` | The number of ranks |
| `ranks` | One record per rank, ordered by `rankId` |
| `p99CompletionTimeUs` | The 99th percentile of the ranks' recorded completion times. Absent when no rank recorded one. |

Each rank record:

| Field | Unit | Record column |
|---|---|---|
| `rankId` | | `chakra_app_logical_id` |
| `completionTimeUs` | µs | `chakra_trace_completion_time_us` |
| `bytesSent` | bytes | `chakra_full_payload_bytes_sent` |
| `bytesRecv` | bytes | `chakra_full_payload_bytes_received` |
| `sendsCompleted` | sends | `num_chakra_sends_completed` |
| `sendsAcked` | sends | `num_chakra_sends_fully_acked` |
| `receivesCompleted` | receives | `num_chakra_receives_completed` |
| `computationsCompleted` | computations | `num_chakra_computations_completed` |
| `computationTimeUs` | µs | `total_chakra_computation_time_us` |

A rank whose record has no value in a measurement column shows `0` in that field. A row with no rank ID, or with one that isn't a whole number, fails the request with `500`. A missing completion time is left out of `p99CompletionTimeUs` rather than counted as `0`, so a percentile recomputed from the `completionTimeUs` values can differ.

## Collectives

The `collectives` projection lists the collective statistics of a Chakra workload, from the [`chakra-comm-collective-percentiles-stats`](../models/chakra-workload/records.md#collectives) record. The simulator computes the statistics. The platform orders them and renames the fields.

| Field | Value |
|---|---|
| `collectiveCount` | The number of records |
| `collectives` | One record per collective type, algorithm, size and group size, sorted by `commType`, `expansionAlgo`, `commSize`, then `pgSize` |

Each collective record:

| Field | Unit | Meaning |
|---|---|---|
| `commType` | | The collective type, such as AllReduce |
| `expansionAlgo` | | The algorithm the collective is modeled with |
| `commSize` | bytes | The collective's size |
| `pgSize` | ranks | The process group's size |
| `count` | collectives | How many collectives the record covers |
| `meanRunTimeUs`, `p50RunTimeUs`, `p99RunTimeUs`, `p999RunTimeUs`, `p100RunTimeUs` | µs | Run-time statistics. `p100` is the longest. |
| `meanIdealRatio`, `p50IdealRatio`, `p99IdealRatio`, `p999IdealRatio`, `p100IdealRatio` | ratio | The same statistics divided by the collective's ideal time |

The ideal time is the time the collective's algorithm needs to move its bytes at the NIC's link rate, on an otherwise idle network. A ratio of 1 is ideal; a larger ratio is slower. A ratio the simulator couldn't compute, such as a Barrier's, which moves no data, is served as `0`.

## CDF

The `cdf` projection shows a Chakra workload's progress over simulation time, from the [`chakra-cdf`](../models/chakra-workload/records.md#rank-completion) record.

| Field | Value |
|---|---|
| `sampleCount` | The number of samples |
| `series` | Samples in ascending `simTimeSec` order |

Each sample has `simTimeSec` and five fractions between 0 and 1: `sendBytes`, `sendsCompleted`, `receivesCompleted`, `sendsAcked` and `computationsCompleted`. `sendBytes` is the fraction of the run's bytes sent so far, not a byte count.

Each record file reports its own ranks' share of the whole run. The platform adds the shares together:

1. At every time any file reported, it takes each file's latest value at or before that time, or `0` before the file's first report. If a file reports the same time more than once, its value at that time is the largest it reported. A `NaN` value counts as no report, so the file's previous value carries on, and a row whose time is `NaN` is skipped.
2. It sums those values across the files.
3. It caps the sum to the range 0 to 1, since rounding can push it just past 1.

A curve starts at its first sample's value, not necessarily 0. It reaches 1 only when every file reports its full share. A flat stretch means that kind of progress stalled, for example while the workload waited on the network; another curve can still be rising.

## Transport

The `transport` projection summarizes a transport record over the whole run: [`uet-transport-stats`](../models/scala-uet-nic/records.md#uet-transport-stats) or [`roce-transport-stats`](../simulation-output-files.md#roce-transport-statistics-roce-transport-stats).

| Field | Value |
|---|---|
| `nicCount` | The NICs included |
| `columns` | A map from column name to one number, with keys sorted alphabetically |

The projection reads each NIC's last row, using the record's columns that keep growing over the run: the columns without the `ivl_` prefix. It then combines the NICs:

- A count is summed. Its name ends in `Sum`.
- A largest value is the highest of any NIC. Its name ends in `Max`.
- A smallest value is the lowest of any NIC. Its name ends in `Min`.
- A mean is averaged over the NICs, each NIC weighted equally, idle NICs included. Its name ends in `Mean`.

A switch tier selects no NIC. It returns `nicCount` `0` and an empty `columns` map.

**UET columns.** Each is named for its record column, in camel case, followed by its aggregation. Where the name differs more than that, the record column follows in parentheses: `totalPktsSentSum`, `totalPktsRcvdSum`, `writePktsSentSum`, `writePktsRcvdSum`, `ackPktsSentSum`, `ackPktsRcvdSum`, `nackPktsSentSum`, `nackPktsRcvdSum`, `wqesCreatedSum`, `wqesCompletedSum`, `maxOutOfOrderOnFlowMax`, `outOfOrderSum` (`num_out_of_order_events_on_nic`), `dupEventsSum` (`num_dup_events_on_nic`), `probeSentSum`, `probeAckRcvdSum`, `numRtoSum`, `numRtxSum`, `maxTxCountMax`, `mMarkedPktsSentSum`, `mMarkedPktsRcvdSum`, `rcvrCwndPenMean` (`calc_mean_rcvr_cwnd_pen`), `bytesInFlightMean` (`calc_mean_bytes_in_flight`), `cwndBytesMin` (`calc_min_cwnd_bytes`), `cwndBytesMean` (`calc_mean_cwnd_bytes`), `qDelayUsecMean` (`avg_calc_avg_q_delay_usec`), `qDelayUsecMax` (`max_calc_avg_q_delay_usec`), `rttUsecMax` (`max_calc_rtt_usec`), `rttUsecMean` (`avg_calc_rtt_usec`), `numQuickAdaptSum`.

**RoCE columns**, named the same way: `numPktsSentSum`, `numVerbPktsSentSum`, `numNonVerbPktsSentSum`, `numConnPktsSentSum`, `numConnPktsRcvdSum`, `rdmaWriteCntSum`, `rdmaSendCntSum`, `rdmaAtomicCntSum`, `numAcksSentSum`, `numAcksRcvdSum`, `numSacksSentSum`, `numSacksRcvdSum`, `numNacksSentSum`, `numNacksRcvdSum`, `numWritesRcvdSum`, `numSendsRcvdSum`, `numCnpSentSum`, `numCnpRcvdSum`, `outOfOrderSum` (`num_seq_out_of_order`), `numDuplicateSum`, `reorderBufPsnMax` (`max_size_reorder_buf_psn`), `reorderBufPsnMean` (`avg_size_reorder_buf_psn`), `numWqeCreatedSum`, `numWqeCompletedSum`, `numRtxSum`, `numRtoSum`, `rttUsecMax` (`max_calc_rtt_usec`), `rttUsecMean` (`avg_calc_rtt_usec`), `numRxDropsSum`, `numRxDropsNoQpDataSum`, `numRxDropsNoQpCtrlSum`, `numRxDropsAfterNakSum`, `numRxDropsGhostAckSum`, `numTxPayloadDiscardsSum`. Received packet columns appear in the record names as `recvd`; the projection spells them `Rcvd`.

Six RoCE columns appear only for runs whose NICs recorded them; runs from older simulator versions don't have them: `numRxDropsSum`, `numRxDropsNoQpDataSum`, `numRxDropsNoQpCtrlSum`, `numRxDropsAfterNakSum`, `numRxDropsGhostAckSum` and `numTxPayloadDiscardsSum`. Read a missing column as not recorded, not as `0`.

The RoCE NIC records no total of received packets, so the projection adds `numPktsRcvdSum`. It's the sum of `numConnPktsRcvdSum`, `numAcksRcvdSum`, `numSacksRcvdSum`, `numNacksRcvdSum`, `numWritesRcvdSum`, `numSendsRcvdSum` and `numCnpRcvdSum`.

## Buffer pools

The `bufferPools` projection summarizes the [`scala-switch-agg-buff-stats`](../simulation-output-files.md#switch-buffer-statistics-scala-switch-agg-buff-stats) record. `pools` holds one entry per tier, buffer class, direction and pool number, in that order.

| Field | Unit | Value |
|---|---|---|
| `tier` | | The switch tier |
| `bufferClass` | | `sharedBuffer`, `ingressUsage` or `egressQueue` |
| `direction` | | `ul` or `dl`. Absent for a shared buffer. |
| `pool` | | The pool number |
| `peakBytes` | bytes | The highest interval peak occupancy of any switch, over the run |
| `minBytes` | bytes | The lowest interval occupancy of any switch, over the run |
| `meanBytes` | bytes | The mean of the interval mean occupancy, over every row |
| `peakUtilPct` | % of the pool's limit | The highest interval peak utilization |
| `meanUtilPct` | % of the pool's limit | The mean interval utilization |
| `bufferLimitBytes` | bytes | The pool's largest buffer limit |
| `switchCount` | switches | The switches that reported the pool |
| `rowCount` | rows | The record rows the entry covers |

Utilization is computed from the byte counts as a share of the pool's buffer limit, and isn't capped. A lossless egress pool can read above 100%.
