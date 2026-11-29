# Fuzzy Time Series (FTS) Forecasting

A from-scratch Python implementation of **1st-order and higher-order Fuzzy Time Series (FTS)** forecasting models using equally spaced triangular membership functions (50% overlap), frequency-weighted Fuzzy Logical Relationship Groups (FLRGs), and grid-search hyperparameter analysis.

Author: Alireza Salahi — Fuzzy Sets and Systems Course Project (February 2026)

## Features

- **No Data Leakage:** Sequential 80/20 train/test split with the universe of discourse $U = [\min(\text{train}), \max(\text{train})]$ fitted strictly on training data.
- **Triangular Partitioning:** $N$ equally spaced triangular membership functions with 50% overlap (adjacent triangles intersect at $\mu = 0.5$).
- **Higher-Order FLRGs:** Supports arbitrary model orders $k$ (evaluated across $k \in \{1, \dots, 8\}$ and odd partition counts $N \in \{5, 7, \dots, 35\}$).
- **Frequency-Weighted Defuzzification:** Predicts crisp values using the frequency-weighted average of consequent fuzzy set centers:
  $$\hat{y}_t = \frac{\sum f_i \cdot c_i}{\sum f_i}$$
- **Robust Edge-Case Handling:**
  - Out-of-range inputs are clamped to the training universe bounds before fuzzification.
  - Unseen antecedents fall back to **persistence** (predicting the last observed crisp value).
- **Evaluation & Diagnostics:** Computes RMSE, MAE, and MAPE, generates parameter sensitivity heatmaps, plots membership functions and one-step-ahead forecasts, exports FLRG rule tables, and includes an interactive prediction interface in the notebook.

## Datasets

1. **Mackey-Glass Time Series** (`value`) — chaotic benchmark time series (1,000 points: 800 train / 200 test).
2. **Specimens Time Series** — evaluated independently on three target columns:
   - `TOTAL SPECIMENS` (`spec total`)
   - `TOTAL A` (`spec A`)
   - `TOTAL B` (`spec B`)

## Key Results (Test Set)

Configurations were selected to balance forecasting accuracy against rule-base interpretability (FLRG count) rather than blindly maximizing partition granularity:

| Dataset | Order ($k$) | Partitions ($N$) | RMSE | MAE | MAPE (%) | FLRG Count |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Mackey-Glass** | 2 | 21 | 0.04 | 0.03 | 5.25 | 76 |
| **Specimens (Total)** | 3 | 25 | 7761.38 | 5634.39 | 6.15 | 114 |
| **Specimens (Total A)** | 2 | 17 | 2810.95 | 1372.22 | 48.52 | 29 |
| **Specimens (Total B)** | 4 | 13 | 283.11 | 196.48 | 42.20 | 35 |

> Full analysis, heatmaps, sensitivity curves, and top FLRG tables are available in [`docs/FTS_Project_Report.pdf`](docs/FTS_Project_Report.pdf).

## Visual Highlights

### Triangular Membership Functions (50% Overlap)
![Mackey-Glass Triangular Membership Functions](results/figures/mackey_mfs.png)

### Hyperparameter Grid Search (Order vs. Partitions)
![Mackey-Glass RMSE Heatmap](results/figures/mackey_rmse_heatmap.png)

### One-Step-Ahead Forecast Performance
![Mackey-Glass Actual vs Predicted](results/figures/mackey_actual_vs_predicted.png)
![Specimens Total Actual vs Predicted](results/figures/spec_total_actual_vs_predicted.png)

## Project Structure

```text
├── data/               # Raw CSV time series datasets
├── docs/               # Full project report (PDF)
├── notebooks/          # End-to-end experiments, plots, and interactive UI
├── results/
│   ├── figures/        # Saved heatmaps, MF plots, and forecast charts
│   └── flrg_tables/    # Exported FLRG CSV rule tables
├── src/                # (Optional) Modular FTS implementation
├── requirements.txt
└── README.md
