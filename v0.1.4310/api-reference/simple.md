---
title: "Simple"
description: "Simple collective-operation simulation"
---

Simple collective-operation simulation

{/* AUTO-GENERATED CONTENT BELOW - DO NOT EDIT MANUALLY */}
{/* Generated from OpenAPI spec by generate-api-reference.py */}

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/v1/simple/simulations` | Submit a collective-operation workload for simple network simulation |
| POST | `/api/v1/simple/simulations/preview` | Preview the derived topology for a simple simulation request |
| GET | `/api/v1/simple/compatibility` | Get the operation/algorithm compatibility matrix |

---

## Submit a collective-operation workload for simple network simulation

<span class="api-method api-method-post">POST</span> `/api/v1/simple/simulations`

Validates the workload against operation/algorithm compatibility rules, resolves or synthesizes a topology and traceset, creates a configuration, and launches a simulation. Returns immediately with status `accepted`; poll `GET /api/v1/simulations/{simulationId}` to track progress. Note: the poll response uses a different schema (`SimulationDetails`) — the simulation ID is returned as `id` (not `simulationId`), the workload is not echoed back, and the status transitions from `accepted` to `provisioning` on the next poll. Identical workloads are deduplicated via content-addressed tracesets.

### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | No | Optional human-readable name for the simulation. Auto-generated when omitted. SECURITY: this value is interpolated into command strings and Slurm entrypoints executed on cluster nodes, so it is restricted to letters, digits, '-' and '_' (1–255 characters), and must start with a letter or digit (no whitespace, other punctuation, or non-ASCII characters, and no leading '-' or '_'). |
| `topology` | string | No | Optional topology reference (reserved for K2 orchestration). |
| `topologyConstraints` | TopologyConstraints | No | Hardware constraints for topology derivation. Mutually exclusive with topology. |
| `topologyConstraints.switchRadix` | string | No | Switch port configuration for TH5-class (51200 Gbps switching capacity). Format: PortsxSpeed (e.g. 128x400G). 64x800G: 64 ports at 800 Gbps. 128x400G: 128 ports at 400 Gbps (default). 256x200G: 256 ports at 200 Gbps. |
| `topologyConstraints.subscriptionRatio` | string | No | Target oversubscription ratio (downlink BW : uplink BW) applied at every switch tier. 1:1: equal uplink and downlink bandwidth (default). 2:1, 3:1, and 4:1: more downlink capacity, fewer uplinks. The ratio is applied to both rack switches (RSW) and fabric switches (FSW) in 3-tier topologies. Actual ratios may differ slightly from the target due to integer port rounding. |
| `topologyConstraints.nicNetworkPortSpeed` | integer | No | NIC network port speed in Gbps. Determines the data rate of each host-to-switch connection. When omitted, defaults to the switch link speed from switchRadix (e.g. 400 for 128x400G). The effective link speed between a NIC and its rack switch is min(nicNetworkPortSpeed, switchLinkSpeed) — the lower of the two is used for both topology capacity planning and the generated configuration. PCIe generation is auto-selected to match the effective NIC speed. Allowed values: 50, 100, 200, 400, 800 Gbps. |
| `workload` | SimpleWorkload | No | Sequential workload: all ranks execute the same phases. Mutually exclusive with groups. |
| `workload.ranks` | integer | Yes, within `workload` | Number of participating ranks. Without topologyConstraints, must be one of the reference topology sizes: 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096. Large sizes (8192, 16384, 32768, 65536) are accepted only on a deployment that offers large topologies; elsewhere they are refused with 400. With topologyConstraints, any count the constraint solver can satisfy is accepted; a count above 4096 still needs a deployment that offers large topologies. |
| `workload.phases` | array[SimpleWorkloadPhase] | Yes, within `workload` | Ordered list of collective operation phases (1–16). Operations execute sequentially via ctrlDeps chaining. |
| `groups` | array[SimpleGroupSpec] | No | Parallel groups: ranks partitioned into independent groups executing concurrently. Mutually exclusive with workload. |
| `scaleUp` | SimpleScaleUp | No | Optional scale-up settings, a sibling of topologyConstraints that works with workload and with groups: ranks form scale-up groups of size consecutive ranks, apart from the process groups groupSize sets. A scaleUp inside workload or a groups entry that gives a setting is refused. Coming Soon: described scale-up networks are not available yet. A request that gives a scale-up setting is refused with 400 SCALE_UP_NOT_AVAILABLE until they are enabled. |
| `scaleUp.size` | integer | Yes, within `scaleUp` | Ranks in each scale-up group: at least 2, and a divisor of the rank count (workload.ranks, or the sum of count times groupSize over groups), so every group is whole. |
| `scaleUp.subgroupSize` | integer | No | Ranks in each subgroup of a scale-up group: at least 2, below size and a divisor of size. It adds a second switch tier; without it, a group has one tier and all its ranks are in subgroup 0. |
| `scaleUp.bandwidthGbps` | number | Yes, within `scaleUp` | Scale-up bandwidth of one GPU in Gbps, written as one scale-up link at that rate: a whole number of bits per second, at least 1 and below 2^52 bits per second. |
| `scaleUp.perHopSwitchLatencyNs` | number | Yes, within `scaleUp` | Latency of one pass through a scale-up switch, in ns: a whole number of picoseconds, at least 0 and below 2^52 picoseconds. It plus twice npuCableLatencyNs must be at least 1 ps. |
| `scaleUp.npuCableLatencyNs` | number | Yes, within `scaleUp` | Latency of one scale-up cable, GPU to switch and, with two tiers, switch to switch, in ns: a whole number of picoseconds, at least 0 and below 2^52 picoseconds. |

**Example: 128-rank AllReduce with default topology**

```json
{
  "workload": {
    "ranks": 128,
    "phases": [
      {
        "operationType": "allReduce",
        "dataSize": 1048576
      }
    ]
  }
}
```

**Example: Custom topology with 192 ranks**

```json
{
  "name": "custom-topology-test",
  "topologyConstraints": {
    "switchRadix": "128x400G",
    "subscriptionRatio": "3:1"
  },
  "workload": {
    "ranks": 192,
    "phases": [
      {
        "operationType": "allReduce",
        "algorithm": "ring",
        "dataSize": 1048576
      }
    ]
  }
}
```

**Example: Multiple phases in one submission**

```json
{
  "workload": {
    "ranks": 256,
    "phases": [
      {
        "operationType": "allReduce",
        "dataSize": 1024
      },
      {
        "operationType": "allGather",
        "dataSize": 1048576
      },
      {
        "operationType": "reduceScatter",
        "dataSize": 67108864
      }
    ]
  }
}
```

**Example: AllToAll with sequential algorithm**

```json
{
  "workload": {
    "ranks": 128,
    "phases": [
      {
        "operationType": "allToAll",
        "algorithm": "sequential",
        "dataSize": 524288
      }
    ]
  }
}
```

**Example: Broadcast followed by scatter**

```json
{
  "workload": {
    "ranks": 64,
    "phases": [
      {
        "operationType": "broadcast",
        "algorithm": "interleaved",
        "dataSize": 2097152
      },
      {
        "operationType": "scatter",
        "algorithm": "direct",
        "dataSize": 1048576
      }
    ]
  }
}
```

**Example: Parallel groups executing concurrently**

```json
{
  "name": "multi-group-benchmark",
  "groups": [
    {
      "count": 4,
      "groupSize": 64,
      "phases": [
        {
          "operationType": "allReduce",
          "algorithm": "ring",
          "dataSize": 1048576
        }
      ]
    }
  ]
}
```

**Example: Multiple group specs with different operations**

```json
{
  "name": "mixed-workload-benchmark",
  "topologyConstraints": {
    "switchRadix": "64x800G",
    "subscriptionRatio": "1:1"
  },
  "groups": [
    {
      "count": 2,
      "groupSize": 128,
      "phases": [
        {
          "operationType": "allReduce",
          "algorithm": "recursiveHalvingDoubling",
          "dataSize": 4194304
        }
      ]
    },
    {
      "count": 4,
      "groupSize": 32,
      "phases": [
        {
          "operationType": "allGather",
          "dataSize": 1048576
        },
        {
          "operationType": "reduceScatter",
          "algorithm": "halving",
          "dataSize": 2097152
        }
      ]
    }
  ]
}
```

### Responses

**202** - Simulation accepted for processing

```json
{
  "simulationId": "sim_abc123",
  "status": "accepted",
  "mode": "sequential",
  "workload": {
    "ranks": 128,
    "phases": [
      {
        "operationType": "allReduce",
        "algorithm": "ring",
        "dataSize": 1048576
      }
    ]
  }
}
```

**400** - Validation error — invalid rank count, unsupported operation/algorithm combination, both topology and topologyConstraints set, or constraint solver cannot satisfy the request

*Rank count not in reference set (no constraints):*

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "ranks must be one of [4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096], got 100"
  }
}
```

*Algorithm not valid for operation:*

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "algorithm 'ring' is not compatible with operation 'allToAll'; allowed algorithms: sequential, interleaved"
  }
}
```

*Both topology and topologyConstraints provided:*

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "topologyConstraints and topology are mutually exclusive"
  }
}
```

**401** - Missing or invalid authentication token

**409** - Conflict; no simulation is created. Code CONFLICT when a simulation with this name already exists in the workspace: choose another name. Code MAPPING_FILE_DELETED_REFERENCE when the platform-built mapping file this simulation would use is deleted while the simulation is created: the message names the file; create the simulation again. Code MAPPING_FILE_HASH_COLLISION when the workspace already holds two platform-built mapping files with the checksum of the mapping file this simulation builds and different contents: the message names both. Delete one, and create the simulation again. Coming Soon: platform-built mapping files are not available yet; the last two cases do not occur until they are enabled.

**422** - No simulation is created. Code LAUNCH_REJECTED when the simulation is larger than the platform runs: the message names its size and the largest the platform runs. Resubmitting it unchanged fails again. The traceset and configuration the request wrote stay, as after any failure to start. Code UNPROCESSABLE_ENTITY when the configuration the request wrote is not validated. Code UNPROCESSABLE_ENTITY, not LAUNCH_REJECTED, answers when the request gives scale-up settings and the traceset declares no rank count: the message names the traceset. Code SCALE_UP_RANK_COUNT_EXCEEDS_HOSTS when the traceset has more ranks than the scale-up network has Chakra-capable hosts: the message names both counts. Code SCALE_UP_DESCRIPTION_INVALID when the scale-up network breaks a limit at create: the message gives the first. Coming Soon: scale-up settings are not available yet; none of the last three cases occurs until they are enabled.

**503** - Service Unavailable - the simulation service could not start the simulation. No simulation is created, so the request can be retried.

---

## Preview the derived topology for a simple simulation request

<span class="api-method api-method-post">POST</span> `/api/v1/simple/simulations/preview`

Runs the full validation and topology derivation pipeline against the provided workload or groups, then returns the physical network topology that would be produced — without creating a simulation, traceset, or configuration. The request body is identical to POST /api/v1/simple/simulations. The workload/groups payload is required because the total rank count drives topology derivation (rack count, tier selection, switch allocation), but no workload details are echoed in the response. The response describes only the physical network: tier structure, switch counts, link counts, data rates, and resolved constraint values.

### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | No | Optional human-readable name for the simulation. Auto-generated when omitted. SECURITY: this value is interpolated into command strings and Slurm entrypoints executed on cluster nodes, so it is restricted to letters, digits, '-' and '_' (1–255 characters), and must start with a letter or digit (no whitespace, other punctuation, or non-ASCII characters, and no leading '-' or '_'). |
| `topology` | string | No | Optional topology reference (reserved for K2 orchestration). |
| `topologyConstraints` | TopologyConstraints | No | Hardware constraints for topology derivation. Mutually exclusive with topology. |
| `topologyConstraints.switchRadix` | string | No | Switch port configuration for TH5-class (51200 Gbps switching capacity). Format: PortsxSpeed (e.g. 128x400G). 64x800G: 64 ports at 800 Gbps. 128x400G: 128 ports at 400 Gbps (default). 256x200G: 256 ports at 200 Gbps. |
| `topologyConstraints.subscriptionRatio` | string | No | Target oversubscription ratio (downlink BW : uplink BW) applied at every switch tier. 1:1: equal uplink and downlink bandwidth (default). 2:1, 3:1, and 4:1: more downlink capacity, fewer uplinks. The ratio is applied to both rack switches (RSW) and fabric switches (FSW) in 3-tier topologies. Actual ratios may differ slightly from the target due to integer port rounding. |
| `topologyConstraints.nicNetworkPortSpeed` | integer | No | NIC network port speed in Gbps. Determines the data rate of each host-to-switch connection. When omitted, defaults to the switch link speed from switchRadix (e.g. 400 for 128x400G). The effective link speed between a NIC and its rack switch is min(nicNetworkPortSpeed, switchLinkSpeed) — the lower of the two is used for both topology capacity planning and the generated configuration. PCIe generation is auto-selected to match the effective NIC speed. Allowed values: 50, 100, 200, 400, 800 Gbps. |
| `workload` | SimpleWorkload | No | Sequential workload: all ranks execute the same phases. Mutually exclusive with groups. |
| `workload.ranks` | integer | Yes, within `workload` | Number of participating ranks. Without topologyConstraints, must be one of the reference topology sizes: 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096. Large sizes (8192, 16384, 32768, 65536) are accepted only on a deployment that offers large topologies; elsewhere they are refused with 400. With topologyConstraints, any count the constraint solver can satisfy is accepted; a count above 4096 still needs a deployment that offers large topologies. |
| `workload.phases` | array[SimpleWorkloadPhase] | Yes, within `workload` | Ordered list of collective operation phases (1–16). Operations execute sequentially via ctrlDeps chaining. |
| `groups` | array[SimpleGroupSpec] | No | Parallel groups: ranks partitioned into independent groups executing concurrently. Mutually exclusive with workload. |
| `scaleUp` | SimpleScaleUp | No | Optional scale-up settings, a sibling of topologyConstraints that works with workload and with groups: ranks form scale-up groups of size consecutive ranks, apart from the process groups groupSize sets. A scaleUp inside workload or a groups entry that gives a setting is refused. Coming Soon: described scale-up networks are not available yet. A request that gives a scale-up setting is refused with 400 SCALE_UP_NOT_AVAILABLE until they are enabled. |
| `scaleUp.size` | integer | Yes, within `scaleUp` | Ranks in each scale-up group: at least 2, and a divisor of the rank count (workload.ranks, or the sum of count times groupSize over groups), so every group is whole. |
| `scaleUp.subgroupSize` | integer | No | Ranks in each subgroup of a scale-up group: at least 2, below size and a divisor of size. It adds a second switch tier; without it, a group has one tier and all its ranks are in subgroup 0. |
| `scaleUp.bandwidthGbps` | number | Yes, within `scaleUp` | Scale-up bandwidth of one GPU in Gbps, written as one scale-up link at that rate: a whole number of bits per second, at least 1 and below 2^52 bits per second. |
| `scaleUp.perHopSwitchLatencyNs` | number | Yes, within `scaleUp` | Latency of one pass through a scale-up switch, in ns: a whole number of picoseconds, at least 0 and below 2^52 picoseconds. It plus twice npuCableLatencyNs must be at least 1 ps. |
| `scaleUp.npuCableLatencyNs` | number | Yes, within `scaleUp` | Latency of one scale-up cable, GPU to switch and, with two tiers, switch to switch, in ns: a whole number of picoseconds, at least 0 and below 2^52 picoseconds. |

**Example: 128-rank AllReduce — produces 2-tier topology**

```json
{
  "workload": {
    "ranks": 128,
    "phases": [
      {
        "operationType": "allReduce",
        "dataSize": 1048576
      }
    ]
  }
}
```

**Example: 8 ranks with constraints — produces 1-tier (single rack)**

```json
{
  "topologyConstraints": {
    "switchRadix": "128x400G",
    "subscriptionRatio": "1:1"
  },
  "workload": {
    "ranks": 8,
    "phases": [
      {
        "operationType": "allReduce",
        "dataSize": 1024
      }
    ]
  }
}
```

**Example: 16384 ranks — produces 3-tier pod topology**

```json
{
  "topologyConstraints": {
    "switchRadix": "128x400G",
    "subscriptionRatio": "1:1"
  },
  "workload": {
    "ranks": 16384,
    "phases": [
      {
        "operationType": "allReduce",
        "dataSize": 1048576
      }
    ]
  }
}
```

### Responses

**200** - Topology preview computed successfully

```json
{
  "topology": {
    "tierCount": 2,
    "totalHosts": 128,
    "ranksPerHost": 1,
    "ranksPerRack": 64,
    "tiers": [
      {
        "name": "RSW",
        "switchCount": 2,
        "downlinksPerSwitch": 64,
        "uplinksPerSwitch": 64,
        "downlinkDataRateGbps": 400,
        "uplinkDataRateGbps": 400,
        "effectiveSubscriptionRatio": "1:1",
        "switchCapacityUtilization": 100.0
      },
      {
        "name": "FSW",
        "switchCount": 1,
        "downlinksPerSwitch": 128,
        "uplinksPerSwitch": 0,
        "downlinkDataRateGbps": 400,
        "uplinkDataRateGbps": 0,
        "switchCapacityUtilization": 100.0
      }
    ],
    "links": {
      "hostToRsw": 128,
      "rswToFsw": 128,
      "fswToSsw": 0
    },
    "resolvedConstraints": {
      "switchRadix": "128x400G",
      "subscriptionRatio": "1:1",
      "nicNetworkPortSpeed": 400,
      "effectiveNicSpeed": 400,
      "switchLinkSpeed": 400,
      "switchingCapacityGbps": 51200
    }
  }
}
```

**400** - Validation error — identical to POST /api/v1/simple/simulations

*Rank count not in reference set (no constraints):*

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "ranks must be one of [4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096], got 100"
  }
}
```

**401** - Missing or invalid authentication token

---

## Get the operation/algorithm compatibility matrix

<span class="api-method api-method-get">GET</span> `/api/v1/simple/compatibility`

Returns the full compatibility matrix mapping each collective operation type to its allowed algorithms, platform default, and power-of-two constraints. This is a static reference endpoint — the matrix does not change between requests.

### Responses

**200** - Compatibility matrix

```json
{
  "entries": [
    {
      "operationType": "...",
      "allowedAlgorithms": [
        "..."
      ],
      "defaultAlgorithm": "...",
      "powerOfTwoRequired": [
        "..."
      ]
    }
  ]
}
```

**401** - Missing or invalid authentication token

---
