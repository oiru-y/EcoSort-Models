# EcoSort — Smart Waste Classification Models

## Project Overview

EcoSort is a deep learning-based waste classification assistant developed for IERG4320/IEMS5726A — Data Science in Practice.

The application classifies household waste images into six categories: cardboard, glass, metal, paper, plastic, and trash.

## Trained Models

| Model | Test Accuracy | Macro F1-score |
|---|---:|---:|
| Custom CNN | 70.26% | 69.30% |
| MobileNetV2 | 92.89% | 92.06% |

MobileNetV2 is initialized with ImageNet-pretrained weights and fine-tuned on the TrashNet dataset. The best checkpoint is selected at epoch 8 based on the lowest validation loss.

## Dataset

TrashNet: https://github.com/garythung/trashnet

- Total images: 2,527
- Training: 1,768
- Validation: 379
- Testing: 380
- Input size: 224 × 224 RGB

## Model Download

The trained PyTorch checkpoints are available in the Releases section of this repository.

- `mobilenet_v2_best.pth` — Main classification model
- `cnn_best.pth` — Baseline model

## Usage

Download the required checkpoint and place it in the following directory of the EcoSort project:

`outputs/checkpoints/`

Launch the local Streamlit application:

```bash
streamlit run application/app.py
```

## Course Project

Group 155

IERG4320/IEMS5726A — Data Science in Practice

2026–27 Term 1
