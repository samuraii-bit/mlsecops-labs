# Lab 2 — Adversarial Attacks (FGSM, PGD, HopSkipJump)

**Course:** MLSecOps, "Information Security and AI Technologies" Master's program, HSE University (MIEM).

## Goal

Understand security threats to ML models. Practice white-box and black-box adversarial attacks using IBM Adversarial Robustness Toolbox (ART). Evaluate the vulnerability of the model trained in Lab 1.

## Methods Tested

### FGSM (Fast Gradient Sign Method)
White-box, single-step attack: computes gradient of loss w.r.t. input, adds a small perturbation in the direction of the sign of the gradient. Controlled by parameter ε.

### PGD (Projected Gradient Descent)
White-box, iterative attack: multiple FGSM-like steps with projection back to ε-ball. More effective than FGSM but more computationally expensive.

### HopSkipJump
Black-box attack: requires only query access to the model (no gradients). Iteratively estimates the gradient direction through queries.

## Results

| Attack | Type | Accuracy after attack | L2 distortion |
|---|---|---|---|
| Baseline (no attack) | — | 83% | — |
| FGSM (ε=0.05) | white-box | 32.5% | low |
| FGSM (ε=0.3) | white-box | 9.5% | visible noise |
| **PGD (ε=0.05, 40 iter)** | white-box | **8%** | **2.42 (least visible)** |
| HopSkipJump | black-box | comparable | larger distortion |

## Conclusion

- **PGD is the most dangerous white-box attack** — high attack success with minimal perceptible perturbation.
- **HopSkipJump demonstrates model vulnerability even without gradient access** — defense cannot rely on hiding gradients.
- **FGSM is the weakest** — fast but easy to detect visually at high ε.

## Files in this folder

- `report.pdf` — full lab report (Russian)
- `notebook.ipynb` — Jupyter notebook with attack implementations
