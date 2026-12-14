---
title: "Congestion control"
description: "With EnableECN true, the Scala RoCE NIC runs a DCQCN-style rate control loop for each queue pair. Switches mark data packets with ECN, the receiving NIC..."
---

With `EnableECN` `true`, the Scala RoCE NIC runs a DCQCN-style rate control loop for each queue pair. Switches mark data packets with ECN, the receiving NIC answers each marked data packet it receives for one of its queue pairs with a congestion notification packet (CNP), and, with `EnableECN` `true`, the sending NIC's loop sets the queue pair's allowed rate from the CNPs it receives and the NIC uses that rate to pace the generation of the queue pair's data packets.

The transport that carries the packets is on [Transport](./transport.md), PFC is on [Buffers and PFC](./buffers-and-pfc.md), and every `ECNHandler` attribute's type, default and description is on [Configuration](./configuration.md#ecnhandler).

## Overview

1. **The sender's NIC** sends its data packets ECN-capable when `EnableECN` is `true` ([ECN on the wire](#ecn-on-the-wire)).
2. **A switch** with a congested egress queue marks those packets Congestion Experienced (CE). The NIC never marks a packet ([ECN marking](../scala-switch/packet-handling.md#ecn-marking) explains how the Scala Switch decides).
3. **The receiver's NIC** sends a CNP for each CE-marked data packet it receives for one of its queue pairs ([Congestion notification](#congestion-notification)). With `EnableECN` `true`, **the sender's NIC** feeds each CNP into the queue pair's rate control loop ([The rate control loop](#the-rate-control-loop)), and paces packet generation with the result ([How the rate is applied](#how-the-rate-is-applied)).

```mermaid
flowchart LR
  S["Sender NIC: ECT(0) data packets"] --> SW["Switch: marks CE when its egress queue is congested"]
  SW --> R["Receiver NIC: CE-marked data packet"]
  R -->|"CNP"| S2["Sender NIC: rate control loop"]
  S2 -->|"allowed rate"| S
```

## Key concepts

| Term | Meaning |
| --- | --- |
| Line rate | The NIC's `DataRate` ([Configuration](./configuration.md#uplinknetworkinterface)). |
| Allowed rate | The rate the loop keeps for each queue pair. It is line rate when the queue pair is created and when an episode ends. |
| Episode | The time a queue pair is congested, from the run that starts it (stage 1) to the increase that ends it (stage 6). |
| Congestion estimate | The queue pair's moving average of the ratio of CNPs to data packets (stage 3). |
| Target rate | The rate increases move the allowed rate toward (stages 1, 4 and 6). |
| Additive step | The amount additive increase adds to and takes off the target rate (stage 7). |
| Recovery count | The count that selects fast recovery or additive increase (stage 4). |
| Floor | `MinimumRatePercentage` × line rate (stage 8). |

## ECN on the wire

| `EnableECN` | Data packets the NIC sends | CNPs it receives |
| --- | --- | --- |
| `true` (default) | ECT(0), so switches can mark them | Fed into the rate control loop |
| `false` | Not-ECT, so switches never mark them | Not fed into the loop; no episode starts |

ACKs, NAKs, and CNPs are sent Not-ECT.

## Congestion notification

When the NIC receives, for one of its queue pairs, a data packet (packet type DATA, WRITE or SEND) whose IP ECN field is CE, it sends one CNP to the queue pair that sent it, whatever its own `EnableECN`. A CE-marked ACK, NAK or CNP draws no CNP. CNPs are not paced or merged. A CNP is 122 bytes on the wire ([Packets on the wire](./transport.md#packets-on-the-wire)) and is sent Not-ECT. It carries the queue pair's control class in its DSCP and goes through the NIC's queue for PFC frames and CNPs ([Transmit scheduling](./buffers-and-pfc.md#transmit-scheduling)).

## The rate control loop

The loop runs only while `EnableECN` is `true`.

1. **Episode start.** When a CNP arrives for a queue pair that is not congested, the loop runs at once, as a reduction half. That run updates the congestion estimate (stage 3) and makes the onset reduction: the target rate is set to the allowed rate, the additive step is fixed (stage 7), the recovery count is set to 0, the queue pair becomes congested, and the allowed rate is multiplied by (1 − estimate ÷ 2) and raised to the floor if below it. The onset run has counted no data packet, so its ratio is 0 and the estimate it uses is the carried-over estimate × (1 − `CongestionProbabilityWeight`). The estimate of a new queue pair is 0, so its first onset reduction leaves the allowed rate at line rate.
2. **Schedule and counts.** While the queue pair is congested, the loop runs every `ControlIntervalDurationNs` ÷ 2 nanoseconds, rounded down, alternating an increase half and a reduction half, starting with an increase half after the onset run. The NIC counts the CNPs the queue pair receives and, while the queue pair is congested, each of its data packets the network port takes for transmission. Both counts are cleared after each reduction-half run, the onset run included, and when an episode ends.
3. **The congestion estimate.** Each run updates the estimate to (1 − w) × estimate + w × ratio, where w is `CongestionProbabilityWeight` and ratio is the CNP count divided by the data packet count, capped at 1, or 0 when the data packet count is 0. The estimate is 0 when the queue pair is created and is not reset when an episode ends.
4. **Reduction half.** A reduction-half run makes a reduction when its CNP count is above 0. While the recovery count is below `FastRecoveryAttempt`, the reduction is a fast-recovery reduction: the allowed rate is multiplied by (1 − estimate ÷ 2) and the recovery count is set to 0. Otherwise it is an additive-increase reduction, which does not use the estimate: the target rate is lowered by the additive step, the allowed rate becomes the lower of its current value and the average of the lowered target rate and its current value, and the recovery count is decreased by one. The recovery count is unsigned, so with `FastRecoveryAttempt` 0 a decrease from 0 wraps to its largest value. Each reduction raises a result below the floor to the floor, and the simulation aborts if a reduction leaves the allowed rate above its value before the reduction.
5. **Increase half.** An increase-half run makes an increase when its CNP count is 0. When its CNP count is above 0, it adds one to a count of such halves, and makes an increase and resets that count to 0 when the count exceeds `NumOfControlLoopsPerIncrease`. That count is not cleared when an episode ends.
6. **Increase.** When the recovery count is at or above `FastRecoveryAttempt`, an increase first raises the target rate by the additive step, up to line rate. It then adds one to the recovery count and sets the allowed rate to the average of the target rate and the allowed rate, raised to the floor if below it. When the result is within 0.1 Gbps of line rate, the episode ends: the allowed rate is set to line rate, the loop stops, the counts are cleared, and the pacing state is reset ([How the rate is applied](#how-the-rate-is-applied)).
7. **Additive step.** The onset reduction fixes the additive step at target rate × (1 − `InitialTargetRatePercentage`) ÷ `NumberActiveIncreaseSteps`.
8. **The floor.** The floor is `MinimumRatePercentage` × line rate. While the queue pair is congested, its pacing rate is the larger of the allowed rate and the floor, truncated to whole bps, and then raised to 1 bps if it is 0.

Increases happen only in increase-half runs; no byte count and no hyper-increase stage drive them.

### How the rate is applied

Pacing works where data packets are generated. When the NIC generates a data packet for a queue pair whose episode is running and whose pacing rate (stage 8) is below line rate, it sets the queue pair's release time to now plus the packet's size on the wire, its payload plus 58 bytes, at that rate. When the packet generation layer takes a queue pair with data to send from the ready queue, it holds the queue pair if its episode is running and its release time is ahead: it generates no packet for it, takes no egress reservation for it, and leaves it out of the ready queue, while the other queue pairs keep their turns. On a hold the NIC schedules a release event at the release time, unless the queue pair already has one pending; the release event puts the queue pair back in the ready queue if the queue pair still exists. A new work request for a held queue pair also puts it back; the same check then applies. When the episode ends, the NIC clears the release time and, if a release event is pending, cancels it and puts the queue pair back in the ready queue at once. The release time uses the pacing rate in effect when the packet was generated; a later change of the allowed rate within the episode does not move it.

The network port serializes every frame at line rate, the data packets of a paced queue pair included. Pacing spaces packet generation, not departure: packets already generated wait in their class's transmit queue and leave at line rate when the port takes them, for example when a PFC pause of their class ends. A paced queue pair shares its data class's egress pool with the other queue pairs of that class; when the pool has no room for its next packet, that packet is generated later than the release time.

## Worked example: values at the defaults

For a NIC with `DataRate` 400 Gbps and every `ECNHandler` attribute at its default:

```text
control interval       ControlIntervalDurationNs           = 45 µs
half interval          45000 ns ÷ 2                        = 22.5 µs
target rate at onset   the allowed rate at onset           = 400 Gbps
additive step          400 Gbps × (1 − 0.90) ÷ 10          = 4 Gbps
floor                  400 Gbps × 0.10                     = 40 Gbps
end of the episode     allowed rate within 0.1 Gbps of 400 Gbps
```

## What congestion control records

| Record and columns | What they show |
| --- | --- |
| `roce-transport-stats` `num_cnp_sent` | CNPs this NIC's transport layer passed down for transmission |
| `roce-transport-stats` `num_cnp_recvd` | CNPs that reached this NIC's transport layer for one of its queue pairs; a CNP for a queue pair the NIC no longer has is dropped before it is counted |
| `ecn-pfc-stats` `pkts_ecn_marked`, on the switches | Packets each switch port marked, per traffic class ([Records a simulation writes](../scala-switch/packet-handling.md#records-a-simulation-writes)) |
| `nd-stats` `tx_rate_Gbps`, for the NIC | The NIC port's send rate in each interval |

No record holds a queue pair's allowed rate. [Records the transport writes](./transport.md#records-the-transport-writes) describes the rest of `roce-transport-stats`.
