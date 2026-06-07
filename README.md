# MLSecOps Labs

> A connected three-part study of the MLSecOps lifecycle: train → attack → defend.

The three labs form a single research narrative on the same dataset (Tiny ImageNet, image classification):

1. **Lab 1** — Build a baseline ML model (foundation)
2. **Lab 2** — Attack the model with adversarial examples (FGSM, PGD, HopSkipJump)
3. **Lab 3** — Defend the model (Adversarial Training + Total Variation Minimization)

## Key Results

| Stage | Method | Clean Accuracy | Robust Accuracy (PGD ε=0.03) |
|---|---|---|---|
| Baseline (Lab 1) | ResNet50, transfer learning | 86.8% | 7.7% |
| Attack analysis (Lab 2) | PGD attack on baseline | — | drops to 8% |
| Defense (Lab 3) | Adversarial Training | 89.3% | 28.0% (+20.3 pp) |
| Defense (Lab 3) | TV Minimization (w=0.03) | 73.3% | 61.0% (+53.3 pp) |
| Defense (Lab 3) | **Combined: AdvTrain + TV (w≈0.0027)** | **90.3%** | **91.0% (+83.3 pp)** |

The combined defense method achieves near-complete robustness with minimal degradation of clean accuracy.

## Repository Structure

```
.
├── README.md
├── README_RU.md
├── LICENSE
├── lab1_baseline_model/
│   ├── README.md            # описание лабы
│   ├── report.pdf           # отчёт ЛР1
│   └── notebook.ipynb       # код в Jupyter
├── lab2_adversarial_attacks/
│   ├── README.md
│   ├── report.pdf
│   └── notebook.ipynb
└── lab3_adversarial_defense/
    ├── README.md
    ├── report.pdf
    └── notebook.ipynb
```

## Lab 1 — Baseline Model

**Goal:** Form a foundational understanding of the full ML model lifecycle — from data to deployment with focus on reproducibility and documentation, as the basis for MLSecOps.

**What was done:**
- Used Tiny ImageNet (reduced version) — image classification across 200 classes
- Fine-tuned ResNet50 (pretrained on ImageNet), unfrozen last layer only
- Trained for 5 epochs on Google Colab GPU (T4)
- Achieved **Accuracy 0.86**, exceeding the technical requirement (≥ 0.8)
- Saved model for use in subsequent labs

**Key takeaway:** Transfer learning from pretrained ResNet50 enables high accuracy on a small dataset with minimal training time.

## Lab 2 — Adversarial Attacks (FGSM, PGD, HopSkipJump)

**Goal:** Understand security threats to ML models. Practice white-box and black-box attacks using IBM ART library, evaluate vulnerability of the Lab 1 model, and analyze the effectiveness of basic defense methods.

**What was done:**
- **FGSM attack** (white-box, single-step) — at ε=0.05 accuracy dropped from 83% to 32.5%; at ε=0.3 — to 9.5%
- **PGD attack** (white-box, iterative, 40 iterations) — most effective: accuracy dropped to 8%, L2 = 2.42 (least perceptible)
- **HopSkipJump attack** (black-box) — comparable effectiveness without gradient access

**Conclusion:** PGD is the most dangerous white-box attack. HopSkipJump demonstrates model vulnerability even without gradient access. FGSM is the weakest and most visually noticeable.

## Lab 3 — Adversarial Training + TV Minimization Defense

**Goal:** Build robust defenses against adversarial attacks. Implement two protection mechanisms (Adversarial Training and Total Variation Minimization) and a novel combined approach.

**What was done:**

### Method 1 — Adversarial Training
- PGD-based training with ε=0.005, 10 iterations, 5 epochs
- Sub-sample of 2000 images, validation on 300
- Best model (epoch 4): **clean acc 89.3%, robust acc 28.0%**
- Robustness improved +20.3 pp vs baseline (7.7%)

### Method 2 — Total Variation Minimization (TV Filter)
- Preprocessing approach (no retraining needed)
- Optimal weight w=0.03 found via grid search
- **Clean acc 73.3%, robust acc 61.0%** (+53.3 pp vs baseline)
- Higher robustness, but cost in clean accuracy

### Method 3 — **Combined: Adversarial Training + TV Filter** (proposed)
- Sequential application: TV filter (weak, w≈0.0027) on input, then adversarially-trained model
- Fine-grained grid search on filter weights from 0.001 to 0.01
- **Clean acc 90.3%, robust acc 91.0%** — synergistic effect
- **+83.3 pp** robustness vs baseline with minimal clean accuracy loss

**Practical recommendations:**
- If small loss in clean accuracy is acceptable: use TV filter (w≈0.03) — no retraining needed
- If clean accuracy is critical: use the combined approach — maximum robustness with minimal loss

## Reproducibility

All experiments were run on Google Colab (GPU T4). Notebooks available at:
- Lab 1: `https://colab.research.google.com/drive/1fH6yNHkGWa51JzWw3ZsXoS2sZi-OXQ9e?usp=sharing`
- Lab 2, part 1: `https://github.com/samuraii-bit/mlsecops-lab2`
- Lab 2, part 2: `https://colab.research.google.com/drive/1rJx7b5C-R7OLPCg6Vc2uFV_03RyTGro7?usp=sharing`
- Lab 3, part 1: `https://colab.research.google.com/drive/1lLUFvizJv7hEnSCJSGN1Ji1j_h41ccDL?usp=sharing`
- Lab 3, part 2: `https://colab.research.google.com/drive/1mNxhHW3ll26QKOmn0Kq6PTJTS059gqkh?usp=sharing`
Dataset: [Tiny ImageNet (Kaggle)](https://www.kaggle.com/datasets/akash2sharma/tiny-imagenet/data)

## Technologies

`Python` · `PyTorch` · `IBM Adversarial Robustness Toolbox (ART)` · `torchvision` · `numpy` · `matplotlib` · `Jupyter`

## Author

**Timur Muzraev** — Master's degree, HSE University (MIEM), "Information Security and AI Technologies" program.

- GitHub: [@samuraii-bit](https://github.com/samuraii-bit)
- Email: muzraevt@mail.ru
- Telegram: [@youmustdefend](https://t.me/youmustdefend)

## License

MIT — see [LICENSE](LICENSE) for details.
