---
title: "Time-series results"
description: "A time series shows how a metric changes over simulation time. This page describes the document mode=timeSeries returns and the columns of each metric."
---

A time series shows how a metric changes over simulation time. This page describes the document `mode=timeSeries` returns and the columns of each metric.

Request a time series with `mode=timeSeries` and one of these metrics: `nd-stats`, `pfc`, `uet-transport-stats`, `roce-transport-stats` or `scala-switch-agg-buff-stats`. [Request computed results](./computed-results.md) covers the request, its filters and its errors.

The examples on this page use `fetch_result` from [A Python helper](./computed-results.md#a-python-helper), with `sim_id` set to your simulation's ID.

```python
series, ignored = fetch_result(sim_id, "nd-stats", mode="timeSeries", tier="fsw", uldl="ul")
```

## The document

```json
{
  "simulationId": "sim_3K9VG9B0TZrUrvmv9lfDopnDAMF",
  "metric": "nd-stats",
  "tier": "fsw",
  "sourceFiles": ["sim_3K9VG9B0TZrUrvmv9lfDopnDAMF-nd-stats-0.csv"],
  "totalRowsProcessed": 96000,
  "groups": [
    {
      "simulationId": "sim_3K9VG9B0TZrUrvmv9lfDopnDAMF",
      "metric": "nd-stats",
      "tier": "fsw",
      "groupKey": null,
      "nicType": null,
      "times": [0.001, 0.002, 0.003],
      "columns": {
        "rxDropsSum": [0, 0, 2],
        "rxRateMaxGbps": [212.4, 398.0, 400.0],
        "txRateMeanGbps": [180.2, 341.7, 355.1]
      },
      "downsampledFrom": null,
      "sourceFiles": ["sim_3K9VG9B0TZrUrvmv9lfDopnDAMF-nd-stats-0.csv"],
      "totalRowsProcessed": 96000
    }
  ]
}
```

The example shows three of the twelve `nd-stats` columns.

| Field | Meaning |
|---|---|
| `groups` | Zero or more series groups. The next section says which groups each metric returns. When the run has rows for the metric but none matches the request's `tier` and filters, `scala-switch-agg-buff-stats` returns an empty array, and the other metrics return one group with an empty `times` array and empty columns. A `totalRowsProcessed` of `0` means the run has no data for the metric. |
| `sourceFiles` | The record files listed for the metric, sorted. Each entry is the file's `name` from the [file listing](./download-files.md). |
| `totalRowsProcessed` | The rows read from those files, counted before `tier` and the filters apply. |

Each group has these fields:

| Field | Meaning |
|---|---|
| `times` | Simulation time in seconds, ascending. Each value is one report time. |
| `columns` | A map from column name to an array of values. Every array has one value per entry in `times`, in the same order. Keys are sorted alphabetically. |
| `groupKey` | `null` for a metric's main group. Names the group otherwise. |
| `nicType` | Reserved. Currently always `null`, even when the request sets `nicType`, so label groups from your own request parameters. |
| `downsampledFrom` | The number of report times before [downsampling](#downsampling), or `null` when the series wasn't downsampled. |
| `simulationId`, `metric`, `tier`, `sourceFiles`, `totalRowsProcessed` | The same as the document's own fields, so a single group can be used alone. |

To work with a group as a table, pair each column with `times`:

```python
import pandas as pd

# One table per group, keyed by groupKey; the main group's key is None.
frames = {group["groupKey"]: pd.DataFrame(group["columns"],
                                          index=pd.Index(group["times"], name="timeSec"))
          for group in series["groups"]}
```

Values are never `null`. If a row the platform reads is missing a value, the request fails with `500` rather than returning a value computed from part of the network.

A record file that can't be parsed at all, for example because it lacks a required column, is handled differently. When other files parse, the platform skips it and computes from the rest, and the file still appears in `sourceFiles`. The request fails only when no file can be parsed.

A run with no data for the metric, once its results are settled, returns a document with an empty `groups` array and `totalRowsProcessed` `0`.

## Network device statistics (`nd-stats`)

`nd-stats` returns one group. At each report time, it combines the rows of every interface the request selects: the `tier`, `nodeId`, `ifid`, `nicType` and `uldl` filters all apply.

| Column | Unit | Value at each report time |
|---|---|---|
| `txRateMeanGbps` | Gbps | Mean transmit rate across the selected interfaces |
| `txRateMinGbps` | Gbps | Lowest transmit rate of any selected interface |
| `txRateMaxGbps` | Gbps | Highest transmit rate of any selected interface |
| `rxRateMeanGbps` | Gbps | Mean receive rate across the selected interfaces |
| `rxRateMinGbps` | Gbps | Lowest receive rate of any selected interface |
| `rxRateMaxGbps` | Gbps | Highest receive rate of any selected interface |
| `txUtilMeanPct` | % | Mean transmit link utilization |
| `txUtilMaxPct` | % | Highest transmit link utilization |
| `rxUtilMeanPct` | % | Mean receive link utilization |
| `rxUtilMaxPct` | % | Highest receive link utilization |
| `txDropsSum` | packets | Transmit drops so far, summed over the selected interfaces |
| `rxDropsSum` | packets | Receive drops so far, summed over the selected interfaces |

The rates and utilizations are the record's `tx_rate_Gbps`, `rx_rate_Gbps`, `tx_link_percent_util` and `rx_link_percent_util` columns. Idle interfaces count as `0` in the means.

The drop columns sum the record's cumulative `tx_drops` and `rx_drops` counters. They are running totals since the start of the run, not drops per interval. When `downsampledFrom` is `null`, the difference between consecutive values is the drops in that report interval. In a [downsampled](#downsampling) group, a difference covers every interval between the two kept report times.

`nicType` separates the two kinds of NIC traffic. `scaleOut` selects scale-out interfaces and every switch interface. `scaleUp` selects scale-up interfaces, which the simulation records only when its configuration turns on scale-up statistics.

## Priority flow control (`pfc`)

`pfc` returns a main group and one group per network tier. The `tier`, `nodeId`, `ifid`, `priority` and `uldl` filters all apply.

### The main group

The main group, `groups[0]`, has a `groupKey` of `null`. It sums the record's cumulative counters over the selected interfaces and priorities, so its columns are running totals:

| Column | Unit | Value at each report time |
|---|---|---|
| `xoffTxSum` | frames | Pause (XOFF) frames sent so far |
| `xoffRxSum` | frames | Pause (XOFF) frames received so far |
| `xonTxSum` | frames | Resume (XON) frames sent so far |
| `xonRxSum` | frames | Resume (XON) frames received so far |
| `timePausedUsecSum` | µs | Time paused so far, summed over interfaces and priorities |
| `ecnMarkedSum` | packets | Packets marked with ECN so far |
| `intervalXoffEgrOccUsecMax` | µs | The largest `interval_total_time_xoff_egr_occ_usec` of any selected interface and priority |

`intervalXoffEgrOccUsecMax` reads a record column that keeps growing over the run despite its name, so it never decreases. To see how badly ports were blocked in each interval, use the tier groups below.

An interface and priority appear in the PFC record only after one of their counters first changes. Before then, they add nothing to these sums.

### The tier groups

After the main group comes one group for each tier present in the selected rows: `ssw`, `fsw`, `rsw` and `nic`, in that order. Each group's `groupKey` is its tier. A run that reported only one time has no tier groups.

The tier groups measure head-of-line blocking. For each series, meaning one interface at one priority on one node, the platform takes the growth of its cumulative `total_xoff_time_egr_occ_usec` between consecutive report times. That growth, divided by the time between the reports, is the share of that interval the series spent paused while its egress queue held data. A series' first report is measured from zero: its counter value, over the gap since the previous report time in the run, or at the run's first report time, the gap to the next one.

| Column | Unit | Value at each report time |
|---|---|---|
| `egrOccPausedPctMax` | % of the interval | The highest blocked share of any series in the tier |
| `egrOccPausedPctMean` | % of the interval | The mean blocked share over the tier's measured series |
| `egrOccPausingSeries` | series | Measured series with a blocked share above zero |
| `egrOccReportingSeries` | series | Series measured in this interval |
| `egrOccExcludedSeries` | series | Series with an interval that couldn't be measured |

A blocked share can read above 100%. The simulator adds a pause episode's whole duration to the counter when the episode ends. An episode longer than one interval therefore lands in the interval where it ends, and the intervals it spanned show none of it. An episode still open when the run ends is never counted.

An interval can't be measured in four cases:

- the counter decreases;
- the report time repeats;
- the interval would span a repeated report time;
- a value it needs is missing or not finite.

Once one of a series' intervals can't be measured, the series is excluded from then to the end of the run, and is counted in `egrOccExcludedSeries` at each of those report times. A decrease of at most 10⁻⁶ µs is rounding, and counts as no growth rather than a decrease.

## Transport statistics (`uet-transport-stats`, `roce-transport-stats`)

Each transport metric returns one group, built from the NICs' interval columns: the record's columns whose names start with `ivl_`. The NIC writes each interval column fresh for every report interval. So every value in these series is a per-interval value, not a running total.

At each report time, the platform combines the NICs that reported then:

- A count is summed over the NICs. These columns end in `Sum`.
- A largest value is the highest of any NIC. These columns end in `Max`.
- A smallest value is the lowest of any NIC. These columns end in `Min`.
- A mean is averaged over the NICs, each NIC weighted equally, idle NICs included. These columns end in `Mean`.

Transport records belong to NICs, so `tier=all` and `tier=nic` return the same series. A switch tier returns one group with an empty `times` array and the metric's columns, each an empty array. Its `totalRowsProcessed` still counts the rows read. Only the `tier` filter applies.

The two transports report on their own timelines. To compare a UET series with a RoCE series, match them on `times`, never by array position.

### UET

| Column | Record column | Unit |
|---|---|---|
| `intervalTotalPktsSentSum` | `ivl_total_pkts_sent` | packets |
| `intervalTotalPktsRcvdSum` | `ivl_total_pkts_rcvd` | packets |
| `intervalWritePktsSentSum` | `ivl_write_pkts_sent` | packets |
| `intervalWritePktsRcvdSum` | `ivl_write_pkts_rcvd` | packets |
| `intervalAckPktsSentSum` | `ivl_ack_pkts_sent` | packets |
| `intervalAckPktsRcvdSum` | `ivl_ack_pkts_rcvd` | packets |
| `intervalNackPktsSentSum` | `ivl_nack_pkts_sent` | packets |
| `intervalNackPktsRcvdSum` | `ivl_nack_pkts_rcvd` | packets |
| `intervalWqesCreatedSum` | `ivl_wqes_created` | work queue entries |
| `intervalWqesCompletedSum` | `ivl_wqes_completed` | work queue entries |
| `intervalOutOfOrderSum` | `ivl_num_out_of_order_events_on_nic` | events |
| `intervalDupEventsSum` | `ivl_num_dup_events_on_nic` | events |
| `intervalProbeSentSum` | `ivl_probe_sent` | probes |
| `intervalProbeAckRcvdSum` | `ivl_probe_ack_rcvd` | probe acknowledgments |
| `intervalNumRtoSum` | `ivl_num_rto` | retransmission timeouts |
| `intervalNumRtxSum` | `ivl_num_rtx` | retransmitted packets |
| `intervalMMarkedPktsSentSum` | `ivl_m_marked_pkts_sent` | packets |
| `intervalMMarkedPktsRcvdSum` | `ivl_m_marked_pkts_rcvd` | packets |
| `intervalNumQuickAdaptSum` | `ivl_num_quick_adapt` | events |
| `intervalMaxOutOfOrderOnFlowMax` | `ivl_max_out_of_order_on_flow` | packets |
| `intervalMaxTxCountMax` | `ivl_max_tx_count` | transmissions |
| `intervalRcvrCwndPenMin`, `intervalRcvrCwndPenMean`, `intervalRcvrCwndPenMax` | `ivl_calc_min_rcvr_cwnd_pen`, `ivl_calc_mean_rcvr_cwnd_pen`, `ivl_calc_max_rcvr_cwnd_pen` | 1/128 |
| `intervalBytesInFlightMin`, `intervalBytesInFlightMean`, `intervalBytesInFlightMax` | `ivl_calc_min_bytes_in_flight`, `ivl_calc_mean_bytes_in_flight`, `ivl_calc_max_bytes_in_flight` | bytes |
| `intervalCwndBytesMin`, `intervalCwndBytesMean`, `intervalCwndBytesMax` | `ivl_calc_min_cwnd_bytes`, `ivl_calc_mean_cwnd_bytes`, `ivl_calc_max_cwnd_bytes` | bytes |
| `intervalQDelayUsecMin`, `intervalQDelayUsecMean`, `intervalQDelayUsecMax` | `ivl_min_calc_avg_q_delay_usec`, `ivl_avg_calc_avg_q_delay_usec`, `ivl_max_calc_avg_q_delay_usec` | µs |
| `intervalRttUsecMin`, `intervalRttUsecMean`, `intervalRttUsecMax` | `ivl_min_calc_rtt_usec`, `ivl_avg_calc_rtt_usec`, `ivl_max_calc_rtt_usec` | µs |

The [UET transport statistics](../models/scala-uet-nic/records.md#uet-transport-stats) record describes each source column.

### RoCE

| Column | Record column | Unit |
|---|---|---|
| `intervalNumPktsSentSum` | `ivl_num_pkts_sent` | packets |
| `intervalNumPktsRcvdSum` | The sum of `ivl_num_conn_pkts_recvd`, `ivl_num_acks_recvd`, `ivl_num_sacks_recvd`, `ivl_num_nacks_recvd`, `ivl_num_writes_recvd`, `ivl_num_sends_recvd` and `ivl_num_cnp_recvd` | packets |
| `intervalNumVerbPktsSentSum` | `ivl_num_verb_pkts_sent` | packets |
| `intervalNumNonVerbPktsSentSum` | `ivl_num_non_verb_pkts_sent` | packets |
| `intervalNumConnPktsSentSum` | `ivl_num_conn_pkts_sent` | packets |
| `intervalNumConnPktsRcvdSum` | `ivl_num_conn_pkts_recvd` | packets |
| `intervalRdmaWriteCntSum` | `ivl_rdma_write_cnt` | packets |
| `intervalRdmaSendCntSum` | `ivl_rdma_send_cnt` | packets |
| `intervalRdmaAtomicCntSum` | `ivl_rdma_atomic_cnt` | packets |
| `intervalNumAcksSentSum` | `ivl_num_acks_sent` | packets |
| `intervalNumAcksRcvdSum` | `ivl_num_acks_recvd` | packets |
| `intervalNumSacksSentSum` | `ivl_num_sacks_sent` | packets |
| `intervalNumSacksRcvdSum` | `ivl_num_sacks_recvd` | packets |
| `intervalNumNacksSentSum` | `ivl_num_nacks_sent` | packets |
| `intervalNumNacksRcvdSum` | `ivl_num_nacks_recvd` | packets |
| `intervalNumWritesRcvdSum` | `ivl_num_writes_recvd` | packets |
| `intervalNumSendsRcvdSum` | `ivl_num_sends_recvd` | packets |
| `intervalNumCnpSentSum` | `ivl_num_cnp_sent` | packets |
| `intervalNumCnpRcvdSum` | `ivl_num_cnp_recvd` | packets |
| `intervalOutOfOrderSum` | `ivl_num_seq_out_of_order` | gaps |
| `intervalNumDuplicateSum` | `ivl_num_duplicate` | packets |
| `intervalNumWqeCreatedSum` | `ivl_num_wqe_created` | work queue entries |
| `intervalNumWqeCompletedSum` | `ivl_num_wqe_completed` | work queue entries |
| `intervalNumRtxSum` | `ivl_num_rtx` | retransmission episodes |
| `intervalNumRtoSum` | `ivl_num_rto` | retransmission timeouts |
| `intervalNumRxDropsSum` | `ivl_num_rx_drops` | packets |
| `intervalNumRxDropsNoQpDataSum` | `ivl_num_rx_drops_no_qp_data` | packets |
| `intervalNumRxDropsNoQpCtrlSum` | `ivl_num_rx_drops_no_qp_ctrl` | packets |
| `intervalNumRxDropsAfterNakSum` | `ivl_num_rx_drops_after_nak` | packets |
| `intervalNumRxDropsGhostAckSum` | `ivl_num_rx_drops_ghost_ack` | packets |
| `intervalNumTxPayloadDiscardsSum` | `ivl_num_tx_payload_discards` | packets |
| `intervalReorderBufPsnMin`, `intervalReorderBufPsnMean`, `intervalReorderBufPsnMax` | `ivl_min_size_reorder_buf_psn`, `ivl_avg_size_reorder_buf_psn`, `ivl_max_size_reorder_buf_psn` | packet sequence numbers |
| `intervalRttUsecMin`, `intervalRttUsecMean`, `intervalRttUsecMax` | `ivl_min_calc_rtt_usec`, `ivl_avg_calc_rtt_usec`, `ivl_max_calc_rtt_usec` | µs |

The five `intervalNumRxDrops…Sum` columns and `intervalNumTxPayloadDiscardsSum` appear only for runs whose NICs recorded them; runs from older simulator versions don't have them. Read a missing column as not recorded, not as `0`.

`intervalOutOfOrderSum` counts gaps, not packets: one for each NAK the receiving NIC sent ([Records the transport writes](../models/scala-roce-nic/transport.md#records-the-transport-writes)). The packets the NIC discarded behind a gap are in `intervalNumRxDropsAfterNakSum`.

`intervalNumRtxSum` counts retransmission episodes, not packets: one for each NAK the sending NIC received and for each transport timer expiry. Each episode resends the whole window from the PSN it rewinds to. `intervalRdmaWriteCntSum` counts every data packet the NIC sends, for RDMA writes and SENDs alike, retransmissions included, and `intervalNumWritesRcvdSum` every data packet it receives. `intervalRdmaSendCntSum` and `intervalNumSendsRcvdSum` are always `0`, because the Scala RoCE NIC sends a SEND's packets as data packets. `intervalRdmaAtomicCntSum` is always `0`: the NIC never reports an atomic packet.

The RoCE NIC records no total of received packets, so the platform adds one: `intervalNumPktsRcvdSum`. The [RoCE transport statistics](../simulation-output-files.md#roce-transport-statistics-roce-transport-stats) section describes each source column.

## Switch buffers (`scala-switch-agg-buff-stats`)

`scala-switch-agg-buff-stats` returns one group per buffer pool, and no main group. Only the `tier` filter applies.

A pool is identified by its tier, buffer class, direction and pool number. The group's `groupKey` joins those four with colons: `{tier}:{bufferClass}:{direction}:{pool}`, for example `rsw:egressQueue:ul:0`. The buffer classes are `sharedBuffer`, `ingressUsage` and `egressQueue`. A shared buffer has no direction, so its key carries `-` in that place, as in `fsw:sharedBuffer:-:0`.

Groups come in tier, buffer class, direction and pool order. A group's `times` are the report times at which that pool reported, so different pools can have different `times`.

At each report time, a group combines every switch that reported that pool:

| Column | Unit | Value |
|---|---|---|
| `peakBytes` | bytes | The highest interval peak occupancy of any switch |
| `minBytes` | bytes | The lowest interval occupancy of any switch |
| `meanBytes` | bytes | The mean of the switches' interval mean occupancy |
| `peakUtilPct` | % of the pool's limit | The highest interval peak utilization of any switch |
| `minUtilPct` | % of the pool's limit | The lowest interval utilization of any switch |
| `meanUtilPct` | % of the pool's limit | The mean of the switches' interval mean utilization |
| `bufferLimitBytes` | bytes | The pool's buffer limit |
| `switchCount` | switches | The switches that reported the pool |

Utilization is computed from the byte counts as a share of the pool's buffer limit, and isn't capped. A lossless egress pool can read above 100%.

## Downsampling

A group with more than 10,000 report times is downsampled before it's served. Its `downsampledFrom` field then holds the original number of report times.

Downsampling divides the run into equal time buckets and keeps a few report times from each:

- The bucket's first and last report times.
- For each of the metric's tracked columns, listed in the table below, the report times of its lowest and highest values in the bucket.

Every kept report time carries the values of all its columns. So the tracked columns keep their peaks and dips, even though most report times are dropped. Other columns are only sampled at the kept report times.

| Metric | Tracked columns | Buckets | Most report times served |
|---|---|---|---|
| `nd-stats` | The ten rate and utilization columns | 350 | 7,700 |
| `pfc`, main group | `intervalXoffEgrOccUsecMax` | 2,000 | 8,000 |
| `pfc`, tier groups | `egrOccPausedPctMax`, `egrOccPausedPctMean` | 1,300 | 7,800 |
| `uet-transport-stats` | Every column | 100 | 7,400 |
| `roce-transport-stats` | Every column | 100 | 7,600 |
| `scala-switch-agg-buff-stats` | The six byte and utilization columns | 550 | 7,700 |

Running totals, such as `txDropsSum`, keep their meaning: each served value is the total at that report time. Per-interval values, such as the transport columns, are values of the intervals that were kept. Don't sum them over a downsampled series to get a run total. Use the [summary](./summary.md) instead.
