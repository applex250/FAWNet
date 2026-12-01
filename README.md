<div align="center">

# FAWNet: Frequency-Aware Wavelet Network with Complementary Supervision for Remote Sensing Image Dehazing

**Yixin Wu<sup>1</sup>, Jin Ning<sup>1,\*</sup>, Haipeng Li<sup>2</sup>, Guo Zhang<sup>1</sup>, and Bin Duo<sup>1</sup>**

<sup>1</sup>College of Computer Science and Cyber Security (Pilot Software College), Chengdu University of Technology  
<sup>2</sup>Institute of Sedimentary Geology, Chengdu University of Technology  
<sup>\*</sup>Corresponding author: `ningjin@cdut.edu.cn`

[![IEEE TGRS](https://img.shields.io/badge/Venue-Submitted%20to%20IEEE%20TGRS-blue.svg)](#citation)
[![PyTorch](https://img.shields.io/badge/Framework-PyTorch-ee4c2c.svg)](#)
[![Release](https://img.shields.io/badge/Code%20%26%20Weights-Full%20%2B%20Lite%20%2B%20Downstream%20Upon%20Acceptance-green.svg)](#news--release-roadmap)

</div>

---

## News & Release Roadmap

> **Open-Source Commitment (Upon Acceptance):**  
> To ensure full reproducibility and practical usability for both high-accuracy restoration and edge deployment, we will publicly release the following assets upon paper acceptance:
> - [ ] **Full Model (`FAWNet`, 9.28 M):** Complete PyTorch training & evaluation code and pretrained checkpoints on all 7 remote sensing benchmarks.
> - [ ] **Lightweight Edge Model (`FAWNet-S3`, 0.85 M, ~100 FPS):** Lightweight architecture, compression/distillation code, deployment scripts, and pretrained weights across all 7 datasets.
> - [ ] **Downstream Task Suite:** Training/evaluation scripts and pretrained dehazing checkpoints for semantic segmentation (LoveDA), oriented object detection (DOTA-v1.0), and elevation estimation (RS3DBench) under combined degradations (heavy haze + blur + noise).

---

## Highlights

1. **State-of-the-Art Restoration (`FAWNet`, 9.28 M):** Ranks **#1 across all 7 remote sensing datasets** (synthetic haze of varying densities, semi-synthetic thin clouds, and real-world thick clouds; 31.14 dB 7-dataset average PSNR-Y), outperforming 14 representative dehazing methods on PSNR-Y, SSIM-Y, MSE, and LPIPS.
2. **Real-Time Lightweight Edge Variant (`FAWNet-S3`, 0.85 M / 24.5 GMACs):** Specifically optimized for resource-constrained and edge-device deployment—**10.9× fewer parameters** and **10.9× fewer MACs** than full FAWNet, running at **~100 FPS on an RTX 5090** ($512\times512$). Remarkably, `FAWNet-S3` reaches **30.13 dB average PSNR-Y across the 7 datasets**, ranking **#2 overall (second only to full FAWNet)** and surpassing all 14 published baselines—including much heavier Transformer and dual-domain networks.
3. **Transparent Practical Efficiency Profiling:** Full wall-clock latency (FP32 & BF16), peak GPU memory, Pareto-front analysis, and multi-resolution scaling ($256^2 \to 1024^2$) measured under a unified protocol on an RTX 5090.
4. **Strong Downstream Task Transfer:** Recovers **90.1% mIoU** (LoveDA segmentation), **97.0% mAP<sub>50:95</sub>** (DOTA-v1.0 oriented detection), and **83.4% Spearman's $\rho$** (RS3DBench elevation estimation) under unseen combined blur and noise degradations.

---

## Method Overview

FAWNet adopts an **asymmetric three-scale wavelet encoder–decoder** paired with a **multi-granularity complementary supervision framework**:

- **Two-Level Wavelet Design:** Every Wavelet Encoder Block (**WEB**) embeds an exact, invertible, parameter-free Haar DWT inside a residual unit with a dedicated low-frequency (`LL`) dehazing branch and a shared high-frequency projection; Wavelet Frequency Enhancement Blocks (**WFEB**) rebalance stage-level sub-bands via content-adaptive gating.
- **Light Refinement Decoder & Physics-Inspired Head:** Adaptive Cross-Scale Decoder Refinement Blocks (**ACDRB**) with Boundary Attention (**BA**) preserve thin structures (roads, building boundaries), while the Multi-Scale Output Head (**MSH**) relaxes the global atmospheric-light assumption for spatially non-uniform haze.
- **Complementary Multi-Granularity Supervision:** Combines Smooth $L_1$, full-spectrum 2-D Fourier $L_1$ loss (identified as the primary auxiliary contributor, reducing global brightness bias by 26.5%–59.5%), VGG-16 perceptual loss, Sobel edge loss, and deep/coarse supervision.

<p align="center">
  <img src="assets/fig1_overall.png" width="95%" alt="Overall Architecture of FAWNet"/>
  <br>
  <em>Overall architecture of FAWNet.</em>
</p>

<details>
<summary><b>Click to view detailed module diagrams (WEB, WFEB, ACDRB+BA, MSH) & Fourier band analysis</b></summary>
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

## Lightweight Deployment Variant (`FAWNet-S3`) & Practical Efficiency

To address practical deployment on edge and on-board platforms where memory-bound operations and model size matter, we developed **`FAWNet-S3`**—an aggressively streamlined variant of FAWNet requiring only **0.85 M parameters** and **24.5 GMACs** (1/10.9 of the full model), achieving **~100 FPS** real-time inference at $512\times512$ on an NVIDIA RTX 5090.

### 1. Complexity, Measured Latency & Accuracy Trade-Off ($512 \times 512$, Batch Size = 1, RTX 5090)

| Method | Params (M) | Relative Size (vs. S3) | MACs / FLOPs (G) | FP32 Latency (ms) | Throughput (FPS) | Peak Mem. (GB) | 7-Dataset Avg. PSNR-Y (dB) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| EMPF-Net (TGRS'23) | 0.43 | 0.51× | 12.6 | 6.94 | 144.1 | 0.39 | 28.69 |
| **FAWNet-S3 (Ours-Lite)** | **0.85** | **1.0×** | **24.5** | **~10.0** | **~100** | — | **30.13 (#2)** |
| DehazeFormer-s (TIP'23) | 1.28 | 1.51× | 52.0 | 15.28 | 65.5 | 0.72 | 29.61 |
| DSCH-Net (TGRS'26) | 1.66 | 1.95× | 61.8 | 14.07 | 71.1 | 0.47 | 28.59 |
| DEA-Net (TIP'24) | 7.79 | 9.16× | 128.9 | 13.46 | 74.3 | 0.43 | 29.91 |
| SFRDP-Net (TGRS'25) | 5.22 | 6.14× | 152.0 | 67.39 | 14.8 | 0.41 | 28.98 |
| DR3DF-Net (TGRS'25) | 9.07 | 10.67× | 427.0 | 53.97 | 18.5 | 1.37 | 29.23 |
| MABDT (SP'25) | 12.57 | 14.79× | 495.7 | 148.16 | 6.8 | 1.46 | 29.95 |
| FSNet (TPAMI'24) | 13.28 | 15.62× | 427.4 | 33.85 | 29.5 | 1.26 | 29.63 |
| **FAWNet (Ours-Full, FP32)** | **9.28** | **10.92×** | **267.0** | **40.17** | **24.9** | **1.16** | **31.14 (#1)** |
| **FAWNet (Ours-Full, BF16)** | **9.28** | **10.92×** | **267.0** | **29.40** | **34.0** | **0.59** | **31.14** *(MAE 0.0015 vs FP32)* |

> **Key Takeaway:**
> - **Full FAWNet** anchors the highest-accuracy point on the latency–accuracy Pareto front (faster than DR3DF-Net, SFRDP-Net, and MABDT, with BF16 reducing latency to 29.4 ms / 34.0 FPS and peak memory to 0.59 GB).
> - **`FAWNet-S3`** bridges the gap to real-time edge deployment: with **0.85 M parameters / 24.5 GMACs** (**1.5× smaller** and **2.1× fewer MACs** than DehazeFormer-s; **10.9× smaller** and **~4× faster** than full FAWNet), it achieves **30.13 dB** average PSNR-Y across all 7 datasets—**surpassing every competing baseline in our benchmark**.

<p align="center">
  <img src="assets/fig12_tradeoff.png" width="58%" alt="Accuracy-Latency Pareto Front"/>
  <br>
  <em>Accuracy vs. measured FP32 latency (RTX 5090) across 14 deep dehazing methods; FAWNet lies on the Pareto front as the highest-accuracy model, while FAWNet-S3 (~10 ms, 30.13 dB) pushes the lightweight frontier even further.</em>
</p>

### 2. Multi-Resolution Scaling of Full FAWNet (RTX 5090, Batch Size = 1)

Because FAWNet is fully convolutional, it handles arbitrary input resolutions with near-linear activation memory scaling:

| Input Resolution | FP32 Latency (ms) | BF16 Latency (ms) | FP32 Peak Activation Mem. (GB) |
| :---: | :---: | :---: | :---: |
| $256 \times 256$ | 22.5 | 22.9 | 0.31 |
| $512 \times 512$ | 40.3 | 29.3 | 1.12 |
| $1024 \times 1024$ | 183.4 | 92.6 | 4.32 |

---

## Main Quantitative Results (PSNR-Y (dB) / SSIM-Y)

All paper baseline & full FAWNet results are averaged over **three random seeds** under unified evaluation splits. `FAWNet-S3` achieves strong second-tier performance directly behind full FAWNet—ranking **#2 overall on RICE1 & RICE2**, **#3 on SateHaze1K-moderate**, and **#2 in 7-dataset average PSNR-Y**.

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

## Downstream Remote Sensing Tasks (Under Combined Degradations)

To verify real-world utility beyond restoration metrics, we evaluate restored outputs using **frozen pretrained downstream models** under **heavy synthetic haze combined with unseen Gaussian blur and additive white Gaussian noise**:

| Input / Method | Segmentation (LoveDA, D2LS)<br>mIoU (%) / Gap Rec. | Detection (DOTA-v1.0, YOLOv8x-obb)<br>mAP<sub>50:95</sub> (%) / Gap Rec. | Elevation (RS3DBench, MoGe2-Aerial)<br>Spearman's $\rho$ / Gap Rec. |
| :--- | :---: | :---: | :---: |
| Degraded Input | 27.37 / — | 58.36 / — | 0.291 / — |
| SFRDP-Net | 57.03 / 82.7% | 66.76 / 87.4% | 0.458 / 78.9% |
| MABDT | 58.25 / 86.1% | 65.10 / 70.1% | 0.457 / 78.3% |
| DR3DF-Net | 53.99 / 74.2% | 65.75 / 76.9% | 0.437 / 68.9% |
| **FAWNet (Ours)** | **59.68 / 90.1%** | **67.68 / 97.0%** | **0.468 / 83.4%** |
| *Clean Image (Upper Bound)* | *63.23 / —* | *67.97 / —* | *0.503 / —* |

<p align="center">
  <img src="assets/fig_downstream.png" width="95%" alt="Downstream Remote Sensing Tasks"/>
  <br>
  <em>Qualitative downstream results under heavy haze + unseen blur and noise: LoveDA segmentation (row 1), DOTA-v1.0 oriented detection (rows 2–3), and RS3DBench elevation estimation (row 4).</em>
</p>

---

## Visual Comparisons

<p align="center">
  <img src="assets/qual_haze1k_moderate.png" width="95%" alt="SateHaze1K-moderate"/>
  <br>
  <em>Qualitative comparison & error maps on SateHaze1K-moderate.</em>
</p>

<p align="center">
  <img src="assets/qual_cuhk_cr2.png" width="95%" alt="CUHK-CR2"/>
  <br>
  <em>Qualitative comparison & error maps on real-world thick-cloud CUHK-CR2.</em>
</p>

<details>
<summary><b>Click to view qualitative comparisons on the other 5 datasets (SateHaze1K-thin/thick, RSID, RICE1, RICE2)</b></summary>
<p align="center"><img src="assets/qual_haze1k_thin.png" width="95%"/><br><em>SateHaze1K-thin</em></p>
<p align="center"><img src="assets/qual_haze1k_thick.png" width="95%"/><br><em>SateHaze1K-thick</em></p>
<p align="center"><img src="assets/qual_rsid.png" width="95%"/><br><em>RSID</em></p>
<p align="center"><img src="assets/qual_rice1.png" width="95%"/><br><em>RICE1</em></p>
<p align="center"><img src="assets/qual_rice2.png" width="95%"/><br><em>RICE2</em></p>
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

For questions regarding the paper, lightweight variant `FAWNet-S3`, or upcoming code/weight releases, please open an issue or contact `ningjin@cdut.edu.cn`.
