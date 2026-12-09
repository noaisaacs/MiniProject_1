# Mini-Project #1: From Data Generation to Scientific Analysis

## Overview
This repository contains two Python notebooks for the Mini-Project:

1. **`Q1_neural_spikes.ipynb`**: Modeling, visual/numerical analysis, validation checks, and multi-realization comparison of regular, irregular, and bursting neural firing patterns.
2. **`Q2_laptop_analysis.ipynb`**: Data audit, cleaning, feature construction, exploratory analysis, outlier sensitivity analysis, and scientific interpretation of the laptop price dataset.

## Repository Structure
- `Q1_neural_spikes.ipynb` – Part 1 notebook
- `Q2_laptop_analysis.ipynb` – Part 2 notebook
- `laptop_price_dataset .csv` – Dataset used in Part 2
- `figures/` – Saved figures from both notebooks
- `requirements.txt` – Python dependencies
- `AI_USAGE.md` – Documentation of AI assistance and verification

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook
```

## Main Findings

### Question 1: Neural Spike Patterns
- Similar mean firing rates (~10 Hz) can hide completely different firing patterns.
- Raster plots, ISI distributions, and summary statistics (especially CV and median vs. mean ISI) clearly separate **Regular** (CV ≈ 0), **Irregular** (CV ≈ 1), and **Bursting** (CV > 1) activity.
- Across 5 stochastic realizations, exact spike times vary, but each model's structural and statistical signature remains consistent.

### Question 2: Laptop Data Analysis
- Laptop prices (n = 1,275) are strongly right-skewed (median €989, mean €1,135).
- RAM shows a strong positive association with price (Pearson r = 0.74, Spearman ρ = 0.76), though prices vary widely within the same RAM tier.
- Median prices follow a clear storage hierarchy (`SSD + HDD` > `SSD` > `HDD` > `Flash Storage`), and laptop category (`TypeName`) strongly affects price even at the same RAM size.
- 28 high-end upper-tail outliers (2.2%) represent genuine Gaming/Workstation models and were retained; sensitivity analysis confirmed that the main findings remain stable with or without them.
