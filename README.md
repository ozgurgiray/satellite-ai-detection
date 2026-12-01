# Detection of AI-Generated Satellite Images via Geo-Structural Artifact Preprocessing and Cross-Generator Evaluation

**Course:** COM 4504 -- Digital Image Processing, Spring 2025--2026, Ankara University  
**Authors:** Ozgur Giray, Baran Lif, Ali Gorgel  
**Supervisor:** Dr. Feyza Toktas

## Overview

This repository contains the experimental code for detecting AI-generated satellite images using a three-tier detection framework (Random Forest, ResNet-50, ViT-B/16) with optional geo-structural artifact preprocessing channels (morphological gradient, Gabor filter response, Canny edge residue). The study evaluates intra-dataset detection and cross-generator generalization on DM-AER (GAN-based) and RSFAKE (diffusion-based) datasets.

## Repository Structure

```
code/
  README.md              -- This file
  requirements.txt       -- Python dependencies
  dip_project.ipynb      -- Main experiment notebook (source)
  experiment_log.md      -- Hardware, hyperparameters, and run details
```

The full project report is available in `paper/Final_Paper.pdf`.

## Quick Start

### 1. Environment Setup

```bash
pip install -r requirements.txt
```

### 2. Running on Google Colab (Recommended)

1. Upload `dip_project.ipynb` to Google Colab.
2. Select a GPU runtime (A100 or G4 recommended for batch_size=128).
3. Mount Google Drive when prompted (for saving outputs).
4. Run all cells sequentially. The notebook handles dataset download, preprocessing, training, evaluation, and visualization.

### 3. Datasets

- **DM-AER**: Downloaded automatically from Google Drive (GAN-generated satellite images). Source: Yerzhanuly, 2025.
- **RSFAKE**: Downloaded from Hugging Face (gated dataset, requires login). Source: Tan et al., 2025.

Both datasets are balanced to 25,000 train / 5,000 val / 5,000 test images per class.

### 4. Key Configuration

The notebook uses a global `CFG` dictionary:

| Parameter | Value | Description |
|-----------|-------|-------------|
| `img_size` | 224 | Input image resolution |
| `batch_size` | 128 | Training batch size |
| `num_workers` | 8 | DataLoader workers |
| `lr` | 1e-4 | Learning rate (AdamW) |
| `epochs` | 8 | Maximum training epochs |
| `patience` | 5 | Early stopping patience |
| `seeds` | [42, 123, 456, 789, 1024] | Multi-seed protocol |
| `weight_decay` | 0.01 | AdamW weight decay |

### 5. Experiments

The notebook runs the following experiments:

1. **Intra-dataset detection** (Section 7.1--7.2): ViT RGB, ViT RGB+Artifacts, ResNet-50, Random Forest on both datasets.
2. **Cross-generator generalization** (Section 7.3): Train on DM-AER, test on RSFAKE, and vice versa.
3. **Ablation study** (Section 7.4): Individual artifact channels tested on DM-AER.
4. **Explainability** (Section 8): Grad-CAM, FFT spectra, calibration diagrams, RF feature importance.
5. **Error analysis** (Section 8.4): Failure-case panels with Grad-CAM overlays.

### 6. Outputs

All outputs are saved to `/content/outputs/` (Colab) and optionally copied to Google Drive:

- `results.json` -- All metrics (intra-dataset, cross-generator, ablation)
- `*.pth` -- Model weights (5 seeds x all experiments)
- `*.png` -- All figures (ROC curves, confusion matrices, Grad-CAM, etc.)
- `*.csv` -- Computational cost table, ablation table, Grad-CAM overlap scores

## Hardware

Experiments were run on Google Colab with an **NVIDIA RTX Pro 6000 Blackwell Server Edition** (96 GB VRAM, 48 vCPUs). Total runtime: approximately 4 hours.

## Citation

If you use this code or methodology, please cite:

```
O. Giray, B. Lif, and A. Gorgel, "Detection of AI-Generated Satellite Images
via Geo-Structural Artifact Preprocessing and Cross-Generator Evaluation,"
COM 4504 Digital Image Processing Final Project, Ankara University, 2026.
```

## License

This project is submitted as coursework for COM 4504. All code is original.
