---
title: "Download record files in bulk"
description: "Every simulation's record files can be listed and downloaded in full. This page shows how to page through the list, download every file safely, and choose..."
---

Every simulation's record files can be listed and downloaded in full. This page shows how to page through the list, download every file safely, and choose between CSV and Parquet.

[Simulation output files](../simulation-output-files.md) describes what each record file holds and its columns. To get statistics without downloading the files, see [Request computed results](./computed-results.md).

## List the files

`GET /api/v1/simulations/{sim_id}/results` returns one page of the simulation's files. In the examples, replace `{sim_id}` with your simulation's ID.

```bash
curl -s "https://api.scalacomputing.com/api/v1/simulations/{sim_id}/results?type=csv&limit=100" \
  -H "Authorization: Bearer $SCALA_API_TOKEN"
```

| Parameter | Values | Default |
|---|---|---|
| `type` | `csv`, `parquet`, `json`, `log`, `pcap`, `state` or `unknown` | Every type |
| `limit` | Files per page, from 1 to 100. A larger value returns 100. | `100` |
| `cursor` | The `pagination.nextCursor` of the previous page | The first page |
| `sort` | `createdAt` (when the file was written) or `size` | `createdAt` |
| `order` | `asc` or `desc` | `desc` |

`next` is an older name for `cursor`, and still works. Don't send both. `metrics` is accepted but doesn't filter the list.

The response:

| Field | Meaning |
|---|---|
| `simulationId` | The simulation |
| `duration` | The run's elapsed time |
| `files` | This page's files |
| `pagination.count` | Files on this page |
| `pagination.hasMore` | `true` when another page follows |
| `pagination.nextCursor` | The cursor for the next page. Present only when `hasMore` is `true`. |

Each entry in `files`:

| Field | Meaning |
|---|---|
| `name` | The file's path within the simulation's results, such as `sim_3K9VG9B0TZrUrvmv9lfDopnDAMF-nd-stats-0.csv`. Files in a subdirectory include it, such as `post-annotated/trace.0.json`. |
| `type` | The file type, from the name's extension |
| `size` | The file's size in bytes, as a string |
| `downloadUrl` | A link to the file, valid for 15 minutes |

Files of the same `createdAt` or `size` are ordered by name, so the order is stable from one request to the next.

### Page through every file

Keep the same `type`, `sort` and `order` on every page, and pass each page's `nextCursor` until `hasMore` is `false`. A large run writes one file per record per simulator process, so expect many pages.

If a file named by your cursor disappears from the list, the next request returns `400`. A cursor also expires 24 hours after its page was returned, and an expired cursor returns `400` too. In either case, start the listing again from the first page.

A listing taken while the simulation is still writing files can miss files written during it: in the default newest-first order, a newer file sorts ahead of the page you're on. List again once the run's results are settled.

## Download the files

Each file's `downloadUrl` works for 15 minutes. A download that has started finishes even if the link expires meanwhile. Don't send your `Authorization` header to the link; it carries its own permission.

To get a new link for one file, ask for it by name:

```bash
curl -s "https://api.scalacomputing.com/api/v1/simulations/{sim_id}/results/download-url?fileName={file_name}" \
  -H "Authorization: Bearer $SCALA_API_TOKEN"
```

Replace `{file_name}` with the file's `name`, URL-encoded when it has a subdirectory. The response:

| Field | Meaning |
|---|---|
| `simulationId` | The simulation the file belongs to |
| `fileName` | The name you asked for |
| `downloadUrl` | A new link, valid for 15 minutes |
| `expiresAt` | When the link expires |
| `contentType` | The file's media type |
| `sizeBytes` | The file's size in bytes |
| `checksum` | A checksum of the whole file, when one is available: `md5:` followed by 32 lowercase hex digits, or `crc64nvme:` followed by the file's CRC-64/NVME value as 8 big-endian bytes in base64url without padding. Use it to check the download is complete and intact. |

The endpoint also accepts `metrics` and `type`, which are reserved and have no effect.

### Save files safely

A file's `name` can contain `/`. Don't join it to a local directory as it stands. Check first that no part between slashes is empty, `.` or `..`, which also refuses a name that starts or ends with `/`, and that it contains no `\` or `:`, which Windows reads as a path separator or a drive. Check the name as it arrives, before any path library normalizes it. Then check that the joined path, resolved, is still inside your directory. Keep the subdirectories, since two files in different subdirectories can share a last segment.

Write each download to a new temporary file in the same directory, one that no other file or download can be using, and move it into place only after its size matches and, when the platform supplies a checksum, the checksum matches too. Then a failed download never replaces a good copy.

### A complete script

This script downloads every CSV file of a simulation into a directory. It lists every file before it downloads any, so no listing cursor has to last while files download. It needs Python 3.9 or later and the `requests` package, and reads your API base URL from `API_BASE`, as set in the [Quickstart](../examples/quickstart.md#setup), or uses the production URL when that's unset. It asks for a fresh link for each file, and checks each file's size, and its MD5 or CRC-64/NVME checksum when one is supplied. A few file names, such as names with characters other than printable ASCII, can be listed but not requested by name. For those, it lists the files again for a fresh link, which comes with no checksum, so only the size is checked.

Computing CRC-64/NVME in pure Python, as the script does, is slow on large files. A compiled CRC-64/NVME library gives the same value faster.

```python
import base64
import hashlib
import os
import pathlib
import tempfile

import requests

BASE_URL = os.environ.get("API_BASE", "https://api.scalacomputing.com/api/v1").rstrip("/")
HEADERS = {"Authorization": f"Bearer {os.environ['SCALA_API_TOKEN']}"}

# CRC-64/NVME, the algorithm behind a `crc64nvme:` checksum.
CRC64_TABLE = []
for value in range(256):
    for _ in range(8):
        value = (value >> 1) ^ (0x9A6C9329AC4BC9B5 if value & 1 else 0)
    CRC64_TABLE.append(value)


def crc64nvme_update(crc, data):
    for byte in data:
        crc = CRC64_TABLE[(crc ^ byte) & 0xFF] ^ (crc >> 8)
    return crc


def list_files(sim_id, file_type="csv"):
    params = {"type": file_type, "limit": 100}
    while True:
        page = requests.get(f"{BASE_URL}/simulations/{sim_id}/results",
                            params=params, headers=HEADERS, timeout=60)
        page.raise_for_status()
        body = page.json()
        yield from body.get("files", [])
        if not body["pagination"]["hasMore"]:
            return
        params["cursor"] = body["pagination"]["nextCursor"]


def safe_path(root, name):
    parts = name.split("/")
    if any(part in ("", ".", "..") or "\\" in part or ":" in part for part in parts):
        raise ValueError(f"unsafe file name: {name}")
    target = root.joinpath(*parts)
    if not target.resolve().is_relative_to(root.resolve()):
        raise ValueError(f"unsafe file name: {name}")
    return target


def link_for(sim_id, entry):
    """A fresh link, with the file's size and checksum when the platform has them."""
    info = requests.get(f"{BASE_URL}/simulations/{sim_id}/results/download-url",
                        params={"fileName": entry["name"]}, headers=HEADERS, timeout=60)
    if info.status_code != 400:
        info.raise_for_status()
        return info.json()
    # Listed, but not requestable by name: list again for a fresh link, which has no checksum.
    fresh = next((e for e in list_files(sim_id) if e["name"] == entry["name"]), None)
    if fresh is None:
        raise IOError(f"{entry['name']} is no longer listed")
    return {"downloadUrl": fresh["downloadUrl"], "sizeBytes": fresh["size"]}


def download_all(sim_id, root):
    root = pathlib.Path(root)
    entries = list(list_files(sim_id))  # every page first: a cursor expires 24 hours after its page
    for entry in entries:
        target = safe_path(root, entry["name"])
        target.parent.mkdir(parents=True, exist_ok=True)
        info = link_for(sim_id, entry)
        checksum = info.get("checksum", "")

        fd, partial = tempfile.mkstemp(dir=target.parent, prefix=f".{target.name}.", suffix=".part")
        try:
            size, md5, crc = 0, hashlib.md5(), 0xFFFFFFFFFFFFFFFF
            with os.fdopen(fd, "wb") as out, \
                    requests.get(info["downloadUrl"], stream=True, timeout=300) as response:
                response.raise_for_status()
                for chunk in response.iter_content(chunk_size=1 << 20):
                    out.write(chunk)
                    size += len(chunk)
                    md5.update(chunk)
                    if checksum.startswith("crc64nvme:"):
                        crc = crc64nvme_update(crc, chunk)

            intact = size == int(info["sizeBytes"])
            if checksum.startswith("md5:"):
                intact = intact and md5.hexdigest() == checksum[len("md5:"):]
            elif checksum.startswith("crc64nvme:"):
                digest = (crc ^ 0xFFFFFFFFFFFFFFFF).to_bytes(8, "big")
                encoded = base64.urlsafe_b64encode(digest).rstrip(b"=").decode()
                intact = intact and encoded == checksum[len("crc64nvme:"):]
            if not intact:
                raise IOError(f"incomplete or corrupt download: {entry['name']}")
            os.replace(partial, target)
        finally:
            if os.path.exists(partial):
                os.unlink(partial)


download_all(os.environ["SIM_ID"], "results")
```

## CSV or Parquet

Every record is written as CSV, one file per simulator process: `{simulation}-{record}-{shard-index}.csv`. Two Chakra workload records are the exception, with one file per run: the collective statistics, `{simulation}-chakra-comm-collective-percentiles-stats-0.csv`, and the rank placement, `chakra-mapping`, which only the first process writes. [File naming convention](../simulation-output-files.md#file-naming-convention) explains the parts of the name.

Where Parquet conversion is turned on, the platform also converts a record's CSV files to Parquet, for some records only. It writes them when a run on the optimized execution path finishes. Runs on the standard path, runs on a platform without Parquet conversion, and runs that finished before platform release 0.1.3847 list CSV files only. Converted files are listed with `type` `parquet`, under the `derived-parquet/` directory. A record's Parquet files are listed only when they're complete: when they cover every one of its CSV files and match them. Until then, they're left out of the list. A record with no Parquet files in the list is available as CSV only.

| | CSV | Parquet |
|---|---|---|
| Columns | Every column the simulator wrote, as written | Every column of the CSV. The columns the platform knows get their types, and any other column is text. |
| A header-only file | Listed | No Parquet file |
| Always available | Yes | Only when the conversion is complete |

Use CSV when you need each value exactly as the simulator wrote it. Use Parquet for faster loading with typed columns.

## Other files

A simulation also writes JSON reports, logs and, when turned on, packet captures and saved state. [Simulation output files](../simulation-output-files.md#file-types-overview) lists them. Use `type` to list one kind at a time.
