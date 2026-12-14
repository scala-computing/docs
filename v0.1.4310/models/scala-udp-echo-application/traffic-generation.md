---
title: "Traffic generation"
description: "This page follows the Scala UDP Echo Application through a run: where it runs, how packets and echoes flow, and what it records."
---

This page follows the Scala UDP Echo Application through a run: where it runs, how packets and echoes flow, and what it records.

Before the simulation starts, the platform places the clients and servers on the hosts and pairs them. In the simulation, each pair's connections start together in the client start window, send packets until `MaxPackets` or the end of the recording window, and record the round-trip time of every echo. [Configuration](./configuration.md) lists the attributes this page refers to, and [the overview](./index.md) summarizes the model.

## Overview

```mermaid
flowchart TB
  RA["Distribution ratios: how many hosts run a client and how many a server"]
  PL["Placement: one component on every host"]
  PA["Pairing: each client with a server on another host, set by RandomSeed"]
  CN["Connections: NumConnections per pair, each with its own server port"]
  ST["Pair start: one random time in the client start window for all its connections"]
  TX["Client: a packet of PacketSize bytes every Interval, up to MaxPackets"]
  SV["Server: sends each packet back at once"]
  RT["Client: round-trip time from sending the packet to the echo's arrival"]
  REC["perf: one row per echo"]
  END["End of the recording window: no new packets, then connections close at the stop time"]
  RA --> PL
  PL --> PA
  PA --> CN
  CN --> ST
  ST --> TX
  TX -->|"packet over UDP"| SV
  SV -->|"echo over UDP"| RT
  RT --> REC
  TX --> END
```

## Placement and pairing

Before the simulation starts, the platform decides how many hosts run the client and how many run the server, assigns the hosts, and pairs them. A host is a server node of the configuration's topology. On these pages, "server" on its own means the UDP Echo Application's server component, not a host.

### Host counts

Each component has a distribution ratio: `prUdpEchoClient` for the client and `prUdpEchoServer` for the server ([Distribution ratios](./configuration.md#distribution-ratios)). The number of hosts that run each is:

```text
hosts running a component = floor(ratio x hosts), and at least 1 for a ratio above 0
```

If these counts add up to fewer than the hosts, each component whose share is still below its ratio gets one more host, in turn and starting with the client, until every host runs one component. If they add up to more, which can happen when several applications share the hosts, each component with more than one host gives one back, in turn, until the counts match the hosts: with 4 hosts and ratios 0.7, 0.1, 0.1 and 0.1, the counts 2, 1, 1 and 1 become 1, 1, 1 and 1. Each host therefore runs one component, of this application or another, never two.

The ratios of all the applications in a configuration share one budget, and they must add up to 1. A ratio of 0 makes the configuration invalid. When you add an application, the platform splits 1.0 evenly over every client and server entry of every application in the configuration, so the Scala UDP Echo Application on its own gets 0.5 for the client and 0.5 for the server.

### Pairing

Each client is paired with a server on another host:

1. Each client in turn takes a server that no other client has yet, picked at random.
2. Once every server has a client, each further client picks any server at random, so a server can serve several clients.
3. If servers are left over because there are more servers than clients, each of them gets a client picked at random, so a client can have several servers.

Pairing is random and set by the global simulation parameter `RandomSeed` (default `18760`): the same configuration with the same seed gives the same pairs. Each pair has its own connections ([Connections](#connections)).

### Worked example: 16 hosts

```text
Ratios 0.5 and 0.5 (the application on its own, as added), 16 hosts
  clients     floor(0.5 x 16) = 8
  servers     floor(0.5 x 16) = 8                    8 + 8 = 16 hosts, no top-up
  pairing     each client takes a different server: 8 pairs

Ratios 0.75 and 0.25, 16 hosts
  clients     floor(0.75 x 16) = 12
  servers     floor(0.25 x 16) = 4                   12 + 4 = 16 hosts, no top-up
  pairing     4 clients each take a different server: 4 pairs
              each of the other 8 clients picks a server at random:
              8 more pairs, 12 in all, and each server has 3 clients on average

Ratios 0.9 and 0.1, 16 hosts
  clients     floor(0.9 x 16) = floor(14.4) = 14
  servers     floor(0.1 x 16) = floor(1.6)  = 1      14 + 1 = 15 hosts
  top-up      clients hold 14 / 16 = 0.875, below 0.9: clients = 15
              (servers, at 1 / 16 = 0.0625, are below 0.1 too, but the
              client comes first and takes the last host)
                                                     15 + 1 = 16 hosts
  pairing     all 15 clients pair with the one server: 15 pairs
```

## Connections

The client's `NumConnections` (default `8`, from 1 to 16) sets the number of connections each pair has. Each of the N connections has its own client instance on the client's host and its own server instance, listening on its own UDP port, on the server's host. The connections are independent: each sends its own packets, one every `Interval`, up to its own `MaxPackets`, and has its own rows in the records. A client paired with several servers has `NumConnections` connections to each.

```text
packets per connection   = MaxPackets, or fewer if the recording window ends first;
                           with MaxPackets 0, every send before the end of the recording window
packets per pair         = NumConnections x packets per connection
```

## Run timeline

Six global simulation parameters set the run's timeline. They are not attributes of this model: they sit in the configuration's `SimulationParameters` and are changed with `PATCH /api/v1/configurations/{config_id}/parameters` ([Change the global simulation parameters](./configuration.md#change-the-global-simulation-parameters)). Times are in seconds of simulation time.

```text
servers start         at StartTime
client start window   from StartTime + ClientStartOffset, lasting ClientStartInterval
recording window      from the end of the client start window + WarmUp, lasting RunTime
stop time             the end of the recording window + CoolDown
```

The servers start listening at `StartTime`. Each pair draws one start time at random, uniformly, in the client start window, and all of the pair's connections start at that time. With an `Interval` of at least 1, a connection sends packets until it has sent `MaxPackets` or the recording window ends ([How a run ends](#how-a-run-ends)).

### Worked example: the default timeline

The defaults are `StartTime` 0.001, `ClientStartOffset` 0.001, `ClientStartInterval` 0.001, `WarmUp` 0.002, `RunTime` 0.5, and `CoolDown` 0.001.

```text
servers start         0.001 s
client start window   0.001 + 0.001 = 0.002 s   to   0.002 + 0.001 = 0.003 s
recording window      0.003 + 0.002 = 0.005 s   to   0.005 + 0.5   = 0.505 s
stop time             0.505 + 0.001 = 0.506 s
```

Each pair's connections start together at the pair's own random time between 0.002 s and 0.003 s. No packet is sent after 0.505 s, and the connections close at 0.506 s.

## Packets and echoes

On each connection, the client sends packets at a fixed interval:

1. **Send.** When the connection starts, the client sends its first packet at once: a UDP packet carrying `PacketSize` bytes of payload. It sends the next packet `Interval` milliseconds later, and so on, whether or not the echoes of earlier packets have arrived.
2. **Echo.** The server sends each packet it receives back to the client that sent it, at once, with no processing time. The echo carries the same payload.
3. **Receipt.** When the echo reaches the client, the client records the packet's round-trip time ([Round-trip time](#round-trip-time)).

The client stops after `MaxPackets` packets. With `MaxPackets` at `0` there is no limit: with an `Interval` of at least 1, the client sends until the end of the recording window. Either way, no packet is sent after the end of the recording window ([How a run ends](#how-a-run-ends)).

```text
send times on a connection        t0, t0 + Interval, t0 + 2 x Interval, ...   (t0 = the pair's start time)
packets per second, per connection = 1,000 / Interval, with Interval in milliseconds
packets per connection            = MaxPackets, or fewer if the recording window ends first;
                                    with MaxPackets 0, every send before the end of the recording window
```

`Interval` is a whole number of milliseconds; a fraction is rounded down. An `Interval` below 1 rounds down to 0: each connection sends its packets at one instant, and with `MaxPackets` at `0` it never stops, so simulation time stops advancing and the run does not finish. `PacketSize` is the UDP payload only: the packet sizes and byte counts in the records do not include UDP, IP, or Ethernet headers.

### Round-trip time

A packet's round-trip time runs from the moment the client sends the packet to the arrival of its echo at the client. It includes the transfers in both directions through the topology; the server adds no time. A packet whose echo does not reach the client has no round-trip time and no `perf` row.

## How a run ends

At the end of the recording window, the clients stop sending: a packet scheduled for later is not sent. The servers keep echoing the packets that reach them, and the clients keep recording the echoes that arrive, until the stop time. The connections close at the stop time, when the simulation ends. The one exception is an `Interval` below 1 with `MaxPackets` at `0`: simulation time never reaches the end of the recording window, and the run does not end ([Packets and echoes](#packets-and-echoes)).

## Worked example: packets with the defaults

The defaults are `NumConnections` 8, `MaxPackets` 100, `PacketSize` 100, and `Interval` 1000, with the default timeline ([Worked example: the default timeline](#worked-example-the-default-timeline)).

```text
16 hosts, the application on its own, every attribute at its default
  pairs         8 clients and 8 servers: 8 pairs (Worked example: 16 hosts)
  connections   8 pairs x NumConnections 8 = 64 connections
  start         each pair at its own time t0, from 0.002 s to 0.003 s
  sends         the first at t0; the next at t0 + 1 s, from 1.002 s on,
                after the end of the recording window at 0.505 s: not sent
  packets       1 per connection, 64 x 1 = 64 in all
  perf          64 rows, one per echo, when every echo arrives; all before the
                recording window opens at 0.005 s when each round trip takes under 2 ms
  beacon        tx_client 64, rx_bytes_writer 64 x 100 = 6,400 bytes
                when every packet reaches its server
```

With the defaults, `Interval` (1 s) is longer than the recording window (0.5 s), so each connection sends one packet and never reaches `MaxPackets`. With a 5 ms `Interval`, each connection reaches `MaxPackets`:

```text
Interval 5 ms, every other attribute at its default
  sends         at t0 + 0.005 x k, for k = 0, 1, 2, ...
  before 0.505  k up to floor((0.505 - t0) / 0.005) = 100 for any t0 from 0.002 s
                to 0.003 s: k = 0 to 100, 101 sends
  MaxPackets    100 caps it: k = 0 to 99, the last at t0 + 0.495 s, 0.497 s to 0.498 s
  packets       100 per connection, 64 x 100 = 6,400 in all
  rate          1,000 / 5 = 200 packets per second on each connection
  beacon        tx_client 6,400, rx_bytes_writer 6,400 x 100 = 640,000 bytes
                when every packet reaches its server
```

## Records

### Records a simulation writes

With the defaults, the Scala UDP Echo Application writes these records. Each file is named after the record, in the form `{simulation}-{record}-{shard-index}.csv`, as [Simulation output files](../../simulation-output-files.md#file-naming-convention) describes. When a simulation runs as several simulator processes, each process writes its own shard, covering the instances that process ran.

| Record | One row for | When |
| --- | --- | --- |
| `perf` | Each echo a client receives, at any time in the run | As each echo arrives |
| `beacon` | Each report interval | Every `BeaconReportInterval`; the application adds to six of its columns |

`BeaconReportInterval` is a global simulation parameter, not an attribute of this model: a `double` in seconds (default `0.001`) in the configuration's `SimulationParameters`.

### perf

**`perf`** has one row for each echo a client receives, written by the client when the echo arrives. The server writes no rows. The rows are not limited to the recording window: they run from the first echo to the stop time, and with the default timeline the first echoes can arrive before the window opens. To look at the recording window only, keep the rows whose `sim_time_sec` lies in it (0.005 s to 0.505 s with the default timeline). The columns are:

| Column | Holds |
| --- | --- |
| `job_id` | The simulation job's identifier |
| `time_utc` | Wall-clock time the row was written |
| `sim_time_sec` | Simulation time the echo reached the client, in seconds |
| `metric_name` | `UdpEchoClient` |
| `perf_metric_usec` | The packet's round-trip time, in microseconds ([Round-trip time](#round-trip-time)) |
| `metric_path` | `NAN` |
| `metric_aggregation_id` | `NAN` |
| `node_id` | The node id of the client's host in the simulation |
| `transaction_number` | `NAN` |
| `start_time_sec` | Simulation time the client sent the packet, in seconds |
| `transfer_size_b` | The packet's payload, `PacketSize`, in bytes |
| `application_name` | The name of the connection's client instance; each connection has its own |

### Beacon

The **`beacon`** record writes running totals every `BeaconReportInterval`. The application adds to six of its columns, each counted from the start of the run:

- `tx_client`: packets the clients have sent.
- `rx_client`: echoes the clients have received.
- `tx_server`: echoes the servers have sent.
- `rx_server`: packets the servers have received.
- `rx_bytes_reader`: payload bytes of the echoes the clients have received.
- `rx_bytes_writer`: payload bytes of the packets the servers have received.

The application counts packets, not bytes, in `tx_client`, `rx_client`, `tx_server`, and `rx_server`. The application reports no goodput of its own: when it is the only application in the configuration, the two goodput columns stay 0. When the Scala Traffic Generator runs in the same simulation, its goodput columns also count this application's payload bytes, which share the same running byte counts.

Each shard counts the instances its simulator process ran. [Simulation output files](../../simulation-output-files.md#beacon-beacon) lists the record's columns.

### Getting the records

`GET /api/v1/simulations/{sim_id}/results` lists a simulation's result files, among them every record on this page; its `type` query parameter filters by file type, for example `csv`. `GET /api/v1/simulations/{sim_id}/results/download-url`, with the `fileName` query parameter set to a file's name, returns a link to download that file. The [Simulations API reference](../../api-reference/simulations.md#get-simulation-results) lists their parameters.

`GET /api/v1/simulations/{sim_id}/results/data` with `metric=perf` also summarizes the `perf` files on the platform ([Simulation output files](../../simulation-output-files.md#performance-metrics-perf)). The summary covers every row in the files, at any simulation time, not only the rows in the recording window.

Set `SIM_ID` to the simulation's ID and `FILE_NAME` to a name from the list:

```bash
curl -X GET "https://api.scalacomputing.com/api/v1/simulations/$SIM_ID/results?type=csv" \
  -H "Authorization: Bearer $SCALA_API_TOKEN"

curl -X GET "https://api.scalacomputing.com/api/v1/simulations/$SIM_ID/results/download-url?fileName=$FILE_NAME" \
  -H "Authorization: Bearer $SCALA_API_TOKEN"
```
