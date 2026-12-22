---
title: "Enzymatic Activity vs eDNA: Modelling"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Part 2 (enzyme_modeling.ipynb) models the five enzyme activity rates: it selects the eDNA features and other covariates, finds the sample set that has all of them, and fits one regression per enzyme, keeping the Part 1 test samples."
permalink: /project_digit_soil/enzyme_modeling/
author_profile: false
date: 2026-12-18 07:00:00 +0100
last_modified_at: 2026-12-21 18:00:00 +0100
---

# Overview

The modeling notebook selects eDNA features from the [correlations][correlation] and other covariates in the database, finds the set of samples that has all of them, and fits one regression per enzyme. This page is the overview of the notebook; each cell has its own page.

**Notebook**: `ai4sh/project_digit_soil/enzyme_modeling.ipynb`

## Steps

| Notebook cell | Page | Process | Job file (`ai4sh/project_digit_soil/process/…`) |
|---|---|---|---|
| **3 Select features** | | | |
| 3.1 Select eDNA correlated features<br>3.1.1 Select best correlated eDNA biodiversity | [3.1 Select eDNA correlated features][select_correlated] | `select_correlated` | `select/select_correlated_edna.json` |
| 3.2 Identify and select covariates<br>3.2.1 Identify covariates | [3.2.1 Identify covariates][identify_covariates] | `identify_covariates` (overview) | `identify/identify_covariates_enzyme_overview.json` |
| 3.2.2 Correlate covariates and enzymatic activity | [3.2.2–3.2.3 Correlate and select covariates][covariate_correlation] | `correlate_features` | `correlation/correlate_enzyme_covariates.json` |
| 3.2.3 Select covariates | [3.2.2–3.2.3 Correlate and select covariates][covariate_correlation] | `select_correlated` | `select/select_correlated_covariates.json` |
| **4 Compile enzymatic activity with selected eDNA and covariates** | [4 Compile][compile] | `identify_covariates` (sample set) | `identify/identify_covariates_enzyme_samples.json` |
| **5 Inspect the parquet files (optional)** | [5 Inspect][inspect_page] | `inspect_pandas_dataset` | `inspect/inspect_enzyme_covariates.json` |
| **6 Modelling** | | | |
| 6.1 Default selected models<br>6.1.1–6.1.5 leu, gla, gls, pho, xyl activity rate | [6.1 Default selected models][model] | `compile_model_data`, `regression_modeling` | `model/model_{leu,gla,gls,pho,xyl}.json` |
| 6.2 Tweaked models<br>6.2.1–6.2.5 leu, gla, gls, pho, xyl activity rate | [6.2 Tweaked models][model_tweaked] | `select_model_covariates`, `regression_modeling` | `model/tweak_{leu,gla,gls,pho,xyl}.json` |

**3 Select features.** Only features related to the enzymatic activity go into the models. They come from two sources: the eDNA features that correlated with the enzymes in Part 1 (3.1), and the other covariates in the database (3.2: identified, correlated with the enzymes, then selected). Only significant correlations (Benjamini–Hochberg q < `alpha`) are used, computed without the Part 1 test samples, so the test samples never influence the selection.

**4 Compile.** This step writes the **sample set** per enzyme (the rows and `is_test`), not yet the modelling parquet. It is the sample-set mode of `identify_covariates`. The modelling parquet is built on this sample set by `compile_model_data` in 6.1.

**5 Inspect the parquet files (optional).** Not part of the process flow: it only shows how the files written by 3.2.1 and then compiled look, and changes nothing. See [5 Inspect][inspect_page].

**6 Modelling.** One regression per enzyme, set up for few samples: significant features only and capped, simple or robust regressors, and the fixed Part 1 test set. See [6.1][model] and [6.2][model_tweaked].

Every run cell starts with `#%%script false --no-raise-error`; remove the `#` to skip the cell.

## Flow

```
Part 1 correlations (6 groups: prokaryotes/fungi × diversity/function/taxa)
        │
        ▼
 3.1.1 select_correlated ─────────────────► covariate_array (eDNA) ─┐
                                                                    │
 3.2.1 identify_covariates (overview) ──► overlap csv + values file │
        │                                                           │
        ▼                                                           │
 3.2.2 correlate_features → 3.2.3 select_correlated ► covariate_array ┤
                                                                    ▼
                         4 identify_covariates (sample set): joint n, greedy drop,
                                  sample set per enzyme (sample_source for modelling)
                                                                │
                                                                ▼
                               5 (optional, not part of the flow) inspect_pandas_dataset
                                                                │
                                                                ▼
                          6.1.1–6.1.5 per enzyme: compile_model_data → regression_modeling
                                                                │
                                                                ▼
                          6.2.1–6.2.5 per enzyme: select_model_covariates → regression_modeling
```

- **3.1.1** picks the significant eDNA features per enzyme from the Part 1 outputs and prints them as a `"covariate_array": [...]` block.
- **3.2.1** lists every covariate the enzyme samples have (laboratory measurements, classes, spectra, eDNA) with its sample overlap per enzyme, and saves the numeric covariate values.
- **3.2.2** correlates the enzymes with those values and **3.2.3** selects the significant covariates, printed the same way.
- **4** takes the two arrays (merged and pasted into its job), counts the samples that have the enzyme and all covariates, drops covariates if that is too few, and saves the sample set per enzyme.
- **5** (optional, not part of the process flow) shows the presence, values and sample-set files; nothing is changed.
- **6.1.1–6.1.5** build the modelling parquet of each enzyme on its sample set and fit the regressors.
- **6.2.1–6.2.5** select fewer covariates by their importance, by cross-validation inside the training samples, and model again.

Pasting the printed arrays is the intended way. Editing the array by hand stays possible, e.g. to add a covariate or to merge two laboratories into an OR-group.

## Holdout

The notebook keeps the Part 1 test samples:

- `correlate_features` writes `holdout.test_sample_ids` to its json (see [Part 1][correlation_holdout]).
- `identify_covariates` reads them (`holdout_source`), reports every count as train/test, and flags `is_test` in its sample files.
- `compile_model_data` copies `is_test` into the modelling parquet, and `regression_modeling` uses that column as its test set (see [Modelling the enzymes][model_holdout]).

**Why the ids are stored and not recomputed.** `Holdout_test_mask` (`src/ai4sh/ml_transformers.py`) hashes each sample id and takes the `round(test_size × n)` samples with the lowest hash *among the samples it is given*. The step 4 sample set is smaller than the Part 1 target set, so recomputing the split on it would give a different test set. Some of those test samples would then already have been used to select the features in Part 1, and the test would no longer be independent.

The 3.2.2 correlation uses the same target file and `test_size` as Part 1, so `Holdout_test_mask` gives the same test samples there.

## Before the first run

1. Run `setup/setup_processes.ipynb`, to register `identify_covariates`, `select_correlated` and `compile_model_data`.
2. Rerun the Part 1 taxa jobs (cells 2.3.x) once. Their json must record the eDNA method pipeline; otherwise step 3.1.1 stops with an error.

## Results

The figures are on the step pages:

- [3.2.2 Enzymes vs covariates][covariate_correlation_results]: the covariate correlations;
- [6.1 Default selected models][model_results]: observed vs predicted and importance, five regressors per enzyme;
- [6.2 Tweaked models][model_tweaked_results]: the covariate selection paths and the models on the reduced datasets.

Printed output (tables, counts, cross-validation paths, metrics) is in the notebook and is not reproduced here.

[model]: {{ site.baseurl }}/project_digit_soil/enzyme_model/
[model_results]: {{ site.baseurl }}/project_digit_soil/enzyme_model/#results
[model_tweaked_results]: {{ site.baseurl }}/project_digit_soil/enzyme_model_tweaked/#results
[covariate_correlation_results]: {{ site.baseurl }}/project_digit_soil/enzyme_covariate_correlation/#results
[model_tweaked]: {{ site.baseurl }}/project_digit_soil/enzyme_model_tweaked/
[model_holdout]: {{ site.baseurl }}/project_digit_soil/enzyme_model/#fixed-test-set-is_test
[correlation]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_correlation/
[correlation_holdout]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_correlation/#holdout
[select_correlated]: {{ site.baseurl }}/project_digit_soil/enzyme_select_correlated/
[identify_covariates]: {{ site.baseurl }}/project_digit_soil/identify_covariates/
[compile]: {{ site.baseurl }}/project_digit_soil/enzyme_compile/
[inspect_page]: {{ site.baseurl }}/project_digit_soil/enzyme_inspect/
[covariate_correlation]: {{ site.baseurl }}/project_digit_soil/enzyme_covariate_correlation/
