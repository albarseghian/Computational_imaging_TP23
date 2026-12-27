# TP23 – Computational Imaging: Deconvolution

Complete Python implementation of TP23 (Computational Imaging) in a single Jupyter notebook: [`TP23_Computational_Imaging.ipynb`](TP23_Computational_Imaging.ipynb).

## Contents

1. **Deconvolution: Basic Computations** — Full and circular convolution in spatial and Fourier domains, plus dense/sparse BCCB matrix verification and 2D DFT diagonalization.
2. **Inverse Problems in Deconvolution**
   - **A. Forward Model:** Natural image (`coat_of_arms.png` with automatic fallback to `cameraman`), piecewise-constant image, and sparse image.
   - **4.1 Image Generation & Visualization:** 15×15 Gaussian blur + additive Gaussian noise (40 dB SNR), Fourier spectra, radial profiles, and naive inverse filtering.
   - **4.2 Tikhonov ($L_2$) Regularization:** Identity and Laplacian regularizers, $\lambda$ sweep, automatic parameter selection via **GCV** and **ML** compared to oracle, plus blur width ($\sigma_h$) and SNR sensitivity studies.
   - **4.3 (Optional) $L_1$ & Total Variation Regularization (ADMM):** Pixel-domain $L_1$, wavelet-domain $L_1$, and isotropic TV solved via ADMM.
   - **4.4 Deep Plug-and-Play Restoration (DPIR):** Explanation of the DPIR/HQS framework, self-contained PyTorch `UNetRes` (DRUNet) implementation using official pretrained weights (downloaded automatically to `model_zoo/`), comparisons against PnP-TV and PnP-NLM, and hyperparameter experiments.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook TP23_Computational_Imaging.ipynb
```
