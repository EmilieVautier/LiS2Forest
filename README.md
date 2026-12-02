<div align="center">

<!-- Replace with your banner: assets/banner.png (e.g. a LiDAR HD forest point cloud next to a Sentinel-2 time series) -->
<img src="assets/banner.png" alt="LiS2Forest banner" width="100%">

# 🌲 LiS2Forest

**A national-scale, multi-modal and multi-temporal benchmark for operational forest analysis**
**from airborne LiDAR HD, Sentinel-2 time series and National Forest Inventory plots**

[![NeurIPS 2026 – REO-2](https://img.shields.io/badge/NeurIPS%202026-REO--2%20Workshop-6f42c1)](https://neurips.cc/virtual/2026/157080)
[![arXiv FLORA](https://img.shields.io/badge/arXiv-2606.32023-b31b1b.svg)](https://arxiv.org/abs/2606.32023)
[![Data](https://img.shields.io/badge/Data-coming%20soon-lightgrey)](#-download)
[![License](https://img.shields.io/badge/License-TBD-lightgrey)](#-license)

[**Paper**](https://neurips.cc/virtual/2026/157080) ·
[**Download**](#-download) ·
[**Tasks**](#-benchmark-tasks) ·
[**Baselines**](#-baselines) ·
[**Quick start**](#-quick-start) ·
[**Citation**](#-citation)

</div>

---

## 📌 Overview

**LiS2Forest** combines three complementary data sources over mainland France:

- 🛩️ **Airborne LiDAR point clouds** from the French national **LiDAR HD** programme,
- 🛰️ **Sentinel-2 time series** (one year of monthly observations per plot),
- 🌳 **National Forest Inventory (NFI) field measurements** as ground truth.

Its distinctive feature is **multi-temporality**: LiDAR HD acquisition blocks overlap, so the same forest is often
captured **twice or more**, by different sensors, providers and seasons (leaf-on / leaf-off). LiS2Forest exploits these
overlap zones to provide both a **large unlabeled set of paired point clouds** and a **labeled overlap subset**, which
makes it possible to evaluate not only *how accurate* a model is, but also *how stable* its predictions are across
acquisitions of the same forest.

## 📊 LiS2Forest in numbers

| | |
|---|---|
| 🌳 **NFI plots** | **29,429** plots across mainland France |
| 🎯 **Targets** | 6 forest structural attributes: dominant height, total volume, broadleaf volume, coniferous volume, basal area, stem density |
| 🏷️ **Classes** | forest type (4 classes) and LiDAR phenology (leaf-off, leaf-start, leaf-on, leaf-shut) |
| 🔁 **Labeled overlap subset** | **3,107** NFI plots acquired by ≥ 2 LiDAR flights (**6,645** point clouds) |
| 🔗 **Unlabeled multi-temporal pairs** | **73,296** pairs from **51,936** locations (**146,626** point clouds, 60 m × 60 m) |
| 🌲 **Forest types (pairs)** | FF1 broadleaf · FF2 coniferous · FF31 mixed broadleaf-dominant · FF32 mixed conifer-dominant |
| 🛰️ **Sentinel-2** | annual time series aligned on each plot |

## 🗂️ Sub-datasets

### `LiS2Forest_NFI` – labeled plots
One normalized LiDAR point cloud per plot and acquisition (30 m × 30 m around the NFI plot centre), the plot
Sentinel-2 time series, auxiliary context variables and the six NFI attributes. An **official train / val / test split**
is provided; **all acquisitions of a given plot belong to the same split** (no leakage across acquisitions).

### `LiS2Forest_MT` – multi-temporal pairs (unlabeled)
<p align="center">
  <img src="assets/phenologie_saisons.gif" width="420" alt="Même forêt, quatre acquisitions LiDAR HD au fil des saisons">
</p>

<table align="center">
  <tr>
    <td align="center"><img src="assets/plot_hiver_3D_cropped.png" width="190"><br><b>Hiver</b><br><sub>leaf off</sub></td>
    <td align="center"><img src="assets/plot_printemps_3D_cropped.png" width="190"><br><b>Printemps</b><br><sub>leaf start</sub></td>
    <td align="center"><img src="assets/plot_ete_3D_cropped.png" width="190"><br><b>Été</b><br><sub>leaf on</sub></td>
    <td align="center"><img src="assets/plot_automne_3D_cropped.png" width="190"><br><b>Automne</b><br><sub>leaf shut</sub></td>
  </tr>
</table>

<p align="center"><i>The same 10 m × 10 m forest patch captured by four LiDAR HD flights at different phenological stages.
Ground and stems stay put; the canopy signal changes with leaf presence.</i></p>
Pairs of point clouds of the **same 60 m × 60 m forest square** acquired at two different dates. Each pair is described
by a `ConfigCode`:

```
ConfigCode = <phenology code><growth periods><same sensor><same provider>
             e.g. 0011 = leaf-off / leaf-off, 0 growth period, same sensor, same provider
```

| Field | Meaning |
|---|---|
| phenology code (0–16) | combination of phenologies of the two flights (e.g. 0 = leaf-off/leaf-off, 1 = leaf-on/leaf-on, 2 = leaf-off/leaf-on) |
| growth periods | number of growing seasons between the two flights |
| same sensor / same provider | 1 if both flights share the sensor / the acquisition provider |

Each pair folder also contains a metadata CSV (flight parameters, scan angle, pulse frequency, days between
acquisitions, …). Squares overlapping validation / test NFI plots are excluded to avoid leakage.

## 🧪 Benchmark tasks

| # | Task | Data | Metric |
|---|---|---|---|
| 1 | **Regression** of the 6 forest structural attributes | `LiS2Forest_NFI` | rRMSE (%), R² |
| 2 | **Classification** of forest type and phenology | `LiS2Forest_NFI` | OA, weighted F1, mIoU |
| 3 | **Self-supervised regression** under limited supervision | `LiS2Forest_MT` + 10 / 25 / 100 % of `LiS2Forest_NFI` | rRMSE (%) |
| 4 | **Cross-acquisition plot matching** | overlap subsets | matching accuracy / inter-acquisition consistency |

## 📈 Baselines

> Untuned baselines from the paper. Lower rRMSE is better.

| Model | Inputs | H0 | Volume | Vol. broadleaf | Vol. coniferous | Basal area | Density |
|---|---|---|---|---|---|---|---|
| OCNN-HRNet | LiDAR | – | – | – | – | – | – |
| OCNN-HRNet + cross-attention | LiDAR + S2 + context | – | – | – | – | – | – |

**Inter-acquisition stability** (task 4): mean relative difference between the predictions of two flights of the same
forest. *To be completed.*

Contributions are welcome: open an issue or a pull request with your results on the official test split.

## 📥 Download

> 🚧 The datasets will be released soon. Links will be added here.

| Sub-dataset | Content | Size | Link |
|---|---|---|---|
| `LiS2Forest_NFI` | point clouds, Sentinel-2, metadata, splits | – | *coming soon* |
| `LiS2Forest_MT` | paired point clouds + pair metadata | ≈ 8 GB | *coming soon* |
| Toy subset | a few hundred plots and pairs to test pipelines | – | *coming soon* |

## 📁 Data structure

```
LiS2Forest/
├── LiS2Forest_NFI/
│   ├── lidar/                 <npp>_<block>_cropped_normalized.laz
│   ├── sentinel2/             per-plot Sentinel-2 time series
│   ├── metadata.csv           targets, forest type, phenology, acquisition date, context variables
│   └── splits/                train.csv · val.csv · test.csv
├── LiS2Forest_NFI_overlap/
│   └── splits/                train.csv · val.csv · test.csv (plots with ≥ 2 acquisitions)
└── LiS2Forest_MT/
    └── <TFV>/<ConfigCode>/<pair_id>/
        ├── <pair_id>_<block>_cl<i>_cl<j>.laz      one file per acquisition
        └── <pair_id>_overlap_info.csv             flight and pair metadata
```

**Pre-processing.** Heights are normalized with a TIN on ground points (class 2), isolated points are removed
(statistical outlier removal before and after normalization) and points are restricted to −2 m ≤ Z ≤ 60 m.

## 🚀 Quick start

```python
import laspy, pandas as pd

# One labeled plot
meta = pd.read_csv("LiS2Forest_NFI/metadata.csv")
row = meta.iloc[0]
las = laspy.read(f"LiS2Forest_NFI/lidar/{row.plot_id}_cropped_normalized.laz")
print(row.plot_id, len(las.points), "points | H0 =", row.H0_wac, "m")

# One multi-temporal pair
import glob
pair_dir = sorted(glob.glob("LiS2Forest_MT/FF1/0011/*/"))[0]
pair = sorted(glob.glob(pair_dir + "*.laz"))
a, b = laspy.read(pair[0]), laspy.read(pair[1])
print("same forest, two flights:", len(a.points), "vs", len(b.points), "points")
```

## 📝 Citation

If you use LiS2Forest, please cite:

```bibtex
@inproceedings{vautier2026lis2forest,
  title     = {LiS2Forest: a multi-modal and multi-temporal dataset for benchmarking operational forest analysis},
  author    = {Vautier, Emilie and Mallet, Cl{\'e}ment and Vega, C{\'e}dric},
  booktitle = {NeurIPS 2026 Workshop on Advances in Representation Learning for Earth Observation (REO-2)},
  year      = {2026}
}

@article{vautier2026flora,
  title   = {FLORA: A deep learning approach to predict forest attributes from heterogeneous LiDAR data},
  author  = {Vautier, Emilie and Mallet, Cl{\'e}ment and Vega, C{\'e}dric},
  journal = {arXiv preprint arXiv:2606.32023},
  year    = {2026}
}
```

## ⚖️ License

*To be defined* (e.g. Etalab Open Licence 2.0, as for other IGN datasets). Please also respect the licences of the
source data (LiDAR HD, Sentinel-2 / Copernicus, NFI).

## 🙏 Acknowledgements

This work relies on the **LiDAR HD** programme and the **National Forest Inventory** of the French National Institute of
Geographic and Forest Information (**IGN**), and on **Copernicus Sentinel-2** data. It was carried out at
**IGN – LASTIG** and **LIF**.

## 📬 Contact

Emilie Vautier – *email to add* · Open an issue for questions about the data or the benchmark.
