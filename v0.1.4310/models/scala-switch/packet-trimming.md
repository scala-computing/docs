---
title: "Packet trimming"
description: "With packet trimming on, a Scala Switch cuts a trimmable packet it cannot queue to 44 bytes and forwards it, so the receiver can ask for it again at once."
---

With packet trimming on, a Scala Switch cuts a trimmable packet it cannot queue to 44 bytes and forwards it, so the receiver can ask for it again at once.

This page explains which packets the switch trims, what a trimmed packet becomes, how the NICs take part, the egress limits and ECN thresholds that apply with trimming on, and how to set trimming up and read its records. [Packet handling](./packet-handling.md) follows a packet through the rest of the switch, [Shared buffer manager](./shared-buffer.md) explains the buffer, and [Configuration](./configuration.md) lists every attribute. The NICs that take part have their own pages: the [Scala MRC NIC](../scala-mrc-nic/index.md) and the [Scala UET NIC](../scala-uet-nic/index.md). To turn trimming on, go to [Set up packet trimming](#set-up-packet-trimming).

## How trimming works

Without trimming, a packet that does not fit in its egress queue is dropped, and the sender learns of the loss only later: a Scala MRC NIC from a gap in its selective acknowledgements or from its retransmission timer, a Scala UET NIC from its retransmission timer. With trimming on, the switch keeps the packet's headers and drops only its payload. The headers travel on to the receiver ahead of the queued data, and a receiver set up for trimming answers at once with a NACK, so the sender can retransmit the packet without waiting for its timer, and its congestion control reacts to the trim.

The switch trims only at egress admission, when a packet is offered to the queue of the port it leaves from:

```mermaid
flowchart TB
  A["Packet offered to its egress port"] --> B{"Within its egress queue limit and its pool's free egress space?"}
  B -->|"yes"| Q["Admitted to its class queue"]
  B -->|"no"| C{"Trimming on, and the packet marked trimmable or trimmable retransmission?"}
  C -->|"no"| D["Dropped: a transmit drop on the egress port"]
  C -->|"yes"| T["Cut to 44 bytes from the IP header; re-marked trimmed, or trimmed on the last hop"]
  T --> M["Moved to TC1 and pool 1"]
  M --> B2{"Within the TC1 queue limit and pool 1's free egress space?"}
  B2 -->|"yes"| Q1["Admitted to the TC1 queue, served ahead of data"]
  B2 -->|"no"| D2["Dropped: a transmit drop on the egress port"]
```

Trimming runs only under the switch's UET policy, which `UETPolicyEnabled` set to `true` turns on. The switch then lays out its buffer as UET 1.0 recommends, with three pools and each packet's traffic class taken from its DSCP codepoint ([Egress limits and ECN under the UET policy](#egress-limits-and-ecn-under-the-uet-policy)). PFC must also be off for every traffic class. Otherwise the simulation stops ([Rules that stop a simulation](#rules-that-stop-a-simulation)). Every class is therefore lossy, and every packet is checked against its egress limits.

## Which packets are trimmed

A packet is trimmed when all of these hold:

1. **The switch has trimming on:** `TrimmingEnabled` is `true` in its `PacketTrimmer`.
2. **The packet does not fit at egress.** Adding it would take the egress port's queue for the packet's pool past its limit, or take the pool past its size ([Egress limits and ECN under the UET policy](#egress-limits-and-ecn-under-the-uet-policy)).
3. **The sending NIC marked it trimmable.** The DSCP codepoint marks the packet's role. A packet marked trimmable, or trimmable retransmission, can be trimmed. A packet marked no-trim, a control packet such as an ACK or a NACK, and a packet that is already trimmed are dropped instead ([How the NICs take part](#how-the-nics-take-part)).

A switch never trims at ingress. A packet that arrives is charged to its pool, and if the pool is then over its size, the packet is dropped and counted as a receive drop on the arriving port. A lossy class has no per-port limit at ingress, only the pool total. A packet's ingress charge lasts exactly as long as its egress charge, so a pool's ingress occupancy equals what its egress queues hold. On the 128-port switch of the [Worked example](#worked-example-the-defaults), step 5, the per-port egress limits are reached before any pool fills, so no packet is dropped at ingress. On a switch with more connected ports a pool can fill first: compare connected ports × 1.5 × `PlaneBDP` with pool 0, and connected ports × `PlaneBDP` with pools 1 and 2.

## What a trimmed packet becomes

When the switch trims a packet, it:

1. **Cuts it to 44 bytes.** The switch keeps the packet's first 44 bytes, counted from the start of the IP header, and drops the rest. The length is fixed, whatever the NIC that sent the packet.
2. **Re-marks it.** The new codepoint is trimmed on the last hop when a rack switch, the switch a NIC connects to, trims the packet on a downlink, a port that faces a NIC, and trimmed everywhere else. A packet trimmed further up the fabric keeps the trimmed mark when a rack switch forwards it on a downlink, because that switch does not trim it again.
3. **Moves it to TC1.** A trimmed packet belongs to traffic class 1 and pool 1. The switch releases the packet's full-size charge, charges 44 bytes to pool 1, and offers the packet again to the egress port's TC1 queue. That second offer is a full egress check, against the TC1 queue limit and pool 1. A trimmed packet is never trimmed again: if it does not fit, it is dropped, and the drop counts as a transmit drop on the egress port.
4. **Sends it ahead of data.** Each port serves its queues in strict priority. Under the UET policy, control packets (TC2) go first, then trimmed packets (TC1), then data (TC0). A trimmed packet waits only behind control packets and the frame already being sent, not behind the data queue it was cut from ([Egress scheduling and transmission](./packet-handling.md#egress-scheduling-and-transmission)).

On the wire, a trimmed packet leaves the switch that trimmed it as a 62-byte frame: 44 bytes, the 14-byte Ethernet header, and the 4-byte frame check sequence. At 400 Gbps it takes 1.24 ns to send. A later switch pads it to the 46-byte Ethernet minimum when it receives it, charges it 46 bytes, and forwards it as a 64-byte frame.

## How the NICs take part

The switch trims; the NICs decide which packets may be trimmed, and react to the trims. Under the UET policy every NIC in the topology must be a [Scala UET NIC](../scala-uet-nic/index.md) or a [Scala MRC NIC](../scala-mrc-nic/index.md), the two NICs that send the codepoints the policy reads.

**Marking.** The sending NIC writes each packet's role into its DSCP codepoint:

| Packet | Scala MRC NIC | Scala UET NIC |
| --- | --- | --- |
| Data, first transmission | Trimmable when `TrimmingEnabled` in `ScalaMrcQpManager` is `true`, its Default; no-trim when it is `false` | Trimmable when `TrimmingEnabled` in `ScalaUETPdsManager` is `true`; no-trim when it is `false`, its Default |
| Data, retransmission | Trimmable retransmission when `UseDistinctDSCPForRetransmit` is `true`, its Default, whatever `TrimmingEnabled` is; otherwise the same mark as a first transmission | Trimmable retransmission when `UseDistinctDSCPForRetransmits` is `true`, its Default, whatever `TrimmingEnabled` is; otherwise the same mark as a first transmission |
| ACKs, NACKs, and other control packets | Control | Control |

The two NICs' Defaults differ. A Scala MRC NIC marks its data trimmable with no change. A Scala UET NIC at its Default `TrimmingEnabled`, `false`, marks only retransmissions trimmable, so a first transmission that does not fit is dropped, and is recovered only when the retransmission timer expires. Packet marking on the [Scala MRC NIC](../scala-mrc-nic/transport.md#packet-marking) and [Scala UET NIC](../scala-uet-nic/transport.md#packet-marking) pages gives the detail.

**The receiver.** A receiving NIC set up as [Set up packet trimming](#set-up-packet-trimming) describes recognizes a trimmed packet by its codepoint, delivers nothing from it to the host, and sends a NACK at once naming the packet, with a code for trimmed or for trimmed on the last hop ([NACKs](../scala-mrc-nic/transport.md#nacks) on the Scala MRC NIC, [Trimmed packets and NACKs](../scala-uet-nic/transport.md#trimmed-packets-and-nacks) on the Scala UET NIC).

**The sender.** On a NACK for a packet still outstanding, the sender queues the packet for retransmission ahead of new data, and congestion control reacts to the trim: Quick Adapt can cut the window at once; otherwise, unless Quick Adapt is ignoring trim NACKs, the window shrinks by the trimmed packet's nominal size. Both codes act the same in congestion control ([Loss reactions](../scala-mrc-nic/congestion-control.md#loss-reactions) on the Scala MRC NIC, [Loss reactions](../scala-uet-nic/congestion-control.md#loss-reactions) on the Scala UET NIC). They differ as path feedback: a trim on the way counts against the path the packet took, and a trim on the last hop does not, because another path cannot avoid the last link ([Path feedback and probes](../scala-mrc-nic/multipath.md#path-feedback-and-probes) on the Scala MRC NIC, [Path feedback](../scala-uet-nic/multipath.md#path-feedback) under Recycled Entropy Packet Spraying on the Scala UET NIC).

**The NIC's operating point.** `TrimmingEnabled` on a NIC does more than mark packets. With it `true`, the NIC's congestion control sets its target queue delay to 0.75 × its configured base RTT, unless `OverrideSpecTargetQueueDelay` is `true`, and runs Quick Adapt only on trim NACKs, not on queueing delay ([Target queue delay](../scala-mrc-nic/congestion-control.md#target-queue-delay) on the Scala MRC NIC, [Target queue delay](../scala-uet-nic/congestion-control.md#target-queue-delay) on the Scala UET NIC). A NIC with `TrimmingEnabled` `true` therefore expects every switch to trim; validating the configuration warns when one does not ([Warnings](#warnings)).

## Egress limits and ECN under the UET policy

Trimming always runs under the UET policy, and under the UET policy the switch sizes its pools, egress queue limits, and ECN thresholds differently. The values below apply whatever `LossyAlpha`, `QueueDropThresholdEnable`, `PoolAllocationMap`, and `TrafficClassPoolMapping` are set to. They replace what [Shared buffer manager](./shared-buffer.md), [Egress admission](./packet-handling.md#egress-admission), [ECN marking](./packet-handling.md#ecn-marking), and the `LossyAlpha`, `QueueDropThresholdEnable`, `QueueDropThreshold`, and `PlaneBDP` rows of [Configuration](./configuration.md#shared-buffer-manager) describe for the switch without the UET policy.

**Headroom.** Headroom is still reserved first: `HeadRoomPerPortLimit` × the switch's connected ports. With PFC off for every class, no packet uses it. Lowering `HeadRoomPerPortLimit` gives that space to the pools.

**Pools.** What remains, the sizing total, is split into three pools in the ratio 1.5 : 1 : 1. `PoolAllocationMap` and `TrafficClassPoolMapping` are not used.

```text
sizing total = TotalSharedBufferSize − HeadRoomPerPortLimit × connected ports
pool 0 (TC0, data)              = sizing total × 1.5 ÷ 3.5
pool 1 (TC1, trimmed packets)   = sizing total × 1 ÷ 3.5
pool 2 (TC2, control packets)   = the rest
```

**Traffic classes.** The class comes from the packet's codepoint: control packets are TC2, trimmed packets, including those trimmed on the last hop, are TC1, and every other packet is TC0. Each class uses the pool with its own number.

**Egress queue limits.** Each egress port has a queue per pool with a fixed limit, the same in every pool. `LossyAlpha` and `QueueDropThresholdEnable` are not used under the UET policy, whatever their values.

| Packet | Limit with trimming on | Limit with trimming off |
| --- | --- | --- |
| Marked trimmable retransmission | 1.5 × `PlaneBDP` | 1.5 × `QueueDropThreshold` × `PlaneBDP` |
| Any other packet | `PlaneBDP` | `QueueDropThreshold` × `PlaneBDP` |

A packet is admitted when the queue's bytes plus the packet stay at or below its limit, and the pool's egress bytes plus the packet stay at or below the pool's size. With trimming on, `QueueDropThreshold` is not used. The larger limit for retransmissions means that between `PlaneBDP` and 1.5 × `PlaneBDP` of queued data, a new packet is trimmed while a retransmission is still admitted whole.

**ECN.** The ECN marker's lower and upper thresholds are `MinThreshold` and `MaxThreshold` times the same base: `PlaneBDP` with trimming on, `QueueDropThreshold` × `PlaneBDP` with it off. The base is the same in every pool, and has no 1.5 × relaxation for retransmissions. Only ECN-capable packets are marked; the Scala UET NIC sends its packets ECN-capable ([ECN marking](./packet-handling.md#ecn-marking)).

**`PlaneBDP` sets both.** Lowering `PlaneBDP` tightens the point at which packets are trimmed and moves the ECN band down with it. Set it to the fabric's bandwidth-delay product: the longest-path round-trip time × the lower of the sender and receiver NIC speeds, 300 KB for a 6 µs base round-trip time at 400 Gbps. Use the same round-trip time as the NICs' `ConfigBaseRTT` (Scala MRC NIC) or `InitialBaseRTT` (Scala UET NIC), 6 µs at their Defaults.

## Worked example: the defaults

A switch with 128 connected ports, 64 uplinks and 64 downlinks, set up for trimming as [Set up packet trimming](#set-up-packet-trimming) describes, with every other attribute at its Default: `TotalSharedBufferSize` 256 MB, `HeadRoomPerPortLimit` 256 KB, `PlaneBDP` 300 KB, `QueueDropThreshold` 5, `MinThreshold` 0.2, `MaxThreshold` 0.8, and `DataRate` 400 Gbps. The packets are 4,000 bytes as the buffer counts them, the packet without its Ethernet header, as on [Shared buffer manager](./shared-buffer.md#worked-example-the-default-configuration).

**Step 1: headroom.** It is reserved although no class uses it.

```text
headroom       256,000 B × 128 ports                    =  32,768,000 B
sizing total   256,000,000 − 32,768,000                 = 223,232,000 B
```

**Step 2: pools,** 1.5 : 1 : 1, rounded up for pools 0 and 1.

```text
pool 0 (TC0, data)         223,232,000 × 1.5 ÷ 3.5     =  95,670,858 B
pool 1 (TC1, trimmed)      223,232,000 × 1 ÷ 3.5       =  63,780,572 B
pool 2 (TC2, control)      223,232,000 − both          =  63,780,570 B
```

**Step 3: egress queue limit,** per port and pool.

```text
any packet                 PlaneBDP                    =     300,000 B
trimmable retransmission   1.5 × 300,000               =     450,000 B
```

With trimming off, the same switch would allow 5 × 300,000 = 1,500,000 B, and 2,250,000 B for a retransmission.

**Step 4: ECN band,** in every pool.

```text
lower threshold            0.2 × 300,000               =      60,000 B
upper threshold            0.8 × 300,000               =     240,000 B
```

With trimming off, the band would be 300,000 to 1,200,000 B.

**Step 5: which bound binds.** Every port's queue at its limit, summed over the 128 ports:

```text
128 × 300,000 B            =  38,400,000 B   less than each of the three pools
128 × 450,000 B            =  57,600,000 B   less than pool 0
```

On this 128-port switch the per-port limit always binds before a pool fills. No packet is dropped at ingress, and every loss is at egress, as a trim or a drop.

**Step 6: one congested downlink.**

```text
TC0 queue admits           300,000 ÷ 4,000             =          75 packets
the 76th trimmable packet would take the queue to 304,000 B: it is trimmed to 44 B and offered to TC1
TC0 retransmissions        450,000 ÷ 4,000             =         112 trimmable retransmissions, up to 450,000 B
TC1 queue holds            300,000 ÷ 44                =       6,818 packets trimmed at this switch
                           300,000 ÷ 46                =       6,521 packets trimmed upstream, charged 46 B
draining 300,000 B at 400 Gbps                         =         6.0 µs
a trimmed frame, 44 + 18 B = 62 B at 400 Gbps          =        1.24 ns
a full frame, 4,000 + 18 B = 4,018 B at 400 Gbps       =       80.36 ns
```

A full queue drains in 6 µs, the base round-trip time `PlaneBDP` assumes. A trimmed packet costs the link about 1/65 of a full one. A Scala MRC NIC's full data packet is 4,156 bytes of IP datagram at its defaults, so 72 of them fit in a 300,000 B queue (72 × 4,156 = 299,232 B).

## Set up packet trimming

Trimming needs every switch and every NIC in the topology set up for it. Change them through the platform API ([Change values in a configuration](./configuration.md#change-values-in-a-configuration) gives the rules every patch follows):

1. **List the configuration's components.** `GET /api/v1/configurations/{config_id}/components` gives each component's `name`. A configuration usually has one Scala Switch component for each tier, and one NIC component for each kind of server.
2. **Set up every Scala Switch component, at every tier.** In each one, set:
   - `SharedBufferManager` › `UETPolicyEnabled` to `true`;
   - `SharedBufferManager` › `EnablePFC` to `"[0, 0, 0, 0, 0, 0, 0, 0]"`. The Default turns PFC on for TC0 and TC1, which trimming does not allow;
   - `PacketTrimmer` › `TrimmingEnabled` to `true`;
   - optionally `PacketTrimmer` › `TrimmingStatsEnabled` to `true`, for the `packet-trimming-stats` record ([Records](#records)).

   A switch component you leave unchanged does not stop the run: it does not trim, and validating the configuration warns when the NICs have `TrimmingEnabled` `true` ([Warnings](#warnings)). Any tier can be congested, and only the rack tier marks packets trimmed on the last hop, so set up the rack switches as well as the tiers above them.
3. **Use only Scala UET NICs and Scala MRC NICs.** Every NIC in the topology must be one of the two.
4. **Scala MRC NIC:** leave `TrimmingEnabled` in `ScalaMrcQpManager` at its Default, `true` ([ScalaMrcQpManager](../scala-mrc-nic/configuration.md#scalamrcqpmanager)).
5. **Scala UET NIC:** set `TrimmingEnabled` in `TransportProcessingLayers` › `ScalaUETPdsManager` to `true`, and keep `PFCEnableVector` in `NetworkInterface` › `IngressBufferManager` at its Default, all `0` ([ScalaUETPdsManager](../scala-uet-nic/configuration.md#scalauetpdsmanager)).
6. **Optionally adjust the limits.** `PlaneBDP` sets the trim point and the ECN band, and a lower `HeadRoomPerPortLimit` gives the pools more room ([Egress limits and ECN under the UET policy](#egress-limits-and-ecn-under-the-uet-policy)).

Set `CONFIG_ID` to the configuration's ID, and `SWITCH_NAME` and `NIC_NAME` to the `name` of the component you are changing. A patch changes only the component it names, so send one patch for each Scala Switch component and one for each Scala UET NIC component; a Scala MRC NIC component at its Defaults needs none.

This patch sets up one Scala Switch component. Leave out `TrimmingStatsEnabled` if you do not want the record:

```bash
curl -X PATCH "https://api.scalacomputing.com/api/v1/configurations/$CONFIG_ID/components/$SWITCH_NAME/parameters" \
  -H "Authorization: Bearer $SCALA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "SharedBufferManager": {
      "UETPolicyEnabled": { "value": true, "type": "bool" },
      "EnablePFC": { "value": "[0, 0, 0, 0, 0, 0, 0, 0]", "type": "string" }
    },
    "PacketTrimmer": {
      "TrimmingEnabled": { "value": true, "type": "bool" },
      "TrimmingStatsEnabled": { "value": true, "type": "bool" }
    }
  }'
```

This patch turns trimming on for one Scala UET NIC component:

```bash
curl -X PATCH "https://api.scalacomputing.com/api/v1/configurations/$CONFIG_ID/components/$NIC_NAME/parameters" \
  -H "Authorization: Bearer $SCALA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "TransportProcessingLayers": {
      "ScalaUETPdsManager": {
        "TrimmingEnabled": { "value": true, "type": "bool" }
      }
    }
  }'
```

A Scala MRC NIC component needs no patch at its Defaults. If its `TrimmingEnabled` has been set to `false`, this patch sets it back:

```bash
curl -X PATCH "https://api.scalacomputing.com/api/v1/configurations/$CONFIG_ID/components/$NIC_NAME/parameters" \
  -H "Authorization: Bearer $SCALA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "ScalaMrcQpManager": {
      "TrimmingEnabled": { "value": true, "type": "bool" }
    }
  }'
```

### What to check after a run

- **`packet-trimming-stats` has a row for each switch** whose `TrimmingStatsEnabled` you set, and `total_trim_events` rises on the switches that saw congestion.
- **Trimmable first transmissions reach the switches.** If `total_trimmable_pkts_rcvd` stays 0 while `total_trimmable_rtx_pkts_rcvd` rises, the NICs mark only their retransmissions trimmable: check `TrimmingEnabled` on the NICs; a Scala UET NIC's Default is `false`.
- **The NICs see the trims.** On a Scala MRC NIC, `total_trim_pkts_rx` or `total_trim_lasthop_pkts_rx` rises at the receivers, and `total_nack_trimmed_rx` or `total_nack_trimmed_lasthop_rx` at the senders; trims at a rack switch's downlinks show only in the `lasthop` columns. On a Scala UET NIC, `nack_pkts_sent` and `nack_pkts_rcvd` rise ([Records](#records)).
- **Where packets were still dropped.** `nd-stats` `tx_drops` on the switch ports counts every egress drop. The second formula under [packet-trimming-stats](#packet-trimming-stats) gives how many of them were trimmed packets the TC1 queue could not hold.

## Configuration rules

### Rules that stop a simulation

The switch stops the run before it starts when, in any Scala Switch component:

- `TrimmingEnabled` is `true` and `UETPolicyEnabled` is `false`. Packet trimming runs only under the UET policy.
- `TrimmingEnabled` is `true` and any entry of `EnablePFC` is not `0`. Trimming cannot be combined with PFC.

The run also stops when any Scala Switch has `UETPolicyEnabled` set to `true` and the topology places a NIC other than the Scala UET NIC or the Scala MRC NIC.

A run reports the first of these it meets. [Configuration rules that stop a simulation](./configuration.md#configuration-rules-that-stop-a-simulation) lists the switch's other rules.

### Warnings

`POST /api/v1/configurations/{config_id}/validate` returns these as warnings, without making the configuration `invalid`, when:

- A Scala Switch has `TrimmingStatsEnabled` `true` and `TrimmingEnabled` `false`. The switch then writes no `packet-trimming-stats` rows.
- The topology places a NIC with `TrimmingEnabled` `true` (a Scala MRC NIC at its Default, or a Scala UET NIC set to `true`) and also a Scala Switch whose `TrimmingEnabled` is not `true`. Such a NIC runs Quick Adapt only on trim NACKs, which a switch that does not trim never causes. To clear the warning, set up every switch for trimming, or, if you do not want trimming, set `TrimmingEnabled` to `false` on the NICs and on every switch.
- A Scala Switch has `UETPolicyEnabled` `true`, `TrimmingEnabled` `false`, and PFC on for some class in `EnablePFC`. The UET policy permits PFC without trimming; set every entry to `0` if no class is meant to be lossless.

## Records

### packet-trimming-stats

A Scala Switch with both `TrimmingEnabled` and `TrimmingStatsEnabled` set to `true` writes one row of `packet-trimming-stats` every `NDStatsReportInterval`, to the file `{simulation}-packet-trimming-stats-{shard-index}.csv`. `NDStatsReportInterval` is a global simulation parameter, a `double` in seconds (default `0.001`), changed with `PATCH /api/v1/configurations/{config_id}/parameters`. [Simulation output files](../../simulation-output-files.md#packet-trimming-statistics-packet-trimming-stats) lists every column.

Each count has two columns: one prefixed `total_`, for the simulation so far, and one prefixed `ivl_`, for the interval since the previous row. A packet counts as received when the switch admits it at ingress, and as sent when the switch admits it to an egress queue, under the mark it carries then.

| Columns | What they count |
| --- | --- |
| `time_utc`, `sim_time_sec` | When the row was written |
| `switch_name`, `switch_id` | The switch: its component name and node ID |
| `total_trim_events` | Packets this switch trimmed, counted at the cut. A trimmed packet the TC1 queue then cannot hold is counted here, and its drop shows in `nd-stats` `tx_drops` on the egress port |
| `total_trimmable_pkts_rcvd`, `total_trimmable_pkts_sent` | Packets marked trimmable, received, and sent whole |
| `total_trimmable_rtx_pkts_rcvd`, `total_trimmable_rtx_pkts_sent` | Packets marked trimmable retransmission, received, and sent whole |
| `total_trimmed_pkts_rcvd` | Packets that arrived already trimmed by an earlier switch |
| `total_trimmed_pkts_sent` | Packets sent marked trimmed: those that arrived trimmed, and those this switch trimmed and did not mark trimmed on the last hop |
| `total_trimmed_last_hop_pkts_sent` | Packets sent marked trimmed on the last hop. Only a rack switch sends them |

Each `total_` column in the table has an `ivl_` twin, for example `ivl_trimmed_pkts_sent`.

Every trimmable packet a switch admits at ingress is either sent whole or trimmed, so in each switch's totals:

```text
total_trimmable_pkts_rcvd + total_trimmable_rtx_pkts_rcvd
  = total_trimmable_pkts_sent + total_trimmable_rtx_pkts_sent + total_trim_events

trimmed packets dropped at egress at this switch
  = total_trimmed_pkts_rcvd + total_trim_events
    − total_trimmed_pkts_sent − total_trimmed_last_hop_pkts_sent
```

`nd-stats` counts every egress drop in `tx_drops`, and every ingress drop in `rx_drops`, without telling trimmed packets apart from others. The second formula gives the trimmed share of a switch's egress drops.

### NIC records

Each NIC's transport record, written by default, shows the trims from the endpoints:

| NIC | Record | Columns |
| --- | --- | --- |
| Scala MRC NIC | [`mrc-transport-stats`](../scala-mrc-nic/records.md#mrc-transport-stats) | As a receiver, `total_trim_pkts_rx` and `total_trim_lasthop_pkts_rx`: trimmed packets received, trimmed on the way and on the last hop. As a sender, `total_nack_trimmed_rx` and `total_nack_trimmed_lasthop_rx`: NACKs received for them, and `total_rtx_nack`: retransmissions a NACK queued. `total_qa_count` counts Quick Adapt |
| Scala UET NIC | [`uet-transport-stats`](../scala-uet-nic/records.md#uet-transport-stats) | `nack_pkts_sent` as a receiver and `nack_pkts_rcvd` as a sender: the NIC sends a NACK only for a trimmed packet, so each counts one trim. `write_pkts_rcvd` includes trimmed packets. `num_rtx` counts retransmissions and `num_quick_adapt` counts Quick Adapt. The record has no column per NACK code |
