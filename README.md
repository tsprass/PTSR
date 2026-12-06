# PTSR: Positive Time Series Regression

[![CRAN status](https://www.r-pkg.org/badges/version/PTSR)](https://CRAN.R-project.org/package=PTSR)
![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)

## Overview

**PTSR** provides a collection of functions to simulate, estimate, and forecast a wide range of observation-driven dynamic regression models for positive time series. The package implements the methodology introduced in Prass, Pumi, Taufemback, & Carlos (2025), supporting flexible link functions ($g_1$ and $g_2$), exogenous covariates (optionally included in the autoregressive recursion), lag-specific ARMA polynomials, and partial maximum likelihood estimation.

## Supported Distributions

All eight positive conditional distributions are reparameterized in terms of the conditional mean $\mu_t = \mathbb{E}(Y_t \mid \mathcal{F}_{t-1})$ and, for two-parameter families, a dispersion/shape parameter $\varphi$:

| Distribution | Density | Random Generator | Parameters |
| :--- | :--- | :--- | :--- |
| **Beta-Prime** | `d.betap()` | `r.betap()` | $(\mu, \varphi)$ |
| **Chi-squared** | `d.chi()` | `r.chi()` | $\mu$ |
| **Fisher-Snedecor ($F$)** | `d.F()` | `r.F()` | $(\mu, \varphi)$ |
| **Gamma** | `d.gamma()` | `r.gamma()` | $(\mu, \varphi)$ |
| **Inverse Gaussian** | `d.invGauss()` | `r.invGauss()` | $(\mu, \varphi)$ |
| **Log-Logistic** | `d.logLogis()` | `r.logLogis()` | $(\mu, \varphi)$ |
| **Log-Normal** | `d.logNorm()` | `r.logNorm()` | $(\mu, \varphi)$ |
| **Rayleigh** | `d.ray()` | `r.ray()` | $\mu$ |

User-defined conditional distributions following the same argument signature are also supported.

## Installation

Install the released version from CRAN:

```r
install.packages("PTSR")
```

Or install the development version from GitHub:

```r
# install.packages("remotes")
remotes::install_github("tsprass/PTSR")
```

## Quick Example

```r
library(PTSR)

# Simulate a Chi-squared PTSR(2, 0) series with phi_1 = 0, phi_2 = -0.3
sim <- ptsr.sim(
  n = 1000,
  burn = 100,
  alpha = 5,
  phi = c(0, -0.3),
  seed = 1929,
  rdist = r.chi,
  link1 = "log",
  link2 = "log"
)

# Fit a lag-specific model fixing phi_1 = 0
fit <- ptsr.fit(
  start = c(0, 0),
  yt = sim$yt,
  fit.alpha = TRUE,
  p = 2,
  q = 0,
  arlag = 2,
  ddist = d.chi,
  link1 = "log1",
  link2 = "log",
  method = "Nelder-Mead",
  control = list(maxit = 1000)
)
summary(fit)

# Out-of-sample forecasting (5 steps ahead)
pred <- predict(fit, nnew = 5)
pred$forecast
```

## Main Functions

| Function | Description |
| :--- | :--- |
| `ptsr.sim()` | Simulate positive time series from any built-in or user-defined conditional distribution |
| `ptsr.fit()` | Estimate PTSR parameters via partial maximum likelihood (`optim`) |
| `ptsr.link()` | Return built-in link functions, their inverses, and derivatives (`"log"`, `"log1"`, `"identity"`, etc.) |
| `summary()` | Compute asymptotic standard errors, Wald $z$-tests, log-likelihood, AIC, BIC, and HQ |
| `predict()` | Compute $h$-step-ahead conditional mean forecasts for a fitted `ptsr` object |
| `print()` | Print a concise summary of a fitted `ptsr` object |

## Companion Code

Reproducible scripts, data, Monte Carlo outputs, tables, and figures for the accompanying paper are available at [tsprass/Codes_PTSR_CompStat](https://github.com/tsprass/Codes_PTSR_CompStat).

## Citation

If you use `PTSR` in your work, please cite:

```bibtex
@article{prass2025ptsr,
  author  = {Prass, Taiane Schaedler and Pumi, Guilherme and Taufemback, Cleiton Guollo and Carlos, Jonas Hendler},
  title   = {Positive time series regression models: theoretical and computational aspects},
  journal = {Computational Statistics},
  year    = {2025},
  volume  = {40},
  number  = {3},
  pages   = {1185--1215},
  doi     = {10.1007/s00180-024-01531-z}
}
```

## License

GPL (>= 3)
