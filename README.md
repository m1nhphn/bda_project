# Cigarette prices and consumption in US states: pooled versus hierarchical Bayesian models

Project for **Bayesian Data Analysis (CS-E5710), Aalto University, 2026**.

**Authors:** Hieu Ngo, Khoi Pham, Minh Pham

This repository contains a full Bayesian workflow analysis of cigarette demand in 46 US states
(1963–1992). It includes the code for every step, from data preparation to model comparison,
and the figures and tables used in the report.

- Course project page: https://avehtari.github.io/BDA_course_Aalto/project.html
- Project rubric: https://avehtari.github.io/BDA_course_Aalto/project_rubric.html

---

## Research question

How strongly is cigarette consumption per person associated with real cigarette prices in US
states, and does a hierarchical model with state-specific price elasticities predict better
than a pooled linear regression?

## Data

- **Source:** the `Cigar` panel of Baltagi and Levin (1992), also distributed with the R
  package `plm`.
- **Size:** 1,380 observations, 46 states (45 states and the District of Columbia) × 30 years,
  1963–1992. No missing values.
- **Outcome:** `sales`, packs sold per person aged 14 and over per year. Modelled as
  `log(sales)`.
- **Predictors:**
  - log real price per pack, `log(price / cpi)`: the variable of interest
  - log real minimum price in neighbouring states, `log(pimin / cpi)`: cross-border buying
  - log real disposable income per person, `log(ndi / cpi)`
  - year, centred and measured in decades
- **Preprocessing:** prices and income are deflated with the consumer price index (1983 = 100),
  log-transformed and centred, so regression slopes can be read as elasticities.
- **Earlier analyses:** Baltagi and Levin (1986, 1992) and Baltagi, Griffin and Xiong (2000)
  analysed the same panel with classical (non-Bayesian) panel estimators. Our analysis uses
  Bayesian hierarchical models, which estimate the state-specific elasticities and the
  variation between states jointly instead of choosing between full pooling and separate
  per-state fits.

## Models

All models use a normal observation model for log sales and are fitted with `brms`.

| Model | Structure | brms formula |
|---|---|---|
| M1a | Pooled, price only | `log_sales ~ log_rprice_c` |
| M1b | Pooled, price + controls | `log_sales ~ log_rprice_c + log_rpimin_c + log_rincome_c + year_c` |
| M2a | Hierarchical, price only | `log_sales ~ log_rprice_c + (1 + log_rprice_c \| state)` |
| M2b | Hierarchical, price + controls | `... + (1 + log_rprice_c \| state)` |
| M3 | Hierarchical with state-specific trends | `... + (1 + log_rprice_c + year_c \| state)` |

**Priors** (all proper and set explicitly; no brms default priors left in use):

| Parameter | Prior |
|---|---|
| Intercept | normal(4.8, 1), since log(120) ≈ 4.8 |
| Price and control slopes | normal(0, 1) |
| Year trend (per decade) | normal(0, 0.5) |
| Residual SD σ | half-normal(0, 0.5) |
| State-level SDs τ | half-normal(0, 0.5) |
| Correlation matrix Ω | LKJ(2) |

## Bayesian workflow

Each step required by the course rubric, and where it is done:

| Workflow step | What we did |
|---|---|
| Prior predictive checks | Simulated data from the priors of every model (`sample_prior = "only"`) |
| Inference | 4 chains. Pooled models: 2000 iterations (1000 warmup). Hierarchical models: 4000 iterations (1000 warmup), because shorter chains mixed slowly. `seed = 2026` |
| Convergence diagnostics | R̂, bulk and tail ESS, divergent transitions and tree-depth hits for all models |
| Posterior predictive checks | Density overlays, min/max test statistics and LOO-PIT for all models, plus a check of residual autocorrelation within states |
| Prior sensitivity | Power-scaling with `priorsense`, and refits with all prior scales ×0.25 and ×5, for all models |
| Model comparison | PSIS-LOO (with Pareto k̂ checks and moment matching available), LOO-R², and leave-states-out 10-fold cross-validation |

## Main results

- In the preferred model (M3), a 10% higher real price is associated with about **6.1% fewer
  packs per person** (90% credible interval 5.6% to 6.6%). Without state-specific trends (M2b),
  the estimate is about 7.6%.
- The hierarchical models predict much better than the pooled models, both for missing years
  in observed states (PSIS-LOO) and for new states (leave-states-out CV).
- Price responses differ between states, with state-specific elasticities from about −1.0 to −0.4.
- The results describe associations, not causal effects of taxes. Residual autocorrelation
  within states means the credible intervals are somewhat too narrow.

See the report for the full analysis and discussion.

## Repository structure

```
data/                 raw data (Cigar.csv) and processed data
code/setup.R          shared setup: packages, preprocessing, model formulas, priors, fitting functions
01_data.qmd           data loading, preprocessing and exploratory plots
...                   one Quarto file per workflow stage
08_results.qmd        results and state-specific elasticities
export_report.R       exports the figures and tables used in the report
figures/              figures for the report and slides
tables/               LaTeX tables for the report
fits/                 cached brms fits (not tracked by git)
report/               report source and PDF
```

## Reproducing the analysis

1. Install R (≥ 4.x), CmdStan via `cmdstanr`, and the packages `brms`, `cmdstanr`,
   `posterior`, `bayesplot`, `loo`, `priorsense`, `ggplot2`, `dplyr`, `patchwork` and `ggdist`.
2. Run the Quarto files `01_data.qmd` to `08_results.qmd` in order. Fitted models are
   cached in `fits/`, so later runs are fast.
3. Run `export_report.R` to recreate the figures and tables in `figures/` and `tables/`.

The package versions we used are listed in the report appendix.

## Use of AI

AI tools were used during the project, as allowed by the course. How they were used is
described in the AI-use section of the report.

## References

- Baltagi, B. H. and Levin, D. (1986). Estimating dynamic demand for cigarettes using panel
  data: the effects of bootlegging, taxation and advertising reconsidered. *Review of Economics
  and Statistics*, 68(1), 148–155.
- Baltagi, B. H. and Levin, D. (1992). Cigarette taxation: raising revenues and reducing
  consumption. *Structural Change and Economic Dynamics*, 3(2), 321–335.
- Baltagi, B. H., Griffin, J. M. and Xiong, W. (2000). To pool or not to pool: homogeneous
  versus heterogeneous estimators applied to cigarette demand. *Review of Economics and
  Statistics*, 82(1), 117–126.
- Bürkner, P.-C. (2017). brms: an R package for Bayesian multilevel models using Stan.
  *Journal of Statistical Software*, 80(1), 1–28.
- Kallioinen, N., Paananen, T., Bürkner, P.-C. and Vehtari, A. (2024). Detecting and
  diagnosing prior and likelihood sensitivity with power-scaling. *Statistics and Computing*, 34, 57.
- Vehtari, A., Gelman, A. and Gabry, J. (2017). Practical Bayesian model evaluation using
  leave-one-out cross-validation and WAIC. *Statistics and Computing*, 27, 1413–1432.