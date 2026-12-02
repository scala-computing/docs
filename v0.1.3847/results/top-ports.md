---
title: "Top ports"
description: "The top-ports result names the ports where congestion hit hardest. This page describes the document mode=topPorts returns and how its rankings are built."
---

The top-ports result names the ports where congestion hit hardest. This page describes the document `mode=topPorts` returns and how its rankings are built.

Request it with `metric=nd-stats&mode=topPorts`. The `tier` filter applies, and `portsPerRanking` sets how many ports each ranking holds: from 3 to 10, 5 by default.

The examples on this page use `fetch_result` from [A Python helper](./computed-results.md#a-python-helper), with `sim_id` set to your simulation's ID.

```python
top, ignored = fetch_result(sim_id, "nd-stats", mode="topPorts", portsPerRanking=10)
for port in top["rankings"]["severity"]["ports"]:
    print(port["rank"], port["rowKey"], port["class"])
```

## What it reads

A port is one interface of one node, identified by its `nodeId` and `ifid`. The result reads three kinds of record for every port:

- [`nd-stats`](../simulation-output-files.md#network-device-statistics-nd-stats), for packets, drops and utilization. A port needs `nd-stats` rows to be ranked at all.
- [`ecn-pfc-stats`](../simulation-output-files.md#ecn-and-pfc-statistics-ecn-pfc-stats), for PFC pause time and ECN marks, summed over the port's priorities.
- The run's transport record, `uet-transport-stats` or `roce-transport-stats`, for each NIC's round-trip time. It applies to NIC ports only.

`families` lists the records the result read, `nd-stats` first.

## Measures

Each port gets a value for each measure at each report time, meaning each step from one report to the next:

| Measure | Value at each step | Unit |
|---|---|---|
| `txDrop` | Transmit drops ÷ (packets transmitted + transmit drops) in the step | ratio |
| `rxDrop` | Receive drops ÷ (packets received + receive drops) in the step | ratio |
| `pfcPaused` | PFC pause time in the step ÷ the step's length, summed over priorities | ratio |
| `ecnMarked` | ECN-marked packets ÷ packets transmitted in the step | ratio |
| `txUtil` | Transmit link utilization ÷ 100 | ratio |
| `rxUtil` | Receive link utilization ÷ 100 | ratio |
| `rtt` | The NIC's mean round-trip time in the step | µs |

A ratio with both its parts `0` reads `0`. Because `pfcPaused` sums over priorities, it can exceed 1.

Some steps can't be measured. They're left out and counted by reason in `excludedSteps`, over every tier:

| Reason | Meaning |
|---|---|
| `noPfcShard` | The port's `nd-stats` file has no matching PFC file, so `pfcPaused` and `ecnMarked` can't be computed |
| `repeatedTime` | The record repeats a report time |
| `decreasingTotal` | A cumulative counter went down |
| `invalidInput` | A value is missing or not finite |
| `marksWithoutTx` | ECN marks grew in a step where the port transmitted nothing |

The step counters count each of the six measures separately, at each of a port's report times. An excluded measure counts once, under the first reason that applies. So a port with no PFC file adds two `noPfcShard` exclusions per report time, for `pfcPaused` and `ecnMarked`. `measuredSteps` counts the measured ones. `rttMeasuredSteps` and `rttExcludedSteps` (`repeatedTime`, `invalidInput`) do the same for round-trip time.

A port's first report is measured from zero counters, over the gap to its next report. Two kinds of exclusion last to the end of the run:

- A repeated report time. Once the port's `nd-stats` record repeats a report time, all six measures are excluded from that time on. A repeated time in its PFC record, in any priority, excludes only `pfcPaused` and `ecnMarked` from that time on.
- A falling counter. Once a cumulative counter goes down, every later value of the measures that read it is excluded.

## Severity classes

Each port gets one severity class, the first that applies:

1. `drops`: the port dropped packets, so its `txDrop` or `rxDrop` peaked above 0.
2. `pfc`: the port was paused by PFC.
3. `ecn`: the port marked packets with ECN.
4. `util`: the port carried measured utilization, but none of the above.
5. `unmeasured`: the port had no utilization measure, and no drop, pause or mark measure above 0.

`classCounts` counts the ports at the requested tier in each class. The five counts add up to `portsMatched`.

## Rankings

`rankings` holds six rankings of the ports at the requested tier:

| Ranking | Which ports | Ordered by | Sub-rows |
|---|---|---|---|
| `severity` | Every port | Class, in the order above, then the class's peak, highest first | The measures that set the class: each drop, PFC and ECN measure with a peak above 0, and both utilization measures |
| `drops` | Ports with a drop peak above 0 | The higher of `txDrop` and `rxDrop` peaks | `txDrop`, `rxDrop` |
| `pfc` | Ports with a `pfcPaused` peak above 0 | `pfcPaused` peak | `pfcPaused` |
| `ecn` | Ports with an `ecnMarked` peak above 0 | `ecnMarked` peak | `ecnMarked` |
| `util` | Ports with a measured utilization | The higher of `txUtil` and `rxUtil` peaks | `txUtil`, `rxUtil` |
| `rtt` | NIC ports with an `rtt` peak above 0 | `rtt` peak | `rtt` |

Ties are broken by tier, then node ID, then interface ID. `tier=all` ranks the four tiers' ports together.

Each ranking has:

| Field | Meaning |
|---|---|
| `portsRanked` | How many ports qualify for the ranking, before the cut to `portsPerRanking` |
| `ports` | The top ports, in order, at most `portsPerRanking` of them |

Each ranked port has:

| Field | Meaning |
|---|---|
| `rank` | Its place in the ranking, from 1 |
| `rowKey` | A label unique in the document: `{componentName} port {ifid}`, with `(node {nodeId})` appended when two ports would share a label, or `port {ifid} (node {nodeId})` for a node with no name |
| `nodeId`, `ifid` | The port's identity |
| `componentName` | The node's component name, or `null` |
| `deviceName` | The device type, from the record's `nd_name` |
| `uldl` | `ul` or `dl` |
| `tier` | `ssw`, `fsw`, `rsw` or `nic` |
| `class` | The port's severity class |
| `subRows` | One entry per measure the ranking shows |

Each sub-row describes one measure of the port over the run:

| Field | Meaning |
|---|---|
| `metric` | The measure |
| `peak` | Its highest value, or `null` when no step was measured |
| `peakTimeSec` | The simulation time of the first step at the peak, or `null` |
| `measuredSteps` | The steps measured |
| `trend` | Up to 100 points, for a sparkline. The measured steps are split into equal runs, and each point is the highest value in its run. |
| `trendTimeSec` | The simulation time of each trend point |

## Counters

The row counters cover the whole run, whatever the requested tier. The port counters cover the requested tier.

| Field | Meaning |
|---|---|
| `totalRowsProcessed` | Every row read, from every record |
| `portRows` | `nd-stats` rows of a port at tiers `ssw` to `nic` |
| `outOfScopeRows` | `nd-stats` rows at tier 4 (hosts) or tier 5 (a device with no tier) |
| `unclassifiedRows` | `nd-stats` rows that couldn't be classified, for example with a missing node ID, interface ID, tier value or time |
| `pfcJoinedRows` | PFC rows matched to a port of the `nd-stats` file they're read with |
| `pfcOutOfScopeRows` | PFC rows of a device whose `nd-stats` rows in that file are all out of scope or unclassified |
| `pfcUnmatchedRows` | PFC rows of a device that isn't in the `nd-stats` file they're read with |
| `pfcUnclassifiedRows` | PFC rows that couldn't be classified: a missing node ID, interface ID or priority, or a missing or non-finite time |
| `rttJoinedRows` | Transport rows matched to their NIC node's one NIC uplink port |
| `rttAmbiguousRows` | Transport rows of a NIC node with two or more NIC uplink ports, which can't be matched to one |
| `rttOutOfScopeRows` | Transport rows of a node with no NIC uplink port in scope |
| `rttUnmatchedRows` | Transport rows of a node with no `nd-stats` row in the file they're read with |
| `rttUnclassifiedRows` | Transport rows that couldn't be classified: a missing node key (`fep_id` or `node_id`), or a missing or non-finite time |
| `portsMatched` | Ports at the requested tier |
| `portsWithoutPfc` | Of those, ports whose `nd-stats` file has no matching PFC file |
| `sourceFiles` | Every record file listed, without its extension |
| `unpairedSourceFiles` | Files that weren't paired: `nd-stats` files read without a PFC file, and companion files not read |

A tier with no ports returns every ranking empty and every port count `0`.

## Limits

A run with too many record files, or with more ports and devices than one computation holds, returns `413`.
