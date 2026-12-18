---
title: "Enzymes vs eDNA: Part 2 Overview"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Part 2 (enzyme_modeling.ipynb) prepares the modelling of the five enzyme activity rates: it selects the eDNA features and other covariates and finds the sample set that has all of them, keeping the Part 1 test samples."
permalink: /project_digit_soil/enzyme_modeling/
author_profile: false
date: 2026-12-18 07:00:00 +0100
last_modified_at: 2026-12-18 07:00:00 +0100
---

Part 2 prepares the modelling of the five enzyme activity rates. It selects the eDNA features from the [Part 1 correlations][correlation] and the other covariates in the database, and finds the set of samples that has all of them. The modelling itself is pending.

**Notebook**: `ai4sh/project_digit_soil/enzyme_modeling.ipynb`

## Steps

| Notebook cell | Step | Process | Job file (`ai4sh/project_digit_soil/process/…`) |
|---|---|---|---|
| 1 | [2a select eDNA features][select_correlated] | `select_correlated` | `select/select_correlated_edna.json` |
| 2 | [2b search covariates, overview][search_covariates] | `search_covariates` | `search/search_covariates_enzyme_overview.json` |
| 3.1 | [2c correlate enzymes with covariates][covariate_correlation] | `correlate_features` | `correlation/correlate_enzyme_covariates.json` |
| 3.2 | [2c select covariates][covariate_correlation] | `select_correlated` | `select/select_correlated_covariates.json` |
| 4 | [2d combine][search_covariates_combine] | `search_covariates` | `search/search_covariates_enzyme_combine.json` |

Every run cell starts with `#%%script false --no-raise-error`; remove the `#` to skip the cell.

## Flow

```
Part 1 correlations (6 groups: prokaryotes/fungi × diversity/function/taxa)
        │
        ▼
 2a select_correlated ──────────────► covariate_array (eDNA)  ──┐
                                                                │
 2b search_covariates (overview) ──► overlap csv + values file  │
        │                                                       │
        ▼                                                       │
 2c correlate_features → select_correlated ► covariate_array ───┤
                                                                ▼
                               2d search_covariates (combine): joint n, greedy drop,
                                  sample set per enzyme (sample_source for modelling)
```

- **2a** picks the significant eDNA features per enzyme from the Part 1 outputs and prints them as a `"covariate_array": [...]` block.
- **2b** lists every covariate the enzyme samples have (laboratory measurements, classes, spectra, eDNA) with its sample overlap per enzyme, and saves the numeric covariate values.
- **2c** correlates the enzymes with those values and selects the significant covariates, printed the same way.
- **2d** takes the two arrays (merged and pasted into its job), counts the samples that have the enzyme and all covariates, drops covariates if that is too few, and saves the sample set per enzyme.

Pasting the printed arrays is the intended way. Editing the array by hand stays possible, e.g. to add a covariate or to merge two laboratories into an OR-group.

## Holdout

Part 2 keeps the Part 1 test samples:

- `correlate_features` writes `holdout.test_sample_ids` to its json (see [Part 1][correlation_holdout]).
- `search_covariates` reads them (`holdout_source`), reports every count as train/test, and flags `is_test` in its sample files.

**Why the ids are stored and not recomputed.** `Holdout_test_mask` (`src/ai4sh/ml_transformers.py`) hashes each sample id and takes the `round(test_size × n)` samples with the lowest hash *among the samples it is given*. The 2d sample set is smaller than the Part 1 target set, so recomputing the split on it would give a different test set. Some of those test samples would then already have been used to select the features in Part 1, and the test would no longer be independent.

The 2c correlation uses the same target file and `test_size` as Part 1, so `Holdout_test_mask` gives the same test samples there.

## Before the first run

1. Run `setup/setup_processes.ipynb`, to register `search_covariates` and `select_correlated`.
2. Rerun the Part 1 taxa jobs (cells 2.3.x) once. Their json must record the eDNA method pipeline; otherwise step 2a stops with an error.

## Results

The results will be published later.

[correlation]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_correlation/
[correlation_holdout]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_correlation/#holdout
[select_correlated]: {{ site.baseurl }}/project_digit_soil/enzyme_select_correlated/
[search_covariates]: {{ site.baseurl }}/project_digit_soil/search_covariates/
[search_covariates_combine]: {{ site.baseurl }}/project_digit_soil/search_covariates/#step-2d-combine
[covariate_correlation]: {{ site.baseurl }}/project_digit_soil/enzyme_covariate_correlation/
