---
title: "API Reference"
description: "This section provides detailed documentation for all Network Simulation API endpoints."
---

This section provides detailed documentation for all Network Simulation API endpoints.

{/* AUTO-GENERATED CONTENT - DO NOT EDIT MANUALLY */}
{/* Generated from OpenAPI spec by generate-api-reference.py */}

## Endpoints Overview

| Tag | Description | Endpoints |
|-----|-------------|-----------|
| [Charts](./charts.md) | Chart definitions served to the simulation UI. A deployment that doesn't offer them answers with 404. | 1 |
| [Components](./components.md) | Component schema discovery | 2 |
| [Configurations](./configurations.md) | Workload configuration management | 35 |
| Health | Health and monitoring endpoints | 2 |
| [Mapping-Files](./mapping-files.md) | Chakra mapping files. The six mapping-file resource operations aren't offered on every deployment; the two configuration attach and detach operations are always offered. | 8 |
| [Models](./models.md) | Model catalog and discovery | 3 |
| [Simple](./simple.md) | Simple collective-operation simulation | 3 |
| [Simulations](./simulations.md) | Simulation execution and results | 14 |
| [Templates](./templates.md) | Curated example configurations | 4 |
| [Topology](./topology.md) | Real-time topology validation | 1 |
| [Tracesets](./tracesets.md) | Trace file management. A deployment that doesn't offer tracesets answers these operations with 404. | 7 |
| [Users](./users.md) | Platform users: the caller's own user and profile, the caller's script tokens, and the administrator's list, add, disable, re-enable and password reset. | 10 |
| [Workspaces](./workspaces.md) | Workspace management | 2 |

## Common Patterns

### Pagination

List endpoints return paginated results. Use the `limit` and `next` parameters:

```bash
# First page
GET /api/v1/workspaces?limit=50

# Next page
GET /api/v1/workspaces?limit=50&next=<cursor>
```

### Error Responses

All errors follow a consistent format:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message"
  }
}
```

### Authentication

All endpoints require bearer token authentication:

```bash
curl -H "Authorization: Bearer YOUR_TOKEN" ...
```
