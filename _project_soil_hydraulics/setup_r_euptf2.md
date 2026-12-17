---
title: "Setup: R and euptf2"
layout: single
sidebar:
  nav: "project_soil_hydraulics"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Install R and the R package euptf2 (European hydraulic pedotransfer functions, euptfv2) on macOS, Linux or Windows; xspatula calls it through Rscript."
permalink: /project_soil_hydraulics/setup_r_euptf2/
author_profile: false
date: 2026-12-17 08:00:00 +0100
last_modified_at: 2026-12-17 08:00:00 +0100
---

The pedotransfer functions euptfv2 (Szabó et al. 2021) exist only as an R package, `euptf2`. xspatula calls it through `Rscript` in a subprocess (no rpy2). The only requirements are:

- R;
- the package euptf2 and its dependencies;
- `Rscript` on the PATH.

**Code** (in `xspatula_ai4sh`): `src/ai4sh/euptf.py` (Python side) and `src/ai4sh/r/euptf2_predict.R` (R side).

## 1. Install R

**macOS** (tested):

```
brew install r
```

with [Homebrew](https://brew.sh). Alternatively, use the installer from [CRAN](https://cran.r-project.org).

**Linux** (Debian/Ubuntu; not tested by us):

```
sudo apt install r-base r-base-dev build-essential libcurl4-openssl-dev libssl-dev libxml2-dev
```

The compiler is needed because ranger, Rcpp and RcppEigen are built from source. On other distributions, use the equivalent packages, e.g. `dnf install R` on Fedora.

**Windows** (not tested by us):

- Install R with the installer from [CRAN](https://cran.r-project.org).
- Install the **Rtools** version that matches the R version. The euptf2 README says Rtools is needed for R ≥ 4.0.
- Add R's `bin` folder (e.g. `C:\Program Files\R\R-4.x.x\bin`) to PATH, so that `Rscript` is found.

## 2. Install euptf2

The same R commands on every system, once R is installed:

```
Rscript -e 'install.packages(c("remotes","ranger","glue","Rdpack","data.table"), repos="https://cloud.r-project.org"); remotes::install_github("tkdweber/euptf2")'
```

The installation downloads the fitted random forest models, a large package. Expect several minutes.

On Windows the quoting differs: double quotes outside, single quotes inside:

```
Rscript -e "install.packages(c('remotes','ranger','glue','Rdpack','data.table'), repos='https://cloud.r-project.org'); remotes::install_github('tkdweber/euptf2')"
```

## 3. Check

```
Rscript -e 'library(euptf2); packageVersion("euptf2")'
```

should print `[1] '1.0.0'`. If it says `there is no package called 'euptf2'`, the package is in a library R does not search by default. Add that folder first, e.g. for `~/Library/R/library`:

```
Rscript -e '.libPaths(c("~/Library/R/library", .libPaths())); library(euptf2); packageVersion("euptf2")'
```

## Package library

If euptf2 is installed outside R's default library, tell xspatula where it is, in this order of precedence:

1. the process parameter `r_library` of `soil_water_capacity`;
2. the environment variable `EUPTF2_LIB`;
3. otherwise `~/Library/R/library`, if that folder exists;
4. otherwise R's default library.

The folder is put first on R's `.libPaths()` before `library(euptf2)` is loaded.

## When R or euptf2 is missing

`soil_water_capacity` prints an error with the install hint, e.g. `❌ ERROR euptfv2: Rscript not found; install R and euptf2: ...`. The BEST and Monte Carlo results are still written; only the PTF columns (`ptf_*`) are missing, and the plots that compare BEST to the PTF (`ksat_ptf`, `fc_wp_ptf`) are skipped.

## References

- Szabó B, Weynants M, Weber TKD (2021). Updated European hydraulic pedotransfer functions with communicated uncertainties in the predicted variables (euptfv2). *Geoscientific Model Development* 14: 151–175. [doi:10.5194/gmd-14-151-2021](https://doi.org/10.5194/gmd-14-151-2021)
- R package euptf2: [github.com/tkdweber/euptf2](https://github.com/tkdweber/euptf2)
