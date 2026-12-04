# Physics-Informed Metal Artifact Reduction (MAR) & Low-Dose CBCT Denoising

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-ee4c2c.svg)](https://pytorch.org/)
[![Inverse Problems](https://img.shields.io/badge/Domain-Computational_Imaging-purple.svg)]()

## Overview
In dental radiology, balancing **diagnostic image quality** against the **ALARA** (As Low As Reasonably Achievable) radiation dose principle is a core engineering challenge. Metallic implants, crowns, and fillings cause severe beam hardening and photon starvation, resulting in bright streaks and dark shadows that obscure adjacent anatomy.

This project implements a **dual-domain (Sinogram + Image domain)** reconstruction and restoration framework that bridges classical inverse problem mathematics with modern deep learning.

## Mathematical & ML Approach
- **Forward Physics Simulation:** Uses the **Radon Transform** and **Filtered Back Projection (FBP)** to simulate realistic metallic traces and low-dose Poisson/Gaussian quantum noise in the sinogram domain.
- **Dual-Domain Restoration:**
  1. *Sinogram Domain:* Linear Interpolation (LI) baseline vs. learned sinogram inpainting to repair corrupted projection lines.
  2. *Image Domain:* Residual U-Net / Conditional Diffusion refinement to suppress secondary streaking while preserving fine trabecular bone textures.
- **Perceptual & Structural Fidelity:** Trained with a hybrid objective combining $L_1$, **SSIM Loss**, and high-frequency edge preservation.

## Evaluation Metrics
- **Fidelity:** Peak Signal-to-Noise Ratio (**PSNR**) and Structural Similarity Index (**SSIM**)
- **Artifact Suppression:** Artifact Index (AI) in regions of interest (ROI) adjacent to metal implants
- **Diagnostic Preservation:** Edge preservation ratio and downstream segmentation stability

## Repository Structure
```text
├── physics/            # Radon transform, FBP, metal mask & low-dose noise simulator
├── models/             # Dual-domain networks (SinogramNet + ImageRefinementNet)
├── datasets/           # Paired synthetic & real dental CT/CBCT data loaders
├── train.py            # Dual-domain end-to-end training loop
└── evaluate.py         # PSNR/SSIM benchmarking and visual residual maps
Roadmap
[ ] Build synthetic metal artifact & low-dose noise generator using Radon/FBP

[ ] Implement classical Linear Interpolation (LI-MAR) baseline

[ ] Train dual-domain deep restoration network

[ ] Benchmark reconstruction speed and quantitative metrics (PSNR, SSIM, RMSE)

[ ] Create interactive side-by-side slice comparison notebook
