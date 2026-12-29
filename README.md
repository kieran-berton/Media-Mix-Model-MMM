# Bayesian Marketing Mix Model (MMM) with PyMC

A from-scratch walkthrough of exploratory data analysis, preprocessing, and Bayesian Marketing Mix Modeling using **PyMC** and **ArviZ** on Google Meridian's simulated geo-level dataset (`geo_all_channels.csv`).

## Project Overview

- **Dataset:** Geo-level weekly panel (40 geos, 156 weeks) with 5 paid media channels, 1 organic channel, promotional intensity (`Promo`), market controls (`competitor_sales_control`, `sentiment_score_control`), and time-invariant `population`.
- **Goal:** Quantify channel-level contribution, carryover (adstock), and diminishing returns (saturation) using a transparent, custom Bayesian workflow rather than a black-box wrapper.

## Project Structure

```text
.
├── notebooks/
│   ├── 01_data_prep_and_eda.ipynb   # Integrity checks, zero-activity/flighting audit, CPM stability, correlations & VIF
│   └── 02_bayesian_mmm.ipynb        # Leakage-free scaling, PyMC model specification, MCMC diagnostics & attribution
├── requirements.txt                 # Python dependencies
└── README.md
```

## Setup & Installation

1. Clone this repository and navigate to the project directory.
2. (Recommended) Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # On Windows: .venv\Scripts\activate
   ```
3. Install the required packages from `requirements.txt`:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

Launch Jupyter and run the notebooks in order:

```bash
jupyter notebook
```

1. **`notebooks/01_data_prep_and_eda.ipynb`** — Downloads the simulated geo dataset, verifies panel completeness, audits zero-spend/impression flighting (including `Channel2`), inspects CPM stability, checks control variance, and runs correlation/VIF diagnostics.
2. **`notebooks/02_bayesian_mmm.ipynb`** — Applies role-specific, leakage-free scaling (population scaling and non-zero anchors for media; unit standardization for signed controls), builds and samples the PyMC MMM, and evaluates posterior diagnostics and channel contributions.