---
title: "Scala NIC PCIe"
description: "The Scala NIC PCIe models a store-and-forward network interface card that joins one host, over a PCIe link, to its rack switch."
---

The Scala NIC PCIe models a store-and-forward network interface card that joins one host, over a PCIe link, to its rack switch.

Model version 3.5.0 is the version these pages describe.

## What this model simulates

The Scala NIC PCIe is a generic NIC with one Ethernet port and no transport of its own. A simulation configuration places one on a server, and it connects one host: the server it is placed on. Its port connects to the rack switch, and a PCIe link connects it to the host. It forwards each packet the host sends from the PCIe link to the network port, and each frame the network delivers from the port to the PCIe link. Whatever the host's stack sends, TCP or UDP, it carries unchanged.

On the way through, the model accounts for what a real adapter spends: the time a frame takes on the network link and the link's propagation delay, the transfers, headers and buffer credits of the PCIe link, and the bytes each direction holds in the NIC's buffers. It sends and honors PFC pause frames, and it stops fetching from the host when its transmit buffer fills.

The [Scala Traffic Generator](../scala-traffic-generator/index.md) and the Scala UDP Echo application run over it on the platform. The [Scala RDMA application](../scala-rdma-application/index.md) and the [Chakra workload](../chakra-workload/index.md) cannot run on a host with this NIC ([Configuration rules that stop a simulation](./configuration.md#configuration-rules-that-stop-a-simulation)).

The results you reason about with it are the throughput and utilization of the NIC's port, receive-buffer drops, the PFC frames the NIC sends and receives and the time its port is paused, the occupancy of its two buffers, and whether the network port or the PCIe link limits a transfer.

Simulations on the platform carry IPv4 traffic.

### What is and is not modeled

- **No transport.** The NIC numbers, acknowledges and retransmits nothing. Reliability, congestion control and segmentation belong to the host's TCP or UDP stack.
- **One host, one port.** Each NIC connects one host to one port of its rack switch.
- **One buffer in each direction.** The receive buffer holds what the network delivered and the host has not yet accepted; the transmit buffer holds what the NIC fetched from the host and has not yet sent. Neither is divided by traffic class ([Buffers and PFC](./buffers-and-pfc.md)).
- **One pause state.** The NIC keeps one pause state for its one receive buffer: it pauses the switch at the Xoff level and resumes it at the Xon level. A pause the NIC receives stops its whole port, whatever traffic class the pause names ([PFC](./buffers-and-pfc.md#pfc)).
- **No ECN processing.** The NIC neither marks packets nor reacts to ECN marks.
- **Host memory.** The host answers each PCIe read at once; host memory latency is not modeled, and host memory has no size limit ([Sending: read requests and completions](./pcie.md#sending-read-requests-and-completions)).
- **Wire framing.** The port adds a 14-byte Ethernet header and a 4-byte frame check sequence to each packet it sends, and removes them from each frame before the packet goes to the host.

## Features

- **One Ethernet port.** The port serializes every frame at `DataRate`, and the link delivers it to the rack switch `Delay` after its serialization ends.
- **PCIe host link.** The NIC fetches each packet the host sends with a PCIe read, and writes each packet it receives to the host with a PCIe write. Each end of the link has its own lane rate, lane count and transaction-layer buffers, so the link can represent any PCIe generation, and its two directions run independently. [PCIe link](./pcie.md) explains it.
- **Receive and transmit buffers.** The receive buffer holds received data until the PCIe link accepts its write to the host, and drops what does not fit. The transmit buffer holds data fetched from the host until the port has sent it. [Buffers and PFC](./buffers-and-pfc.md) explains both.
- **Priority Flow Control (PFC), IEEE 802.1Qbb.** With `PfcStaticEnable` `true`, its default, the NIC sends a pause frame to the rack switch when its receive buffer reaches a fixed Xoff level, and a resume frame when it falls to a fixed Xon level. It holds its own transmission for the time a pause frame from the switch requests.
- **Host flow control.** When the transmit buffer reaches its high utilization threshold, the NIC stops fetching from the host, and it starts again when the buffer drains to its low threshold. The host's packets wait in host memory meanwhile; nothing is dropped.
- **Statistics.** Device counters for the network port and PFC counters, by default, and the occupancy of the two buffers when turned on ([Records the NIC writes](./buffers-and-pfc.md#records-the-nic-writes)).

## Architecture

The NIC is assembled from cooperating components. The network port and its link face the rack switch, the PCIe link faces the host, and the NIC node between them owns the two buffers, PFC and host flow control.

```mermaid
flowchart TB
  SW["Rack switch"]
  PORT["Network port and link"]
  RXB["Receive buffer and PFC"]
  TXB["Transmit buffer and host flow control"]
  NICEND["PCIe link, NIC end: writes to the host, read requests"]
  HOSTEND["PCIe link, host end: data-available notices, completions"]
  HOST["Host: TCP or UDP stack and host memory"]
  SW -->|"frames from the network"| PORT
  PORT --> RXB
  RXB -->|"writes of received packets"| NICEND
  NICEND --> HOSTEND
  HOSTEND --> HOST
  HOST -->|"packets to send"| HOSTEND
  HOSTEND -->|"completions with the packets"| NICEND
  NICEND -->|"read requests"| HOSTEND
  NICEND --> TXB
  TXB --> PORT
  PORT -->|"frames to the network, PFC frames first"| SW
```

| Component | Responsibility | Configured by |
| --- | --- | --- |
| NIC node | Holds the other components, owns the receive and transmit buffers, sends PFC pause and resume frames, and turns host flow control on and off. | [NIC](./configuration.md#nic) |
| Receive buffer | Charges each frame received from the network until the PCIe link accepts its write to the host, and drops a frame that does not fit. The PFC thresholds are compared with its occupancy. | [NIC](./configuration.md#nic) |
| Transmit buffer | Charges each packet fetched from the host until the port has sent it. The host flow control thresholds are compared with its occupancy. | [NIC](./configuration.md#nic) |
| Network port | The NIC's one Ethernet port to its rack switch. Sends every frame at `DataRate`, PFC frames ahead of data, and holds data while a received pause lasts. | [UplinkNetworkInterface](./configuration.md#uplinknetworkinterface) |
| Link | Carries frames between the port and the rack switch with the configured propagation delay. | [TransmissionMedium](./configuration.md#transmissionmedium) |
| PCIe link, NIC end | Sends the writes that deliver received packets to the host and the read requests that fetch the packets to send, through its transaction-layer buffers, at its lane rate and count. | [NIC side](./configuration.md#nic-side) |
| PCIe link, host end | Tells the NIC when the host has packets to send, and answers each read request with the next packet, through its transaction-layer buffers, at its lane rate and count. | [Host side](./configuration.md#host-side) |

## How to read these pages

Read them in this order:

1. [Buffers and PFC](./buffers-and-pfc.md): the receive buffer and how the NIC sends and honors PFC, the transmit buffer and host flow control, a worked example of the defaults, and the records the NIC writes.
2. [PCIe link](./pcie.md): the two directions of the link, the transfers and their overhead, the transaction-layer buffers and credits, the read requests that fetch the host's packets, and a worked example of the PCIe and network rates.
3. [Configuration](./configuration.md): every attribute a simulation configuration can set, with its type and default, how to add the NIC and change attributes through the platform API, and the configuration rules that stop a simulation.
