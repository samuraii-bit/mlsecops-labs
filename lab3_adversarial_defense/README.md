# Lab 3 — Adversarial Training + TV Minimization Defense

**Course:** MLSecOps, "Information Security and AI Technologies" Master's program, HSE University (MIEM).

## Goal

Build robust defenses against adversarial attacks. Implement two standard protection mechanisms (Adversarial Training and Total Variation Minimization) and propose a novel combined approach.

## Methods

### Method 1 — Adversarial Training
Retrain the model on a mix of clean and adversarially perturbed examples.

- PGD-based training: ε=0.005, eps_step=0.00125, 10 iterations
- 5 epochs with early stopping on validation robustness
- Sub-sample: 2000 images training, 300 validation

### Method 2 — Total Variation Minimization (TV Filter)
Preprocess inputs by minimizing total variation — removes high-frequency adversarial perturbations.

- No retraining required, applied at inference time
- Optimal weight w=0.03 found via grid search over w ∈ {0.01, 0.02, 0.03, 0.04, 0.05, 0.1, 0.15, 0.2}

### Method 3 — Combined: Adversarial Training + TV Filter
Sequential application: weak TV filter on input, then adversarially-trained model.

- Fine-grained grid search on filter weights from 0.001 to 0.01
- Optimal weight w≈0.0027 found

## Results

| Method | Clean Accuracy | Robust Accuracy (PGD ε=0.03) | Δ vs baseline |
|---|---|---|---|
| Baseline (Lab 1 model) | 86.8% | 7.7% | — |
| Adversarial Training | 89.3% | 28.0% | **+20.3 pp** |
| TV Filter (w=0.03) | 73.3% | 61.0% | **+53.3 pp** |
| **Combined (AdvTrain + TV w≈0.0027)** | **90.3%** | **91.0%** | **+83.3 pp** |

The combined method achieves **synergistic effect**: near-complete robustness with minimal degradation of clean accuracy.

## Practical Recommendations

- **If small loss in clean accuracy is acceptable:** use TV filter (w≈0.03) — no retraining needed, easily integrable into existing pipelines.
- **If clean accuracy is critical:** use the combined approach — train adversarially, apply weak TV filter (w ≈ 0.002–0.003) at inference. Maximum robustness with minimal loss.
- **Adversarial Training alone is insufficient against strong attacks**, but serves as a good foundation for further reinforcement.

## Files in this folder

- `report.pdf` — full lab report (Russian)
- `notebook_part1.ipynb` — Jupyter notebook with defense implementations (part 1)
- `notebook_part2.ipynb` — Jupyter notebook with defense experiments (part 2)
