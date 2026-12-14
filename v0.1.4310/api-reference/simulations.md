---
title: "Simulations"
description: "Simulation execution and results"
---

Simulation execution and results

{/* AUTO-GENERATED CONTENT BELOW - DO NOT EDIT MANUALLY */}
{/* Generated from OpenAPI spec by generate-api-reference.py */}

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/simulations` | List simulations |
| POST | `/api/v1/simulations` | Start simulation |
| POST | `/api/v1/simulations/compare` | Compare simulations |
| GET | `/api/v1/simulations/topology-facets` | List topology facets |
| GET | `/api/v1/simulations/{sim_id}` | Get simulation status |
| DELETE | `/api/v1/simulations/{sim_id}` | Delete simulation and free storage |
| GET | `/api/v1/simulations/{sim_id}/topology` | Get simulation topology structure |
| GET | `/api/v1/simulations/{sim_id}/topology/templates/{template_key}` | Get a simulation topology template |
| GET | `/api/v1/simulations/{sim_id}/topology/neighbors` | List a simulation topology node's neighbors |
| POST | `/api/v1/simulations/{sim_id}/terminate` | Terminate simulation |
| GET | `/api/v1/simulations/{sim_id}/results` | Get simulation results |
| GET | `/api/v1/simulations/{sim_id}/results/download-url` | Generate presigned download URL for result file |
| GET | `/api/v1/simulations/{sim_id}/results/data` | Get computed summary data for simulation results |
| GET | `/api/v1/simulations/{sim_id}/logs` | Get simulation logs |

---

## List simulations

<span class="api-method api-method-get">GET</span> `/api/v1/simulations`

Retrieves a paginated list of simulations with optional filtering by workspace, status, name search, and creation date. Results are sorted by creation date (newest first) by default.

### Parameters

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `limit` | query | integer | No | Maximum number of items to return (default: 100, max: 100) |
| `next` | query | string | No | Opaque cursor token from previous response's `nextCursor` for pagination |
| `workspaceId` | query | string | No | Filter by workspace ID (format: `workspace_xxx`) |
| `status` | query | string | No | Filter by simulation status. Supports comma-separated values for OR logic (e.g., `running,completed,failed`). Valid values: `validating`, `provisioning`, `running`, `completed`, `failed`, `terminated`, `invalid`. Invalid values are silently ignored for forward compatibility. |
| `search` | query | string | No | Case-insensitive search on simulation name, family label and, from 3 characters, switch and NIC model names (max 100 characters) |
| `createdAfter` | query | string | No | Filter by creation date - items created on or after this time (ISO 8601, inclusive) |
| `createdBefore` | query | string | No | Filter by creation date - items created before this time (ISO 8601, exclusive) |
| `sort` | query | string | No | Sort order: a single `field:direction` pair (e.g., `created_at:desc`). Sortable fields: `name`, `created_at`, `status`. Default: `created_at:desc`. Compound (multi-field) sorts are not supported and return 400, because a cursor cannot express them. |
| `topologyFamily` | query | string | No | Topology families, matched exactly. Comma-separated; `\,` is a literal comma and `\\` a literal backslash, and any other backslash sequence is rejected. At most 20 values, each at most 300 bytes after unescaping; an empty value or element is rejected. Values: `electricalScaleUpFabric`, `opticalCircuitSwitchScaleUpFabric`, `unclassified`, `twoTierClos`, `threeTierClos`. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologyTiersMin` | query | string | No | Least switch tiers, inclusive: ASCII digits, 0 to 3. Must not exceed topologyTiersMax when both are set. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologyTiersMax` | query | string | No | Most switch tiers, inclusive: ASCII digits, 0 to 3. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologyGpusMin` | query | string | No | Least GPUs, inclusive: ASCII digits, 0 to 131072. Must not exceed topologyGpusMax when both are set. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologyGpusMax` | query | string | No | Most GPUs, inclusive: ASCII digits, 0 to 131072. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologyRacksMin` | query | string | No | Least racks, inclusive: ASCII digits, 0 to 65536. Must not exceed topologyRacksMax when both are set. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologyRacksMax` | query | string | No | Most racks, inclusive: ASCII digits, 0 to 65536. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologyPodsMin` | query | string | No | Least pods, inclusive: ASCII digits, 0 to 256. Must not exceed topologyPodsMax when both are set. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologyPodsMax` | query | string | No | Most pods, inclusive: ASCII digits, 0 to 256. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologyHostsPerRackMin` | query | string | No | Least hosts per rack, overlapping the simulation's hosts-per-rack range, inclusive: ASCII digits, 0 to 512. Must not exceed topologyHostsPerRackMax when both are set. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologyHostsPerRackMax` | query | string | No | Most hosts per rack, overlapping the simulation's hosts-per-rack range, inclusive: ASCII digits, 0 to 512. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologyRacksPerPodMin` | query | string | No | Least racks per pod, overlapping the simulation's racks-per-pod range, inclusive: ASCII digits, 0 to 256. Must not exceed topologyRacksPerPodMax when both are set. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologyRacksPerPodMax` | query | string | No | Most racks per pod, overlapping the simulation's racks-per-pod range, inclusive: ASCII digits, 0 to 256. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologySwitchTier` | query | string | No | A switch tier that must exist in the topology: ASCII digits, 0 to 2. Required by `topologySwitchesMin` and `topologySwitchesMax`. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologySwitchesMin` | query | string | No | Least switches in `topologySwitchTier`, inclusive: ASCII digits, 0 to 512 in tier 0, 8192 in tier 1 or 65536 in tier 2. Must not exceed topologySwitchesMax when both are set. Requires `topologySwitchTier`. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologySwitchesMax` | query | string | No | Most switches in `topologySwitchTier`, inclusive: ASCII digits, 0 to 512 in tier 0, 8192 in tier 1 or 65536 in tier 2. Requires `topologySwitchTier`. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologySwitchModel` | query | string | No | Switch models, matched exactly; a simulation matches when it uses any of them. Comma-separated; `\,` is a literal comma and `\\` a literal backslash, and any other backslash sequence is rejected. At most 20 values, each at most 300 bytes after unescaping; an empty value or element is rejected. A NUL character is rejected. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologyNicModel` | query | string | No | NIC models, matched exactly; a simulation matches when it uses any of them. Comma-separated; `\,` is a literal comma and `\\` a literal backslash, and any other backslash sequence is rejected. At most 20 values, each at most 300 bytes after unescaping; an empty value or element is rejected. A NUL character is rejected. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |
| `topologyLinkSpeedGbps` | query | string | No | Link speeds in Gb/s; a simulation matches when it uses any of them. Comma-separated; `\,` is a literal comma and `\\` a literal backslash, and any other backslash sequence is rejected. At most 20 values, each at most 300 bytes after unescaping; an empty value or element is rejected. Each value is ASCII digits with an optional point and 1 to 3 fractional digits (whole Mb/s), at most 32 bytes and at most 9007199254740.991; a sign, an exponent, `inf` or `NaN` is rejected. Any topology parameter excludes simulations whose topology is not available and returns `topologyUnavailableCount`. |

### Responses

**200** - List of simulations

```json
{
  "simulations": [
    {
      "id": "sim_abc123xyz",
      "workspaceId": "workspace_def456",
      "configurationId": "config_ghi789",
      "configurationVersion": 1,
      "name": "my-network-simulation",
      "status": "running",
      "createdAt": "2024-01-15T10:30:00Z"
    }
  ],
  "pagination": {
    "count": 1,
    "hasMore": true,
    "nextCursor": "eyJjcmVhdGVkIjoiMjAyNC0wMS0xNVQxMDozMDowMFoifQ=="
  }
}
```

**400** - Bad Request - Invalid query parameters (e.g., malformed cursor, invalid workspaceId format, search query too long, a compound sort, a cursor minted under a different sort, or a topology parameter that is empty, malformed, out of range, over its list bounds, a Min above its Max, or a switch count without `topologySwitchTier`). A topology error's message names the parameter and never echoes its value.

```json
{
  "error": {
    "message": "Invalid workspaceId format: expected 'workspace_' prefix"
  }
}
```

**504** - The read exceeded the server-side statement budget and was cancelled

---

## Start simulation

<span class="api-method api-method-post">POST</span> `/api/v1/simulations`

Creates and starts a new simulation based on the specified configuration. The simulation begins in `validating` status, or in `provisioning` for simulations that skip that status, then progresses to `running`. Poll the GET endpoint to monitor progress. `checkpointing` is accepted but not yet supported.

### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `workspaceId` | string | No | - |
| `configurationId` | string | Yes | - |
| `configurationVersion` | integer | No | - |
| `name` | string | Yes | Simulation name. SECURITY: this value is interpolated into command strings and Slurm entrypoints executed on cluster nodes, so it is restricted to letters, digits, '-' and '_' (1–255 characters), and must start with a letter or digit (no whitespace, other punctuation, or non-ASCII characters, and no leading '-' or '_'). |
| `duration` | string | Yes | - |
| `checkpointing` | CheckpointingConfig | No | - |
| `checkpointing.enabled` | boolean | No | - |
| `checkpointing.interval` | string | No | - |

```json
{
  "configurationId": "config_def456",
  "configurationVersion": 1,
  "name": "production-network-test",
  "duration": "1h"
}
```

### Responses

**201** - Simulation started successfully

```json
{
  "id": "string",
  "workspaceId": "string",
  "configurationId": "string",
  "configurationVersion": 1,
  "name": "string",
  "status": "validating",
  "createdAt": "2024-01-15T10:30:00Z",
  "startedAt": "2024-01-15T10:30:00Z",
  "completedAt": "2024-01-15T10:30:00Z",
  "failureReason": "string",
  "terminationRequestedAt": "2024-01-15T10:30:00Z",
  "metrics": {
    "simulatedTime": "string",
    "eventsProcessed": 1,
    "throughput": "string"
  },
  "transportStats": [
    "uet"
  ],
  "networkTiers": [
    "ssw"
  ],
  "appliedMappingFile": {
    "id": "string",
    "name": "string",
    "deleted": true
  },
  "topologyStatus": "available",
  "topology": {
    "family": "electricalScaleUpFabric",
    "familyLabel": "string",
    "recognitionVersion": 1,
    "derivationVersion": 1,
    "gpus": 1,
    "hosts": 1,
    "tiers": 1,
    "racks": 1,
    "pods": 1,
    "hostsPerRack": {
      "min": "...",
      "max": "..."
    },
    "racksPerPod": {
      "min": "...",
      "max": "..."
    },
    "switchesPerTier": {
      "items": "..."
    },
    "switchModels": [
      "string"
    ],
    "nicModels": [
      "string"
    ],
    "linkSpeedsGbps": [
      1.0
    ],
    "scaleUpGroups": {
      "items": "..."
    }
  },
  "createdBy": {
    "id": "string",
    "firstName": "string",
    "lastName": "string"
  }
}
```

**400** - Bad Request; no simulation is created. Code VALIDATION_ERROR when the simulation parameters are invalid. Code LAUNCH_CONFIG_INVALID when the configuration could not be prepared for the simulator: the message says why, and resubmitting it unchanged fails again.

**402** - Payment Required - the platform's credit balance is exhausted. Add credits before launching simulations.

**404** - Configuration or workspace not found

**409** - Conflict; no simulation is created. Code CONFLICT when a simulation with this name already exists in the workspace: choose another name. Code MAPPING_FILE_DELETED_REFERENCE when the Chakra mapping file attached to the configuration has been deleted: the message names the file. Detach it, or attach another mapping file, and create the simulation again. Code MAPPING_FILE_DELETED_REFERENCE also answers when the platform-built mapping file this simulation would use is deleted while the simulation is created: the message names the file, and there is nothing to detach, so create the simulation again. Code MAPPING_FILE_HASH_COLLISION when the workspace already holds two platform-built mapping files with the checksum of the mapping file this simulation builds and different contents: the message names both. Delete one, and create the simulation again. Coming Soon: platform-built mapping files are not available yet; neither of these two cases occurs until they are enabled.

**422** - No simulation is created. Code UNPROCESSABLE_ENTITY when the configuration is not validated: it must have status `validated` before starting a simulation. Code LAUNCH_REJECTED when the simulator rejected the configuration, or the simulation is larger than the platform runs: the message names its size and the largest the platform runs. Resubmitting it unchanged fails again. Code TRACESET_NOT_USABLE when the configuration's traceset is deleted or not ready: the message names the traceset and which of the two it is. Attach another traceset and create the simulation again. Code UNPROCESSABLE_ENTITY, not LAUNCH_REJECTED, answers when the configuration describes a scale-up network and its traceset declares no rank count: the message names the traceset. Code SCALE_UP_RANK_COUNT_EXCEEDS_HOSTS when the traceset has more ranks than the configuration's scale-up network has Chakra-capable hosts: the message names both counts. Code SCALE_UP_DESCRIPTION_INVALID when the configuration's scale-up network breaks a limit at create: the message gives the first. Coming Soon: scale-up networks are not available yet; a configuration carrying any scale-up element is refused with 422 SCALE_UP_NOT_AVAILABLE, and none of the last three cases occurs, until they are enabled.

**503** - Service Unavailable - the simulation service could not start the simulation. No simulation is created, so the request can be retried.

---

## Compare simulations

<span class="api-method api-method-post">POST</span> `/api/v1/simulations/compare`

Compares two to four simulations and returns aligned summaries, per-metric deltas and a diff context. The result is returned inline as JSON rather than as a presigned download envelope.

### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `simulationIds` | array[string] | Yes | - |
| `tier` | string | Yes | - |

```json
{
  "simulationIds": [
    "string"
  ],
  "tier": "all"
}
```

### Responses

**200** - Comparison result

```json
{
  "simulations": [
    {
      "simulationId": "string",
      "summaryByMetric": "..."
    }
  ],
  "deltas": [
    {
      "metric": "nd-stats",
      "fieldPath": "string",
      "baseline": null,
      "comparisonValues": [
        "..."
      ],
      "percentChange": [
        "..."
      ]
    }
  ],
  "diffContext": {
    "changedParams": [
      "..."
    ],
    "heldConstant": [
      "string"
    ]
  },
  "confidence": "singleChange"
}
```

**400** - Invalid request body (simulationIds count outside 2..4, malformed simulation id, or unknown tier)

**404** - Simulation not found, or its workspace has been deleted

**500** - Internal server error

---

## List topology facets

<span class="api-method api-method-get">GET</span> `/api/v1/simulations/topology-facets`

Returns the sorted distinct topology families, switch models, NIC models, link speeds and tier counts over the readable topology rows of the workspace's live simulations. Each list holds at most 200 values; `truncated` is true when any list was cut. A workspace with no such rows, or none by that id, answers with empty lists.

### Parameters

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `workspaceId` | query | string | Yes | The workspace whose simulations the facets cover (format: `workspace_xxx`) |

### Responses

**200** - The workspace's topology facets

```json
{
  "families": {
    "items": [
      "..."
    ]
  },
  "switchModels": [
    "string"
  ],
  "nicModels": [
    "string"
  ],
  "linkSpeedsGbps": [
    1.0
  ],
  "tiers": [
    1
  ],
  "truncated": true
}
```

**400** - Bad Request - `workspaceId` is missing, repeated or malformed

**504** - The read was cancelled by the server

---

## Get simulation status

<span class="api-method api-method-get">GET</span> `/api/v1/simulations/{sim_id}`

Retrieves detailed information about a specific simulation, including its current status, timing information, and metrics (if available).

### Parameters

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `sim_id` | path | string | Yes | Simulation ID in `sim_xxx` format (base32-encoded UUID with prefix) |

### Responses

**200** - Simulation details

```json
{
  "id": "string",
  "workspaceId": "string",
  "configurationId": "string",
  "configurationVersion": 1,
  "name": "string",
  "status": "validating",
  "createdAt": "2024-01-15T10:30:00Z",
  "startedAt": "2024-01-15T10:30:00Z",
  "completedAt": "2024-01-15T10:30:00Z",
  "failureReason": "string",
  "terminationRequestedAt": "2024-01-15T10:30:00Z",
  "metrics": {
    "simulatedTime": "string",
    "eventsProcessed": 1,
    "throughput": "string"
  },
  "transportStats": [
    "uet"
  ],
  "networkTiers": [
    "ssw"
  ],
  "appliedMappingFile": {
    "id": "string",
    "name": "string",
    "deleted": true
  },
  "topologyStatus": "available",
  "topology": {
    "family": "electricalScaleUpFabric",
    "familyLabel": "string",
    "recognitionVersion": 1,
    "derivationVersion": 1,
    "gpus": 1,
    "hosts": 1,
    "tiers": 1,
    "racks": 1,
    "pods": 1,
    "hostsPerRack": {
      "min": "...",
      "max": "..."
    },
    "racksPerPod": {
      "min": "...",
      "max": "..."
    },
    "switchesPerTier": {
      "items": "..."
    },
    "switchModels": [
      "string"
    ],
    "nicModels": [
      "string"
    ],
    "linkSpeedsGbps": [
      1.0
    ],
    "scaleUpGroups": {
      "items": "..."
    }
  },
  "createdBy": {
    "id": "string",
    "firstName": "string",
    "lastName": "string"
  }
}
```

**404** - Simulation not found

---

## Delete simulation and free storage

<span class="api-method api-method-delete">DELETE</span> `/api/v1/simulations/{sim_id}`

Permanently deletes a simulation and all associated data including results, logs, and checkpoints. This action cannot be undone. Running simulations must be terminated before deletion. Not every deployment offers this endpoint; one that doesn't answers 405.

### Parameters

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `sim_id` | path | string | Yes | Simulation ID in `sim_xxx` format |

### Responses

**200** - Simulation scheduled for deletion

```json
{
  "id": "string",
  "status": "string",
  "message": "string"
}
```

**400** - Invalid simulation ID format

**404** - Simulation or workspace not found

**405** - The deployment doesn't offer simulation deletion. Other methods are served on this path, so this one isn't allowed, and the status carries no body.

---

## Get simulation topology structure

<span class="api-method api-method-get">GET</span> `/api/v1/simulations/{sim_id}/topology`

Returns the simulation's topology status and, when its sources cannot be read, why (`unreadableCause`); a stored topology this service cannot describe is unavailable with no cause. When available, it also returns the topology descriptor, the catalog models the topology uses, the traceset and mapping file the simulation runs, and the picture drawn from the simulation's topology report. The picture is pending while the report is parsed, and unavailable, with its reason, when there is no report, it cannot be drawn, or its parse is still not done some time after the simulation ended (`reportDelayed`).

### Parameters

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `sim_id` | path | string | Yes | Simulation ID in `sim_xxx` format (base32-encoded UUID with prefix) |

### Responses

**200** - The simulation's topology structure

```json
{
  "topologyStatus": "available",
  "unreadableCause": "parse",
  "descriptor": {
    "family": "electricalScaleUpFabric",
    "familyLabel": "string",
    "recognitionVersion": 1,
    "derivationVersion": 1,
    "gpus": 1,
    "hosts": 1,
    "tiers": 1,
    "racks": 1,
    "pods": 1,
    "hostsPerRack": {
      "min": "...",
      "max": "..."
    },
    "racksPerPod": {
      "min": "...",
      "max": "..."
    },
    "switchesPerTier": {
      "items": "..."
    },
    "switchModels": [
      "string"
    ],
    "nicModels": [
      "string"
    ],
    "linkSpeedsGbps": [
      1.0
    ],
    "scaleUpGroups": {
      "items": "..."
    }
  },
  "models": {
    "items": [
      "..."
    ]
  },
  "application": {
    "tracesetName": "string",
    "tracesetId": "string",
    "mappingFileId": "string"
  },
  "picture": {
    "status": "available",
    "reason": "noReport",
    "nodes": {
      "items": "..."
    },
    "bundles": {
      "items": "..."
    },
    "tierRatios": {
      "items": "..."
    },
    "totals": {
      "switches": "...",
      "nics": "...",
      "hosts": "...",
      "gpus": "..."
    },
    "hostBase": 1
  }
}
```

**400** - Bad Request - the simulation ID is malformed

**404** - Simulation not found

**500** - The topology could not be read

**503** - The topology is temporarily unavailable; retry later

---

## Get a simulation topology template

<span class="api-method api-method-get">GET</span> `/api/v1/simulations/{sim_id}/topology/templates/{template_key}`

Returns one configuration component placed in the simulation's topology, named by its template key: its kind, its catalog model and version, the model's identifier, its declared ports, and its parameters, which merge the simulation's configuration version over the catalog model's defaults. It reads only what the simulation ran with, never a later configuration version or the live catalog.

### Parameters

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `sim_id` | path | string | Yes | Simulation ID in `sim_xxx` format (base32-encoded UUID with prefix) |
| `template_key` | path | string | Yes | Template key: dot-separated decimal positions of the component in the placement, as the topology picture names them |

### Responses

**200** - The template

```json
{
  "templateKey": "string",
  "componentName": "string",
  "kind": "pod",
  "model": "string",
  "version": "string",
  "modelId": "string",
  "declaredPorts": 1,
  "parameters": {}
}
```

**400** - Bad Request - the simulation ID or the template key is malformed

**404** - Simulation or template not found

**409** - The simulation's topology is not available

**500** - The template could not be read

**503** - The template is temporarily unavailable; retry later

---

## List a simulation topology node's neighbors

<span class="api-method api-method-get">GET</span> `/api/v1/simulations/{sim_id}/topology/neighbors`

Returns one page of a topology picture node's neighbors: up to 32 members in neighbor node id order, then speed, each one neighbor at one speed with its parallel link count; on the first page, the neighbors aggregated by stack; and, for a host, whether it runs a rank. Follow `pagination.nextCursor` with the same `nodeId` for the next page. The picture must be available.

### Parameters

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `sim_id` | path | string | Yes | Simulation ID in `sim_xxx` format (base32-encoded UUID with prefix) |
| `nodeId` | query | integer | Yes | Node id of a topology picture node |
| `cursor` | query | string | No | Opaque cursor from the previous page's `pagination.nextCursor` |

### Responses

**200** - One page of the node's neighbors

```json
{
  "nodeId": 1,
  "gpus": 1,
  "groups": {
    "items": [
      "..."
    ]
  },
  "members": {
    "items": [
      "..."
    ]
  },
  "pagination": {
    "count": 1,
    "hasMore": true,
    "nextCursor": "string"
  }
}
```

**400** - Bad request. `VALIDATION_ERROR`: a malformed simulation ID, or a missing, repeated or out-of-range `nodeId`. `INVALID_CURSOR`: a malformed cursor, or one issued for another node or another picture.

**404** - Simulation or node not found

**409** - The simulation's topology picture is not available

**500** - The neighbors could not be read

**503** - The neighbors are temporarily unavailable; retry later

---

## Terminate simulation

<span class="api-method api-method-post">POST</span> `/api/v1/simulations/{sim_id}/terminate`

Initiates termination of a simulation. There is no status pre-check: a simulation that has already finished is accepted and keeps its status; otherwise it transitions to `terminated`. Results generated up to the termination point will be available.

### Parameters

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `sim_id` | path | string | Yes | Simulation ID in `sim_xxx` format |

### Responses

**200** - Simulation termination initiated

```json
{
  "id": "string",
  "workspaceId": "string",
  "configurationId": "string",
  "configurationVersion": 1,
  "name": "string",
  "status": "validating",
  "createdAt": "2024-01-15T10:30:00Z",
  "startedAt": "2024-01-15T10:30:00Z",
  "completedAt": "2024-01-15T10:30:00Z",
  "failureReason": "string",
  "terminationRequestedAt": "2024-01-15T10:30:00Z",
  "metrics": {
    "simulatedTime": "string",
    "eventsProcessed": 1,
    "throughput": "string"
  },
  "transportStats": [
    "uet"
  ],
  "networkTiers": [
    "ssw"
  ],
  "appliedMappingFile": {
    "id": "string",
    "name": "string",
    "deleted": true
  },
  "topologyStatus": "available",
  "topology": {
    "family": "electricalScaleUpFabric",
    "familyLabel": "string",
    "recognitionVersion": 1,
    "derivationVersion": 1,
    "gpus": 1,
    "hosts": 1,
    "tiers": 1,
    "racks": 1,
    "pods": 1,
    "hostsPerRack": {
      "min": "...",
      "max": "..."
    },
    "racksPerPod": {
      "min": "...",
      "max": "..."
    },
    "switchesPerTier": {
      "items": "..."
    },
    "switchModels": [
      "string"
    ],
    "nicModels": [
      "string"
    ],
    "linkSpeedsGbps": [
      1.0
    ],
    "scaleUpGroups": {
      "items": "..."
    }
  },
  "createdBy": {
    "id": "string",
    "firstName": "string",
    "lastName": "string"
  }
}
```

**202** - Termination dispatched for a simulation whose workspace has been deleted. Returned without a body: workspace deletion revokes the simulation's details, so the acknowledgement carries no SimulationDetails payload. Also returned when the backend refuses the request with a 4xx, whose message would describe the revoked simulation; a backend 5xx is reported as itself.

**400** - Bad Request - Invalid simulation ID format, or a scala-go simulation has no platform link and cannot be terminated. An orchestrator-backed simulation carries no link and is terminated through the gateway, so it never reaches this refusal

**404** - Simulation not found

**500** - Internal Server Error - A fault a retry cannot clear: the gateway or scala-go refused central's own request or credentials, or answered in a form central could not read

**503** - Service Unavailable - The termination transport is unavailable

---

## Get simulation results

<span class="api-method api-method-get">GET</span> `/api/v1/simulations/{sim_id}/results`

Retrieves simulation duration and downloadable result files, including CSV and Parquet. Agent-derived Parquet is available only when its source manifest covers all current CSV shards and every converted object matches its recorded size and ETag. Manifests and incomplete sources are hidden. Header-only shards have no Parquet object. Derived Parquet contains parsed schema columns; use CSV for the original columns.

### Parameters

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `sim_id` | path | string | Yes | Simulation ID in `sim_xxx` format |
| `cursor` | query | string | No | Opaque cursor token from previous response's `nextCursor` for pagination |
| `limit` | query | integer | No | Maximum number of items to return (default: 100, min: 1, max: 100) |
| `type` | query | string | No | Filter by result file type (pcap, csv, parquet, json, log, state, unknown) |
| `metrics` | query | string | No | Filter by metrics query parameter |
| `sort` | query | string (enum) | No | Field to sort the result files by (default: createdAt) |
| `order` | query | string (enum) | No | Sort direction (default: desc) |
| `next` | query | string | No | Deprecated alias of `cursor`. Sending both `cursor` and `next` is a 400. |

### Responses

**200** - Simulation results

```json
{
  "simulationId": "string",
  "duration": "string",
  "files": [
    {
      "type": "pcap",
      "name": "string",
      "size": "string",
      "downloadUrl": "https://example.com"
    }
  ],
  "pagination": {
    "count": 1,
    "hasMore": true,
    "nextCursor": "string"
  }
}
```

**400** - Invalid simulation ID format, invalid pagination cursor, limit out of range, or an unrecognized sort or order value

**404** - Simulation not found or results not yet available

**500** - Internal server error

**503** - Service Unavailable - The simulation's state could not be read from its backend: the backend's database is not configured, or it gave the read no connection within the read's time budget. The first persists until the backend is configured; the second usually clears on its own. The response body does not distinguish them, so a client should retry with backoff under a bounded attempt count rather than indefinitely.

**504** - Gateway Timeout - Reading the simulation's state from its backend's database exceeded the read's time budget. The request may be retried.

---

## Generate presigned download URL for result file

<span class="api-method api-method-get">GET</span> `/api/v1/simulations/{sim_id}/results/download-url`

Downloads an existing result file. Agent-derived Parquet requires a complete, current source manifest and matching converted objects, as in the results listing. Incomplete sources, unknown derived sources, and manifests return 404. CSV downloads remain available independently.

### Parameters

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `sim_id` | path | string | Yes | Simulation ID in sim_xxx format (base32-encoded UUID with prefix) |
| `fileName` | query | string | Yes | Path of the result file to download, relative to the simulation's results prefix. Nested files use their subdirectory path (e.g. "subdir/file.csv"). |
| `metrics` | query | string | No | Reserved for future use. Filter by metrics type (e.g., nd-stats, perf-stats, pfc-stats, post-annotated, logs) |
| `type` | query | string | No | Reserved for future use. File type filter (e.g., zstd) |

### Responses

**200** - File download URL generated

```json
{
  "simulationId": "string",
  "fileName": "string",
  "contentType": "string",
  "sizeBytes": 1,
  "checksum": "string",
  "downloadUrl": "https://example.com",
  "expiresAt": "2024-01-15T10:30:00Z"
}
```

**400** - Invalid simulation ID format or missing fileName

**404** - Simulation or file not found

**500** - Internal server error

**503** - Service Unavailable - The simulation's state could not be read from its backend: the backend's database is not configured, or it gave the read no connection within the read's time budget. The first persists until the backend is configured; the second usually clears on its own. The response body does not distinguish them, so a client should retry with backoff under a bounded attempt count rather than indefinitely.

**504** - Gateway Timeout - Reading the simulation's state from its backend's database exceeded the read's time budget. The request may be retried.

---

## Get computed summary data for simulation results

<span class="api-method api-method-get">GET</span> `/api/v1/simulations/{sim_id}/results/data`

Computes or retrieves cached summary statistics for simulation result CSV files using Polars. Returns a presigned URL to download the zstd-compressed JSON summary. For a run whose status is `completed`, `failed` or `terminated` and whose `completedAt` is at least 60 minutes old, and that has no rows for the requested metric (no data file for it, or only a header-only one), the response is 200 with a summary whose `totalRowsProcessed` is 0 and whose projection fields are absent. The one exception is a `completed` run whose only data for the PFC metric is a header-only shard: its `pfc` projection is present with five zero totals (`totalXoffRx`, `totalXoffTx`, `totalXonRx`, `totalXonTx`, `totalTimePausedUsec`) and `byTier` omitted. A run that is not yet settled, or whose status is `invalid`, keeps 404.

### Parameters

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `sim_id` | path | string | Yes | Simulation ID in sim_xxx format (base32-encoded UUID with prefix) |
| `metric` | query | string (enum) | Yes | Metric type to summarize. `rank-analysis` is published but returns 501 Not Implemented until its compute path ships. `uet-transport-stats` and `roce-transport-stats` serve `summary`, which carries the whole-run `transport` projection, and `timeSeries`. Both return 501 for `sampled` until that compute path ships. `scala-switch-agg-buff-stats` serves `summary`, which carries the whole-run `bufferPools` projection unless the run settled with no buffer rows, and `timeSeries`, one group per buffer pool. It returns 501 for `sampled` until that compute path ships. |
| `mode` | query | string (enum) | No | Output mode (default: summary). `timeSeries` is served for `nd-stats`, `pfc`, `uet-transport-stats`, `roce-transport-stats` and `scala-switch-agg-buff-stats` and returns 501 Not Implemented for the other metrics; `sampled` is published but returns 501 Not Implemented until its compute path ships. `utilizationBins` (a binned distribution of link utilization over time) is offered for `nd-stats` only: every other metric returns 400 with error code `UNSUPPORTED_COMBINATION`, a permanent answer that must not be retried, and for `nd-stats` the response's `file` presigns a `UtilizationBinsDocument`. `uplinkFairness` (uplink port fairness per switch over time) is offered for `nd-stats` only in the same way: every other metric returns 400 with error code `UNSUPPORTED_COMBINATION`, and for `nd-stats` the response's `file` presigns an `UplinkFairnessDocument`. `completionTimeBins` (a binned distribution of completion times over time) is offered on the Performance projection: `perf` returns the envelope whose presigned URL serves a `CompletionTimeBinsDocument`; `chakra-perf` returns 404 Not Found, as a run with no result shards does, because this shape does not bin its completions; and every other metric returns 400 with error code `UNSUPPORTED_COMBINATION`, a permanent answer that must not be retried. `topPorts` (the top ports of each tier, ranked by severity class and by each type of measure) is offered for `nd-stats` only: every other metric, `pfc` and the two transport metrics included, returns 400 with error code `UNSUPPORTED_COMBINATION`, a permanent answer that must not be retried, and for `nd-stats` the response's `file` presigns a `TopPortsDocument`. |
| `tier` | query | string (enum) | No | Tier filter for network device results (default: all) |
| `nodeId` | query | array | No | Filter to these node ids. Comma-separated on the wire. An empty list is not accepted — omit the parameter instead. |
| `ifid` | query | array | No | Filter to these interface ids. Comma-separated on the wire. An empty list is not accepted — omit the parameter instead. |
| `nicType` | query | string | No | Filter to a NIC class. |
| `metricName` | query | array | No | Filter to these metric names. Comma-separated on the wire; values may not contain commas. An empty list is not accepted — omit the parameter instead. |
| `application` | query | array | No | Filter to these application names. Comma-separated on the wire; values may not contain commas. An empty list is not accepted — omit the parameter instead. |
| `priority` | query | array | No | Filter to these PFC priorities. Comma-separated on the wire. An empty list is not accepted — omit the parameter instead. |
| `uldl` | query | string (enum) | No | Filter to uplink or downlink direction. |
| `preset` | query | string (enum) | No | Rank-analysis grouping preset (only consumed when metric=rank-analysis). Omit to get the server default, `balanced`. Carries no schema `default`: a schema default makes generated clients send the value on every request, which lists it in X-Ignored-Params on every mode and metric that does not consume it. |
| `tolerance` | query | number | No | Dimensionless multiplier on the per-dimension tolerance bands (only consumed when metric=rank-analysis). Omit to get the server default, 0.0. Carries no schema `default`: a schema default makes generated clients send the value on every request, which lists it in X-Ignored-Params on every mode and metric that does not consume it. |
| `outlierThreshold` | query | number | No | Outlier deviation-score fraction (only consumed when metric=rank-analysis). Omit to get the server default, 0.10. Carries no schema `default`: a schema default makes generated clients send the value on every request, which lists it in X-Ignored-Params on every mode and metric that does not consume it. |
| `portsPerRanking` | query | integer | No | How many ports each ranking serves (only consumed when mode=topPorts and metric=nd-stats): an integer from 3 to 10. Omit to get the server default, 5. On every other mode and metric it is not parsed, whatever its value, and is named in X-Ignored-Params. Carries no schema `default`: a schema default makes generated clients send the value on every request, which lists it in X-Ignored-Params on every mode and metric that does not consume it. |

### Responses

**200** - Summary data with presigned download URL. For a run whose status is `completed`, `failed` or `terminated` and whose `completedAt` is at least 60 minutes old, and that has no rows for the requested metric (no data file for it, or only a header-only one), this is a summary whose `totalRowsProcessed` is 0 and whose projection fields are absent. The one exception is a `completed` run whose only data for the PFC metric is a header-only shard: its `pfc` projection is present with five zero totals (`totalXoffRx`, `totalXoffTx`, `totalXonRx`, `totalXonTx`, `totalTimePausedUsec`) and `byTier` omitted. A run that is not yet settled, or whose status is `invalid`, keeps 404.

```json
{
  "simulationId": "string",
  "metric": "nd-stats",
  "mode": "summary",
  "tier": "all",
  "file": {
    "name": "string",
    "size": 1,
    "contentType": "string",
    "downloadUrl": "https://example.com",
    "expiresAt": "2024-01-15T10:30:00Z"
  },
  "metadata": {
    "cached": true,
    "computedAt": "2024-01-15T10:30:00Z",
    "rowsProcessed": 1,
    "computeTimeMs": 1
  }
}
```

**400** - Invalid parameters (bad metric, mode, or tier value), with error code `VALIDATION_ERROR`; or, with error code `UNSUPPORTED_COMBINATION`, a result shape the requested projection does not offer (`mode=utilizationBins`, `mode=uplinkFairness` or `mode=topPorts` on any metric but `nd-stats`, or `mode=completionTimeBins` on any metric but `perf` and `chakra-perf`). `UNSUPPORTED_COMBINATION` is permanent for the request and must not be retried; its message names the result shape and the projection, and only it carries `X-Ignored-Params`.

**404** - Simulation not found or no data files available for the specified metric for a simulation that is not yet settled, or is invalid. For `mode=utilizationBins`, `mode=uplinkFairness` and `mode=topPorts`, no data files answers 404 whether or not the simulation is settled; for `mode=topPorts` that is no `nd-stats` data file, whatever `pfc` or transport files the run has. For `mode=completionTimeBins`, also a run with no perf result shards, settled or not, and every `metric=chakra-perf` request

**413** - Payload Too Large - The summarized result set exceeds one of the server's size limits: its row count is over the ceiling, summarizing it would exceed the memory budget, or, for `mode=utilizationBins` or `mode=uplinkFairness`, it spans more distinct sample times or more data files than that mode accepts, or, for `mode=uplinkFairness`, its switch uplinks hold more samples than the fold accepts, or, for `mode=topPorts`, it lists more data files of one family than that mode accepts or its ports, nodes and device names need more fold memory than the fold accepts, or, for `mode=completionTimeBins`, it lists more data files than that mode accepts. This condition is permanent for the request and must not be retried.

**500** - Internal server error

**501** - The requested mode or metric is recognized but its compute path has not shipped yet

**503** - Service Unavailable - Several conditions render this status and they differ in whether a retry resolves them; the ones named here are the known ones rather than a closed set. The common one is a transient fault against the results object store on any mode - a network error, throttling, or a 5xx from the dependency - which is retriable: a client that backs off and retries will usually succeed. A second retriable one is a lost cache-write race the server could not recover from: a concurrent request stored the summary object first, and when this request went back to read it the object was no longer there, so a later attempt normally succeeds against the object the next writer stores. The last is a required backend dependency that is not available or not configured, so the simulation's artifact location could not be resolved. Retrying does not help if the dependency is unconfigured. The response body does not distinguish them, so a client should retry with backoff under a bounded attempt count rather than indefinitely.

**504** - Gateway Timeout - Summary computation, or reading the simulation's state from its backend's database, exceeded the server's time budget. The request may be retried.

---

## Get simulation logs

<span class="api-method api-method-get">GET</span> `/api/v1/simulations/{sim_id}/logs`

Retrieves paginated logs from a simulation with optional filtering by log level and component. Logs are returned in chronological order.

### Parameters

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `sim_id` | path | string | Yes | Simulation ID in `sim_xxx` format |
| `level` | query | string (enum) | No | Filter logs by minimum severity level |
| `component` | query | string | No | Filter logs by component name (e.g., `simulator`, `flownizer`, `annotator`) |
| `since` | query | string | No | Filter logs to entries at or after this time (ISO 8601 / RFC 3339) |
| `limit` | query | integer | No | Maximum number of log entries to return (default: 100, max: 1000). A page may return up to two entries more than `limit`: the in-band truncation notice and the in-progress-log notice do not count against it. |
| `cursor` | query | string | No | Opaque cursor token from previous response's `nextCursor` for pagination |
| `next` | query | string | No | Deprecated alias of `cursor`. Sending both `cursor` and `next` is a 400. |

### Responses

**200** - Simulation logs

```json
{
  "logs": [
    {
      "timestamp": "2024-01-15T10:30:00Z",
      "level": "debug",
      "component": "string",
      "message": "string"
    }
  ],
  "pagination": {
    "count": 1,
    "hasMore": true,
    "nextCursor": "string"
  }
}
```

**400** - Bad Request - Invalid simulation ID format, invalid `since` timestamp, invalid `level` or `component`, or invalid pagination cursor

**404** - Simulation not found

**500** - Internal server error

**503** - Service Unavailable - The simulation's state could not be read from its backend: the backend's database is not configured, or it gave the read no connection within the read's time budget. The first persists until the backend is configured; the second usually clears on its own. The response body does not distinguish them, so a client should retry with backoff under a bounded attempt count rather than indefinitely.

**504** - Gateway Timeout - Reading the simulation's state from its backend's database exceeded the read's time budget. The request may be retried.

---
