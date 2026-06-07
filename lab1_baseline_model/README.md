# Lab 1 — Baseline Model

**Course:** MLSecOps, "Information Security and AI Technologies" Master's program, HSE University (MIEM).

## Goal

Form a foundational understanding of the full ML model lifecycle — from data to deployment with focus on reproducibility and documentation, as the basis for MLSecOps.

## Task

Train an image classification model on Tiny ImageNet, achieve Accuracy ≥ 0.8, save the model for use in subsequent labs (Lab 2 — attacks, Lab 3 — defenses).

## Dataset

[Tiny ImageNet (Kaggle)](https://www.kaggle.com/datasets/akash2sharma/tiny-imagenet/data) — reduced version: image classification across 200 classes.

## Method

- **Architecture:** ResNet50 (pretrained on ImageNet)
- **Approach:** Transfer learning — only the last layer is trainable
- **Training:** 5 epochs on Google Colab GPU (T4)

## Results

| Metric | Value |
|---|---|
| **Accuracy** | **0.86** |
| F1-score | balanced across classes |
| Test set size | 1000 images (50 per class) |

Result exceeds the technical requirement (Accuracy ≥ 0.8). Model saved for use in Labs 2 and 3.

## Files in this folder

- `report.pdf` — full lab report (Russian)
- `notebook.ipynb` — Jupyter notebook with training code
