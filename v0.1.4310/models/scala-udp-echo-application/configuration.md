---
title: "Configuration"
description: "This page lists the Scala UDP Echo Application attributes that change a run, with their types and defaults, and shows how to set the application up."
---

This page lists the Scala UDP Echo Application attributes that change a run, with their types and defaults, and shows how to set the application up.

The Scala UDP Echo Application is an application in a simulation configuration. Its `typedParameters` hold two components: `client` and `server`. Its distribution ratios are set apart from `typedParameters`. The page ends with the rules that stop a simulation. [Traffic generation](./traffic-generation.md) explains the behavior behind the attributes.

## How to read the tables

**Default** is the value an attribute carries in a UDP Echo application the platform adds to a configuration with `POST /api/v1/configurations/{config_id}/applications` ([Add the application](#add-the-application)). Such an application carries every attribute in these tables at its Default until you change it. If you supply the application's `typedParameters` yourself instead, for example in the `applications` of `POST /api/v1/configurations`, an attribute you leave out takes its Default.

**Type** is the value of the attribute's `type` field in the API, which a patch must repeat. Values of type `uint` are whole numbers, 0 or more; the sizes are in bytes. Values of type `milliseconds` are whole numbers of milliseconds of simulation time, sent with no `unit`; a fraction is rounded down. Values of type `double`, which the timeline parameters and `BeaconReportInterval` use, are numbers.

## Distribution ratios

The distribution ratios set the share of the hosts that run each component ([Host counts](./traffic-generation.md#host-counts)). They are not in the application's `typedParameters`: each is an entry of the configuration's application distribution, named by its `distributionId`, and is changed with `PATCH /api/v1/configurations/{config_id}/distribution` ([Change the distribution ratios](#change-the-distribution-ratios)).

| `distributionId` | Default | Description |
| --- | --- | --- |
| `prUdpEchoClient` | An even share: `0.5` for the application on its own | Share of the hosts that run a client: more than 0.0 and less than 1.0, since every ratio must be above 0 and the ratios must add up to 1. |
| `prUdpEchoServer` | An even share: `0.5` for the application on its own | Share of the hosts that run a server: more than 0.0 and less than 1.0, since every ratio must be above 0 and the ratios must add up to 1. |

When you add an application, the platform splits 1.0 evenly over every client and server entry of every application in the configuration. A configuration body you build yourself, for example for `POST /api/v1/configurations`, needs a distribution entry for each component in `topology.appDistribution.randomApplicationDistribution`: a component without one gets a ratio of 0, which makes the configuration invalid. The ratios of all the applications in a configuration must add up to 1, and none can be 0.

## Client

These attributes sit in the `client` object of the application's `typedParameters`, whose `name` is `udpEchoClient`. The tables group them by what they control.

### Connections

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `NumConnections` | `uint` | `8` | Number of connections between the client and each server it is paired with, from 1 to 16. Each connection has its own client instance and its own server instance, on its own port, and sends its own packets, one every `Interval` ([Connections](./traffic-generation.md#connections)). |

### Packets

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `MaxPackets` | `uint` | `100` | Number of packets each connection sends, from 0 to 200. At `0` there is no limit, and, with an `Interval` of at least 1, the connection sends until the end of the recording window. A connection also stops sending at the end of the recording window, so with the default `Interval` and timeline each connection sends one packet ([Worked example: packets with the defaults](./traffic-generation.md#worked-example-packets-with-the-defaults)). |
| `PacketSize` | `uint` | `100` | UDP payload of each packet, in bytes, from 0 to 200. The echo carries the same payload. Headers are not counted ([Packets and echoes](./traffic-generation.md#packets-and-echoes)). |
| `Interval` | `milliseconds` | `1000` | Time from one packet to the next on a connection, in whole milliseconds; a fraction is rounded down. The first packet leaves as soon as the connection starts, and with an `Interval` of at least 1 each connection sends 1,000 / `Interval` packets per second ([Packets and echoes](./traffic-generation.md#packets-and-echoes)). An `Interval` below 1 rounds down to 0: each connection sends its packets at one instant, and with `MaxPackets` at `0` it never stops, so simulation time stops advancing and the run does not finish. |

## Server

The `server` object of the application's `typedParameters`, whose `name` is `udpEchoServer`, is the server. A server listens on its own port for each connection of each client paired with it, and sends each packet it receives back to the client that sent it, at once. The client's attributes set the connections and the packets ([Client](#client)).

## Setting up a UDP Echo simulation through the platform

A UDP Echo simulation needs a configuration whose topology gives every host a Scala NIC PCIe, and that has the Scala UDP Echo Application. The reference pages for the APIs involved are [Components](../../api-reference/components.md) and [Configurations](../../api-reference/configurations.md). Get an API token first ([Authentication](../../authentication.md#using-your-token)) and export it as `SCALA_API_TOKEN`.

### Read the application's parameters

`GET /api/v1/components?category=application` lists the application models the platform offers; the `ScalaUdpEchoApplication` entry gives the UDP Echo Application's `id` and its `versions`. `GET /api/v1/components/{component_id}`, with the `version` query parameter set to the model version these pages describe, returns the application's `typedParameters`: `client` and `server` objects that each hold the component's `name` and its own `typedParameters`. Each attribute in the tables above appears there as an object with its `value`, its `type`, and, where the model sets them, its `default`, `description`, `min` and `max` (each an object with a `value`), and allowed values in `enum`.

```bash
curl -X GET "https://api.scalacomputing.com/api/v1/components?category=application" \
  -H "Authorization: Bearer $SCALA_API_TOKEN"

# Set COMPONENT_ID to the id of the ScalaUdpEchoApplication entry in that response.
export COMPONENT_ID="model_..."

curl -X GET "https://api.scalacomputing.com/api/v1/components/$COMPONENT_ID?version=3.5.0" \
  -H "Authorization: Bearer $SCALA_API_TOKEN"
```

### Add the application

`POST /api/v1/configurations/{config_id}/applications` adds the UDP Echo Application to a configuration, with every attribute at its Default ([Add application to configuration](../../api-reference/configurations.md#add-application-to-configuration)). The query parameters are `modelId`, the application's component `id`; `name`, a name for the application that is unique in the configuration, 1 to 64 characters; and `version`. Set `CONFIG_ID` to the configuration's ID.

```bash
curl -X POST "https://api.scalacomputing.com/api/v1/configurations/$CONFIG_ID/applications?modelId=$COMPONENT_ID&name=udp-echo&version=3.5.0" \
  -H "Authorization: Bearer $SCALA_API_TOKEN"
```

The platform also adds the application's two distribution entries, `prUdpEchoClient` and `prUdpEchoServer`, and splits 1.0 evenly over every entry in the configuration: `0.5` each when the UDP Echo Application is the only application. The Scala UDP Echo Application cannot share a simulation with the [Scala RDMA application](../scala-rdma-application/index.md) or the [Chakra workload](../chakra-workload/index.md).

### Change the distribution ratios

`PATCH /api/v1/configurations/{config_id}/distribution` sets one distribution ratio ([Update distribution entry value](../../api-reference/configurations.md#update-distribution-entry-value)). Its body has three fields, all required:

- `parentApplication`: the application's `name`.
- `distributionId`: `prUdpEchoClient` or `prUdpEchoServer`.
- `value`: the ratio, from 0.0 to 1.0. A value outside that range returns 400.

The request returns 404 when the configuration has no entry for that `parentApplication` and `distributionId`, and a 200 response returns the configuration's application distribution. A write does not need the ratios to add up to 1, but the configuration is `invalid` until they do, so change both entries. This example gives three quarters of the hosts to clients and one quarter to servers, which at 16 hosts gives 12 clients and 4 servers ([Worked example: 16 hosts](./traffic-generation.md#worked-example-16-hosts)):

```bash
curl -X PATCH "https://api.scalacomputing.com/api/v1/configurations/$CONFIG_ID/distribution" \
  -H "Authorization: Bearer $SCALA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "parentApplication": "udp-echo", "distributionId": "prUdpEchoClient", "value": 0.75 }'

curl -X PATCH "https://api.scalacomputing.com/api/v1/configurations/$CONFIG_ID/distribution" \
  -H "Authorization: Bearer $SCALA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "parentApplication": "udp-echo", "distributionId": "prUdpEchoServer", "value": 0.25 }'
```

### Change values in a configuration

`PATCH /api/v1/configurations/{config_id}/applications/{app_name}/parameters` merges a patch into the `typedParameters` of the application named `app_name` ([Update application parameters](../../api-reference/configurations.md#update-application-parameters)); `GET /api/v1/configurations/{config_id}/applications?withDetails=true` lists the configuration's applications with their parameters. Set `APP_NAME` to the application's `name`.

The patch repeats the nesting of the application's `typedParameters`, down to each attribute you change:

- A client attribute sits in the `client` object, which carries the component's `name`, `udpEchoClient`, beside its `typedParameters`. Without `name`, the request returns 400.
- Only keys the application already has can be updated. An unknown key returns 400; the distribution ratios are not keys of `typedParameters` ([Change the distribution ratios](#change-the-distribution-ratios)).
- Each attribute's `type` must match the stored type, or the request returns 400. The request also returns 400 for an empty patch, or when a nested object is sent where an attribute is expected, or the reverse.
- A value outside the attribute's range (`min`, `max`), a `uint` value that is negative or fractional, or a `milliseconds` value sent with a `unit` returns 400.
- A 200 response returns the application's full, updated `typedParameters`.

With the default timeline, a 5 ms `Interval` has each connection send all 100 of its packets, the default `MaxPackets`, before the recording window ends ([Worked example: packets with the defaults](./traffic-generation.md#worked-example-packets-with-the-defaults)). This example sets that `Interval` and a 200-byte payload:

```bash
curl -X PATCH "https://api.scalacomputing.com/api/v1/configurations/$CONFIG_ID/applications/$APP_NAME/parameters" \
  -H "Authorization: Bearer $SCALA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "client": {
      "name": "udpEchoClient",
      "typedParameters": {
        "Interval": { "value": 5, "type": "milliseconds" },
        "PacketSize": { "value": 200, "type": "uint" }
      }
    }
  }'
```

### Change the global simulation parameters

The run's timeline (`StartTime`, `ClientStartOffset`, `ClientStartInterval`, `WarmUp`, `RunTime`, and `CoolDown`), `RandomSeed`, and `BeaconReportInterval` are global simulation parameters, not attributes of this model ([Run timeline](./traffic-generation.md#run-timeline)). They sit in the configuration's `SimulationParameters`, and `PATCH /api/v1/configurations/{config_id}/parameters` changes them ([Update global parameters](../../api-reference/configurations.md#update-global-parameters)). The patch names the section, then the parameter. This example lengthens the recording window to 1 second:

```bash
curl -X PATCH "https://api.scalacomputing.com/api/v1/configurations/$CONFIG_ID/parameters" \
  -H "Authorization: Bearer $SCALA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "SimulationParameters": {
      "RunTime": { "value": 1.0, "type": "double" }
    }
  }'
```

## Configuration rules that stop a simulation

A simulation can start only from a configuration whose `status` is `validated`; `POST /api/v1/simulations` returns 422 for any other. `POST /api/v1/configurations/{config_id}/validate` returns the configuration's validation errors and warnings ([Validate configuration](../../api-reference/configurations.md#validate-configuration)). A configuration with the Scala UDP Echo Application is `invalid` when:

- A host has a Scala RoCE NIC or a Scala UET NIC.
- The distribution ratios of all the applications in the configuration do not add up to 1.
- A distribution ratio is 0.
- The topology has fewer hosts than there are components with a ratio above 0: 2 for the Scala UDP Echo Application on its own.
- The configuration also has the Scala RDMA application or the Chakra workload.

A write that sets a value outside an attribute's range (`min`, `max`) returns 400.
