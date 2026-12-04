<div align="center">

<!-- Replace with your banner: assets/banner.png (e.g. a LiDAR HD forest point cloud next to a Sentinel-2 time series) -->
<img src="assets/banner.svg" alt="LiS2Forest banner" width="100%">

# 🌲 LiS2Forest

**A national-scale, multi-modal and multi-temporal benchmark for operational forest analysis**
**from airborne LiDAR HD, Sentinel-2 time series and National Forest Inventory plots**

[![NeurIPS 2026 – REO-2](https://img.shields.io/badge/NeurIPS%202026-REO--2%20Workshop-6f42c1)](https://neurips.cc/virtual/2026/157080)
[![arXiv FLORA](https://img.shields.io/badge/arXiv-2606.32023-b31b1b.svg)](https://arxiv.org/abs/2606.32023)
[![Data](https://img.shields.io/badge/Data-coming%20soon-lightgrey)](#-download)


[**Paper**](https://neurips.cc/virtual/2026/157080) ·
[**Download**](#-download) ·
[**Tasks**](#-benchmark-tasks) ·
[**Leaderboard**](#-leaderboard) ·
[**Citation**](#-citation)

</div>

---

## 📌 Overview

**LiS2Forest** combines three complementary data sources over mainland France:

- 🛩️ **Airborne LiDAR point clouds** from the French national **LiDAR HD** programme,
- 🛰️ **Sentinel-2 time series** (one year of monthly observations per plot),
- 🌳 **National Forest Inventory (NFI) field measurements** as ground truth.

<table>
<tr>
<td width="62%" valign="top">

Its distinctive feature is **multi-temporality**: LiDAR HD acquisition blocks overlap, so the same forest is often
captured **twice or more**, by different sensors, providers and seasons (leaf-on / leaf-off). LiS2Forest exploits these
overlap zones to provide both a **large unlabeled set of paired point clouds** and a **labeled overlap subset**, which
makes it possible to evaluate not only *how accurate* a model is, but also *how stable* its predictions are across
acquisitions of the same forest.

</td>
<td width="38%" align="center" valign="middle">
<img src="assets/phenologie_saisons.gif" alt="Seasonal NDVI over France" width="60%">
</td>
</tr>
</table>

## 🎯 Objective: forest attribute models that are robust to acquisition conditions
 
National LiDAR programmes such as LiDAR HD are flown block by block over several years, by different providers and
sensors, and in every season. An operational model must give **the same answer for the same forest, whatever the flight
that captured it**, and say where it can be trusted. LiS2Forest is built to measure this.

<p align="center"><img src="assets/generalization.svg" alt="Domains, generalization, transferability and robustness" width="100%"></p>

## 📊 LiS2Forest in numbers

| | |
|---|---|
| 🌳 **NFI plots** | **29,429** plots across mainland France |
| 🎯 **Targets** | 6 forest structural attributes: dominant height, total volume, broadleaf volume, coniferous volume, basal area, stem density |
| 🏷️ **Classes** | forest type (4 classes) and LiDAR phenology (leaf-off, leaf-start, leaf-on, leaf-shut) |
| 🔁 **Labeled overlap subset** | **3,107** NFI plots acquired by ≥ 2 LiDAR flights (**6,645** point clouds) |
| 🔗 **Unlabeled multi-temporal pairs** | **73,296** pairs from **51,936** locations (**146,626** point clouds, 60 m × 60 m) |
| 🌲 **Forest types (pairs)** | FF1 broadleaf · FF2 coniferous · FF31 mixed broadleaf-dominant · FF32 mixed conifer-dominant |
| 🛰️ **Sentinel-2** | Monthly time series spanning one year, aligned with each plot. |

## 🗂️ Sub-datasets

### `LiS2Forest_NFI` – labeled plots
One normalized LiDAR point cloud per plot and acquisition (30 m × 30 m around the NFI plot centre), the plot
Sentinel-2 time series, auxiliary context variables and the six NFI attributes. An **official train / val / test split**
is provided; **all acquisitions of a given plot belong to the same split** (no leakage across acquisitions).

### `LiS2Forest_MT` – multi-temporal pairs (unlabeled)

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

| # | Task | Data | Metrics |
|---|---|---|---|
| 1 | **Regression** of the 6 forest structural attributes | `LiS2Forest_NFI` | rRMSE (%), R² |
| 2 | **Classification** of forest type and phenology | `LiS2Forest_NFI` | OA, weighted F1, mIoU |
| 3 | **Self-supervised regression** under limited supervision | `LiS2Forest_MT` + `LiS2Forest_NFI` | rRMSE (%) |
| 4 | **Cross-acquisition plot matching** | subsets of `LiS2Forest_MT` | matching accuracy / inter-acquisition consistency |

## 🏆 Leaderboard
 
> ⚠️ **Provisional**: internal split with 5,417 test plots, mean ± standard deviation over seeds. Scores will be
> recomputed on the official release split. Lower is better for rRMSE and stability, higher for matching and
> classification. **Bold** = best score to beat.
 
### Regression of the 6 attributes (`LiS2Forest_NFI`, rRMSE %)
 
| # | Model | Inputs | H0 | Volume | Broadleaf vol. | Conifer vol. | Basal area | Density | Mean |
|---|---|---|---|---|---|---|---|---|---|
| 1 | OCNN-HRNet + cross-attention ([schema](#-reference-model)) | LiDAR + S2 + context | **13.6 ± 0.2** | **38.4 ± 0.4** | **48.2 ± 0.6** | **74.8 ± 0.8** | **34.7 ± 0.1** | **53.5 ± 0.1** | **43.9** |
| 2 | OCNN-HRNet | LiDAR | 14.0 ± 0.1 | 39.6 ± 0.6 | 49.6 ± 0.7 | 79.9 ± 1.6 | 36.6 ± 0.3 | 54.0 ± 0.4 | 45.6 |
 
### Self-supervised pre-training on `LiS2Forest_MT` (fine-tuning on 100 % of the training plots, rRMSE %)
 
| # | Model | Pre-training | H0 | Volume | Broadleaf vol. | Conifer vol. | Basal area | Density | Mean |
|---|---|---|---|---|---|---|---|---|---|
| 1 | OCNN-HRNet + cross-attention | SimSiam on `LiS2Forest_MT` | 13.7 ± 0.2 | **38.2 ± 0.4** | **48.2 ± 0.5** | **74.1 ± 0.6** | **34.6 ± 0.3** | 53.7 ± 0.4 | **43.8** |
| 2 | OCNN-HRNet + cross-attention | none | **13.6 ± 0.2** | 38.4 ± 0.4 | **48.2 ± 0.6** | 74.8 ± 0.8 | 34.7 ± 0.1 | **53.5 ± 0.1** | 43.9 |
 
The two rows are within seed variability: **a pre-training that clearly beats training from scratch is still open.**

### Classification (`LiS2Forest_NFI`)
 
| Label | OA | Weighted F1 | mIoU |
|---|---|---|---|
| Forest type (4 classes) | 64.8 | 71.0 | 37.4 |
| LiDAR phenology (4 classes) | 74.2 | 75.7 | 53.8 |
 

### Cross-acquisition plot matching (`LiS2Forest_MT`)
 
Nearest neighbour (L2) on fuel metrics from LidarForFuel (CBH, CFL, MFL, FL_0_1, FSG), 795 pairs per group.
 
| Pair of flights | Top-1 | Top-5 | Top-10 |
|---|---|---|---|
| leaf-off / leaf-off | 50.8 | 67.3 | 71.9 |
| leaf-on / leaf-on | **62.1** | **75.6** | **80.8** |
| leaf-off → leaf-on (1 growing season) | 6.2 | 10.6 | 15.7 |
| leaf-on → leaf-off | 7.3 | 18.7 | 23.9 |
 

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

**Pre-processing.** Heights are normalized with a TIN on ground points (class 2).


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


## 🙏 Acknowledgements

This work relies on the **LiDAR HD** programme and the **National Forest Inventory** of the French National Institute of
Geographic and Forest Information (**IGN**), and on **Copernicus Sentinel-2** data. It was carried out at
**IGN – LASTIG** and **LIF**.

## 📬 Contact

Emilie Vautier – emilie.vautier@ign.fr · Open an issue for questions about the data or the benchmark.
