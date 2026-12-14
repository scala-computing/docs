---
title: "Buffers and PFC"
description: "The Scala NIC PCIe keeps received data in a receive buffer guarded by PFC, and fetched data in a transmit buffer guarded by host flow control."
---

The Scala NIC PCIe keeps received data in a receive buffer guarded by PFC, and fetched data in a transmit buffer guarded by host flow control.

This page follows a frame through each of the NIC's two buffers, and explains the PFC frames the NIC sends and honors and the flow control between the NIC and its host. [PCIe link](./pcie.md) explains the link to the host that each buffer waits on, and [Configuration](./configuration.md#nic) lists each attribute's type and default.

## Overview

The NIC has one buffer in each direction. Neither is divided by traffic class:

- **The receive buffer** holds what the network has delivered and the PCIe link has not yet accepted for the host. Its size is `RXBufferSize`, 16 MB by default. It fills only when the network delivers faster than the PCIe link writes to the host, and a frame that does not fit is dropped. The PFC thresholds are compared with its occupancy ([Receive buffer](#receive-buffer), [PFC](#pfc)).
- **The transmit buffer** holds what the NIC has fetched from the host and not yet sent on the network. Its size is `TXBufferSize`, 16 MB by default. It fills only when the host offers more than the port can send, or while a pause from the switch holds the port. The host flow control thresholds are compared with its occupancy, and they stop the NIC fetching before it overflows ([Transmit buffer and host flow control](#transmit-buffer-and-host-flow-control)).

```mermaid
flowchart LR
  SW["Rack switch"] -->|"frame"| RX["Receive buffer, RXBufferSize"]
  RX -->|"write accepted by the PCIe link"| HOSTIN["Host"]
  HOSTOUT["Host memory"] -->|"read request and completion"| TX["Transmit buffer, TXBufferSize"]
  TX -->|"frame serialized at DataRate"| SW
  RX -.->|"Xoff and Xon levels: pause and resume frames"| SW
  TX -.->|"high and low thresholds: stop and restart reads"| HOSTOUT
```

## Key concepts

| Term | Meaning |
| --- | --- |
| Receive occupancy | The bytes of received frames, each counted with its 14-byte Ethernet header and 4-byte frame check sequence, whose writes to the host the PCIe link has not yet accepted. |
| Transmit occupancy | The bytes of packets fetched from the host, counted at their IP size, that the port has not yet finished sending. |
| Xoff level | `PfcStaticXoffThreshold`: the receive occupancy, in bytes, at which the NIC sends a PFC pause frame to the rack switch. |
| Xon level | `PfcXonResumeThreshold`: the receive occupancy, in bytes, at or below which the NIC sends a PFC resume (XON) frame. It is a level of its own, not an offset from Xoff. |
| Headroom | `RXBufferSize` − `PfcStaticXoffThreshold`: the part of the receive buffer above Xoff, which absorbs what arrives after a pause is sent. |
| Pause time | The time a pause frame stops its receiver: 512 bit times per quantum at the link rate, plus the link's propagation delay. |
| Line rate | The lower of the NIC's `DataRate` and the rack switch's downlink `DataRate`. `DataRate` on these pages means line rate ([UplinkNetworkInterface](./configuration.md#uplinknetworkinterface)). |
| High and low thresholds | `HighBufferUtilizationThreshold` and `LowBufferUtilizationThreshold`: fractions of `TXBufferSize` at which the NIC stops and restarts fetching from the host. |

## Receive buffer

Each frame that arrives from the rack switch goes through these steps:

1. **PFC.** With `PfcStaticEnable` `true`, a PFC frame is consumed by the NIC ([Receiving a pause](#receiving-a-pause)), and a data frame is first compared with the PFC levels ([Sending a pause](#sending-a-pause)).
2. **Admission.** The frame is charged to the receive buffer at its full size, its IP packet plus the 14-byte Ethernet header and 4-byte frame check sequence: 1,518 bytes for a 1,500-byte IP packet. If occupancy plus the frame would exceed `RXBufferSize`, the frame is dropped and counted in the port's `rx_drops`.
3. **Forwarding.** The NIC strips the Ethernet header and frame check sequence and queues the IP packet for the host. Packets go to the host in the order they arrived.
4. **Release.** The PCIe link takes each packet whole, as a write to host memory, when its transaction-layer transmit buffers have room for it ([Receiving: writes to the host](./pcie.md#receiving-writes-to-the-host)). At that moment the frame's bytes are released from the receive buffer.

Receive occupancy is therefore the received data waiting for the PCIe link. While the PCIe link writes to the host faster than the network delivers, it stays near empty; when the link is slower, the difference accumulates here. PFC pauses the switch when occupancy reaches Xoff; when the host link stays slower than the network for longer than a pause, the receive buffer can still fill and drop frames (`rx_drops`).

## PFC

With `PfcStaticEnable` `true`, its default, the NIC takes part in priority flow control in both directions: it pauses the rack switch when its receive buffer fills, and it holds its own transmission when the switch pauses it. With `PfcStaticEnable` `false`, it does neither.

The NIC keeps one pause state for its one receive buffer. It is not configured per traffic class: a pause frame it sends names the traffic class of the frame that triggered it, and a pause frame it receives stops its whole port.

```mermaid
flowchart TB
  A["Data frame arrives"] --> P{"Pause already sent?"}
  P -->|"no"| X{"Occupancy plus this frame at or above Xoff?"}
  X -->|"yes"| S["Send a pause frame requesting QuantaValue quanta"]
  X -->|"no"| C["Charge the frame, or drop it if the buffer cannot hold it"]
  S --> C
  P -->|"yes"| L{"Occupancy plus this frame at or below Xon?"}
  L -->|"yes"| XN["Send XON; the pause state clears"]
  L -->|"no"| C
  XN --> C
```

### Sending a pause

For each data frame that arrives while no pause is outstanding, the NIC adds the frame's size to the receive occupancy. When the sum is at or above `PfcStaticXoffThreshold`, it sends one PFC pause frame to the rack switch:

- **What it requests.** The frame requests `QuantaValue` quanta, 65535 by default, for the traffic class of the arriving frame, which comes from its DSCP divided by 8. The Scala Traffic Generator's packets carry DSCP 0, so they are paused as class 0.
- **How it is sent.** The pause frame is 84 bytes on the wire: a 46-byte body, 34 bytes of addresses, type, opcode, class-enable vector and eight pause times, and the frame check sequence. It goes out ahead of all data waiting at the port, after the frame being transmitted.
- **The arriving frame.** It is still charged to the receive buffer if it fits.

### Resuming

The NIC checks the resume condition only when a frame arrives. When a frame arrives while a pause is outstanding and the receive occupancy plus that frame is at or below `PfcXonResumeThreshold`, the NIC sends a resume frame (quanta 0) for the arriving frame's traffic class and clears its pause state.

`PfcXonResumeThreshold` is an absolute level, 24 KB by default, not an offset below Xoff. With Xon at or above Xoff, the first frame that arrives after a pause with occupancy plus its size at or below Xon resumes the switch, usually at once.

### Receiving a pause

With `PfcStaticEnable` `true`, a PFC frame received from the rack switch pauses or resumes the NIC's whole port, whatever traffic class it names:

- **Pause.** A frame with non-zero quanta stops data transmission for its pause time, `512 × quanta ÷ DataRate` plus the link's `Delay`. A fresh pause frame restarts that time in full.
- **Resume.** A frame with quanta 0, or the end of the pause time, resumes the port at once.
- **What still goes out.** PFC frames the NIC sends are not held by a pause.

While the port is paused, packets fetched from the host wait at the port and stay charged to the transmit buffer, so a long pause fills the transmit buffer and brings host flow control into play ([Transmit buffer and host flow control](#transmit-buffer-and-host-flow-control)). A received PFC frame is consumed by the NIC and never charged to the receive buffer.

### Sizing the headroom

The frame that triggers the pause is still admitted after the pause is sent, so it can take occupancy up to one frame above Xoff. After that, the switch keeps sending until the pause frame reaches it and it finishes the frame it is transmitting, and what is already on the link still arrives. The pause frame itself also waits for the frame the NIC is transmitting. All of it is charged to the receive buffer above Xoff, so the headroom, `RXBufferSize` − `PfcStaticXoffThreshold`, has to hold it, or frames are dropped:

```text
headroom  ≥  2 × DataRate × Delay ÷ 8  +  3 × 1,518 B  +  84 B
```

The first term is the bytes on the link while the pause travels to the switch and the switch's last bytes travel back. The second is three full frames: the one that triggered the pause, and one in progress at each end. The third is the pause frame. The worked example below puts numbers on it.

Keep `PfcStaticXoffThreshold` below `RXBufferSize` by at least that much. With Xoff more than one frame above `RXBufferSize`, the occupancy with an arriving frame added can never reach Xoff: the buffer drops frames and the NIC never pauses the switch.

## Transmit buffer and host flow control

The NIC fetches the packets it sends from host memory over the PCIe link ([Sending: read requests and completions](./pcie.md#sending-read-requests-and-completions)). Each packet goes through these steps:

1. **Charge.** When a packet arrives from the host, it is charged to the transmit buffer at its IP size: 1,500 bytes for a 1,500-byte IP packet.
2. **Queue and send.** It joins the port's transmit queue at once. PFC frames go out ahead of it, and the port serializes it at `DataRate` with the 14-byte Ethernet header and 4-byte frame check sequence added.
3. **Release.** When its serialization ends, its bytes are released from the transmit buffer.

Transmit occupancy is therefore the data fetched from the host and not yet fully sent. The transmit queue itself never drops a packet.

### Host flow control

The two utilization thresholds turn the NIC's PCIe reads off and on:

1. **Stop.** When a packet from the host is charged, the NIC adds the packet to the transmit occupancy and divides by `TXBufferSize`. At or above `HighBufferUtilizationThreshold`, it stops sending read requests to the host.
2. **Restart.** While reads are stopped, the NIC checks again each time the port finishes sending a frame. When the occupancy is at or below `LowBufferUtilizationThreshold` × `TXBufferSize`, it resumes sending read requests for the packets waiting in host memory.

Host flow control never drops anything: the host's packets wait in host memory, which has no size limit, until the NIC asks for them. It does not affect the receive buffer or PFC.

Both thresholds must lie from `0` to `1` inclusive, with `LowBufferUtilizationThreshold` below `HighBufferUtilizationThreshold`; the simulation stops when it starts with Low at or above High, Low at or above 1, or High above 1 ([Configuration rules that stop a simulation](./configuration.md#configuration-rules-that-stop-a-simulation)).

## Worked example: the default configuration

A NIC with every attribute at its default: `DataRate` 400 Gbps, `Delay` 125 ns, `RXBufferSize` and `TXBufferSize` 16 MB (16,000,000 bytes), `PfcStaticXoffThreshold` 14.4 MB, `PfcXonResumeThreshold` 24 KB, `QuantaValue` 65535, and utilization thresholds 0.8 and 0.2. The traffic is 1,500-byte IP packets, a full 1,460-byte TCP segment with its 20-byte IPv4 and 20-byte TCP headers.

**PFC levels against the receive buffer.**

```text
RXBufferSize                     16MB                                  = 16,000,000 B
Xoff                             14.4MB                                = 14,400,000 B
headroom above Xoff              16,000,000 − 14,400,000               =  1,600,000 B
Xon                              24KB, an absolute occupancy           =     24,000 B
frame charged per packet         1,500 + 14 + 4                        =      1,518 B
```

The NIC pauses the switch on the first frame that arrives with the buffer holding 14,400,000 − 1,518 = 14,398,482 bytes or more. It resumes the switch on the first frame that arrives after the buffer has drained to 24,000 − 1,518 = 22,482 bytes or less.

**Pause time.**

```text
pause the NIC requests           65,535 quanta × 512 bits ÷ 400 Gbps   = 83.885 µs of transmission
pause the NIC applies on receipt 83.885 µs + 125 ns Delay              = 84.010 µs
```

**Headroom against what arrives after a pause.**

```text
link round trip                  2 × 400 Gbps × 125 ns ÷ 8             = 12,500 B
the frame that triggered it      1,518 B                               =  1,518 B
a frame in progress at each end  2 × 1,518 B                           =  3,036 B
the pause frame                                                        =     84 B
bytes the headroom must hold                                           = 17,138 B
```

The 1,600,000 bytes of headroom hold about 93 times that.

**Why the defaults do not pause.** The receive buffer fills only when received data arrives faster than the PCIe link writes it to the host. At the defaults the link carries about 460 Gbps or more of payload toward the host, against the port's 395.3 Gbps ([Worked example: PCIe and network rates](./pcie.md#worked-example-pcie-and-network-rates)), so the receive buffer stays near empty and PFC does not trigger in steady state. With a slower host link it does ([When the PCIe link is the bottleneck](./pcie.md#when-the-pcie-link-is-the-bottleneck)).

**Host flow control.**

```text
high threshold                   0.8 × 16,000,000                      = 12,800,000 B
low threshold                    0.2 × 16,000,000                      =  3,200,000 B
bytes to drain                   12,800,000 − 3,200,000                =  9,600,000 B
drain rate at line rate          400 Gbps × 1,500 ÷ 1,518 ÷ 8          = 49.41 GB/s
time to drain                    9,600,000 B ÷ 49.41 GB/s              ≈ 194 µs
```

The NIC stops fetching from the host when the transmit buffer, with the next packet, reaches 12.8 MB. With the port sending at line rate and nothing more arriving, the buffer drains to 3.2 MB in about 194 µs, and the NIC then fetches again. The transmit buffer fills this far only when the host offers more than the port's rate, or while a pause from the switch holds the port.

## Records the NIC writes

With the defaults, a simulation writes these records for every Scala NIC PCIe. [Simulation output files](../../simulation-output-files.md) lists their columns.

| Record | One row for | What a row holds | Spacing |
| --- | --- | --- | --- |
| `nd-stats` | The NIC's network port, each interval | Packets sent and received, cumulative; bytes sent and received, cumulative and in the interval; send and receive rates; link utilization; transmit and receive drops | `NDStatsReportInterval` |
| `ecn-pfc-stats` | The NIC's port and traffic classes 0 and 1, each interval | PFC pause and resume frames sent and received for the class, and the time the NIC's port was paused by pauses it received | `NDStatsReportInterval` |

On this NIC:

- **`nd-stats` has rows for the network port only.** The two ends of the PCIe link write none.
- **`nd-stats` counts every frame on the port**, PFC frames included, and its byte counts include the Ethernet header and frame check sequence.
- **`nd-stats` `rx_drops` counts the frames dropped because the receive buffer could not hold them**, and nothing else. The transmit side never drops, so `tx_drops` stays 0 in normal operation.
- **`ecn-pfc-stats` has rows for traffic classes 0 and 1**, the two classes the NIC keeps PFC counters for, once one of their counters is non-zero. The Scala Traffic Generator's packets carry DSCP 0, so the pause and resume frames the NIC sends are counted under class 0. `pfcxoff_tx` counts the pause frames the NIC sends; `pfcxon_tx` the resume frames it sends; `pfcxoff_rx` and `pfcxon_rx` the frames it receives from the switch, counted under the class each frame names; and `pfc_time_paused_usec` the time a received pause held the port. The NIC never marks packets, so `pkts_ecn_marked` stays 0.

`NDStatsReportInterval` is a global simulation parameter, not an attribute of this model: a `double` in seconds (default `0.001`) in the configuration's `SimulationParameters`. The global `EnableNetDeviceStatLogging` and `EnablePFCECNStatsLogging`, both default `true`, turn the two records on.

With the global `EnableNetworkBufferStatsReporting` (default `false`) set to `true` in `SimulationParameters`, the NIC's two buffers also take part in the network buffer statistics record, `net-buff-stats`, written every `NetworkBufferStatsReportingInterval` (a `double` in seconds, default `0.001`). This NIC has no attribute of its own for it. Its rows have the `buffer_id` `RX_BUFFER_MGR` for the receive buffer, sized `RXBufferSize`, and `TX_BUFFER_MGR` for the transmit buffer, sized `TXBufferSize`, with occupancy counted as on this page: received frames with their Ethernet header and frame check sequence, and fetched packets at their IP size. Its columns are those of the network buffer statistics record ([net-buff-stats](../scala-uet-nic/records.md#net-buff-stats) lists them); `buffer_max_size_B` is the buffer's size, `RXBufferSize` or `TXBufferSize`, and `tc` is `-1`, since neither buffer is divided by traffic class.

All these global parameters are changed with `PATCH /api/v1/configurations/{config_id}/parameters` ([Change the global simulation parameters](./configuration.md#change-the-global-simulation-parameters)).
