---
title: "Scala UDP Echo Application"
description: "The Scala UDP Echo Application sends UDP packets between pairs of hosts, echoes each one back, and records each echo's round-trip time."
---

The Scala UDP Echo Application sends UDP packets between pairs of hosts, echoes each one back, and records each echo's round-trip time.

Model version 3.5.0 is the version these pages describe.

## What this model simulates

The Scala UDP Echo Application is an application model for simulations that do not replay Chakra traces. It has two components: the client, which sends packets, and the server, which echoes them back. Before the simulation starts, the platform assigns each host (a server node of the configuration's topology) one component, of this application or of another application in the configuration, in the proportions the distribution ratios set, and pairs each client with a server on another host. On these pages, "server" on its own means the UDP Echo Application's server component, not a host. Each pair has one or more connections. Each connection has its own instance of the client and of the server, and the server instance listens on its own UDP port.

On each connection, the client sends a UDP packet of `PacketSize` bytes as soon as the connection starts, then one every `Interval` milliseconds, whether or not the echoes of earlier packets have arrived. With an `Interval` of at least 1, it stops after `MaxPackets` packets or at the end of the recording window, whichever comes first. The server sends each packet back to the client at once. For every echo, the client records the time from sending the packet to receiving its echo.

The results you reason about with it are round-trip times of UDP packets through the topology at a fixed send rate, and the counts of packets and echoes sent and received.

The Scala UDP Echo Application runs on hosts that all have a Scala NIC PCIe (platform model `ScalaNicPcie`). It cannot share a simulation with the [Scala RDMA application](../scala-rdma-application/index.md) or the [Chakra workload](../chakra-workload/index.md).

Simulations on the platform carry IPv4 traffic.

## Features

- **UDP echo.** The client sends UDP packets to its server, and the server sends each packet back to the client that sent it, at once, with no processing time. See [Packets and echoes](./traffic-generation.md#packets-and-echoes).
- **Fixed send interval.** Each connection sends one packet every `Interval` milliseconds, a whole number, the first as soon as the connection starts, without waiting for echoes. See [Packets and echoes](./traffic-generation.md#packets-and-echoes).
- **Packet count and size.** `MaxPackets`, from 0 to 200, sets how many packets each connection sends, and `0` sets no limit; `PacketSize`, from 0 to 200 bytes, sets each packet's UDP payload. See [Packets and echoes](./traffic-generation.md#packets-and-echoes).
- **Round-trip time.** The client measures each packet's round trip, from sending the packet to the arrival of its echo. See [Round-trip time](./traffic-generation.md#round-trip-time).
- **Several connections per pair.** `NumConnections`, from 1 to 16, sets the number of independent connections between a client and each server it is paired with, each sending its own packets, one every `Interval`. See [Connections](./traffic-generation.md#connections).
- **Placement and pairing by ratio.** The distribution ratios set how many hosts run the client and how many run the server; each host runs one component, of this application or another, never two, and pairing is random and repeatable for a given `RandomSeed`. See [Placement and pairing](./traffic-generation.md#placement-and-pairing).
- **Statistics.** One `perf` row for each echo a client receives, with its round-trip time, and running counts of packets, echoes, and payload bytes in the beacon record. See [Records](./traffic-generation.md#records).

## Architecture

The platform assigns and pairs the hosts before the simulation starts. In the simulation, each connection's client sends UDP packets through its host's NIC, and the server on the paired host sends each one back.

```mermaid
flowchart TB
  PL["Placement and pairing: host counts from the distribution ratios, one component per host, clients paired with servers"]
  CL["Client, one instance per connection: a packet of PacketSize bytes every Interval, up to MaxPackets"]
  SV["Server, one instance per connection: sends each packet back at once"]
  NC["Client host's Scala NIC PCIe"]
  NET["Simulated network"]
  NS["Server host's Scala NIC PCIe"]
  REC["perf: one row per echo"]
  PL -->|"installs on the client's host"| CL
  PL -->|"installs on the server's host"| SV
  CL -->|"packets over UDP"| NC
  NC --> NET
  NET --> NS
  NS --> SV
  SV -->|"echoes over UDP"| NS
  NS --> NET
  NET --> NC
  NC --> CL
  CL -->|"round-trip time of each echo"| REC
```

| Component | Responsibility | Configured by |
| --- | --- | --- |
| Placement and pairing | Runs before the simulation. Turns the distribution ratios into numbers of client and server hosts, gives each host one component, of this application or another, and pairs each client with a server on another host. | [Distribution ratios](./configuration.md#distribution-ratios) |
| Client | One instance per connection. Sends a packet of `PacketSize` bytes to its server every `Interval`, up to `MaxPackets`, measures each echo's round-trip time, and writes a `perf` row for each echo. | [Client](./configuration.md#client) |
| Server | One instance per connection, listening on its own port. Sends each packet it receives back to the client that sent it. | [Server](./configuration.md#server) |

## How to read these pages

Read them in this order:

1. [Traffic generation](./traffic-generation.md): how hosts are assigned and paired, the run's timeline, how packets and echoes flow, how a run ends, and the records a run writes, with worked examples of placement, timing, and packet counts.
2. [Configuration](./configuration.md): every attribute that changes a run, with its type and default, how to add the application and change its values through the platform API, and the rules that stop a simulation.
