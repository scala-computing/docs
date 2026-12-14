---
title: "Workload Metadata"
description: "workloadMetadata describes the workload a traceset was captured from. You send it when you request upload URLs (POST /api/v1/tracesets/upload-url), and GET..."
---

`workloadMetadata` describes the workload a traceset was captured from. You send it when you request upload URLs (`POST /api/v1/tracesets/upload-url`), and `GET /api/v1/tracesets/{id}` returns it as stored. This page describes it on upload, where its schema is `UploadWorkloadMetadata` in the [OpenAPI description](./api-reference/openapi.json). Clients generated from an earlier version of the OpenAPI description name this type `WorkloadMetadata`; the JSON is the same.

The schema describes the members that declare the traceset's rank count: `shape.rankCount` and the `parallelism` degrees. Every member is optional. The object may also carry descriptive members (see [Descriptive members](#descriptive-members)). Upload stores and returns the whole object as given, up to 65,536 bytes when serialized, and validates only the rank-count members.

## Declaring the rank count

An upload that contains `primary` trace files must declare its rank count in one of two ways, or both:

- **`shape.rankCount`**: the total rank count.
- **`parallelism`**: the degrees `dp`, `tp`, `sp`, `ep` and `pp`. The rank count is their product, and an absent degree counts as 1. Other degrees, such as `cp` and `fsdp`, may be given but are not factors, and upload does not check them.

The rules:

- Each of `shape.rankCount`, `dp`, `tp`, `sp`, `ep` and `pp` that you give must be a whole number of at least 1. `0`, `-1`, `2.0` and `"4"` are refused.
- When both forms are given, `shape.rankCount` must equal the product.
- The rank count must not exceed 2,147,483,647.
- JSON `null` counts as absent, for `shape`, `parallelism` and each value inside them.
- A `parallelism` object that holds none of `dp`, `tp`, `sp`, `ep` and `pp` declares nothing.
- The key is `rankCount`. A `shape.rank_count` is not read as a declaration.

Declaring `shape.rankCount` alone is enough; the parallelism degrees are optional.

The product treats each of `dp`, `tp`, `sp`, `ep` and `pp` as an independent factor of the rank count. Some training frameworks count an axis differently, for example expert parallelism within data parallelism, sequence parallelism within the tensor-parallel group, or context parallelism as a factor of the rank count. When your rank count is not this product, declare `shape.rankCount`, and give degrees only if their product equals it.

An upload of supporting files only (no `primary` file) does not need a rank count.

The traceset reports its rank count as `rankCountDerived` on `GET /api/v1/tracesets/{id}`. A rank count cannot be changed after upload.

## Members

| Member | Type | Description |
|---|---|---|
| `shape` | `WorkloadShape` or null | Workload scale (below) |
| `parallelism` | `WorkloadParallelism` or null | Parallelism degrees (below) |

### `WorkloadShape`

| Member | Type | Description |
|---|---|---|
| `rankCount` | integer, 1 to 2,147,483,647, or null | Total rank count. When parallelism degrees are also given, their product must equal it |

Other members of `shape` are stored and returned as given.

### `WorkloadParallelism`

| Member | Type | Description |
|---|---|---|
| `dp` | integer, at least 1, or null | Data parallelism degree: the number of data-parallel ranks, each processing its own share of the global batch and synchronizing gradients with the others. Without FSDP each holds a full replica of the model; with `fsdp`, each group of `fsdp` of them holds one replica between them, so there are `dp` ÷ `fsdp` replicas |
| `tp` | integer, at least 1, or null | Tensor parallelism degree: the number of ranks that split each layer's weight matrices, and the layer's computation, between them |
| `sp` | integer, at least 1, or null | Sequence parallelism degree: the number of ranks that split each input sequence along its length |
| `ep` | integer, at least 1, or null | Expert parallelism degree: the number of ranks a mixture-of-experts (MoE) model's experts are distributed across, each rank holding a subset of the experts and exchanging tokens with the others |
| `pp` | integer, at least 1, or null | Pipeline parallelism degree: the number of pipeline stages, each a contiguous group of the model's layers on its own ranks, that microbatches pass through in turn |

Other members of `parallelism`, such as `cp` and `fsdp`, are stored and returned as given. Upload does not check them. Neither is a factor of the product:

- **`cp`**, the context parallelism degree: the number of ranks that split the attention computation over a long sequence's context.
- **`fsdp`**, the fully sharded data parallel (FSDP) degree: the number of data-parallel ranks the model's parameters, gradients and optimizer state are sharded across. It divides `dp` rather than adding ranks.

## Descriptive members

`workloadMetadata` may also describe the workload, for example its family, name, precision or accelerator. Upload does not read these members: it stores and returns them as given, whatever their spelling. The schema does not describe them yet, because the platform does not spell them consistently. The traceset list's workload filters (`workloadFamily`, `executionKind`, `computeModel`, `paramCountMin`, `paramCountMax` and `metadataFilter` on `GET /api/v1/tracesets`) read these members in either spelling: `workloadFamily` or `workload_family`, `shape.paramCount` or `shape.param_count`, and so on. If a member is present in both spellings with different values, a filter on either value finds the traceset; the parameter-count range reads `shape.paramCount` when it holds a value and `shape.param_count` otherwise, and leaves out a traceset whose count is not an integer. Declare the rank count itself in the camelCase spellings above: upload reads it that way, and a `shape.rank_count` does not count as a declaration.

## Example

A 256-rank trace, declared both ways (32 × 8 × 1 = 256):

```bash
curl -X POST https://api.scalacomputing.com/api/v1/tracesets/upload-url \
  -H "Authorization: Bearer $SCALA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "GPT training, 256 ranks",
    "files": [
      { "name": "traces.zip", "size": 1048576, "role": "primary" }
    ],
    "workloadMetadata": {
      "parallelism": { "dp": 32, "tp": 8, "pp": 1 },
      "shape": { "rankCount": 256 }
    }
  }'
```

## Errors

`POST /api/v1/tracesets/upload-url` answers `400` before issuing any upload URL when:

- the upload has `primary` files and declares no rank count: `Uploads with primary trace files must declare a rank count: set workloadMetadata.shape.rankCount, or workloadMetadata.parallelism degrees (dp, tp, sp, ep, pp)`;
- a rank-count value is not a whole number of at least 1, naming the member and the value;
- `shape.rankCount` and the parallelism product differ, naming both;
- the rank count exceeds 2,147,483,647;
- `workloadMetadata`, `shape` or `parallelism` is neither an object nor null;
- `workloadMetadata` is larger than 65,536 bytes when serialized.
