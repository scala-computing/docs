---
title: "Configuration"
description: "This page lists the Scala NIC PCIe attributes a simulation configuration can set, with their types and defaults, and shows how to set them."
---

This page lists the Scala NIC PCIe attributes a simulation configuration can set, with their types and defaults, and shows how to set them.

The tables list the attributes the components API offers for the Scala NIC PCIe, grouped by the component that holds them: the NIC itself, its network interface, and the two ends of its PCIe link. The page ends with the configuration rules that stop a simulation. [Buffers and PFC](./buffers-and-pfc.md) and [PCIe link](./pcie.md) explain the behavior behind them.

## How to read the tables

**Default** is the value an attribute carries in a NIC the platform adds to a configuration, for example with `POST /api/v1/configurations/{config_id}/components`. Such a NIC carries every attribute in these tables at its Default until you change it.

If you supply a NIC's `typedParameters` yourself instead, for example in the `components` of `POST /api/v1/configurations`, include every attribute of each sub-component you send, such as `UplinkNetworkInterface` or a `TransactionLayer`: an attribute left out of it runs the model's built-in value, which can differ from the Default shown here. Attributes at the NIC's top level, and sub-components you leave out entirely, take their Defaults.

**Type** is the value of the attribute's `type` field in the API, which a patch must repeat. Values of type `queuesize`, `datarate`, and `timeval` carry a `unit`: sizes are in `B`, `KB`, `KiB`, `MB`, or `MiB`, where `KB` is 1,000 bytes, `KiB` 1,024 bytes, `MB` 1,000,000 bytes, and `MiB` 1,048,576 bytes; data rates are in `Gbps` or `Mbps`; times are in `ps`, `ns`, `us` (µs), `ms`, or `s`. A `queuesize` value can be at most 4,294,967,295 bytes. A `double` is a decimal number, a `uint` a whole number of 0 or more, and a `bool` `true` or `false`.

## NIC

These attributes sit at the top level of the NIC component's `typedParameters`. [Buffers and PFC](./buffers-and-pfc.md) explains how they work together.

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `RXBufferSize` | `queuesize` | `16MB` | Size of the receive buffer, which holds frames received from the network until the PCIe link accepts their writes to the host. Each frame is charged with its Ethernet header and frame check sequence, and a frame that does not fit is dropped ([Receive buffer](./buffers-and-pfc.md#receive-buffer)). |
| `TXBufferSize` | `queuesize` | `16MB` | Size of the transmit buffer, which holds packets fetched from the host until the port has sent them. The host flow control thresholds are fractions of it ([Transmit buffer and host flow control](./buffers-and-pfc.md#transmit-buffer-and-host-flow-control)). |
| `PfcStaticEnable` | `bool` | `true` | When `true`, the NIC sends PFC pause and resume frames as its receive buffer crosses `PfcStaticXoffThreshold` and `PfcXonResumeThreshold`, and holds its port for the pause frames it receives from the rack switch. When `false`, it does neither ([PFC](./buffers-and-pfc.md#pfc)). |
| `PfcStaticXoffThreshold` | `queuesize` | `14.4MB` | Receive-buffer occupancy at which the NIC sends a PFC pause frame: when the occupancy, with an arriving frame added, reaches it while no pause is outstanding. The rest of the buffer above it, `RXBufferSize` minus this value, is headroom for what arrives after the pause ([Sizing the headroom](./buffers-and-pfc.md#sizing-the-headroom)). Set more than one frame above `RXBufferSize`, the occupancy with an arriving frame added never reaches it: the buffer drops frames and the NIC never pauses the switch. |
| `PfcXonResumeThreshold` | `queuesize` | `24KB` | Receive-buffer occupancy at or below which the NIC sends a PFC resume (XON) frame: when a frame arrives while a pause is outstanding and the occupancy, with that frame added, is at or below it. It is an absolute level, not an offset from `PfcStaticXoffThreshold`. Set it below `PfcStaticXoffThreshold`: with Xon at or above Xoff, the NIC resumes the switch almost as soon as it pauses it ([Resuming](./buffers-and-pfc.md#resuming)). |
| `QuantaValue` | `uint` | `65535` | Pause quanta the NIC requests in each pause frame it sends; the pause time field of a PFC frame holds at most 65535. One quantum is 512 bit times, so 65535 quanta request 83.9 µs at 400 Gbps, to which the receiver adds the link's propagation delay. The NIC's own pause time, for frames it receives, comes from the quanta in the received frame. |
| `HighBufferUtilizationThreshold` | `double` | `0.8` | Fraction of `TXBufferSize` at which the NIC stops sending PCIe read requests to the host: when the transmit buffer's occupancy, with the next packet from the host added, reaches it. Above `LowBufferUtilizationThreshold` and at most 1.0 ([Host flow control](./buffers-and-pfc.md#host-flow-control)). |
| `LowBufferUtilizationThreshold` | `double` | `0.2` | Fraction of `TXBufferSize` at or below which the NIC, once it has stopped reading from the host, starts again. From 0.0 up to, but not including, `HighBufferUtilizationThreshold`. |

## Network interface

The `NetworkInterface` component holds two sub-components: `UplinkNetworkInterface`, the NIC's Ethernet port to its rack switch, and `TransmissionMedium`, the link.

### UplinkNetworkInterface

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `DataRate` | `datarate` | `400Gbps` | Rate of the NIC's port. The link to the rack switch runs at the lower of this rate and the `DataRate` of the rack switch's `DownlinkNetworkInterface` ([Scala Switch configuration](../scala-switch/configuration.md#downlinknetworkinterface)). That lower rate is the NIC's line rate, and every other mention of `DataRate` on these pages means line rate. Every frame the NIC sends is serialized at line rate, and line rate is also the base of the pause time the NIC applies when it receives a pause frame. |

### TransmissionMedium

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `Delay` | `timeval` | `125ns` | Propagation delay of the link between the NIC and its rack switch: a frame arrives this long after its serialization ends. The link takes its delay from the NIC; the rack switch's own `Delay` does not apply to it. This delay is also added to the pause time the NIC applies when it receives a pause frame ([Receiving a pause](./buffers-and-pfc.md#receiving-a-pause)). |

## PCIe link

The PCIe link between the NIC and its host is held by two components at the top level of the NIC's `typedParameters`: `NICSide`, the NIC's end of the link, and `HostSide`, the host's end. [PCIe link](./pcie.md) explains how a transfer uses them, with a worked example of the rates.

Each end holds a container named `PCIeGen3.0`. The name does not set the PCIe generation: each end's `LaneBps` does, and the default 31.52 Gbps per lane is the PCIe 5.0 rate.

Each end's payload buffers, and its header buffers, must hold the largest packet that crosses the link and its transfer headers: at least 1,500 bytes and 60 bytes for 1,500-byte packets ([Transaction-layer buffers and credits](./pcie.md#transaction-layer-buffers-and-credits)).

### NIC side

On the NIC's end of the link, each attribute's path in the NIC's `typedParameters` is:

- `RXHeaderBufferSize`, `TXHeaderBufferSize`, `RXDataBufferSize`, `TXDataBufferSize`: `NICSide` → `PCIeGen3.0` → `NicDeviceLayer` → `NicPCIeInterface` → `TransactionLayer`
- `LaneBps`, `LaneCount`: `NICSide` → `PCIeGen3.0` → `NicDeviceLayer` → `NicPCIeInterface` → `PhysicalLayer`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `RXHeaderBufferSize` | `queuesize` | `2KB` | Size of the transaction-layer buffers for the headers of transfers the NIC receives from the host, one buffer for each kind of transfer. Each transfer's header takes 20 bytes. |
| `TXHeaderBufferSize` | `queuesize` | `2KB` | Size of the transaction-layer buffers for the headers of transfers the NIC sends to the host, one buffer for each kind of transfer. Each transfer's header takes 20 bytes. |
| `RXDataBufferSize` | `queuesize` | `32KB` | Size of transaction-layer buffers for transfer payload on the NIC's end of the link. `RXDataBufferSize` and `TXDataBufferSize` together size the payload buffers in both directions. |
| `TXDataBufferSize` | `queuesize` | `32KB` | Size of transaction-layer buffers for transfer payload on the NIC's end of the link. `RXDataBufferSize` and `TXDataBufferSize` together size the payload buffers in both directions. |
| `LaneBps` | `datarate` | `31.52Gbps` | Rate of one PCIe lane in the NIC-to-host direction, which carries the writes of received packets and the read requests. Any rate can be set, so the link can represent any PCIe generation. |
| `LaneCount` | `uint` | `16` | Number of PCIe lanes, `1` to `16`. The NIC-to-host direction runs at `LaneCount` × `LaneBps`. |

### Host side

On the host's end of the link:

- `RXHeaderBufferSize`, `TXHeaderBufferSize`, `RXDataBufferSize`, `TXDataBufferSize`: `HostSide` → `PCIeGen3.0` → `HostSideDeviceLayer` → `HostPCIeInterface` → `TransactionLayer`
- `LaneBps`, `LaneCount`: `HostSide` → `PCIeGen3.0` → `HostSideDeviceLayer` → `HostPCIeInterface` → `PhysicalLayer`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `RXHeaderBufferSize` | `queuesize` | `2KB` | Size of the transaction-layer buffers for the headers of transfers the host receives from the NIC, one buffer for each kind of transfer. Each transfer's header takes 20 bytes. |
| `TXHeaderBufferSize` | `queuesize` | `2KB` | Size of the transaction-layer buffers for the headers of transfers the host sends to the NIC, one buffer for each kind of transfer. Each transfer's header takes 20 bytes. |
| `RXDataBufferSize` | `queuesize` | `32KB` | Size of transaction-layer buffers for transfer payload on the host's end of the link. `RXDataBufferSize` and `TXDataBufferSize` together size the payload buffers in both directions. |
| `TXDataBufferSize` | `queuesize` | `32KB` | Size of transaction-layer buffers for transfer payload on the host's end of the link. `RXDataBufferSize` and `TXDataBufferSize` together size the payload buffers in both directions. |
| `LaneBps` | `datarate` | `31.52Gbps` | Rate of one PCIe lane in the host-to-NIC direction, which carries the notices of new packets and the completions with the packets the NIC sends. Any rate can be set, so the link can represent any PCIe generation. |
| `LaneCount` | `uint` | `16` | Number of PCIe lanes, `1` to `16`. The host-to-NIC direction runs at `LaneCount` × `LaneBps`. |

## Setting attributes through the platform

Attributes are set per configuration, through the platform API. The reference pages for the two APIs involved are [Components](../../api-reference/components.md) and [Configurations](../../api-reference/configurations.md). Get an API token first ([Authentication](../../authentication.md)) and export it as `SCALA_API_TOKEN`.

### Read the NIC's parameters

`GET /api/v1/components` lists the component types the platform offers; the Scala NIC PCIe entry, `ScalaNicPcie`, gives its `id` and its `versions`. `GET /api/v1/components/{component_id}`, with the `version` query parameter set to the model version these pages describe, returns the NIC's `typedParameters`. Each attribute in the tables above appears there as an object with its `value`, its `type`, a `unit` for dimensional types, and, where the model sets them, its `default`, `description`, `min`, and `max`. A sub-component, such as `NetworkInterface` or `NICSide`, is a nested object named after it. A sub-component with no attribute you can set appears as an empty object.

For example:

```bash
curl -X GET "https://api.scalacomputing.com/api/v1/components" \
  -H "Authorization: Bearer $SCALA_API_TOKEN"

# Set COMPONENT_ID to the id of the Scala NIC PCIe entry in that response.
export COMPONENT_ID="model_..."

curl -X GET "https://api.scalacomputing.com/api/v1/components/$COMPONENT_ID?version=3.5.0" \
  -H "Authorization: Bearer $SCALA_API_TOKEN"
```

### Add the NIC to a server

A Scala NIC PCIe belongs to a server component: every instance of that server carries one NIC with the same `typedParameters`. Placing it takes two calls:

1. `POST /api/v1/configurations/{config_id}/components`, with the query parameters `modelId=ScalaNicPcie`, `type=nic`, a `name` for the NIC component, and `version`, adds the NIC to the configuration with every attribute at its Default.
2. `PATCH /api/v1/configurations/{config_id}/configurations/{component_name}`, where `component_name` is the server component, adds the NIC to that server. The body names the NIC component, with `type` `nic` and `count` 1.

Set `CONFIG_ID` to the configuration's ID and `SERVER_NAME` to the `name` of the server component, which must already be in the configuration; `GET /api/v1/configurations/{config_id}/components` lists the configuration's components and their names. `modelId` takes the model name, `ScalaNicPcie`, or its `id` from `GET /api/v1/components`.

```bash
curl -X POST "https://api.scalacomputing.com/api/v1/configurations/$CONFIG_ID/components?modelId=ScalaNicPcie&type=nic&name=Nic&version=3.5.0" \
  -H "Authorization: Bearer $SCALA_API_TOKEN"

curl -X PATCH "https://api.scalacomputing.com/api/v1/configurations/$CONFIG_ID/configurations/$SERVER_NAME" \
  -H "Authorization: Bearer $SCALA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "name": "Nic", "type": "nic", "count": 1 }'
```

Servers that need different NIC settings need different NIC components, each added to its own server component. The [Scala Traffic Generator](../scala-traffic-generator/configuration.md) and the Scala UDP Echo application run over the NIC.

### Change values in a configuration

`PATCH /api/v1/configurations/{config_id}/components/{component_name}/parameters` merges a patch into the `typedParameters` of the component named `component_name` in the configuration; `GET /api/v1/configurations/{config_id}/components` lists the configuration's components and their names. Set `CONFIG_ID` to the configuration's ID and `NIC_NAME` to the `name` of the NIC component you are changing. A patch changes only the component it names, and so every server that carries that NIC component.

The patch repeats the nesting of the component's `typedParameters`, down to each attribute you change, as nested objects, one per name in the attribute's path:

- Only keys the component already has can be updated. An unknown key returns 400.
- Each attribute's `type` must match the stored type, or the request returns 400. The request also returns 400 for an empty patch, or when a nested object is sent where an attribute is expected, or the reverse.
- The `value` and the `unit` you send replace the stored ones, so send the `unit` with every dimensional value.
- A 200 response returns the component's full, updated `typedParameters`.

This example lowers the PFC Xoff level to 12 MB and runs the NIC-to-host direction of the PCIe link on 8 lanes:

```bash
curl -X PATCH "https://api.scalacomputing.com/api/v1/configurations/$CONFIG_ID/components/$NIC_NAME/parameters" \
  -H "Authorization: Bearer $SCALA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "PfcStaticXoffThreshold": { "value": 12, "unit": "MB", "type": "queuesize" },
    "NICSide": {
      "PCIeGen3.0": {
        "NicDeviceLayer": {
          "NicPCIeInterface": {
            "PhysicalLayer": {
              "LaneCount": { "value": 8, "type": "uint" }
            }
          }
        }
      }
    }
  }'
```

A NIC the platform added carries every attribute at its Default, so a patch only needs the attributes you change. For a NIC whose `typedParameters` you supplied yourself, see [How to read the tables](#how-to-read-the-tables).

### Change the global simulation parameters

`NDStatsReportInterval`, `EnableNetDeviceStatLogging`, `EnablePFCECNStatsLogging`, `EnableNetworkBufferStatsReporting`, and `NetworkBufferStatsReportingInterval` are global simulation parameters, not attributes of this model ([Records the NIC writes](./buffers-and-pfc.md#records-the-nic-writes)). They sit in the configuration's `SimulationParameters`, and `PATCH /api/v1/configurations/{config_id}/parameters` changes them ([Update global parameters](../../api-reference/configurations.md#update-global-parameters)). The patch names the section, then the parameter. This example turns the `net-buff-stats` record on:

```bash
curl -X PATCH "https://api.scalacomputing.com/api/v1/configurations/$CONFIG_ID/parameters" \
  -H "Authorization: Bearer $SCALA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "SimulationParameters": {
      "EnableNetworkBufferStatsReporting": { "value": true, "type": "bool" }
    }
  }'
```

## Configuration rules that stop a simulation

A configuration write returns 400 when a value breaks the rules in [Change values in a configuration](#change-values-in-a-configuration), when a dimensional value has a unit its type does not accept or is negative, when a `uint` is negative or fractional, when `LaneCount` is outside `1` to `16`, or when a `bool` is neither `true` nor `false`.

The platform's validation marks a configuration `invalid`, and a simulation does not start from it, when any of the following holds. `POST /api/v1/configurations/{config_id}/validate` returns the configuration's validation errors ([Validate configuration](../../api-reference/configurations.md#validate-configuration)).

- A host with a Scala NIC PCIe runs the [Scala RDMA application](../scala-rdma-application/index.md) or the [Chakra workload](../chakra-workload/index.md). Both need an RDMA NIC.
- A switch in the topology has `UETPolicyEnabled` set to `true`. That policy assigns traffic classes from codepoints that only the [Scala UET NIC](../scala-uet-nic/index.md) and the [Scala MRC NIC](../scala-mrc-nic/index.md) send ([Buffer under the UET policy](../scala-switch/shared-buffer.md#buffer-under-the-uet-policy)).

The NIC checks these rules when the simulation starts, and stops the run when one is broken:

- `LowBufferUtilizationThreshold` is at or above `HighBufferUtilizationThreshold`.
- `LowBufferUtilizationThreshold` is at or above 1.0.
- `HighBufferUtilizationThreshold` is above 1.0.
