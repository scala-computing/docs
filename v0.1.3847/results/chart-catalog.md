---
title: "Charts in the web app"
description: "The Scala web app draws a simulation's results as charts, on up to five tabs. This page lists every chart, says what it shows, and gives the API request..."
---

The Scala web app draws a simulation's results as charts, on up to five tabs. This page lists every chart, says what it shows, and gives the API request and fields behind it, so you can reproduce or extend any chart yourself.

The [Charts](../api-reference/charts.md) API reference covers chart definitions, which describe how a chart is drawn rather than a simulation's data, on platforms that serve them.

Each chart has a name and an ID. The name is what the web app shows. The ID, such as `TU2`, is the chart's stable key; it appears in a chart's link when you share it.

## How to read the chart types

| Chart type | What it shows |
|---|---|
| Band | A line for the mean, inside a shaded band from the lowest to the highest value at each moment |
| Step | A running total over time. It only rises, so a steep step marks a burst. |
| Lollipop | A count per report interval, as one stem per interval |
| Heat map | A grid over time, colored by value |
| Bullet | One figure against shaded bands that grade it |
| Bullet rows | One bullet per network tier |
| Table with sparklines | Rows of figures, each with a small trend chart |
| Table | Rows of figures, with no trend charts |
| Table with inline bullets | Rows of percentiles, each drawn as a small bullet |

## Filters in the web app

Some charts offer filters. Each one maps to a request parameter or to a choice of fields:

| Web-app filter | API equivalent |
|---|---|
| **Tier** | The `tier` parameter: **All Tiers** is `all`, and **Spine (SSW)**, **Fabric (FSW)**, **Rack (RSW)** and **NIC** are `ssw`, `fsw`, `rsw` and `nic`. |
| **Direction** | The `uldl` parameter: **Uplink** is `ul`, **Downlink** is `dl`, and **Both** omits it. |
| **TX/RX** | No parameter. **TX**, the default, reads a document's transmit fields, and **RX** its receive fields. |

A chart's fixed NIC class, such as scale-out only, is the `nicType` parameter. [Request computed results](./computed-results.md#filter-the-result) describes every parameter.

The Tier control applies to every chart on its tab:

- **All Tiers** shows every chart.
- A single tier shows only the charts whose **Filters** below include Tier. The scale-up charts, `TU1A` and `TU6`, show only at **NIC**.
- At **Spine (SSW)**, **Fabric (FSW)** and **Rack (RSW)**, two charts take a shorter title, since the tier already names the links: `TU1` is titled **Per-port link utilization**, and `TU2` **Throughput**.

The requests below use the parameter values the web app sends by default: `tier=all`, and no `uldl`.

## Summary

On a completed run, the Summary tab currently shows only its tables, `S7`, `S8` and `S9`, and the throughput chart `TU12`. The web app doesn't show the other Summary charts there, but their requests and fields work as this page describes, so you can still compute each figure.

| Chart | ID | Type | Request | Unit | Shown on the tab |
|---|---|---|---|---|---|
| Network throughput | `S1` | Bullet | `metric=nd-stats&mode=summary` | Gbps | No |
| Packet drop rate | `S2` | Bullet | `metric=nd-stats&mode=summary` | ratio | No |
| p99 workload completion time | `S3` | Bullet | `metric=ranks&mode=summary`, or `metric=perf&mode=summary` | ms | No |
| Total PFC pause time | `S4` | Bullet | `metric=pfc&mode=summary` | µs | No |
| Fabric link utilization | `S5` | Bullet | `metric=nd-stats&mode=utilizationBins&tier=fsw` | % | No |
| Switch bandwidth by tier | `S6` | Bullet rows | The run's configuration, not a results request | Gbps | No |
| Network interface statistics by tier | `S7` | Table with sparklines | `metric=nd-stats&mode=summary`, plus `mode=timeSeries` at each tier for the trends | | Yes |
| PFC statistics by tier | `S8` | Table | `metric=pfc&mode=summary` | | Yes |
| PFC pause frames | `S11` | Step | `metric=pfc&mode=timeSeries` | frames | No |
| Uplink and downlink throughput by tier | `TU12` | Band | `metric=nd-stats&mode=timeSeries`, once per link group | Gbps | Yes |
| Top ports by severity class | `S9` | Table with sparklines | `metric=nd-stats&mode=topPorts` | ratio, µs | Yes |

### Network throughput (`S1`)

- **Shows:** the run's average throughput, its 99th percentile and its peak.
- **Reads:** `network.throughput.avgGbps`, `p99Gbps` and `maxGbps`.
- **How to read it:** the figures pool every interface's transmit and receive rates over the run, leaving out idle samples. When the run yields `network.linkCapacityGbps`, the bands grade throughput against that capacity. The figures include scale-up traffic.
- **Export columns:** Measure, Average throughput (Gbps), p99 (Gbps), Peak throughput (Gbps).

### Packet drop rate (`S2`)

- **Shows:** the share of all packets dropped over the run.
- **Reads:** `network.dropRate`.
- **How to read it:** the bands run up to 0.01% (negligible loss), 0.1% (within tolerance), 1% (elevated loss) and above (severe loss). 0% is best.
- **Export columns:** Measure, Drop rate, Tolerance.

### p99 workload completion time (`S3`)

- **Shows:** the 99th-percentile completion time, in milliseconds. For workloads other than Chakra, it also marks the median and the maximum.
- **Reads:** for a Chakra workload, `ranks.p99CompletionTimeUs`. For any other workload, `performance.p99LatencyUsec`, `p50LatencyUsec` and `maxLatencyUsec`. The web app uses the ranks summary whenever the run has one.
- **How to read it:** for a Chakra workload, the bands run up to 5 ms (tight tail), 15 ms (moderate tail) and 60 ms (long tail). For other workloads, they run up to 1 ms (fast), 2.5 ms (acceptable) and 100 ms (slow). The ranks summary has no median or maximum, so for a Chakra workload only the p99 is measured: the chart's other two marks, and the export's Median and Maximum columns, hold fixed values of 5 ms and 60 ms.
- **Export columns:** Measure, p99 completion time (ms), Median (ms), Maximum (ms).

### Total PFC pause time (`S4`)

- **Shows:** how long ports spent paused by PFC, summed over every port and priority.
- **Reads:** `pfc.totalTimePausedUsec`.
- **How to read it:** the bands run up to 1,000 µs (minimal backpressure), 5,000 µs (moderate) and 100,000 µs (heavy). 0 is best.
- **Export columns:** Measure, Pause time (µs).

### Fabric link utilization (`S5`)

- **Shows:** the mean utilization of the fabric switches' links over the whole run, transmit and receive.
- **Reads:** `tx.meanPct` and `rx.meanPct` of the [link-utilization document](./heat-maps.md#run-wide-statistics).
- **How to read it:** transmit is the traffic leaving the fabric switches, and receive the traffic arriving at them. The bands run up to 20% (underused), 70% (healthy), 90% (heavily loaded) and above (saturated).
- **Missing when:** the run has no fabric switches.
- **Export columns:** Measure, Mean link utilization (%).

### Switch bandwidth by tier (`S6`)

- **Shows:** each switch tier's deployed link bandwidth, graded against that tier's switching capacity.
- **Requests:** `GET /api/v1/configurations/{config_id}/versions/{version}/switch-bandwidth`, for the `configurationId` and `configurationVersion` that `GET /api/v1/simulations/{sim_id}` returns. This describes the configuration the simulation ran, not its results.
- **Reads:** `tiers`, one entry per network tier, with `networkTier`, `usedCapacityGbps` and `switchingCapacityGbps`. Either figure is `null` when the tier's switches don't all report it.
- **Missing when:** the configuration version has no switch bandwidth record. The request then returns `404`.
- **Export columns:** Tier, Used bandwidth (Gbps), Switching capacity (Gbps).

### Network interface statistics by tier (`S7`)

- **Shows:** per tier: total packets, drops, drop rate, average and peak throughput, and a throughput trend.
- **Reads:** `network.byTier`, and each tier's `throughput.avgGbps` and `maxGbps`. Each tier's trend is `txRateMeanGbps` from `metric=nd-stats&mode=timeSeries` at that tier.
- **How to read it:** the throughput columns pool the nonzero transmit and receive rate samples of every interface in the tier, so idle time doesn't lower them. The trend is a different measure: the mean send rate across the tier's interfaces at each moment, with idle interfaces counted as 0. The figures include scale-up traffic.
- **Export columns:** Tier, Total packets, Packet drops, Drop rate (ratio), Average throughput (Gbps), Peak throughput (Gbps), Throughput trend (Gbps).

### PFC statistics by tier (`S8`)

- **Shows:** per tier and direction: pause frames sent, pause frames received, and time paused.
- **Reads:** `pfc.byTier`.
- **How to read it:** the table has no trend charts.
- **Export columns:** Tier / direction, Pause frames sent, Pause frames received, Time paused (µs).

### PFC pause frames (`S11`)

- **Shows:** running totals of PFC pause frames sent and received, over every port.
- **Reads:** `xoffTxSum` and `xoffRxSum` of the [PFC time series](./time-series.md#the-main-group).
- **Export columns:** Simulation time (s), Pause frames, TX/RX.

### Uplink and downlink throughput by tier (`TU12`)

- **Shows:** throughput of several groups of links on one axis, each as a band with its mean.
- **Requests:** one `nd-stats` time series per link group:

  | Link group | Parameters |
  |---|---|
  | Spine downlink | `tier=ssw&uldl=dl` |
  | Fabric uplink | `tier=fsw&uldl=ul` |
  | Fabric downlink | `tier=fsw&uldl=dl` |
  | Rack uplink | `tier=rsw&uldl=ul` |
  | Rack downlink | `tier=rsw&uldl=dl` |
  | NIC uplink | `tier=nic&uldl=ul&nicType=scaleOut` |
  | NIC scale-up | `tier=nic&uldl=ul&nicType=scaleUp` |

  The web app shows the fabric downlink and rack uplink groups first; the others can be turned on. NIC uplink leaves out scale-up traffic, which NIC scale-up plots.
- **Reads:** `txRateMinGbps`, `txRateMeanGbps` and `txRateMaxGbps`, or the `rx` equivalents, for each group.
- **Filters:** TX/RX.
- **Empty when:** no traffic crossed the selected links.
- **Export columns:** Elapsed time (s), Throughput floor (Gbps), Throughput ceiling (Gbps), Mean throughput (Gbps), Slice and TX/RX.

### Top ports by severity class (`S9`)

- **Shows:** the ports with the worst congestion, ranked by severity class: drops before PFC pausing, PFC before ECN marking, ECN before load alone.
- **Reads:** a ranking of the [top-ports document](./top-ports.md), the `severity` ranking unless you choose another. Each port shows a row for each drop, pause and mark measure it had, then its transmit and receive utilization, each with its peak, peak time and trend.
- **Ranking:** the chart's Ranking control switches between the document's six rankings:

  | Ranking control | Ranking | Title shown |
  |---|---|---|
  | Severity class | `rankings.severity` | Top ports by severity class |
  | Drops | `rankings.drops` | Top ports by drops |
  | PFC pause | `rankings.pfc` | Top ports by PFC pause |
  | ECN marks | `rankings.ecn` | Top ports by ECN marks |
  | Utilization | `rankings.util` | Top ports by utilization |
  | Round-trip time | `rankings.rtt` | Top ports by round-trip time |

  The round-trip time ranking lists NIC ports only, in µs; every other ranking's values are ratios.
- **Request details:** the web app sends no `portsPerRanking`, so each ranking holds the default 5 ports.
- **Export columns:** Port and measure, Severity class, Peak share (ratio), Peak round-trip time (µs), Peak time (s), Measure trend (ratio, or µs under the Round-trip time ranking).

## Throughput & utilization

| Chart | ID | Type | Request | Unit |
|---|---|---|---|---|
| Scale-out per-port link utilization | `TU1` | Heat map | `metric=nd-stats&mode=utilizationBins&nicType=scaleOut` | share of interfaces |
| Scale-up link utilization | `TU1A` | Heat map | `metric=nd-stats&mode=utilizationBins&nicType=scaleUp` | share of interfaces |
| Scale-out throughput | `TU2` | Band | `metric=nd-stats&mode=timeSeries&nicType=scaleOut` | Gbps |
| Scale-out uplink fairness per switch | `TU3` | Heat map | `metric=nd-stats&mode=uplinkFairness` | Jain index |
| Scale-up throughput | `TU6` | Band | `metric=nd-stats&mode=timeSeries&nicType=scaleUp` | Gbps |

### Scale-out per-port link utilization (`TU1`)

- **Shows:** how the scale-out interfaces spread across ten utilization bands at each moment. Scale-up links are left out; `TU1A` shows them.
- **Reads:** the `cells`, `columns` and `binEdgesPct` of the [link-utilization document](./heat-maps.md#link-utilization).
- **How to read it:** each cell is one band at one time, colored by the share of interfaces in the band. [Read a cell as a share](./heat-maps.md#read-a-cell-as-a-share) gives the formula. Each port counts once, in the selected direction.
- **Filters:** Tier, Direction, TX/RX.
- **Export columns:** Elapsed time (s), Link utilization, Interfaces, Share of interfaces (fraction).

### Scale-up link utilization (`TU1A`)

- **Shows:** the same bands for scale-up interfaces only.
- **Filters:** TX/RX.
- **Empty when:** the run recorded no scale-up interfaces. A Chakra workload records them when its `ScaleUpStatsEnabled` attribute is `true`, as [Scale-up records](../models/chakra-workload/records.md#scale-up-records) describes.
- **Export columns:** as `TU1`.

### Scale-out throughput (`TU2`)

- **Shows:** the scale-out interfaces' throughput. The line is the mean across ports, and the band runs from the slowest to the fastest port at each moment.
- **Reads:** `txRateMinGbps`, `txRateMeanGbps` and `txRateMaxGbps`, or the `rx` equivalents, of the [`nd-stats` time series](./time-series.md#network-device-statistics-nd-stats).
- **How to read it:** scale-up traffic is left out here and plotted by `TU6`. The Summary tab's throughput figures include it.
- **Filters:** Tier, Direction, TX/RX.
- **Empty when:** no traffic crossed the selected links.
- **Export columns:** Elapsed time (s), Scale-out throughput floor, ceiling and mean (Gbps), TX/RX.

### Scale-out uplink fairness per switch (`TU3`)

- **Shows:** for each fabric and rack switch, how evenly it spread the bytes it sent upward over its uplinks.
- **Reads:** the `switches` and `cells` of the [uplink-fairness document](./heat-maps.md#uplink-fairness); each cell's `fairnessIndex`.
- **How to read it:** each row is a switch, least fair at the top, and each cell is one stretch of time. 1 means every uplink sent the same; lower means a few uplinks carried most of the traffic. The web app dims cells whose `meanUtilPct` is under 5%, since a handful of packets decides their index.
- **Filters:** Tier.
- **Export columns:** Elapsed time (s), Switch, Fairness (Jain index), Uplink TX (MB), Mean uplink utilization (%), Usable time (report times).

### Scale-up throughput (`TU6`)

- **Shows:** the scale-up interfaces' throughput, as a band with its mean.
- **Reads:** as `TU2`.
- **Filters:** TX/RX.
- **Empty when:** the run recorded no scale-up interfaces. A Chakra workload records them when its `ScaleUpStatsEnabled` attribute is `true`, as [Scale-up records](../models/chakra-workload/records.md#scale-up-records) describes.
- **Export columns:** Elapsed time (s), Scale-up throughput floor, ceiling and mean (Gbps), TX/RX.

## Congestion & drops

| Chart | ID | Type | Request | Unit |
|---|---|---|---|---|
| PFCs | `CD11` | Step | `metric=pfc&mode=timeSeries` | frames |
| ECNs | `CD12` | Step | `metric=pfc&mode=timeSeries` | packets |
| Packet drops | `CD1` | Step | `metric=nd-stats&mode=timeSeries` | packets |
| Head-of-line blocking severity by tier | `CD3` | Heat map | `metric=pfc&mode=timeSeries` | % of the interval |
| Shared buffer pool usage by tier | `CD9` | Band | `metric=scala-switch-agg-buff-stats&mode=timeSeries` | % of the pool's limit |
| Uplink ingress buffer pool usage by tier | `CD10IU` | Band | `metric=scala-switch-agg-buff-stats&mode=timeSeries` | % of the pool's limit |
| Downlink ingress buffer pool usage by tier | `CD10ID` | Band | `metric=scala-switch-agg-buff-stats&mode=timeSeries` | % of the pool's limit |
| Uplink egress queue pool usage by tier | `CD10EU` | Band | `metric=scala-switch-agg-buff-stats&mode=timeSeries` | % of the pool's limit |
| Downlink egress queue pool usage by tier | `CD10ED` | Band | `metric=scala-switch-agg-buff-stats&mode=timeSeries` | % of the pool's limit |
| Congestion notifications received | `T13` | Lollipop | `metric=roce-transport-stats&mode=timeSeries` | packets |

### PFCs (`CD11`)

- **Shows:** running totals of pause (XOFF) and resume (XON) frames, sent or received.
- **Reads:** `xoffTxSum`, `xoffRxSum`, `xonTxSum` and `xonRxSum` of the [PFC time series](./time-series.md#the-main-group).
- **Filters:** Tier, Direction, TX/RX.
- **Empty when:** no switch queue filled far enough to pause a sender.
- **Export columns:** Simulation time (s), Running total of pause and resume frames, PFC signal and TX/RX.

### ECNs (`CD12`)

- **Shows:** the running total of packets marked with ECN.
- **Reads:** `ecnMarkedSum` of the PFC time series.
- **Filters:** Tier, Direction.
- **Empty when:** no queue crossed its marking threshold.
- **Export columns:** Simulation time (s), Running total of ECN-marked packets.

### Packet drops (`CD1`)

- **Shows:** running totals of dropped packets, on transmit and on receive.
- **Reads:** `txDropsSum` and `rxDropsSum` of the [`nd-stats` time series](./time-series.md#network-device-statistics-nd-stats).
- **Filters:** Tier, Direction, TX/RX.
- **Empty when:** no packet was dropped.
- **Export columns:** Simulation time (s), Packet drops, TX/RX.

### Head-of-line blocking severity by tier (`CD3`)

- **Shows:** per tier and moment, the largest share of the interval that any one port and priority spent paused while its egress queue held data.
- **Reads:** `egrOccPausedPctMax` of the PFC time series' [tier groups](./time-series.md#the-tier-groups).
- **How to read it:** rows run from spine at the top through fabric and rack to NIC. A blocked stretch is counted when it ends, so a stretch longer than an interval shows above 100% where it ends, with zeros where it ran. A stretch still under way when the run ends isn't counted. Colors stop at 100%; the value itself can be higher.
- **Filters:** Direction.
- **Export columns:** Simulation time (s), Network tier, Worst port-priority blocked share (%).

### Switch buffer pool usage (`CD9`, `CD10IU`, `CD10ID`, `CD10EU`, `CD10ED`)

These five charts share one request and split its pool groups by buffer class and direction:

| Chart | Pools shown |
|---|---|
| `CD9` Shared buffer pool usage by tier | `sharedBuffer` |
| `CD10IU` Uplink ingress buffer pool usage by tier | `ingressUsage`, `ul` |
| `CD10ID` Downlink ingress buffer pool usage by tier | `ingressUsage`, `dl` |
| `CD10EU` Uplink egress queue pool usage by tier | `egressQueue`, `ul` |
| `CD10ED` Downlink egress queue pool usage by tier | `egressQueue`, `dl` |

- **Shows:** for each tier and pool, how full the switches' pools were, as a share of the pool's limit.
- **Reads:** `minUtilPct`, `meanUtilPct` and `peakUtilPct` of each [buffer-pool group](./time-series.md#switch-buffers-scala-switch-agg-buff-stats).
- **How to read it:** at each moment the band runs from the emptiest to the fullest switch in the tier, and the line is the mean across its switches. The legend names each tier and pool. An egress pool can read above 100% when it borrows headroom.
- **Filters:** Tier.
- **Export columns:** Simulation time (s), Lowest, Highest and Mean switch pool usage (%), Tier and pool.

### Congestion notifications received (`T13`)

- **Shows:** congestion notification packets sent and received in each interval, summed over every NIC.
- **Reads:** `intervalNumCnpSentSum` and `intervalNumCnpRcvdSum` of the [RoCE time series](./time-series.md#roce).
- **Filters:** TX/RX.
- **Shown for:** runs that record RoCE transport statistics.
- **Empty when:** no receiver signaled congestion back to a sender.
- **Export columns:** Elapsed time (s), Congestion notifications, TX/RX.

## Transport

The Transport tab follows the transports the simulation's configuration turns statistics on for. The web app reads them from the `transportStats` field of `GET /api/v1/simulations/{sim_id}`, which lists `uet`, `roce`, both or neither.

- The tab appears only when `transportStats` lists at least one transport.
- A chart with a UET and a RoCE variant reads UET when `transportStats` lists `uet`, and RoCE when it lists only `roce`.
- A chart for one transport appears only when `transportStats` lists that transport.

`transportStats` lists what the configuration declares. A transport it lists can still have no data, when the topology places no NIC that uses it. An empty list means the configuration declares neither. When the field is absent, the platform couldn't work out the set, for example because the configuration can no longer be read, and the tab doesn't appear.

| Chart | ID | Type | UET request | RoCE request | Unit |
|---|---|---|---|---|---|
| Packets by direction | `T1` | Table with sparklines | `metric=uet-transport-stats&mode=summary`, plus `mode=timeSeries` for the trends | `metric=roce-transport-stats&mode=summary`, plus `mode=timeSeries` for the trends | packets |
| Reliability and latency | `T1A` | Table with sparklines | `metric=uet-transport-stats&mode=summary`, plus `mode=timeSeries` for the trends | `metric=roce-transport-stats&mode=summary`, plus `mode=timeSeries` for the trends | |
| Round-trip time (RTT) range | `T2` | Band | `metric=uet-transport-stats&mode=timeSeries` | `metric=roce-transport-stats&mode=timeSeries` | µs |
| Congestion window size | `T3` | Band | `metric=uet-transport-stats&mode=timeSeries` | | bytes |
| Bytes in flight | `T5` | Band | `metric=uet-transport-stats&mode=timeSeries` | | bytes |
| Receiver congestion penalty | `T6` | Band | `metric=uet-transport-stats&mode=timeSeries` | | 1/128 |
| Per-hop queue delay | `T8` | Band | `metric=uet-transport-stats&mode=timeSeries` | | µs |
| Packet retransmissions (RTX) | `T10` | Lollipop | `metric=uet-transport-stats&mode=timeSeries` | `metric=roce-transport-stats&mode=timeSeries` | packets (UET), episodes (RoCE) |
| ECN echoes | `T11` | Lollipop | `metric=uet-transport-stats&mode=timeSeries` | | packets |
| UET out-of-order events | `T12U` | Lollipop | `metric=uet-transport-stats&mode=timeSeries` | | events |
| RoCE out-of-order packets | `T12R` | Lollipop | | `metric=roce-transport-stats&mode=timeSeries` | gaps |
| UET negative acknowledgments | `T14U` | Lollipop | `metric=uet-transport-stats&mode=timeSeries` | | packets |
| RoCE negative acknowledgments | `T14R` | Lollipop | | `metric=roce-transport-stats&mode=timeSeries` | packets |
| Retransmission timeouts (RTO) | `T15` | Lollipop | `metric=uet-transport-stats&mode=timeSeries` | `metric=roce-transport-stats&mode=timeSeries` | events |

A band chart draws the `Min`, `Mean` and `Max` columns of one measure, combined across NICs at each report time. A lollipop chart draws a `Sum` column: the total across NICs for each interval.

### Packets by direction (`T1`)

- **Shows:** whole-run packet counts, sent and received, by kind, each with a per-interval trend.
- **Reads:** these [transport summary](./summary.md#transport) columns. Each row's trend is a column of the [transport time series](./time-series.md#transport-statistics-uet-transport-stats-roce-transport-stats): `interval` followed by the summary column's name with its first letter capitalized. With **TX** selected, the trend follows the sent column, such as `intervalTotalPktsSentSum`; with **RX**, the received column.

  | Row | UET (sent, received) | RoCE (sent, received) |
  |---|---|---|
  | Total packets | `totalPktsSentSum`, `totalPktsRcvdSum` | `numPktsSentSum`, `numPktsRcvdSum` |
  | Data packets | `writePktsSentSum`, `writePktsRcvdSum` | |
  | RDMA write packets | | `rdmaWriteCntSum`, `numWritesRcvdSum` |
  | RDMA send packets | | `rdmaSendCntSum`, `numSendsRcvdSum` |
  | Acknowledgments | `ackPktsSentSum`, `ackPktsRcvdSum` | `numAcksSentSum`, `numAcksRcvdSum` |
  | Negative acknowledgments | `nackPktsSentSum`, `nackPktsRcvdSum` | `numNacksSentSum`, `numNacksRcvdSum` |
  | Selective acknowledgments | | `numSacksSentSum`, `numSacksRcvdSum` |
  | Congestion notifications | | `numCnpSentSum`, `numCnpRcvdSum` |
  | ECN echoes | `mMarkedPktsSentSum`, `mMarkedPktsRcvdSum` | |

- **Filters:** TX/RX.
- **Export columns:** Statistic, Sent (TX), Received (RX), Unit, Per-interval trend.

### Reliability and latency (`T1A`)

- **Shows:** whole-run reliability counts and latency figures, each with a per-interval trend.
- **Reads:** these transport summary columns. Each row's trend is the transport time-series column named the same way as for `T1`, such as `intervalNumRtxSum` for Retransmissions, whichever TX/RX is selected.

  | Row | UET | RoCE |
  |---|---|---|
  | Retransmissions | `numRtxSum` | `numRtxSum` |
  | Retransmission timeouts | `numRtoSum` | `numRtoSum` |
  | Peak transmissions per packet | `maxTxCountMax` | |
  | Out-of-order events or packets | `outOfOrderSum` | `outOfOrderSum` |
  | Duplicate events or packets | `dupEventsSum` | `numDuplicateSum` |
  | Transmit discards | | `numTxPayloadDiscardsSum` |
  | Receive drops | | `numRxDropsSum` |
  | Round-trip time ceiling | `rttUsecMax` | `rttUsecMax` |
  | Mean round-trip time | `rttUsecMean` | `rttUsecMean` |
  | Queue delay ceiling | `qDelayUsecMax` | |
  | Mean queue delay | `qDelayUsecMean` | |
  | Quick adapt events | `numQuickAdaptSum` | |

- **How to read it:** each mean averages every NIC's own mean, and an idle NIC counts as 0. So idle NICs pull the means down. The Transmit discards and Receive drops rows appear only for runs whose NICs recorded those counters; runs from older simulator versions don't.
- **Export columns:** Statistic, Value, Unit, Per-interval trend.

### Round-trip time (RTT) range (`T2`)

- **Shows:** the round-trip time's floor, mean and ceiling over time.
- **Reads:** `intervalRttUsecMin`, `intervalRttUsecMean` and `intervalRttUsecMax`.
- **Export columns:** Elapsed time (s), Round-trip time floor, ceiling and mean (µs).

### Congestion window size (`T3`)

- **Shows:** the UET congestion window's floor, mean and ceiling over time.
- **Reads:** `intervalCwndBytesMin`, `intervalCwndBytesMean` and `intervalCwndBytesMax`.
- **Export columns:** Elapsed time (s), Congestion window floor, ceiling and mean (bytes).

### Bytes in flight (`T5`)

- **Shows:** UET bytes in flight, as floor, mean and ceiling.
- **Reads:** `intervalBytesInFlightMin`, `intervalBytesInFlightMean` and `intervalBytesInFlightMax`.
- **Export columns:** Elapsed time (s), Bytes in flight floor, ceiling and mean (bytes).

### Receiver congestion penalty (`T6`)

- **Shows:** the UET receiver's congestion-window penalty, as floor, mean and ceiling, in units of 1/128.
- **Reads:** `intervalRcvrCwndPenMin`, `intervalRcvrCwndPenMean` and `intervalRcvrCwndPenMax`.
- **Export columns:** Elapsed time (s), Receiver congestion penalty floor, ceiling and mean (1/128).

### Per-hop queue delay (`T8`)

- **Shows:** UET per-hop queue delay, as floor, mean and ceiling.
- **Reads:** `intervalQDelayUsecMin`, `intervalQDelayUsecMean` and `intervalQDelayUsecMax`.
- **Export columns:** Elapsed time (s), Queue delay floor, ceiling and mean (µs).

### Packet retransmissions (RTX) (`T10`)

- **Shows:** retransmissions per interval, over every NIC. For UET, each is a retransmitted packet. For RoCE, each is a retransmission episode: one for each NAK the sending NIC received and for each transport timer expiry, and each episode resends the whole window from the PSN it rewinds to. The chart's unit, and the unit of its exported column, say packets for both.
- **Reads:** `intervalNumRtxSum`.
- **Empty when:** no packet was retransmitted.
- **Export columns:** Elapsed time (s), Retransmissions.

### ECN echoes (`T11`)

- **Shows:** UET ECN echoes sent and received per interval.
- **Reads:** `intervalMMarkedPktsSentSum` and `intervalMMarkedPktsRcvdSum`.
- **Filters:** TX/RX.
- **Export columns:** Elapsed time (s), ECN echoes, TX/RX.

### Out-of-order arrivals (`T12U`, `T12R`)

- **Shows:** out-of-order arrivals per interval. For UET (`T12U`), each is a data packet received ahead of the next expected sequence number. For RoCE (`T12R`), each is a gap: one for each NAK the receiving NIC sent, although the chart's title, series label, unit, exported column and empty-state headline say packets. The two transports count differently, so they're separate charts.
- **Reads:** `intervalOutOfOrderSum` of the run's transport.
- **Empty when:** nothing arrived out of order.
- **Export columns:** Elapsed time (s), and the count: Out-of-order events for UET, and Out-of-order packets for RoCE, which holds the gap count.

### Negative acknowledgments (`T14U`, `T14R`)

- **Shows:** negative acknowledgments sent and received per interval.
- **Reads:** for UET, `intervalNackPktsSentSum` and `intervalNackPktsRcvdSum`. For RoCE, `intervalNumNacksSentSum` and `intervalNumNacksRcvdSum`.
- **Filters:** TX/RX.
- **Empty when:** no receiver reported a missing packet.
- **Export columns:** Elapsed time (s), Negative acknowledgments, TX/RX.

### Retransmission timeouts (RTO) (`T15`)

- **Shows:** retransmission timeouts per interval, over every NIC.
- **Reads:** `intervalNumRtoSum`.
- **Empty when:** every packet was acknowledged in time.
- **Export columns:** Elapsed time (s), Retransmission timeouts.

## Workload performance

Chakra workloads and other workloads record different things, so the tab shows one of two chart sets, never both:

- The Chakra set: `WP6`, `WP8`, `WP9` and `WP10`, which read the `collectives` and `cdf` summaries.
- The standard set: `WP1`, `WP4` and `WP5`, which read the `perf` record.

When the run's configuration isn't a Chakra workload, the tab shows the standard set. Otherwise it shows the Chakra set if a `ranks`, `collectives` or `cdf` summary request succeeds, and the standard set if only `perf` does. The tab appears only when one of those requests succeeds. A settled run answers them with an empty summary, so the tab can show charts with nothing to draw.

| Chart | ID | Type | Request | Unit |
|---|---|---|---|---|
| Completion time percentile breakdown | `WP1` | Table with inline bullets | `metric=perf&mode=summary` | µs |
| Completion time vs simulation time | `WP4` | Heat map | `metric=perf&mode=completionTimeBins` | completions |
| Filtered traffic aggregation statistics | `WP5` | Table with inline bullets | `metric=perf&mode=summary` | the metric's unit |
| Collective run time percentiles | `WP6` | Table with inline bullets | `metric=collectives&mode=summary` | µs, ratio |
| Cumulative distribution of bytes sent | `WP8` | Step | `metric=cdf&mode=summary` | fraction |
| Cumulative distribution of flow completion | `WP9` | Step | `metric=cdf&mode=summary` | fraction |
| Cumulative distribution of computation | `WP10` | Step | `metric=cdf&mode=summary` | fraction |

### Completion time percentile breakdown (`WP1`)

- **Shows:** the p50, p95, p99, p99.9 and largest completion time, over every `perf` sample.
- **Reads:** `performance.p50LatencyUsec`, `p95LatencyUsec`, `p99LatencyUsec`, `p999LatencyUsec` and `maxLatencyUsec`.
- **Export columns:** Measure, p50, p95, p99, p99.9, Max (µs).

### Completion time vs simulation time (`WP4`)

- **Shows:** how many operations finished in each stretch of simulation time, by how long they took.
- **Reads:** the `cells` and `bins` of the [completion-time document](./heat-maps.md#completion-time).
- **How to read it:** each cell counts the completions in one duration band during one stretch of time, with the slowest band at the top. The colors use a log scale, so a sparse slow band stays visible beside the busiest one. Slow completions that cluster in time point to a congestion episode.
- **Export columns:** Simulation time (s), Completion band, Count.

### Filtered traffic aggregation statistics (`WP5`)

- **Shows:** for each named `perf` metric: mean, p50, p95, p99, p99.9, maximum and sample count.
- **Reads:** `performance.byMetric`.
- **Export columns:** Metric, Mean, p50, p95, p99, p99.9, Max (in the metric's unit), Samples.

### Collective run time percentiles (`WP6`)

- **Shows:** one row per collective type, algorithm, size and process-group size, with run-time percentiles and ideal ratios.
- **Reads:** `collectives.collectives`.
- **How to read it:** an ideal ratio of 1 means the collective ran as fast as an idle network allows; higher is slower. See [Collectives](./summary.md#collectives).
- **Export columns:** Collective, Operations, Mean, p50, p99, p99.9, Max (µs), Mean, p50 and p99 ideal ratio.

### Cumulative distributions (`WP8`, `WP9`, `WP10`)

| Chart | Reads |
|---|---|
| `WP8` Cumulative distribution of bytes sent | `sendBytes` |
| `WP9` Cumulative distribution of flow completion | `sendsCompleted`, `receivesCompleted`, `sendsAcked` |
| `WP10` Cumulative distribution of computation | `computationsCompleted` |

- **Shows:** the fraction of the run's work completed, against simulation time.
- **Reads:** the [`cdf` summary](./summary.md#cdf)'s `series`.
- **How to read it:** each curve rises toward 1. It starts at the first sample's value, and reaches 1 only when every record file reports its full share. A flat stretch means that kind of progress stalled, for example while the workload waited on the network; another curve can still be rising. A steep rise means much of the work finished together.
- **Export columns:** Simulation time (s), the completed fraction, and for `WP9` the flow event.
