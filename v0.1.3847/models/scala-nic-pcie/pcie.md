---
title: "PCIe link"
description: "The Scala NIC PCIe reaches its host over a PCIe link whose two directions each have their own lane rate, lane count and transaction-layer buffers."
---

The Scala NIC PCIe reaches its host over a PCIe link whose two directions each have their own lane rate, lane count and transaction-layer buffers.

This page covers the link between the NIC and its host: how its two directions carry received packets, read requests and the host's packets, what each transfer costs on the link, how the transaction-layer buffers and credits pace it, and when the link rather than the network port limits throughput. [Buffers and PFC](./buffers-and-pfc.md) explains the NIC buffers on either side of it, and [Configuration](./configuration.md#pcie-link) lists each attribute's type and default.

## Overview

The link has a protocol stack at each end, the NIC end and the host end, joined by two independent directions:

- **NIC to host** carries the writes that deliver received packets to host memory, and the read requests that fetch the packets the host sends.
- **Host to NIC** carries the notices that the host has packets to send, and the completions that bring each packet to the NIC.

```mermaid
flowchart LR
  RXB["NIC: receive buffer"]
  REQ["NIC: read requests"]
  TXB["NIC: transmit buffer"]
  STACK["Host: stack"]
  MEM["Host: memory"]
  RXB -->|"write: received packet"| STACK
  REQ -->|"read request: one per packet"| MEM
  STACK -->|"packets to send"| MEM
  MEM -->|"notice: count of new packets"| REQ
  MEM -->|"completion: the packet"| TXB
```

## Link rate

Each end of the link transmits at its own `LaneBps` × `LaneCount`:

- **The NIC side's** `LaneBps` and `LaneCount` set the NIC-to-host direction: writes of received packets and read requests.
- **The host side's** `LaneBps` and `LaneCount` set the host-to-NIC direction: notices and completions with the packets to send.

The defaults, 31.52 Gbps per lane on 16 lanes at both ends, give 504.32 Gbps in each direction. Each end holds a container named `PCIeGen3.0`. The name does not set the PCIe generation: each end's `LaneBps` does, and the default 31.52 Gbps per lane is the PCIe 5.0 rate. With 7.88 Gbps per lane, the link represents PCIe 3.0.

The link has no propagation delay: a transfer arrives at the far end when its serialization ends.

## Transfers

PCIe moves data in transfers of at most 512 bytes of payload. A packet is split into as many transfers as its size needs, and each transfer adds 34 bytes of PCIe protocol overhead on the link: its header, the link's framing, and its acknowledgement. A request or notice with no payload is one transfer of 34 bytes. Flow-control updates are not transfers: each is 8 bytes on the link.

```text
transfers for a packet of N bytes      ceil(N ÷ 512)
bytes on the link for the packet       N + 34 × ceil(N ÷ 512)
```

A 1,500-byte IP packet is three transfers, of 512, 512 and 476 bytes of payload, and 1,602 bytes on the link.

## Transaction-layer buffers and credits

Each end of the link has transaction-layer buffers for three kinds of transfer: posted writes (the writes of received packets and the notices), read requests, and completions. For each kind, an end has a transmit header buffer and a transmit payload buffer, and a receive header buffer and a receive payload buffer:

- **Header buffers** are sized by `TXHeaderBufferSize` and `RXHeaderBufferSize`, 2 KB each by default. A packet's transfers take 20 bytes of header buffer each.
- **Payload buffers:** `RXDataBufferSize` and `TXDataBufferSize` together size the payload buffers in both directions, 32 KB each by default. A packet takes its own size in payload buffer.

The buffers pace the link in two ways:

1. **Whole packets in.** A packet enters its end's transmit buffers only whole: its header bytes, 20 × ceil(size ÷ 512), and its payload bytes must both fit. Until they do, it waits at that end, in the order it arrived.
2. **Credits out.** A transfer goes on the link only when the far end's receive buffers for its kind have room for it. The far end advertises that room with flow-control updates (8 bytes each, one each time it accepts a packet's transfers) as its receive buffers empty.

Size each payload buffer to hold the largest packet that crosses the link, and each header buffer to hold that packet's transfer headers, 20 bytes for each 512 bytes of payload: for the 1,500-byte packets of a TCP connection at the platform's default 1,460-byte segment size ([TCP](../scala-traffic-generator/traffic-generation.md#tcp)), at least 1,500 bytes and 60 bytes. The defaults hold many such packets ([Transaction-layer buffer capacity](#transaction-layer-buffer-capacity)).

## Receiving: writes to the host

A frame received from the network is charged to the NIC's receive buffer, and its IP packet, without the Ethernet header and frame check sequence, is queued for the host ([Receive buffer](./buffers-and-pfc.md#receive-buffer)). The NIC end then delivers each packet as a posted write to host memory:

1. **Admission.** The packet enters the NIC end's transmit buffers whole, in arrival order. At that moment its bytes are released from the NIC's receive buffer.
2. **Transfer.** Its transfers go on the NIC-to-host direction as credits allow.
3. **Delivery.** When the last transfer arrives, the host end hands the packet to the host's stack.

The PCIe transmit buffers therefore hold received data that has left the NIC's receive buffer but not yet reached the host. Their size sets how much can wait there; the receive buffer, and with it PFC, sees only what does not fit.

## Sending: read requests and completions

The NIC fetches each packet the host sends with its own read request:

1. **The host queues the packet.** The host's stack hands the packet to the host end of the link, where it waits in host memory. Host memory has no size limit.
2. **Notice.** At each instant of simulated time in which the host has queued new packets, the host end sends the NIC one notice, a posted write with no payload that carries the count of new packets.
3. **Read requests.** The NIC adds the count to the packets it has not yet requested, and sends one read request for each, on the NIC-to-host direction. A read request has no payload: it is 34 bytes on the link.
4. **Completion.** The host end answers each read request at once with the next packet in host memory, as a completion that carries the packet. Host memory latency is not modeled: what the fetch costs is the time the request and the packet take on the link.
5. **Transmit buffer.** When the completion's last transfer arrives, the packet is charged to the NIC's transmit buffer and joins the port's transmit queue ([Transmit buffer and host flow control](./buffers-and-pfc.md#transmit-buffer-and-host-flow-control)).

The NIC stops sending read requests when its transmit buffer reaches `HighBufferUtilizationThreshold`, and starts again when it drains to `LowBufferUtilizationThreshold` ([Host flow control](./buffers-and-pfc.md#host-flow-control)). Packets that are not requested meanwhile wait in host memory.

## Worked example: PCIe and network rates

At the defaults, 16 lanes of 31.52 Gbps at both ends and a 400 Gbps network port, with 1,500-byte IP packets:

```text
PCIe link, each direction        16 × 31.52 Gbps                       = 504.32 Gbps
one packet on PCIe               1500 B ÷ 512 B → 3 transfers (512, 512, 476)
                                 1500 B + 3 × 34 B                     = 1,602 B
PCIe payload rate                504.32 Gbps × 1500 ÷ 1602             = 472.2 Gbps
read request on the link         0 B payload + 34 B                    =    34 B
network frame                    1500 B + 14 B header + 4 B FCS        = 1,518 B
network payload rate             400 Gbps × 1500 ÷ 1518                = 395.3 Gbps
NIC to host, receiving and sending at full rate (writes + read requests + flow-control updates)
                                 504.32 Gbps × 1500 ÷ (1602 + 34 + 8)  ≈ 460.1 Gbps
```

Both directions of the PCIe link carry payload faster than the network port can, so at the defaults the network port, not the PCIe link, limits throughput. Per packet, the PCIe link takes 1,602 × 8 ÷ 504.32 Gbps = 25.41 ns, against 1,518 × 8 ÷ 400 Gbps = 30.36 ns on the network link. When the NIC sends and receives at full rate together, the NIC-to-host direction carries the received packets, a read request for each packet being sent, and an 8-byte flow-control update for each completion it receives, and still carries about 460 Gbps of received payload, above the network's 395.3 Gbps. The receive buffer therefore stays near empty, and PFC does not trigger in steady state.

### Transaction-layer buffer capacity

```text
header bytes per 1,500 B packet  3 transfers × 20 B                    = 60 B
packets per 2 KB header buffer   2,000 ÷ 60                            = 33
packets per 32 KB payload buffer 32,000 ÷ 1,500                        = 21
```

On a busy direction, a payload buffer holds 21 full packets of each kind, and at this packet size the header buffer is not the binding limit.

## When the PCIe link is the bottleneck

With a slower NIC side, received data arrives faster than the link can write it to the host, and it accumulates in the NIC's receive buffer. Take NIC-side lanes at 7.88 Gbps, the PCIe 3.0 rate, or 4 lanes at the default 31.52 Gbps, with the rack switch sending to the NIC at its full 400 Gbps:

```text
PCIe link, NIC to host           16 × 7.88 Gbps = 4 × 31.52 Gbps       = 126.08 Gbps
PCIe payload rate                126.08 Gbps × 1500 ÷ 1602             = 118.05 Gbps
network payload rate             400 Gbps × 1500 ÷ 1518                = 395.3 Gbps
frames charged to the buffer     400e9 ÷ (1,518 × 8)  = 32.94 million/s → 50.00 GB/s
writes accepted by the link      126.08e9 ÷ (1,602 × 8) = 9.84 million/s → 14.93 GB/s
net fill of the receive buffer   50.00 − 14.93                         = 35.07 GB/s
time from empty to Xoff          14,400,000 B ÷ 35.07 GB/s             ≈ 410.6 µs
```

Each frame is charged and released at 1,518 bytes, its IP packet with the Ethernet header and frame check sequence. The PCIe link delivers about 118 Gbps of the network's 395 Gbps, and after about 410.6 µs at line rate the receive buffer reaches the default Xoff level and the NIC sends a pause frame to the switch ([PFC](./buffers-and-pfc.md#pfc)).

## What the records show

The two ends of the PCIe link write no rows to the default records: `nd-stats` covers the NIC's network port only ([Records the NIC writes](./buffers-and-pfc.md#records-the-nic-writes)). To see whether the PCIe link limits a simulation, convert the port's `rx_rate_Gbps` in `nd-stats`, which counts whole frames, to payload: × 1,500 ÷ 1,518 for 1,500-byte packets. Compare it with the PCIe payload rate above, 472.2 Gbps at the defaults, or about 460.1 Gbps while the NIC also sends at full rate. Then look for pause frames the NIC sends (`pfcxoff_tx` in `ecn-pfc-stats`) and frames it drops (`rx_drops` in `nd-stats`). With `net-buff-stats` turned on, the receive buffer's occupancy shows the backlog directly.
