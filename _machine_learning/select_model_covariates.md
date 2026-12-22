---
title: "Select Model Covariates"
layout: single
sidebar:
  nav: "machine_learning"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "select_model_covariates, an optional step before regression_modeling: selects the covariates of a model dataset by their importance in one regressor, with repeated k-fold cross-validation inside the training samples only, so the test score stays independent of the selection."
permalink: /machine_learning/select_model_covariates/
author_profile: false
date: 2026-12-21 07:00:00 +0100
last_modified_at: 2026-12-21 07:00:00 +0100
---

`select_model_covariates` (root `machine_learning`, stratum 3) is an optional step before [regression_modeling][ml_model]. It selects the covariates of a model dataset, e.g. a [compile_model_data][enzyme_model] output, by their importance in one regressor. It saves a reduced dataset that `regression_modeling` then models.

**Definition**: `setup/zzz/ai4sh/setup_processes/json/machine_learning/select_model_covariates_v10_sql.json` (in `setup_processes.txt` after `regression_models`)<br>
**Code** (in `xspatula_ai4sh`): `src/ai4sh/select_model_covariates.py`, class `Process_select_model_covariates`. It is a subclass of `Process_regression_model`, so it reuses the regression settings helpers. The module docstring is the reference.

## The test samples are never used

This is the core of the process.

- **Training samples only.** A boolean `is_test` column marks the test samples. Without it, the hash holdout of `test_size` is used, as in `regression_modeling`. Training samples without a target value, outside the domain of the indicator transformation, or without a value for every candidate covariate are also left out.
- **Every score is a repeated k-fold cross-validation inside the training samples** (`cv_folds` × `cv_repeats`, default 5 × 10). The permutation importances are computed on the held-out folds; the model importance on a fit to the training samples.
- **The test samples are used once**, afterwards, by `regression_modeling`. Its test score therefore stays independent of the selection.

**Why not select by the importance plots of `regression_modeling`?** In train/test mode, its permutation importance is computed on the test samples. If you select covariates by it and then judge the new model on the same samples, you use the test set twice. The test score then looks better than the model is, and with few test samples the "winner" is mostly luck.

## Score

- **Per repeat:** the r² of the pooled out-of-fold predictions of all training samples. This is computed the same way as the k-fold r² of `regression_modeling`.
- **Standard error:** from the squared errors of the samples, se = sd(e²) / √n / var(y).
- **Reported:** the mean r² and the mean se over the repeats.

**Why not the r² per fold?** A fold of only a few samples gives a very noisy r², and a single fold can fall far below zero.

## Model

The model is the `regression_modeling` model:

- the same regressor (`regressor`, default `huber`) and hyperparameters (`model_parameters_fp`);
- the numeric covariates standardised with the mean and standard deviation of the training samples;
- the same `indicator_transformation` and `indicator_standardisation`.

Nominal covariates are not supported; they stop the process with an error. `indicator_array` must name exactly one indicator, because the selection is per indicator. There must be at least two candidate covariates.

**Use the same `indicator_transformation` in this process and in the `regression_modeling` entry that follows.** Otherwise the covariates are selected for a different model than the one fitted. The transformation is part of the model; the dataset is not transformed. The target is transformed before the fit and the predictions are transformed back, so the scores are in the original units.

## Importance

| `importance` | What | Allowed with |
|---|---|---|
| `permutation` (default) | The drop in r² when a covariate is permuted. It is computed per fold on the held-out samples (5 permutations), then averaged over all folds and repeats | everything |
| `model` | \|coefficient\| (`ols`, `huber`, `theil_sen`), impurity importance (`dectree`, `randfor`) or PLS loadings, from a fit on all training samples | `iterate` true only, and not with `stop_rule` `all_positive`: it is never negative |

A regressor without a model importance stops the process with an error; use `permutation`.

## Iteration

- **`iterate` false**: one pass. The covariates with a positive permutation importance are kept. If none has one, the most important covariate is kept, with a warning.
- **`iterate` true**: backward elimination. At every step the least important covariate is dropped and the importance recomputed, until `stop_rule`:

| `stop_rule` | Result |
|---|---|
| `cv_best` (default) | The whole path down to one covariate. Then the **smallest** set whose mean cv r² is within one standard error of the best (the one-standard-error rule) |
| `cv_max` | The whole path down to one covariate. Then the set with the **highest** mean cv r² |
| `all_positive` | Stops as soon as every remaining covariate has a positive importance |
| `n_features` | Stops at `n_features` covariates (`n_features` ≥ 1 needed) |

**Why the one-standard-error rule.** Along the path, the differences in cv r² are often smaller than their standard error. The rule then takes the simplest model that is statistically as good as the best one, instead of the one that happens to score highest.

## Output

**Files**, in `project_root_fp`: `{output_name}.parquet` and `{output_name}.json`. The default `output_name` is `{dataframe}_sel`, and it must differ from the input.

- **The parquet:** the input rows with only the selected covariates, units kept.
- **The json:** the input companion json, with:
  - `covariate_array` replaced by the selected covariates;
  - `features` reduced to them, if present;
  - a `covariate_selection` block, holding:
    - the parameters, the regressor and its hyperparameters, the transform, `n_train` and the holdout used;
    - the `path`, one entry per step: `step`, `n`, `dropped`, `mean`, `se`, `covariates` with their importance;
    - `chosen_step`, `selected` and `dropped`.

A following `regression_modeling` entry with `covariate_array: ["all"]` therefore runs on it unchanged.

**Printed:**

- the path table: step, n, cv r² mean ± se, and the covariate dropped, with `*` at the chosen step;
- the chosen count and the rule;
- at verbose ≥ 1, the selected covariates.

**Warning** when the best mean of the path is ≤ 0: "no covariate set has a positive cross-validated r2: the covariates do not predict {indicator} better than its mean in the training samples".

**Plot:** the cv r² (mean ± se) against the number of covariates, with the chosen set marked. It is shown with `show_plot` and saved with `save_plot` as `{project_root_fp}/plot/{output_name}_selection.png`.

## How to read the result

Run the selection with both `cv_best` and `cv_max`:

- report **`cv_max` as the optimistic best case**;
- report **`cv_best` as the honest one**.

When the two differ much, e.g. `cv_max` keeps several covariates and `cv_best` only one, the standard error is larger than the differences along the path. Statistically the sets are tied. **The gap between the two rules is then itself the finding:** at this sample size, and with a skewed target, covariate selection is not reliable.

Why this happens:

- **A skewed target.** With few samples and a strongly skewed target, a handful of high values produce most of the squared error. The standard error of r² is then large, and the one-standard-error rule falls back to the simplest model.
- **A log transformation does not fully help.** A log `indicator_transformation` changes the fit, but r² is computed in the original units, so those samples still weigh heavily.
- **No positive cv r².** If no set reaches a positive cross-validated r² (the warning), the covariates do not predict the target at all, whatever the rule.

When the candidate covariates were themselves chosen by correlations on the same training samples, as in [Enzymes vs eDNA][enzyme_model_tweaked], the cross-validation here is still somewhat optimistic about them.

## Parameters

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `project_root_fp` | text | | Folder of the model dataset (relative to the project root), as in `regression_modeling` |
| `dataframe` | text | | Model dataset (parquet stem in `project_root_fp`), e.g. a `compile_model_data` output |
| `indicator_array` | array | | Exactly one indicator: the target the covariates are selected for |
| `covariate_array` | array | `all` | Candidate covariates: `all` = every covariate of the dataset (companion json), or their names; numeric only |
| `regressor` | text | `huber` | The regressor used for the selection (any `regression_modeling` key); huber is robust and stable at few samples |
| `model_parameters_fp` | text | `default` | Hyperparameters, as in `regression_modeling` (parameter set, `default` or a json relative to the project root) |
| `importance` | text | `permutation` | `permutation` or `model` (see [Importance](#importance)) |
| `iterate` | boolean | true | false = one pass, keep the covariates with a positive permutation importance; true = backward elimination until `stop_rule` |
| `stop_rule` | text | `cv_best` | With `iterate`: `cv_best`, `cv_max`, `all_positive` or `n_features` |
| `n_features` | integer | 0 | Number of covariates to keep with `stop_rule` `n_features` |
| `cv_folds` | integer | 5 | Folds of the repeated k-fold cross-validation inside the training samples (≥ 2) |
| `cv_repeats` | integer | 10 | Repeats of the k-fold cross-validation |
| `test_size` | float | 0.3 | Hash holdout, only used when the dataset has no boolean `is_test` column; the test samples are never used |
| `indicator_transformation` | text | `none` | Indicator transformation, as in `regression_modeling`; use the same as the following model |
| `indicator_standardisation` | text | `none` | Indicator standardisation, as in `regression_modeling` |
| `show_plot` | boolean | true | Show the cv r² against the number of covariates |
| `save_plot` | boolean | true | Save that plot as `{project_root_fp}/plot/{output_name}_selection.png` |
| `output_name` | text | empty | Stem of the reduced dataset; empty = `{dataframe}_sel` |

There must be at least 2 × `cv_folds` training samples.

## Example

[Modelling the enzymes, 6.2 Tweaked models][enzyme_model_tweaked]: one job per enzyme, `select_model_covariates` followed by `regression_modeling` on the reduced dataset.

[ml_model]: {{ site.baseurl }}/machine_learning/ml_model/
[enzyme_model]: {{ site.baseurl }}/project_digit_soil/enzyme_model/
[enzyme_model_tweaked]: {{ site.baseurl }}/project_digit_soil/enzyme_model_tweaked/
