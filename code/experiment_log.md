# Experiment Log

## Hardware Configuration

| Component | Specification |
|-----------|---------------|
| GPU | NVIDIA RTX Pro 6000 Blackwell Server Edition |
| GPU VRAM | 96 GB |
| vCPUs | up to 48 |
| Platform | Google Colab (G4 runtime) |
| Python | 3.10 |
| PyTorch | 2.6.x (CUDA 12.6) |
| Framework | timm 1.x (ViT-B/16), torchvision (ResNet-50) |

## Hyperparameters

### Deep Learning (ViT-B/16 and ResNet-50)

| Parameter | Value |
|-----------|-------|
| Image size | 224 x 224 |
| Batch size | 128 |
| Optimizer | AdamW |
| Learning rate | 1e-4 |
| Weight decay | 0.01 |
| LR scheduler | Cosine annealing |
| Max epochs | 8 |
| Early stopping patience | 5 (on validation AUC) |
| Data augmentation | Random H/V flip, +/-15 deg rotation |
| Normalization | ImageNet mean/std |
| Mixed precision | float16 autocast |
| Seeds | 42, 123, 456, 789, 1024 |

### Classical ML (Random Forest)

| Parameter | Value |
|-----------|-------|
| Number of trees | 500 |
| Max depth | None (unlimited) |
| Feature count | 51 hand-crafted features |
| Feature types | Color histogram (24), GLCM (20), statistical moments (12), artifact stats (9) |
| Seeds | 42, 123, 456, 789, 1024 |

## Dataset Splits

| Dataset | Generator | Train/class | Val/class | Test/class | Total |
|---------|-----------|-------------|-----------|------------|-------|
| DM-AER | GAN | 25,000 | 5,000 | 5,000 | 60,000 |
| RSFAKE | Diffusion | 25,000 | 5,000 | 5,000 | 60,000 |

## Experiment Timeline

| Experiment | Duration (approx.) |
|------------|-------------------|
| DM-AER ViT RGB (5 seeds) | 25 min |
| DM-AER ViT RGB+Art (5 seeds) | 32 min |
| DM-AER ResNet-50 (5 seeds) | 24 min |
| DM-AER Random Forest (5 seeds) | < 1 min |
| RSFAKE ViT RGB (5 seeds) | 28 min |
| RSFAKE ViT RGB+Art (5 seeds) | 33 min |
| RSFAKE ResNet-50 (5 seeds) | 26 min |
| RSFAKE Random Forest (5 seeds) | < 1 min |
| Cross-generator eval (all) | ~5 min |
| Ablation DM-AER (5 configs x 5 seeds) | ~100 min |
| Ablation RSFAKE (5 configs x 1 seed) | ~20 min |
| Grad-CAM + post-hoc analyses | ~15 min |
| **Total** | **~4 hours** |

## Peak VRAM Usage

| Experiment | Peak VRAM (GB) |
|------------|----------------|
| DM-AER ViT RGB (seed 0) | 27.72 |
| DM-AER ViT RGB+Art (seed 0) | 13.63 |
| RSFAKE ViT RGB (last seed) | 38.34 |
| RSFAKE ViT RGB+Art (last seed) | 42.16 |
| Ablation (last seed, last config) | 50.05 |

Note: VRAM accumulates across seeds within a session because trained models
are kept in the `models` list on GPU. Individual model peak is ~13-28 GB.

## Output Files (77 total)

- Model weights: 40 .pth files (5 seeds x 8 experiments)
- Figures: 17 PNG files
- Data files: results.json, compute_cost_table.csv, gradcam_artifact_overlap.csv, ablation_table.csv
- All saved to Google Drive at `/content/drive/MyDrive/dip-project/outputs/`
