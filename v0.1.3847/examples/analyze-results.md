---
title: "Analyze simulation results"
description: "This example analyzes one finished simulation from start to finish, in Python. You list the run's record files, read its network summary, plot its fabric..."
---

This example analyzes one finished simulation from start to finish, in Python. You list the run's record files, read its network summary, plot its fabric uplink throughput, rebuild its link-utilization heat map, find its worst ports, and, optionally, compare it with a variant.

Each step names the web-app chart that shows the same result, so you can check your output against it. [Charts in the web app](../results/chart-catalog.md) gives the request behind every chart.

## Before you start

You need:

- A finished simulation, such as the one from the [Quickstart](./quickstart.md). Steps 1 to 6 need only this one. A run's results are settled 60 minutes after it ends. [When results are available](../results/computed-results.md#when-results-are-available) explains why.
- For the optional comparison in step 7, a second simulation that differs from the first in one setting. [Running a Simulation](./run-simulation.md) shows how to change a configuration, validate it and start another run.
- Python 3 with five packages:

  ```bash
  pip install requests zstandard pandas matplotlib numpy
  ```

- Your API token, your API base URL and the simulation's ID, in the environment. Keep `SCALA_API_TOKEN` and `API_BASE` from the Quickstart, and set `SIM_ID` to the `id` in the response that started your simulation:

  ```bash
  export SCALA_API_TOKEN="your-token-here"
  export API_BASE="https://api.scalacomputing.com/api/v1"
  export SIM_ID="sim_3K9VG9B0TZrUrvmv9lfDopnDAMF"
  ```

See [Authentication](../authentication.md) for how to get a token.

## 1. Set up the helper

Save the helper in [A Python helper](../results/computed-results.md#a-python-helper) as `scala_results.py`, next to your script. Its `fetch_result` function requests a computed result, downloads and decompresses it, and returns it with the list of parameters the platform ignored.

Start your script, `analyze_results.py`, with the code below. Add each later step's code to the end of the same script, and run it with `python3 analyze_results.py`.

```python
import collections
import os

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import requests

from scala_results import BASE_URL, TOKEN, NotReady, fetch_result

SIM_ID = os.environ["SIM_ID"]
HEADERS = {"Authorization": f"Bearer {TOKEN}"}
```

## 2. List the record files

Page through the run's files and count them by type:

```python
def list_files(sim_id):
    params = {"limit": 100}
    while True:
        page = requests.get(f"{BASE_URL}/simulations/{sim_id}/results",
                            params=params, headers=HEADERS, timeout=60)
        if page.status_code == 404:
            raise SystemExit("No result files are listed. Check SIM_ID, or try again later.")
        page.raise_for_status()
        body = page.json()
        yield from body.get("files", [])
        if not body["pagination"]["hasMore"]:
            return
        params["cursor"] = body["pagination"]["nextCursor"]


files = list(list_files(SIM_ID))
print(collections.Counter(entry["type"] for entry in files))
```

Each CSV file holds one record from one simulator process. [Simulation output files](../simulation-output-files.md) describes each record's columns, and [Download record files in bulk](../results/download-files.md) has a script that downloads every CSV file.

The steps below don't download any record file. They ask the platform for computed results instead.

## 3. Read the network summary

Request the `nd-stats` summary and print its headline figures:

```python
try:
    summary, _ = fetch_result(SIM_ID, "nd-stats")
except NotReady as error:
    raise SystemExit(f"No network results: {error}")

network = summary.get("network")
if network is None:
    raise SystemExit("The run recorded no network statistics.")
throughput = network["throughput"]
print(f"Average throughput {throughput['avgGbps']:.1f} Gbps, "
      f"p99 {throughput['p99Gbps']:.1f} Gbps, peak {throughput['maxGbps']:.1f} Gbps")
print(f"Drop rate {network['dropRate']:.4%}")

for tier, stats in sorted(network.get("byTier", {}).items()):
    print(f"{tier:<4} packets {stats['totalPackets']:>14,}  drop rate {stats['dropRate']:.4%}  "
          f"peak {stats['throughput']['maxGbps']:.1f} Gbps")
```

The throughput figures leave out idle samples, so they describe the traffic that moved, not the average load. [Network](../results/summary.md#network) explains each figure.

In the web app: **Network interface statistics by tier** (`S7`), on the Summary tab, shows the per-tier figures. The run-wide figures are those of **Network throughput** (`S1`) and **Packet drop rate** (`S2`), which the web app doesn't currently show on a completed run's Summary tab.

## 4. Plot fabric uplink throughput

Request the `nd-stats` time series for the fabric tier's uplinks, and plot the transmit rate as a band from the slowest port to the fastest, with the mean:

```python
series, ignored = fetch_result(SIM_ID, "nd-stats", mode="timeSeries",
                               tier="fsw", uldl="ul", nicType="scaleOut")
if ignored:
    print("Ignored parameters:", ignored)

groups = series["groups"]
if not groups or not groups[0]["times"]:
    print("The run recorded no fabric uplink traffic, so there's nothing to plot.")
else:
    group = groups[0]
    frame = pd.DataFrame(group["columns"], index=pd.Index(group["times"], name="timeSec"))

    fig, ax = plt.subplots(figsize=(10, 4))
    ax.fill_between(frame.index, frame["txRateMinGbps"], frame["txRateMaxGbps"],
                    alpha=0.3, label="Slowest to fastest port")
    ax.plot(frame.index, frame["txRateMeanGbps"], label="Mean across ports")
    ax.set_xlabel("Simulation time (s)")
    ax.set_ylabel("Transmit rate (Gbps)")
    ax.legend()
    fig.savefig("fabric-uplink-throughput.png", dpi=150)
```

A wide band means the fabric uplinks carried uneven loads. When `group["downsampledFrom"]` isn't `None`, the series was [downsampled](../results/time-series.md#downsampling) to fit, and still keeps each stretch's peaks and dips.

In the web app: **Scale-out throughput** (`TU2`) on the Throughput & utilization tab, with **Tier** set to **Fabric (FSW)**, **Direction** to **Uplink** and **TX/RX** to **TX**. At a single switch tier, the chart is titled **Throughput**.

## 5. Rebuild the link-utilization heat map

Request the fabric tier's link-utilization bands, and turn the cells into a grid of shares: one row per band, one column per stretch of time.

```python
bins, _ = fetch_result(SIM_ID, "nd-stats", mode="utilizationBins",
                       tier="fsw", nicType="scaleOut")

columns = bins["columns"]
if not bins["scopesMerged"] or not columns:
    print("The run has no fabric scale-out links or report times, so there's no heat map to draw.")
else:
    column_index = {column["timeSec"]: i for i, column in enumerate(columns)}
    lower_edges = bins["binEdgesPct"][:-1]

    grid = np.zeros((len(lower_edges), len(columns)))
    for cell in bins["cells"]:
        if cell["txrx"] != "tx":
            continue
        i = column_index[cell["timeSec"]]
        column = columns[i]
        share = round(cell["interfaces"] * column["ticks"]) / column["rows"] if column["rows"] else 0
        grid[lower_edges.index(cell["binLowerPct"]), i] = share

    # Place each column as TU1 does: centered between its first and last report time, and
    # reaching halfway to its neighbors. A column's report interval is the gap to the next
    # column divided by its ticks; the last column takes the previous column's interval.
    def report_interval(i):
        if i + 1 < len(columns):
            return (columns[i + 1]["timeSec"] - columns[i]["timeSec"]) / columns[i]["ticks"]
        if i > 0:
            return (columns[i]["timeSec"] - columns[i - 1]["timeSec"]) / columns[i - 1]["ticks"]
        return 0.0

    centers = [column["timeSec"] + report_interval(i) * (column["ticks"] - 1) / 2
               for i, column in enumerate(columns)]
    if len(centers) > 1:
        middles = [(a + b) / 2 for a, b in zip(centers, centers[1:])]
        time_edges = [2 * centers[0] - middles[0], *middles, 2 * centers[-1] - middles[-1]]
    else:
        half = abs(centers[0]) / 2 or 0.5
        time_edges = [centers[0] - half, centers[0] + half]

    fig, ax = plt.subplots(figsize=(10, 4))
    mesh = ax.pcolormesh(time_edges, bins["binEdgesPct"], grid, shading="flat", vmin=0, vmax=1)
    fig.colorbar(mesh, label="Share of interfaces")
    ax.set_xlabel("Simulation time (s)")
    ax.set_ylabel("Transmit link utilization (%)")
    fig.savefig("fabric-utilization.png", dpi=150)

    if bins["tx"]["meanPct"] is not None:
        print(f"Mean fabric transmit utilization: {bins['tx']['meanPct']:.1f}%")
```

If your topology has no fabric tier, set `tier` in steps 4 and 5 to a tier it has, such as `rsw`.

Weight in the top rows means links ran near capacity. Weight split between the top and bottom rows at the same moment means some links were saturated while others sat idle. [Link utilization](../results/heat-maps.md#link-utilization) describes the document.

In the web app: **Scale-out per-port link utilization** (`TU1`) on the Throughput & utilization tab, with **Tier** set to **Fabric (FSW)** and **TX/RX** to **TX**. At a single switch tier, the chart is titled **Per-port link utilization**.

The printed mean is the transmit figure of **Fabric link utilization** (`S5`). The web app doesn't currently show that chart on a completed run's Summary tab, so this request is the way to read it.

## 6. Find the worst ports

Request the top-ports result and print the severity ranking:

```python
top, _ = fetch_result(SIM_ID, "nd-stats", mode="topPorts", portsPerRanking=10)
print("Ports by class:", top["classCounts"])

for port in top["rankings"]["severity"]["ports"]:
    peaks = ", ".join(f"{row['metric']} {row['peak']:.3g} at {row['peakTimeSec']:.4f} s"
                      for row in port["subRows"] if row["peak"] is not None)
    print(f"{port['rank']:>2}. {port['rowKey']} ({port['tier']}, {port['class']}): {peaks}")
```

The severity ranking puts ports that dropped packets first, then ports paused by PFC, then ports that marked packets with ECN, then ports that only carried load. [Top ports](../results/top-ports.md) describes each measure and ranking.

To look closer at one port, narrow a time series to it with `nodeId` and `ifid`:

```python
ranked = top["rankings"]["severity"]["ports"]
if ranked:
    worst = ranked[0]
    try:
        pfc_series, _ = fetch_result(SIM_ID, "pfc", mode="timeSeries",
                                     nodeId=worst["nodeId"], ifid=worst["ifid"])
    except NotReady:
        print("No PFC series is available for this port.")
```

[Priority flow control](../results/time-series.md#priority-flow-control-pfc) describes the PFC series' columns.

In the web app: **Top ports by severity class** (`S9`), on the Summary tab.

## 7. Compare with a variant

This step is optional. Set `VARIANT_ID` to the second simulation's ID:

```bash
export VARIANT_ID="sim_3K9VH2Q7XnYb1TmKc0aRfWpLsE4"
```

Then compare the two runs, and print the settings that differ and, when the topologies match, the figures that moved most:

```python
VARIANT_ID = os.environ.get("VARIANT_ID")
if VARIANT_ID is None:
    print("Set VARIANT_ID to a second simulation's ID to compare the two runs.")
else:
    response = requests.post(f"{BASE_URL}/simulations/compare", headers=HEADERS, timeout=300,
                             json={"simulationIds": [SIM_ID, VARIANT_ID], "tier": "all"})
    response.raise_for_status()
    comparison = response.json()

    print("Confidence:", comparison["confidence"])
    for change in comparison["diffContext"]["changedParams"]:
        print(f"Changed {change['path']}: {change['baselineValue']} -> {change['comparisonValues'][0]}")

    if comparison["confidence"] == "incomparable":
        print("The topologies differ, so the deltas have no clear meaning. Compare with a run of the same topology.")
    else:
        moved = [delta for delta in comparison["deltas"] if delta["percentChange"][0] is not None]
        moved.sort(key=lambda delta: abs(delta["percentChange"][0]), reverse=True)
        for delta in moved[:10]:
            print(f"{delta['metric']:<9} {delta['fieldPath']:<45} "
                  f"{delta['baseline']:>12.4g} -> {delta['comparisonValues'][0]:>12.4g} "
                  f"({delta['percentChange'][0]:+.1f}%)")
```

Read `confidence` before the deltas:

- `singleChange`: at most one setting differs. With one, it's the only configuration difference that can explain the result differences.
- `multipleChanges`: several settings differ, and any of them could explain a difference.
- `incomparable`: the networks differ in structure, so field-by-field deltas have no clear meaning.

`confidence` looks at the configurations only. Compare runs from the same platform release, since a release can change results too.

The comparison covers the network, PFC and performance summaries. [Compare simulations](../results/compare.md) describes the response.

## Next steps

- [Charts in the web app](../results/chart-catalog.md): the request behind every chart, to reproduce the rest.
- [Time-series results](../results/time-series.md): PFC, transport and switch-buffer series.
- [Request computed results](../results/computed-results.md): every parameter, error and limit.
