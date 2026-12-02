---
title: "Scale-up fabrics"
description: "A typed scale-up group divides its bandwidth across planes, and an OCS-XBar plane carries each transfer over an optical circuit the sender obtains first."
---

A typed scale-up group divides its bandwidth across planes, and an OCS-XBar plane carries each transfer over an optical circuit the sender obtains first.

This page describes Chakra workload 4.1.0. Typed scale-up groups also run on Chakra workload 4.0.3, which has neither of the two attributes below and uses their defaults, 1 µs and 100 ns; version 4.1.0 is needed only to change them.

A mapping file declares each scale-up group in its Section II, with a bandwidth, a per-hop switch latency, an NPU cable latency, and optionally a fabric type and a number of planes. [Chakra mapping files](../../chakra-mapping-files.md#section-ii-scale-up-group-parameters-optional) gives the row format, the accepted values, and the `scale_up_plane` trace attribute. [Scale-up groups](./workload-execution.md#scale-up-groups) describes how an untyped group carries a transfer as packets. An `EPS` plane follows the same steps at the plane's rate. An `OCS-XBar` plane also obtains a circuit before sending, sends to one receiver at a time, and crosses one crossbar pass and two cable segments whatever the subgroups. This page describes what the fabric type and the planes change: how a plane shares bandwidth, how an `OCS-XBar` plane sets up circuits, what the two circuit timing attributes do, and what the records show for each plane.

## Overview

```mermaid
flowchart TB
  SN["Send node to a rank in the same typed group"]
  PL["Plane: the send node's scale_up_plane"]
  TY{"Fabric type of the group"}
  EQ["EPS plane: one send queue per receiver, sharing the plane rate"]
  RQ["OCS-XBar plane: request a circuit from the circuit controller"]
  GR["Grant: after 2 control latencies, plus the switching delay if the crossbar must reconfigure"]
  TX["Packets sent on the plane"]
  RX["Receiver: one receive queue per sender on the plane"]
  AK["Acknowledged one round trip after the last packet"]
  RL["OCS-XBar: release the circuit once every transfer on it is acknowledged"]
  SN --> PL
  PL --> TY
  TY -->|"EPS"| EQ
  TY -->|"OCS-XBar"| RQ
  RQ --> GR
  GR --> TX
  EQ --> TX
  TX -->|"crossing time"| RX
  TX --> AK
  AK --> RL
```

## Group types

A Section II row with four fields is an untyped group. A row with six fields names a fabric type and a number of planes, from 1 to 64. The fabric type is `EPS`, an electrical packet switch with the same switches as an untyped group, or `OCS-XBar`, an optical circuit switch: one crossbar on each plane that connects a sender to a receiver for the length of a circuit.

| Group | Planes | Rate of each plane | Crossing between two ranks | Circuits |
| --- | --- | --- | --- | --- |
| Untyped | 1 | The group bandwidth | Same subgroup: 1 switch hop and 2 cable segments. Different subgroups: 3 switch hops and 4 cable segments | None |
| `EPS` | `NumOfPlanes` | The group bandwidth divided by `NumOfPlanes` | As for an untyped group, on every plane | None |
| `OCS-XBar` | `NumOfPlanes` | The group bandwidth divided by `NumOfPlanes` | 1 pass through the plane's crossbar and 2 cable segments, whatever the subgroups | A circuit from sender to receiver on the transfer's plane, obtained before the first packet; a rank holds one at a time on each plane |

The group bandwidth is the row's `ScaleUpBandwidthGbps`, a required field with no default. On an `OCS-XBar` group, `ScaleUpPerHopSwitchLatencyNs` is the latency of one pass through the crossbar. An untyped group behaves as an `EPS` group with one plane. The topology report shows each plane's switches or crossbar and the rate and delay of each link ([Topology report: Scale-up groups](../../simulation-output-files.md#scale-up-groups)). It counts planes from 0, so the plane a `scale_up_plane` of 1 selects is plane 0 there.

## Planes

### Choosing a plane

In a typed group, every scale-up send and receive node, one whose partner rank is in the same scale-up group, must carry a `scale_up_plane` attribute, from 1 to `NumOfPlanes`, that selects the plane of its transfer. A transfer travels on the plane its send node names, and every packet of the transfer uses that plane. Give each receive node the same `scale_up_plane` as its matching send node. The receive's value must be present and in range, but it is not compared with the send's: the receive matches its transfer by communication tag, whatever plane the transfer arrives on.

An untyped group has one plane and ignores `scale_up_plane`.

### Rate and sharing

Each plane runs at the group bandwidth divided by `NumOfPlanes`, and each rank keeps a separate set of queues for each plane. The planes run in parallel: traffic on one plane never slows traffic on another.

1. **Sending on an `EPS` plane.** On each plane, the sending rank keeps one queue for each receiver and takes packets from those queues in turn. A packet takes its size (data plus `ScaleUpHeaderSize` bytes of header) at the plane rate to send, multiplied by the number of receivers the rank is sending to on that plane at that moment. Transfers to the same receiver on the same plane take turns packet by packet.
2. **Sending on an `OCS-XBar` plane.** On each plane, a rank sends to one receiver at a time, over a circuit ([OCS-XBar circuits](#ocs-xbar-circuits)). Each packet takes its size at the full plane rate.
3. **Receiving.** On each plane, the receiving rank keeps one queue for each sender, and each packet takes its size at the plane rate multiplied by the number of senders the rank is receiving from on that plane. The receive node finishes when every byte of the transfer has arrived.

The send node finishes when its last packet has been sent. The transfer counts as acknowledged one round trip after that, twice the crossing time, and that is when its `chakra-perf` row is written.

## OCS-XBar circuits

Each plane of an `OCS-XBar` group has one optical crossbar, with one transmit port and one receive port for each member of the group. A circuit connects a sender's transmit port to a receiver's receive port on one plane. A circuit controller sets up the circuits of every `OCS-XBar` plane in the simulation. Every control message between a rank and the controller, a request, a grant, or a release, takes `ScaleUpControlLatency`.

### Obtaining a circuit

When a send node on an `OCS-XBar` plane starts, its transfer needs a circuit to its receiver on that plane:

1. **Circuit already held.** If the rank holds a circuit to that receiver on that plane, the transfer joins it at once and sends no control message.
2. **Circuit already requested.** If the rank has requested that circuit and is waiting for the grant, the transfer waits for the same grant.
3. **No circuit.** Otherwise the rank sends a request to the controller.

The controller grants requests in arrival order among those whose two ports are free. A request whose sender's transmit port or receiver's receive port is in use waits at the controller until both are free.

To grant a request, the controller checks whether the crossbar is already configured for that sender and receiver pair:

- **Configured pair.** If the crossbar is still configured for this pair from an earlier circuit, the controller sends the grant at once.
- **Pair to reconfigure.** Otherwise the crossbar must reconfigure, and the controller sends the grant `ScaleUpOpticalSwitchingDelay` later. This happens for the first circuit of every pair in a run, and whenever the sender has had a circuit to another receiver, or the receiver a circuit from another sender, since the pair's last circuit.

A released circuit leaves its pair configured, so the next circuit between the same two ranks on that plane skips the switching delay unless another circuit has reconfigured either port in between. When the rank receives the grant, it holds the circuit and starts sending; the first packet takes its size at the plane rate to send, as on any plane:

```text
L = ScaleUpControlLatency, D = ScaleUpOpticalSwitchingDelay
configured pair:      grant reaches the sender 2 x L after the request leaves
pair to reconfigure:  grant reaches the sender 2 x L + D after the request leaves
(both counted from a request whose two ports are free when it arrives)
```

### Holding and releasing a circuit

A rank holds a circuit from the grant until every transfer sent on it has been acknowledged, including transfers to the same receiver that joined while it was held. The rank then sends a release, and the two ports become free when the release reaches the controller, `ScaleUpControlLatency` after the last acknowledgment. A request from the same sender to another receiver on the same plane waits at the controller until then, so on each plane a rank sends to one receiver at a time.

The time in a transfer's `chakra-perf` row runs from its send node's start, so on an `OCS-XBar` plane it includes the wait for the circuit.

### Runs on more than one core

Control latencies and circuit timings do not depend on how ranks are placed on cores, apart from the order of simultaneous requests described below. The circuit controller runs on one core of the run. A run on more than one core synchronizes that core with each other core that runs a member of an `OCS-XBar` group at least every `ScaleUpControlLatency`, as if it were a link delay between them. That can make the run take longer in wall-clock time; simulated times do not change. A `ScaleUpControlLatency` below 100 ns gets a validation warning for this reason ([Rules and warnings](#rules-and-warnings)).

The controller handles requests that reach it at the same simulation time in the order the simulator delivers them, which can differ with the placement. Like the rest of a scale-up group, the run is reproducible for a fixed placement of ranks on cores ([Scale-up groups](./workload-execution.md#scale-up-groups)).

## Worked example

Three ranks, 0, 1, and 2, form one `OCS-XBar` group with four planes, in one subgroup. All three run on one core, nothing else is running, and the model attributes are at their defaults: `ScaleUpHeaderSize` 24 bytes, `ScaleUpMaxPayloadSize` 4,096 bytes, `ScaleUpOpticalSwitchingDelay` 1 µs, and `ScaleUpControlLatency` 100 ns. The mapping file is:

```text
# Section I: ChakraLogicalId, serverId, ScaleUpGroupId, ScaleUpSubgroupId
0, 0, 0, 0
1, 1, 0, 0
2, 2, 0, 0
@ Section II: ScaleUpGroupId, ScaleUpBandwidthGbps, ScaleUpPerHopSwitchLatencyNs, ScaleUpNpuCableLatencyNs, Type, NumOfPlanes
0, 800.0, 100.0, 50.0, OCS-XBar, 4
```

Rank 0 sends 10,000 bytes to rank 1 with `scale_up_plane` 1, and its send node starts at 0 ns.

1. **Plane rate.** The group bandwidth comes from the row; it has no default. 800 Gbit/s ÷ 4 planes = 200 Gbit/s on each plane.
2. **Packets.** 10,000 bytes are cut into 4,096 + 4,096 + 1,808 bytes of data, which with 24 bytes of header each are packets of 4,120, 4,120, and 1,832 bytes.

   ```text
   4,120 B x 8 / 200 Gbit/s = 164.8 ns
   1,832 B x 8 / 200 Gbit/s = 73.28 ns
   all three packets: 164.8 + 164.8 + 73.28 = 402.88 ns
   ```

3. **Crossing.** One pass through the crossbar and two cable segments: 100 + 2 × 50 = 200 ns, for any two ranks of the group.
4. **First circuit from rank 0 to rank 1.** The crossbar has never been configured for this pair, so the grant waits for the switching delay.

   ```text
   0 ns          request leaves rank 0
   100 ns        request reaches the controller; the pair must be configured
   1,100 ns      grant leaves the controller (100 + 1,000)
   1,200 ns      grant reaches rank 0 (2 x 100 + 1,000); the first packet starts
   1,364.8 ns    packet 1 sent
   1,529.6 ns    packet 2 sent
   1,564.8 ns    packet 1 reaches rank 1 (1,364.8 + 200)
   1,602.88 ns   packet 3 sent; the send node finishes
   1,967.68 ns   rank 1's receive node finishes (1,564.8 + 402.88: rank 1 takes the three packets at the plane rate, one after another)
   2,002.88 ns   transfer acknowledged (1,602.88 + 2 x 200); chakra-perf row; rank 0 sends the release
   2,102.88 ns   release reaches the controller; both ports are free
   ```

5. **The same pair again.** Rank 0 sends another 10,000 bytes to rank 1 on plane 1, starting at 3,000 ns. The crossbar is still configured for the pair, so the controller grants at once. The grant reaches rank 0 at 3,200 ns (2 × 100), and the first packet is sent at 3,364.8 ns.
6. **A new receiver while the circuit is held.** Instead of step 5, rank 0 starts a send to rank 2 on plane 1 at 1,700 ns, while it still holds the circuit to rank 1. The request reaches the controller at 1,800 ns and waits, because rank 0's transmit port is in use. The release at 2,102.88 ns frees it, and the request is granted. The crossbar must reconfigure for the new pair, so the grant leaves at 3,102.88 ns and reaches rank 0 at 3,202.88 ns. The crossbar is now configured for rank 0 to rank 2, so rank 0's next circuit to rank 1 on plane 1 pays the switching delay again.

The same 10,000-byte transfer from rank 0 to rank 1 on other group types, with the same bandwidth and latencies, times measured from the send node's start:

| Group row | Plane rate | Send node finishes | Receive node finishes | Acknowledged |
| --- | --- | --- | --- | --- |
| `0, 800.0, 100.0, 50.0, OCS-XBar, 4`, first circuit (step 4) | 200 Gbit/s | 1,602.88 ns | 1,967.68 ns | 2,002.88 ns |
| `0, 800.0, 100.0, 50.0, OCS-XBar, 4`, configured pair (step 5) | 200 Gbit/s | 602.88 ns | 967.68 ns | 1,002.88 ns |
| `0, 800.0, 100.0, 50.0, EPS, 4` | 200 Gbit/s | 402.88 ns | 767.68 ns | 802.88 ns |
| `0, 800.0, 100.0, 50.0` (untyped) | 800 Gbit/s | 100.72 ns | 341.92 ns | 500.72 ns |

An `EPS` plane needs no circuit, so its packets start at once. The untyped group sends the three packets at four times the rate: 41.2 + 41.2 + 18.32 = 100.72 ns. In both, ranks 0 and 1 share a subgroup, so the crossing is 1 × 100 + 2 × 50 = 200 ns. In different subgroups it would be 3 × 100 + 4 × 50 = 500 ns, while on the `OCS-XBar` group it stays 200 ns.

## Records

With `ScaleUpStatsEnabled` set to `true`, every rank in a typed group gets one scale-up device for each plane in the `nd-stats` record, rather than one device for the group, and each device's utilization is measured against its plane's rate, the group bandwidth divided by `NumOfPlanes` ([Scale-up records](./records.md#scale-up-records) describes the device and its rows). Each device writes a row every `NDStatsReportInterval`, with `nd_name` `ChakraScaleUpNetDevice`, `component_type` `ChakraScaleUpNic`, and the rank's server as `component_name`. Every scale-up row has `tier` `3`, the tier of a NIC's rows, `uldl` `ul`, and `subtier` `4294967295`, the value for a device with no sub-tier. The rows of one rank are told apart by `ifid`, the plane counted from 0: `ifid` is the plane's `scale_up_plane` minus 1. The one device of a rank in an untyped group has `ifid` 0.

Each row counts the packets the rank sent and received on that plane, and their bytes including headers. A plane that carries no traffic still writes rows, with zero counts. [Simulation output files](../../simulation-output-files.md#network-device-statistics-nd-stats) lists the `nd-stats` columns.

Control messages carry no data and are not counted in `nd-stats`. The circuit controller (the OCS controller of the [topology report](../../simulation-output-files.md#scale-up-groups)) writes no rows there.

## Attributes

These attributes sit in the `ChakraConfiguration` object of the Chakra application's `typedParameters`, with the other scale-up attributes ([Scale-up](./configuration.md#scale-up)). Both are times of type `timeval`, a `value` with a `unit`: `ps`, `ns`, `us` (µs), `ms`, or `s`. Both apply only to `OCS-XBar` groups, and both are checked on every run, whatever the groups.

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `ScaleUpOpticalSwitchingDelay` | `timeval` | `1us` | Time the crossbar of an `OCS-XBar` plane takes to reconfigure for a sender and receiver pair it is not configured for. It delays the grant whenever the crossbar must reconfigure: for the first circuit of each pair, and for a circuit whose sender or receiver has been connected to another rank since the pair's last circuit. `0ps` or more. See [Obtaining a circuit](#obtaining-a-circuit). |
| `ScaleUpControlLatency` | `timeval` | `100ns` | Time each control message between a rank and the circuit controller takes: a request, a grant, or a release. A circuit for a configured pair is granted 2 × this latency after the request. `1ps` or more. Below `100ns` it gets a validation warning ([Runs on more than one core](#runs-on-more-than-one-core)). |

To change them, add the workload at version 4.1.0 (`version=4.1.0` in [Add the application](./configuration.md#add-the-application)), then patch the application's `ChakraConfiguration` with `PATCH /api/v1/configurations/{config_id}/applications/{app_name}/parameters`, as [Change values in a configuration](./configuration.md#change-values-in-a-configuration) describes. Send the `unit` with every `timeval` value, as for a `bytes` value.

## Rules and warnings

Among its rules, the mapping file upload refuses a Section II row with a `Type` other than `EPS` or `OCS-XBar`, with five fields or more than six, with `NumOfPlanes` outside 1 to 64, with a bandwidth that does not divide by `NumOfPlanes`, or with both latencies at 0 ([When each rule is checked](../../chakra-mapping-files.md#when-each-rule-is-checked)).

A configuration with the Chakra workload is `invalid` when:

- `ScaleUpOpticalSwitchingDelay` or `ScaleUpControlLatency` has no number, or a unit other than `ps`, `ns`, `us`, `ms`, or `s`.
- Either time has a fraction finer than 1 ps.
- `ScaleUpOpticalSwitchingDelay` is negative, or `ScaleUpControlLatency` is below `1ps`.

`POST /api/v1/configurations/{config_id}/validate` returns a warning when `ScaleUpControlLatency` is below `100ns`. The warning concerns runs on more than one core ([Runs on more than one core](#runs-on-more-than-one-core)). It is raised for every configuration with such a value, whether or not the mapping file has an `OCS-XBar` group, and it does not make the configuration `invalid`.

The run stops before the simulation starts when either time is above 9,223,372,036,854,775,807 ps, the largest time the simulator represents. This is checked on every run, whatever the groups.

The run stops during the simulation, at the moment the node starts, when a scale-up send or receive node of a typed group has no `scale_up_plane`, has one that is not a JSON integer under `uint64Val`, or has one outside 1 to `NumOfPlanes` ([Chakra mapping files](../../chakra-mapping-files.md#section-ii-scale-up-group-parameters-optional)).
