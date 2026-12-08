# What explains price-to-rent ratios? Replication of Vogt (2025) and an extension to German counties

AI for Finance capstone project (Type B: replication).

## What this repository does

1. **Replicates** Vogt, J. (2025), *Understanding Price-to-Rent Ratios Through Simulation-Based Distributions and
   Explainable Machine Learning*, Real Estate Management and Valuation 33(3), 36–48,
   https://doi.org/10.2478/remav-2025-0024. It covers the bootstrapped distributions (Table 1, Figure 3), the
   boosted-tree model and its benchmarks (Table 2), variable importance, partial dependence and SHAP
   (Table 3, Figures 4–8), and actual vs. predicted PTR in 2019 (Table 4).
2. **Tests the replication for robustness and look-ahead bias:** 50 random country splits, cross-validation by
   country, features computed only from past data with a strict time split, and Diebold-Mariano tests.
3. **Extends** the approach to 401 German counties (2007–2025). It tests the model on unseen counties and unseen
   years, and backtests whether the model's "mispricing" signal predicts subsequent returns, compared with a naive
   price-to-rent rule, after transaction costs and across two market regimes.
4. **Groups the counties into types of region** with unsupervised learning, flags unusual data, and closes with a
   case study of Saxony's 13 counties.

## Course methods used (AI for Finance, Lectures 1–9)

| Lecture | Where it is used in the notebook |
|---|---|
| 2 – Linear models | OLS, Ridge and Lasso benchmarks; R², RMSE, MAE; VIF check of correlated features; train/test, K-fold and time-ordered validation |
| 3 – Trees & ensembles | Gradient boosting (main model), random forest, hyper-parameter search, impurity **and** held-out permutation importance, partial dependence, SHAP |
| 4 – Unsupervised | K-means clusters of counties (elbow + silhouette), PCA map, adjusted Rand index vs. official settlement types, cluster-neutral signals, isolation forest for anomalies |
| 5 – Time series | Holt exponential smoothing, rolling windows, block bootstrap, walk-forward backtest, no-change benchmark, leakage test (shuffled vs. time-ordered), Diebold-Mariano tests, Newey-West t-statistics |
| 6 – Neural networks | MLP benchmark in the replication |
| 7–9 – LSTM/CNN, RL, GenAI | Not used; Section 5.6 explains why (Lecture 8's own RL checklist) |

## How to run

**Google Colab (recommended):**
1. Open the notebook directly in Colab:
   https://colab.research.google.com/github/eriksalzsieder/ptr-capstone/blob/main/PTR_Vogt_replication_Germany.ipynb
2. Runtime → Run all.

Nothing needs to be uploaded. The JST file is downloaded from `data/JSTdatasetR6.xlsx` in this repository, and the
German county data (about 4 MB) from the authors' GitHub repository with a sparse `git` checkout. A full run takes about 15 minutes. All tables are saved to `tables/` and all figures to `figures/`.
Every random step uses the seed 42, so the numbers are identical on every run.

**Locally:** `pip install -r requirements.txt` and run the notebook (`git` must be installed). The data files are
downloaded the same way as in Colab. To use an existing clone of the AHS repository, set the environment variable `AHS_LOCAL`
to its path.

## Data

| Data | Source | Used for |
|---|---|---|
| Jordà-Schularick-Taylor Macrohistory Database, Release 6 (`data/JSTdatasetR6.xlsx`, a copy of the file from https://www.macrohistory.net/data/) | https://www.macrohistory.net/data/ | Replication (16 countries with rent data, 1870–2019) |
| AHS residential price and rent indices, county level, 2026 edition | https://github.com/Ahlfeldt/AHS2023-toolkit (`APPLICATIONS/DATA/OUTPUT/2026`) | German extension |
| Postcode covariates (income 2005, distance to CBD), settlement types, postcode–county crosswalk, postcode population | same repository (`APPLICATIONS/DATA/INPUT`, `APPLICATIONS/XWALKS`) | German extension |

Required citations: Jordà, Schularick & Taylor (2017), *Macrofinancial History and the New Business Cycle Facts*,
NBER Macroeconomics Annual 31; Ahlfeldt, Heblich & Seidel (2023), *Micro-geographic property price and rent
indices*, Regional Science and Urban Economics 98, https://doi.org/10.1016/j.regsciurbeco.2022.103836.

## Assumptions where the paper is not specific

- Window for the "experienced" variances: 20 years (5 years in the German panel, which starts in 2007).
- Holt smoothing: α = 0.3, β = 0.1, run forward in time only.
- Eight features: the paper's Table 3 lists seven, but its Figure 6b also shows 5-year price growth.
- Outlier filter (2.5 × IQR) applied to features, not to the PTR, so that Australia 2019 stays in the sample as in
  the paper's Table 4.
- The rent index is built as `hpnom × housing_rent_yd`, because JST's own rent index (`rent_ipolated`) has only 29
  observations.
- JST Release 6 differs slightly from the release used in the paper: 2019 PTRs match exactly for 10 of 16 countries.

## Files

| File | Content |
|---|---|
| `PTR_Vogt_replication_Germany.ipynb` | The full analysis, commented, runs top to bottom |
| `requirements.txt` | Python packages |
| `data/JSTdatasetR6.xlsx` | JST Macrohistory Database, Release 6 (input data) |
| `tables/` | Every table in the report (CSV), created by the notebook |
| `figures/` | Every figure in the report (PNG), created by the notebook |

## Use of generative AI

The code was developed with the help of Claude (Anthropic) as a coding assistant. This is disclosed in the
manuscript as the course's AI policy requires.
