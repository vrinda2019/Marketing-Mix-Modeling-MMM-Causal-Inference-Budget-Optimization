# Marketing Mix Modeling (MMM), Causal Inference & Budget Optimization

## Overview

Built an end-to-end marketing measurement framework combining **Media Mix Modeling (MMM)**, **causal inference**, and **budget optimization** to evaluate advertising effectiveness and optimize media spend.

## Key Components

### Media Mix Modeling (MMM)
- Adstock transformations for carryover effects
- Saturation modeling for diminishing returns
- Channel contribution and ROI estimation
- TV, Search, and Social media analysis

### Causal Inference
- Difference-in-Differences (DiD)
- Incrementality measurement
- Treatment vs. Control analysis
- Campaign lift estimation

### Budget Optimization
- Constrained optimization using SciPy
- Media allocation recommendations
- Scenario planning and ROI analysis

## Project Structure

```text
marketing-mix-modeling-causal-inference/

├── data/
├── notebooks/
│   ├── 01_data_generation.ipynb
│   ├── 02_eda_marketing_diagnostics.ipynb
│   ├── 03_classical_mmm_model.ipynb
│   ├── 04_budget_optimization.ipynb
│   └── 05_causal_inference_did.ipynb
├── dashboard/
├── reports/
└── README.md
```

## Tech Stack

- Python
- Pandas
- NumPy
- Scikit-Learn
- StatsModels
- SciPy
- Matplotlib

## Resume Highlights

- Built a **Media Mix Modeling (MMM)** framework on **104 weeks of simulated marketing data**, incorporating adstock and saturation effects to estimate channel contribution and ROI.
- Applied **Difference-in-Differences (DiD)** to estimate **incremental marketing lift** and quantify causal campaign impact.
- Developed a **budget optimization engine** to evaluate media allocation scenarios and maximize projected sales under fixed budget constraints.

## Future Work

- Bayesian MMM (PyMC)
- Hill Saturation Curves
- Streamlit Dashboard
- Double Machine Learning (EconML)
