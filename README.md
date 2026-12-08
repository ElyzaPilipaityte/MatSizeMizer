# MatSizeMizer

Code and data for the manuscript:

> **Declining maturity sizes restructure fish community and reduce fisheries yields in a multispecies size-spectrum model**
>
> by Elyza Pilipaityte, Eglė Jakubavičiūtė, Asta Audzijonyte

**Status:** submitted to *Ecosphere*.

**Contact:** elyza.pilipaityte@gamtc.lt

## About the study

This repository contains a multispecies size-spectrum model of the fish community of the Curonian Lagoon (Baltic Sea), built with [mizer](https://sizespectrum.org/mizer/). It is used to explore how declining size at maturity affects fish biomass, size structure, diet, mortality and fisheries yields.

**Modelled groups:** small fish, ruffe, bream, white bream, roach, perch and pikeperch.

**Scenarios:** a 1% annual decline in maturation size (and the associated maximum size), applied to:

- all seven groups,
- the five commercial species (bream, white bream, roach, perch, pikeperch),
- one group at a time,

each compared with a no-change baseline. The main scenarios run for 50 years, both with and without fishing. A further analysis applies the decline to the five commercial species under year-by-year historical fishing mortality.

**Uncertainty** is represented by five alternative calibrated models, selected from 40 candidates.

## Repository contents

### Code

| File | Purpose |
|---|---|
| `model_calibration.qmd` | Builds and calibrates the model, compares candidate models and plots calibration diagnostics |
| `time_varying_wMat.qmd` | Runs the maturity-decline scenarios and analyses biomass, diet, mortality, size spectra and yields |
| `MatSizeMizer.Rproj` | RStudio project file |

### Data and parameters

| File | Contents |
|---|---|
| `curonian_params3.csv` | Species parameters, including observed biomass and yield |
| `curonian_interaction2.csv` | Species interaction matrix |
| `curonian_gear_params.csv` | Fishing gear selectivity and catchability |
| `CLF_1990_2023matrix_ci.csv` | Annual fishing mortality with lower and upper bounds, 1992–2021 |
| `obslandings.csv` | Observed landings of five commercial species, 1990–2023 |
| `size_at_age.csv` | Individual size and age records, 1949–2023 |
| `models.csv` | Summary metrics for the 40 candidate calibrations |

### Calibrated models

| File | Label in code | Resource level (kappa) | External mortality coefficient | Size exponent |
|---|---|---|---|---|
| `M4_kappa7_lambda2.05extMort01_0.25.rds` | M4 | 7 | 0.1 | -1/4 |
| `M5_kappa7_lambda2.05extMort01_0.333.rds` | M5 | 7 | 0.1 | -1/3 |
| `M6_kappa8_lambda2.05extMort01_0.333.rds` | M3 | 8 | 0.1 | -1/3 |
| `M7_kappa9_lambda2.05extMort01_0.333.rds` | M13 | 9 | 0.1 | -1/3 |
| `M12_kappa7_lambda2.05extMort02_0.333.rds` | M12 | 7 | 0.2 | -1/3 |

## How to use the code

### 1. Requirements

[R](https://www.r-project.org/) and [RStudio](https://posit.co/download/rstudio-desktop/), with these packages:

```r
install.packages(c("remotes", "mizer", "tidyverse", "reshape2", "patchwork",
                   "ggh4x", "cowplot", "gt", "assertthat"))

remotes::install_github("sizespectrum/mizerExperimental")
remotes::install_github("sizespectrum/mizerMR")
remotes::install_github("sizespectrum/mizerHowTo")
```

### 2. Get the repository

```bash
git clone https://github.com/ElyzaPilipaityte/MatSizeMizer.git
```

Open `MatSizeMizer.Rproj` in RStudio, so that the relative file paths work.

### 3. Quick start: run one calibrated model

```r
library(mizer)

params <- readRDS("M5_kappa7_lambda2.05extMort01_0.333.rds")

# Fishing effort, in the order: small fish, ruffe, bream, white bream,
# roach, perch, pikeperch
effort <- c(0, 0, 0.111, 0.006, 0.131, 0.077, 0.083)

sim <- project(params, effort = effort, t_max = 50)
plotBiomass(sim)
```

### 4. Reproduce the analysis

Run the `.qmd` files **chunk by chunk** rather than rendering them in one go, because some steps are manual. Each file begins with `rm(list = ls())`, which clears your R workspace.

**Calibration (optional).** The five calibrated models are already included, so you can skip to the scenarios. To repeat the calibration, use `model_calibration.qmd`. Rescaling the resource and recalibrating is repeated by hand until kappa reaches the target value. Tuning reproduction levels can take from about 30 minutes to several hours.

**Scenarios.** Use `time_varying_wMat.qmd`:

1. Run the scenarios **with fishing**, then the biomass summaries.
2. Run the diet, mortality and size-spectrum chunks, and save the fished versions of the plots under new names (for example, copy `diet` to `dietF`).
3. Run the scenarios **without fishing**. This overwrites `all_model_results`.
4. Run the same analysis chunks again, then combine the fished and unfished plots.
5. For yields under historical fishing, run the "Yield changes" chunk first (it defines the models and fishing data), then "Yields with true effort".

Figures are not saved automatically. Uncomment the relevant `ggsave()` line to export one. The plots use the Gill Sans font (`family = "gillsans"`); if it is not available on your system, remove or replace that argument.

## Citation

If you use this code or data, please cite:

> Pilipaityte, E., Jakubavičiūtė, E., & Audzijonyte, A. Declining maturity sizes restructure fish community and reduce fisheries yields in a multispecies size-spectrum model. Manuscript submitted to *Ecosphere*.

## Funding

This study was supported by a PhD scholarship from the State Scientific Research Institute Nature Research Centre.

## Acknowledgements

We would like to thank Max Lindmark (Swedish University of Agricultural Sciences) for carefully reading the manuscript and providing valuable comments and suggestions. We also thank Gustav Delius (University of York) for valuable consultations on mizer models during the initial stage of the analysis.

## License

Released under the [MIT License](LICENSE).