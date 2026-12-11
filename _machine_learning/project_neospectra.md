---
title: "Project NeoSpectra"
layout: single
sidebar:
  nav: "machine_learning"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Predicting AI4SoilHealth soil indicators from NeoSpectra near-infrared spectra with machine learning: the project folder, its notebooks and the order of the steps."
permalink: /machine_learning/
author_profile: false
date: 2026-12-09 08:00:00 +0100
last_modified_at: 2026-12-09 08:00:00 +0100
---

Project NeoSpectra predicts soil indicators (e.g. organic carbon, texture fractions, pH) from the NeoSpectra near-infrared spectra in the AI4SH database. Spectra, indicators and covariates are selected from the database, pre-processed, compiled into one dataset and modelled with a set of regressors. Final models are registered in the database and can be applied to new spectra.

The project lives in its own folder of the code repo:

```
xspatula_ai4sh/ai4sh/project_neospectra/
    *.ipynb      notebooks, one per step
    process/     job files (process JSON) per step: select, plot, ml_preprocess, compile, ml_model, predict, ...
    data/        output: indicator, spectra, covariate and compiled selections
    settings/    custom ML setting files
```

The sibling folder `project_neospectra_2nm/` runs the same chain on spectra at 2 nm bandwidth. It is not documented separately.

## Steps

| Step | Notebook | Page |
|---|---|---|
| Select spectra, indicators and covariates | `select_data.ipynb` (also `select_indicator_only.ipynb`, `select_spectra_only.ipynb`) | [Select data][select_data], [Parquet files][parquet_files] |
| Look at the selections | process files in `process/plot/` | [Plot data][plot_data] |
| Pre-process indicators and spectra separately | `ml_preprocess_separated.ipynb` | [ML pre-processing 1][pp1] |
| Compile one dataset | `compile_dataframe.ipynb` | [Compile dataframe][compile] |
| Supervised band selection | `ml_preprocess_compiled.ipynb` | [ML pre-processing 2][pp2] |
| Train and evaluate regressors | `ml_model.ipynb` | [ML modeling][ml_model] |
| Predict and register final models | `ml_predict.ipynb` | [Predict and register][ml_predict] |
| Settings used by all steps | `ml_settings.ipynb` | [ML settings][ml_settings] |

Select data, Parquet files, Plot data and ML settings are shared processes used by every project; they are listed under **Shared processes** in the Projects menu.

## Prerequisites

The AI4SH database is loaded, including the spectra (see [Loading data][loading_data]), or restored from a dump.

[select_data]: {{ site.baseurl }}/machine_learning/select_data/
[parquet_files]: {{ site.baseurl }}/machine_learning/parquet_files/
[plot_data]: {{ site.baseurl }}/machine_learning/plot_data/
[ml_settings]: {{ site.baseurl }}/machine_learning/ml_settings/
[pp1]: {{ site.baseurl }}/machine_learning/ml_preprocess1/
[compile]: {{ site.baseurl }}/machine_learning/compile/
[pp2]: {{ site.baseurl }}/machine_learning/ml_preprocess2/
[ml_model]: {{ site.baseurl }}/machine_learning/ml_model/
[ml_predict]: {{ site.baseurl }}/machine_learning/ml_predict/
[loading_data]: {{ site.baseurl }}/loading_data/
