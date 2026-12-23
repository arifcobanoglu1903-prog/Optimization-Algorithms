# Surrogate-Assisted Structural Optimization

This repository contains Jupyter notebooks for surrogate-model-based constrained
optimization of a structural design with eight decision variables (`x1`–`x8`).

The optimization objective is to **minimize mass** while satisfying deformation,
stress and fatigue-life constraints. Surrogate models replace expensive finite
element analyses during optimization:

- **GPR** – Gaussian Process Regressor
- **SVR** – Support Vector Regressor
- **MLP** – Multi-Layer Perceptron

Optimization algorithms compared in the notebooks:

- **MPFA** – Modified Arctic Fox Optimizer
- **PSO** – Particle Swarm Optimization
- **GA** – Genetic Algorithm

## Repository Structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md                  # Place LHS.csv here (not included)
└── notebooks/
    ├── 01_mpfa_gpr_sensitivity_analysis.ipynb
    ├── 02_mpfa_gpr_optimization.ipynb
    ├── 03_mpfa_vs_pso_comparison.ipynb
    ├── 04_mpfa_vs_ga_comparison.ipynb
    ├── 05_mpfa_vs_pso_vs_ga_comparison.ipynb
    ├── 06_mpfa_svr_optimization.ipynb
    ├── 07_mpfa_mlp_optimization.ipynb
    └── 08_surrogate_convergence_comparison.ipynb
```

## Notebooks

| # | Notebook | Description |
|---|----------|-------------|
| 01 | `01_mpfa_gpr_sensitivity_analysis.ipynb` | Trains GPR surrogates, evaluates 5-fold CV metrics, runs Sobol and SHAP sensitivity analyses, then optimizes with MPFA. |
| 02 | `02_mpfa_gpr_optimization.ipynb` | Trains GPR surrogates and runs MPFA optimization; plots actual vs. predicted values, convergence and variable evolution. |
| 03 | `03_mpfa_vs_pso_comparison.ipynb` | Compares MPFA and PSO over 10 random seeds; reports best/worst/mean/std, Wilcoxon test and comparison plots. |
| 04 | `04_mpfa_vs_ga_comparison.ipynb` | Compares MPFA and GA in a single run; reports comparison table, convergence curves and variable evolution. |
| 05 | `05_mpfa_vs_pso_vs_ga_comparison.ipynb` | Three-way comparison of MPFA, PSO and GA on the same GPR surrogates. |
| 06 | `06_mpfa_svr_optimization.ipynb` | Trains SVR surrogates and runs MPFA optimization. |
| 07 | `07_mpfa_mlp_optimization.ipynb` | Trains MLP surrogates and runs MPFA optimization. |
| 08 | `08_surrogate_convergence_comparison.ipynb` | Compares MPFA convergence when using SVR, GPR and MLP surrogates in a single plot. |

## Requirements

Python 3.10+ is recommended.

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

The notebooks use standard Jupyter/IPython features, `numpy`, `pandas`,
`matplotlib`, `scikit-learn`, `scipy`, `shap` and `SALib`.

## Data

The notebooks read the Latin Hypercube Sampling dataset `LHS.csv`. The data file
is **not included** in this repository. Place it in the `data/` directory:

```text
data/LHS.csv
```

The notebooks automatically search for `LHS.csv` in the current directory, the
`data/` directory, `../data/` and the notebook's parent directory.

Required columns:

- Design variables: `x1`, `x2`, `x3`, `x4`, `x5`, `x6`, `x7`, `x8`
- FEA responses: `Tot-Deformation-Max`, `Stress-Max`, `Life-Min`

If the dataset is confidential, keep `data/LHS.csv` out of Git (add it to
`.gitignore`) and share it separately.

## Usage

From the repository root:

```bash
jupyter lab
```

Open the notebooks in `notebooks/` and run them in numeric order. Each notebook
is self-contained and defines the functions it needs.

Generated figures (`.jpg` / `.png`) and CSV summaries are written to the current
working directory when a notebook runs. The notebooks were cleaned of stored
outputs so the repository stays lightweight; run them locally to regenerate
results.

## Optimization Problem Summary

- **Objective:** minimize total mass
  `m(x) = W_base - k * ((x1*x2) + (x3*x4) + (x5*x6) + (x7*x8))`
- **Decision variables:** 8 geometric design variables with box bounds
- **Constraints:**
  - Maximum deformation within `[D_MIN, D_MAX]`
  - Maximum stress below allowable stress / safety factor
  - Minimum fatigue life
  - Geometric constraints: `x2 + x4 <= 80`, `x1 + x3 <= 260`
- **Constraint handling:** exterior penalty method with adaptive penalty
  multipliers (`R1`, `R2`)

## Notes

- Stored notebook outputs and Colab-specific metadata were removed.
- `%reset` and in-notebook `pip install` cells were removed; install
  dependencies with `requirements.txt` instead.
- If you want others to reuse this work, add a `LICENSE` file before publishing.
