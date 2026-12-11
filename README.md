<div align="center">

# FAWNet: Frequency-Aware Wavelet Network with Complementary Supervision for Remote Sensing Image Dehazing

**Yixin Wu<sup>1</sup>, Jin Ning<sup>1,\*</sup>, Haipeng Li<sup>2</sup>, Guo Zhang<sup>1</sup>, and Bin Duo<sup>1</sup>**

<sup>1</sup>College of Computer Science and Cyber Security (Pilot Software College), Chengdu University of Technology  
<sup>2</sup>Institute of Sedimentary Geology, Chengdu University of Technology  
<sup>\*</sup>Corresponding author: `ningjin@cdut.edu.cn`

[![IEEE TGRS](https://img.shields.io/badge/Venue-Submitted%20to%20IEEE%20TGRS-blue.svg)](#citation)
[![PyTorch](https://img.shields.io/badge/Framework-PyTorch-ee4c2c.svg)](#)
[![Release](https://img.shields.io/badge/Code%20%26%20Weights-Full%20%2B%20Lite%20%2B%20Downstream%20Upon%20Acceptance-green.svg)](#news--release-roadmap)

<p align="center">
  <img src="assets/fig_tradeoff_hero.png" width="88%" alt="Accuracy-Efficiency Pareto Frontier"/>
  <br>
  <em>Accuracy vs. measured FP32 latency (RTX 5090) across 14 deep dehazing methods; <b>FAWNet</b> lies on the Pareto front as the highest-accuracy model (<b>31.14 dB, #1</b>), while lightweight <b>FAWNet-S3</b> (<b>0.85 M, 8.69 ms / 115 FPS, 30.13 dB, #2 overall</b>) pushes the lightweight frontier even further—surpassing all 14 baselines.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/NEW-RK3588%20NPU%20Deployment-orange.svg" alt="RK3588 NPU"/>
  <br>
  <b>FAWNet-S3-NPU</b> — a dedicated student model engineered natively for the Rockchip RK3588 NPU.<br>
  <em>On a single RK3588 (ELFboard ELF2), it dehazes at <b>26 FPS @ 256×256</b> (FP16) and <b>60 FPS</b> (INT8), and <b>17.7 FPS @ 512×512</b> when pipelining three parallel NPU instances (<b>2.5×</b> the throughput of a single instance). Accuracy is preserved to the last decimal: <b>30.09 dB PSNR-Y</b> on SateHaze1K-moderate, <i>identical</i> to the FP32 reference — whereas the original FAWNet-S3 is not RKNN-compatible at all.<br>
  <b>Training code, weights and the full RKNN deployment toolkit will be open-sourced upon paper acceptance.</b></em>
</p>

</div>

---

## News & Release Roadmap

> **Open-Source Commitment (Upon Acceptance):**  
> To ensure full reproducibility and practical usability for both high-accuracy restoration and real-time edge deployment, we will publicly release the following assets upon paper acceptance:
> - [ ] **Full Model (`FAWNet`, 9.28 M):** Complete PyTorch training & evaluation code and pretrained checkpoints on all 7 remote sensing benchmarks.
> - [ ] **Lightweight Edge Model (`FAWNet-S3`, 0.85 M, 115 FPS):** Lightweight architecture, compression/deployment scripts, and pretrained weights across all 7 datasets.
> - [ ] **RK3588 NPU Deployment Kit (`FAWNet-S3-NPU`):** NPU-native student architecture, RKNN conversion pipeline, INT8/FP16 quantization recipes, and board-level latency/accuracy benchmarks.
> - [ ] **Downstream Task Suite:** Evaluation scripts and pretrained dehazing checkpoints for semantic segmentation (LoveDA), oriented object detection (DOTA-v1.0), and elevation estimation (RS3DBench) under combined degradations (heavy haze + blur + noise).

---

## Highlights

- **Real-World Downstream Application Impact:** Restoring heavily degraded remote sensing imagery under **heavy haze + unseen Gaussian blur and noise**, `FAWNet` recovers **90.1% mIoU** on semantic segmentation (LoveDA), **97.0% mAP<sub>50:95</sub>** on oriented object detection (DOTA-v1.0), and **83.4% Spearman's $\rho$** on monocular elevation estimation (RS3DBench) with frozen off-the-shelf downstream models.
- **#1 Restoration Quality Across All 7 Benchmarks (`FAWNet`, 9.28 M):** Ranks **1st on every single dataset** (synthetic thin/moderate/thick haze, RSID, semi-synthetic thin-cloud RICE1, and real-world thick-cloud RICE2 & CUHK-CR2), reaching **31.14 dB** 7-dataset average PSNR-Y across 3 random seeds.
- **Real-Time Lightweight Edge Deployment (`FAWNet-S3`, 0.853 M / 24.5 GMACs):** Engineered with **10.9× fewer parameters** and **10.9× fewer MACs** than full FAWNet, running at **8.69 ms (115 FPS) on an RTX 5090** ($512\times512$) while achieving **30.13 dB average PSNR-Y**—**ranking #2 overall and outperforming all 14 published baselines**, including much heavier Transformers and dual-domain models.
- **Full Practical Efficiency Profiling:** Transparent wall-clock latency (FP32 & BF16), peak GPU memory, and multi-resolution scaling ($256^2 \to 1024^2$) measured under a unified protocol on an RTX 5090.

---

## Downstream Remote Sensing Applications (Under Combined Degradations)

To demonstrate real-world utility beyond pixel fidelity metrics, we evaluate restored images using **frozen pretrained downstream models** under **heavy synthetic haze combined with unseen $7\times7$ Gaussian blur and additive white Gaussian noise ($\sigma = 7$)**. Note that none of the dehazing networks were trained on blur or noise.

| Input / Method | Semantic Segmentation (LoveDA, D2LS)<br>mIoU (%) / Gap Rec. | Oriented Object Detection (DOTA-v1.0, YOLOv8x-obb)<br>mAP<sub>50:95</sub> (%) / Gap Rec. | Elevation Estimation (RS3DBench, MoGe2-Aerial)<br>Spearman's $\rho$ / Gap Rec. |
| :--- | :---: | :---: | :---: |
| Degraded Input | 27.37 / — | 58.36 / — | 0.291 / — |
| SFRDP-Net [TGRS'25] | 57.03 / 82.7% | 66.76 / 87.4% | 0.458 / 78.9% |
| MABDT [SP'25] | 58.25 / 86.1% | 65.10 / 70.1% | 0.457 / 78.3% |
| DR3DF-Net [TGRS'25] | 53.99 / 74.2% | 65.75 / 76.9% | 0.437 / 68.9% |
| **FAWNet (Ours)** | **59.68 / 90.1%** | **67.68 / 97.0%** | **0.468 / 83.4%** |
| *Clean Image (Upper Bound)* | *63.23 / —* | *67.97 / —* | *0.503 / —* |

<p align="center">
  <img src="assets/fig_downstream.png" width="96%" alt="Downstream Remote Sensing Tasks Overview"/>
  <br>
  <em>Overview across all three downstream tasks under heavy haze + unseen blur and noise: LoveDA segmentation (row 1), DOTA-v1.0 oriented detection (rows 2–3), and RS3DBench elevation estimation (row 4).</em>
</p>

### 1. Semantic Segmentation on LoveDA (D2LS)
FAWNet cleanly separates agricultural fields, water bodies, roads, and barren land under heavy haze and unseen noise/blur, recovering **90.1%** of the clean-image mIoU gap (+1.43% mIoU over MABDT, +2.65% over SFRDP-Net, +5.69% over DR3DF-Net).

<p align="center">
  <img src="assets/showcase_d2ls_heavy_clean_4_n5.png" width="96%" alt="LoveDA Semantic Segmentation Showcase"/>
  <br>
  <em>Four-scene qualitative comparison on LoveDA semantic segmentation (white: background, red: building, yellow: road, blue: water, purple: barren, green: forest, orange: agriculture).</em>
</p>

### 2. Oriented Object Detection on DOTA-v1.0 (YOLOv8x-obb)
Even under heavy haze and shadow interference around dense vehicles and storage tanks, FAWNet restores crisp object boundaries and natural contrast—recovering **97.0%** of the clean-image mAP<sub>50:95</sub> (`67.68%` vs. clean `67.97%`).

<p align="center">
  <img src="assets/showcase_det_heavy_clean_n5.png" width="96%" alt="DOTA-v1.0 Oriented Object Detection Showcase"/>
  <br>
  <em>Four-scene qualitative comparison on DOTA-v1.0 oriented object detection across dense parking lots, buses, warehouses, and storage tanks.</em>
</p>

### 3. Monocular Elevation / DEM Estimation on RS3DBench (MoGe2-Aerial)
Under depth-independent fractal cloud/haze veils, FAWNet preserves terrain shading and ridgeline relief, achieving the highest Spearman rank correlation with DEM ground truth (**$\rho = 0.468$**, **83.4%** gap recovery).

<p align="center">
  <img src="assets/showcase_depth_veil_4m_clean_n5.png" width="96%" alt="RS3DBench Elevation Estimation Showcase"/>
  <br>
  <em>Four-scene qualitative comparison on RS3DBench mountain orthoimagery elevation estimation.</em>
</p>

---

## Dehazing Visual Comparisons Across All 7 Benchmarks

Each panel below displays the hazy input, 14 state-of-the-art competitors, **FAWNet (Ours, framed in red)**, and the ground truth (top), together with the corresponding per-pixel RGB MAE error maps rendered with a jet colormap (bottom; deeper blue indicates smaller error).

### Synthetic Haze Benchmarks (SateHaze1K & RSID)

<p align="center">
  <img src="assets/qual_haze1k_thin.png" width="96%" alt="SateHaze1K-thin"/>
  <br>
  <em><b>SateHaze1K-thin:</b> Sharp recovery of port docks, ships, and fine coastal structures with minimal error.</em>
</p>

<p align="center">
  <img src="assets/qual_haze1k_moderate.png" width="96%" alt="SateHaze1K-moderate"/>
  <br>
  <em><b>SateHaze1K-moderate:</b> Clean removal of non-uniform moderate haze veil without color cast.</em>
</p>

<p align="center">
  <img src="assets/qual_haze1k_thick.png" width="96%" alt="SateHaze1K-thick"/>
  <br>
  <em><b>SateHaze1K-thick:</b> Accurate global brightness restoration and edge preservation under dense haze.</em>
</p>

<p align="center">
  <img src="assets/qual_rsid.png" width="96%" alt="RSID"/>
  <br>
  <em><b>RSID:</b> High-fidelity texture reconstruction in complex terrain scenes.</em>
</p>

### Semi-Synthetic Thin-Cloud & Real-World Cloud-Contaminated Benchmarks (RICE1, RICE2 & CUHK-CR2)

<p align="center">
  <img src="assets/qual_rice1.png" width="96%" alt="RICE1"/>
  <br>
  <em><b>RICE1 (Thin Cloud):</b> Near-zero residual error across roads and urban blocks (39.48 dB PSNR-Y).</em>
</p>

<p align="center">
  <img src="assets/qual_rice2.png" width="96%" alt="RICE2"/>
  <br>
  <em><b>RICE2 (Real Landsat-8 Thick Cloud):</b> Faithful color and surface recovery under real cloud contamination.</em>
</p>

<p align="center">
  <img src="assets/qual_cuhk_cr2.png" width="96%" alt="CUHK-CR2"/>
  <br>
  <em><b>CUHK-CR2 (Real 0.5-m Jilin-1 Thick Cloud):</b> Largest SSIM-Y and LPIPS margin over all competitors on high-resolution imagery.</em>
</p>

---

## Lightweight Edge Variant (`FAWNet-S3`) & Practical Efficiency

For edge and on-board remote sensing platforms where parameter footprint, MACs, and real-time throughput are critical, **`FAWNet-S3`** compresses FAWNet down to **0.853 M parameters** and **24.5 GMACs** (**10.9× smaller** than full FAWNet), achieving **8.69 ms (115 FPS)** at $512\times512$ on an NVIDIA RTX 5090 while maintaining **30.13 dB** 7-dataset average PSNR-Y (**#2 overall across all 16 evaluated models**).

### 1. Complexity, Measured Latency & Accuracy Trade-Off ($512 \times 512$, Batch Size = 1, RTX 5090)

| Method | Params (M) | Relative Size (vs. S3) | MACs / FLOPs (G) | FP32 Latency (ms) | Throughput (FPS) | Peak Mem. (GB) | 7-Dataset Avg. PSNR-Y (dB) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| EMPF-Net (TGRS'23) | 0.43 | 0.51× | 12.6 | 6.94 | 144.1 | 0.39 | 28.69 |
| **FAWNet-S3 (Ours-Lite)** | **0.85** | **1.0×** | **24.5** | **8.69** | **115** | — | **30.13 (#2)** |
| DehazeFormer-s (TIP'23) | 1.28 | 1.51× | 52.0 | 15.28 | 65.5 | 0.72 | 29.61 |
| DSCH-Net (TGRS'26) | 1.66 | 1.95× | 61.8 | 14.07 | 71.1 | 0.47 | 28.59 |
| DEA-Net (TIP'24) | 7.79 | 9.16× | 128.9 | 13.46 | 74.3 | 0.43 | 29.91 |
| SFRDP-Net (TGRS'25) | 5.22 | 6.14× | 152.0 | 67.39 | 14.8 | 0.41 | 28.98 |
| DR3DF-Net (TGRS'25) | 9.07 | 10.67× | 427.0 | 53.97 | 18.5 | 1.37 | 29.23 |
| MABDT (SP'25) | 12.57 | 14.79× | 495.7 | 148.16 | 6.8 | 1.46 | 29.95 |
| FSNet (TPAMI'24) | 13.28 | 15.62× | 427.4 | 33.85 | 29.5 | 1.26 | 29.63 |
| **FAWNet (Ours-Full)** | **9.28** | **10.92×** | **267.0** | **40.17** | **24.9** | **1.16** | **31.14 (#1)** |

### 2. Multi-Resolution Scaling of Full FAWNet (RTX 5090, Batch Size = 1)

| Input Resolution | FP32 Latency (ms) | BF16 Latency (ms) | FP32 Peak Activation Mem. (GB) |
| :---: | :---: | :---: | :---: |
| $256 \times 256$ | 22.5 | 22.9 | 0.31 |
| $512 \times 512$ | 40.3 | 29.3 | 1.12 |
| $1024 \times 1024$ | 183.4 | 92.6 | 4.32 |

---

## Main Quantitative Results (PSNR-Y (dB) / SSIM-Y)

All paper baseline and full `FAWNet` results are averaged over **three random seeds** under unified evaluation splits. `FAWNet-S3` delivers strong second-tier performance right behind full `FAWNet`—ranking **#2 overall in 7-dataset average PSNR-Y (30.13 dB)** and **#2 on RICE1 & RICE2**.

| Method | Params | SateHaze1K-thin | SateHaze1K-mod | SateHaze1K-thick | RSID | RICE1 | RICE2 | CUHK-CR2 | 7-Dataset Avg. |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| EMPF-Net [TGRS'23] | 0.43 M | 24.25 / 0.9591 | 28.80 / 0.9710 | 22.72 / 0.9227 | 25.77 / 0.9629 | 36.85 / 0.9887 | 37.70 / 0.9208 | 24.74 / 0.6910 | 28.69 / 0.9166 |
| DehazeFormer-s [TIP'23] | 1.28 M | 26.39 / 0.9761 | 29.13 / 0.9759 | 24.51 / 0.9436 | 26.69 / 0.9640 | 38.24 / 0.9889 | 37.06 / 0.9231 | 25.28 / 0.7050 | 29.61 / 0.9252 |
| DEA-Net [TIP'24] | 7.79 M | 26.99 / 0.9723 | 29.43 / 0.9735 | 24.18 / 0.9457 | 28.52 / 0.9702 | 37.55 / 0.9907 | 37.81 / 0.9081 | 24.88 / 0.6809 | 29.91 / 0.9202 |
| FSNet [TPAMI'24] | 13.28 M | 26.84 / 0.9752 | 27.19 / 0.9746 | 23.18 / 0.9391 | 27.96 / 0.9728 | 38.35 / 0.9907 | 37.89 / 0.9187 | 25.97 / 0.7357 | 29.63 / 0.9295 |
| DR3DF-Net [TGRS'25] | 9.07 M | 27.16 / 0.9763 | 30.11 / 0.9777 | 24.59 / 0.9469 | 26.34 / 0.9607 | 36.26 / 0.9891 | 34.78 / 0.9199 | 25.34 / 0.7318 | 29.23 / 0.9289 |
| MABDT [SP'25] | 12.57 M | 27.13 / 0.9751 | 29.99 / 0.9741 | 24.01 / 0.9409 | 27.04 / 0.9705 | 38.25 / 0.9757 | 38.01 / 0.9273 | 25.21 / 0.7018 | 29.95 / 0.9236 |
| SFRDP-Net [TGRS'25] | 5.22 M | 27.22 / 0.9766 | 29.33 / 0.9746 | 22.87 / 0.9320 | 28.12 / 0.9725 | 36.32 / 0.9896 | 34.56 / 0.9116 | 24.44 / 0.6877 | 28.98 / 0.9207 |
| **FAWNet-S3 (Ours-Lite)** | **0.85 M** | **26.75 / 0.9716** | **30.03 / 0.9774** | **24.16 / 0.9410** | **27.34 / 0.9694** | **38.73 / 0.9913** | **38.12 / 0.9191** | **25.81 / 0.7099** | **30.13 / 0.9257** |
| **FAWNet (Ours-Full)** | **9.28 M** | **28.24 / 0.9789** | **31.37 / 0.9811** | **25.37 / 0.9499** | **28.65 / 0.9754** | **39.48 / 0.9918** | **38.59 / 0.9292** | **26.31 / 0.7547** | **31.14 / 0.9373** |

---

## Method Summary

FAWNet pairs an **asymmetric three-scale wavelet encoder–decoder** with a **multi-granularity complementary supervision framework**:

- **Two-Level Wavelet Design (WEB & WFEB):** Every Wavelet Encoder Block (**WEB**) embeds an exact, invertible, parameter-free Haar DWT inside a residual unit with a dedicated low-frequency (`LL`) dehazing branch and a shared high-frequency projection; Wavelet Frequency Enhancement Blocks (**WFEB**) rebalance stage-level sub-bands via content-adaptive gating.
- **Boundary-Aware Decoder & Physics-Inspired Head (ACDRB + BA & MSH):** Preserves thin ground structures (roads, building boundaries) via dual-stream boundary attention and relaxes the global atmospheric-light assumption for spatially varying haze and thin clouds.
- **Multi-Granularity Supervision:** Jointly optimizes Smooth $L_1$, full-spectrum 2-D Fourier $L_1$ alignment (which cuts global brightness bias by 26.5%–59.5%), VGG-16 perceptual similarity, Sobel edge structure, and intermediate deep/coarse supervision.

<details>
<summary><b>Click to view operator-level module details (WEB, WFEB, ACDRB+BA, MSH) & Fourier band analysis</b></summary>
<p align="center">
  <img src="assets/fig2_modules.png" width="90%" alt="Module Details"/>
  <br>
  <em>Operator-level structures of WEB, WFEB, and ACDRB with Boundary Attention (BA).</em>
</p>
<p align="center">
  <img src="assets/fig3_head.png" width="85%" alt="Multi-Scale Output Head"/>
  <br>
  <em>Multi-Scale Output Head (MSH).</em>
</p>
<p align="center">
  <img src="assets/fig_fft_band.png" width="75%" alt="Band-Wise Fourier Analysis"/>
  <br>
  <em>Band-wise spectral error reduction of the full-spectrum Fourier loss across haze densities.</em>
</p>
</details>

---

## Citation

If you find FAWNet or FAWNet-S3 useful in your research, please consider citing:

```bibtex
@article{wu2026fawnet,
  title={Frequency-Aware Wavelet Network with Complementary Supervision for Remote Sensing Image Dehazing},
  author={Wu, Yixin and Ning, Jin and Li, Haipeng and Zhang, Guo and Duo, Bin},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2026},
  note={Submitted}
}
```

## Contact

For questions regarding the paper, lightweight variant `FAWNet-S3`, downstream evaluations, or upcoming code/weight releases, please open an issue or contact `ningjin@cdut.edu.cn`.
