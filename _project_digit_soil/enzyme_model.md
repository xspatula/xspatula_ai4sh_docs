---
title: "6.1 Default Selected Models"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Sections 6 and 6.1 of enzyme_modeling.ipynb: per enzyme, compile_model_data builds the modelling Parquet on the step 4 sample set, and regression_modeling fits five simple and robust regressors with the Part 1 test samples as a fixed test set."
permalink: /project_digit_soil/enzyme_model/
author_profile: false
date: 2026-12-21 07:00:00 +0100
last_modified_at: 2026-12-21 17:00:00 +0100
---

Section 6 of [Part 2][overview] models how the enzymatic activity depends on eDNA biodiversity and other soil properties. It fits one regression per enzyme activity rate, using the features selected in step 3 and the samples compiled in step 4.

- **6.1 Default selected models**: all the selected features, five regressors.
- **6.2 Tweaked models**: fewer covariates, chosen by their importance inside the training samples, then one regressor (huber). See [Modelling the enzymes: tweaked models][tweaked].

## Set up for few samples

There are few samples, tens per enzyme, and this shapes the setup:

- **Few features.** Only features with a significant correlation are used. They are capped by `max_features` (by default one per five training samples), so there are always far fewer features than training samples.
- **Simple or robust regressors.** Their hyperparameters suit few samples: shallow trees, few PLS components, and Huber and Theil-Sen, which tolerate outliers.
- **A fixed test set.** The test samples are the Part 1 test samples (`is_test`). They were used neither to select the features nor to train the models, so the test scores are independent.

Each model shows observed vs predicted for the test samples, and the feature and permutation importance: which eDNA measures and soil properties the model relies on.

## 6.1.1–6.1.5 One cell per enzyme

Section **6.1 Default selected models** uses the features selected by default in steps 3.1.1 and 3.2.3 (`select_n_best` 0: all significant). It has one cell per enzyme:

| Notebook cell | Enzyme | Job file (`ai4sh/project_digit_soil/process/…`) |
|---|---|---|
| 6.1.1 | leu activity rate | `model/model_leu.json` |
| 6.1.2 | gla activity rate | `model/model_gla.json` |
| 6.1.3 | gls activity rate | `model/model_gls.json` |
| 6.1.4 | pho activity rate | `model/model_pho.json` |
| 6.1.5 | xyl activity rate | `model/model_xyl.json` |

Each job has **two entries**, which run in order:

1. `compile_model_data` builds the modelling Parquet of the enzyme;
2. `regression_modeling` models it.

This is the same pattern as the several entries of the [inspect job][inspect_job] in section 5, but here the two entries are different processes. The pho job, shortened:

```json
{
  "process": [
    {
      "process": "compile_model_data",
      "overwrite": false,
      "parameters": {
        "target": "pho activity rate",
        "target_source": "./project_digit_soil/data/observation/digit-soil-bob/ai4sh/bob_enzymes_good.parquet",
        "samples_source": "./project_digit_soil/data/identify/enzyme_covariates__pho-activity-rate_samples.parquet",
        "values_source": "./project_digit_soil/data/identify/enzyme_covariates_values.parquet",
        "selection_array": [
          "./project_digit_soil/data/selection/enzyme_edna_selected.json",
          "./project_digit_soil/data/selection/enzyme_covariates_selected.json"
        ],
        "correlation_root_fp": "./project_digit_soil/data/correlation",
        "edna_transform": "clr",
        "max_features": -1,
        "output_root_fp": "./project_digit_soil/data/model",
        "output_name": "enzyme_model"
      }
    },
    {
      "process": "regression_modeling",
      "overwrite": false,
      "parameters": {
        "project_root_fp": "./project_digit_soil/data/model/pho-activity-rate",
        "dataframe": "enzyme_model",
        "indicator_array": ["pho activity rate"],
        "covariate_array": ["all"],
        "regressor_array": ["randfor", "dectree", "huber", "theil_sen", "plsr"],
        "model_parameters_fp": "./project_digit_soil/process/model/regressor_small_n.json",
        "traintest": true,
        "kfold": false,
        "show_feature_importance": true,
        "show_permutation_importance": true
      }
    }
  ]
}
```

## compile_model_data

The process `compile_model_data` (root `select_data`, stratum 1) does not use the database. It builds the modelling Parquet of one target from the outputs of `identify_covariates` and `select_correlated`.

**Definition**: `setup/zzz/ai4sh/setup_processes/json/select/compile_model_data_v10_sql.json`<br>
**Code** (in `xspatula_ai4sh`): `src/ai4sh/compile_model_data.py` (`Compile_model_data_mixin`); the module docstring is the reference.

### Rows and target

- **Rows**: the sample set of [step 4][sample_set] (`samples_source`, `{name}__{target}_samples.parquet`), with its `is_test` column. The test samples are therefore those of Part 1.
- **Target**: the `target` column of `target_source`, averaged per `sample_id`.

### Features

The features are the target's selection in the `select_correlated` jsons (`selection_array`: the outputs of 3.1.1 and 3.2.3), limited to what the sample-set step kept:

| Selected feature | Column in the modelling Parquet |
|---|---|
| Covariate key `{indicator}@{provision}`, e.g. `ph-water@lab-a` (made up) | Its column of the values file (`values_source`) |
| Indicator name (an OR-group in the sample set) | Its members coalesced in member order: the first member with a value |
| eDNA taxon | The abundance at the Part 1 taxon rank, averaged over the sample's observations (an absent taxon counts as 0), then transformed by `edna_transform` |

`edna_transform`:

- `clr` (default): the centred log-ratio over all taxa of that rank in the sample, with the Part 1 pseudocount. This is exactly the transform Part 1 uses for its Pearson r. The code is shared: the module function `Taxa_tables` in `src/ai4sh/correlate_features.py`.
- `abundance`: the abundance itself.

The rank, the source file and the pseudocount are read from the Part 1 correlate jsons in `correlation_root_fp`.

### Cap

The features are ranked by \|r\| of the selection and cut to `max_features`:

- `-1` (default) = auto: max(2, n_train // 5);
- `0` = all;
- `n` = at most n.

**Why.** Few samples need few features. A rule of thumb is at least about five training samples per feature.

**What is reported.**

- **Printed:** the features that are left out, with the reason: dropped by the sample-set step, or no values in `values_source`.
- **Printed:** the kept features, with r and n.
- **Features cut by the cap:**
  - at the default verbosity only their number is printed;
  - at verbose 2 each is listed;
  - they are always listed in the json.

### Output

`{output_root_fp}/{target with - for spaces}/{output_name}.parquet`, e.g. `data/model/pho-activity-rate/enzyme_model.parquet`, with the key columns, `is_test`, the target and the features, with units.

The companion json holds:

- `role` `model_data`;
- `covariate_array`, so that `regression_modeling` can use `"all"`;
- the source of each feature (`features`), the features left out (`left_out`, with the reason) and those cut (`cut`);
- `n_train`, `n_test` and the test sample ids (`test_sample_ids`).

### Parameters

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `target` | text | (required) | Target column of `target_source` to model, e.g. `leu activity rate` |
| `target_source` | text | (required) | Parquet (relative to the project root) with the target column; rows averaged per `sample_id` |
| `samples_source` | text | (required) | `identify_covariates` sample-set output `{name}__{target}_samples.parquet`: the samples and `is_test` |
| `values_source` | text | (required) | `identify_covariates` values file `{name}_values.parquet` (one column per `{indicator}@{provision}`) |
| `selection_array` | array | (required) | `select_correlated` jsons (relative to the project root) whose selection for the target gives the features |
| `correlation_root_fp` | text | `./data/correlation` | Folder with the `correlate_features` outputs named as groups in the selections (eDNA source, rank, clr pseudocount) |
| `edna_transform` | text | `clr` | eDNA taxa as `clr` (centred log-ratio over all taxa of the rank, per sample) or `abundance` |
| `max_features` | integer | -1 | Maximum number of features, the highest \|r\| first; -1 = auto (max(2, n_train // 5)), 0 = all |
| `output_root_fp` | text | `./data/model` | Folder (relative to the project root); the Parquet goes to `{output_root_fp}/{target with - for spaces}/` |
| `output_name` | text | `model_data` | Output stem (`{output_name}.parquet` + `.json`) |

## regression_modeling

Everything not listed here is as described in [ML Modeling][ml_model].

### Fixed test set: `is_test`

When the input dataframe has a boolean column `is_test`, that column is the test set, and `test_size` is not used.

- The run prints `Holdout: is_test column (n test samples); test_size not used`.
- The pipeline json records `holdout: {column, n_test, key}`.
- Without the column, the hash holdout (`Holdout_test_mask`) is used as before.
- `is_test` is also a metadata column, so it is never modelled.

Why: recomputing the hash split on the smaller sample set would put samples that were used for feature selection into the test set. See [Holdout][overview_holdout] on the overview page.

This is a general feature of `regression_modeling`. It is also described on [ML Modeling][ml_model_holdout].

### A regressor that fails is skipped

If a regressor raises an error (a `ValueError`) when it is fitted, a warning names it and the other regressors still run. This also applies to every `regression_modeling` run.

### The project setup

- `covariate_array` `["all"]`: all features of the compiled Parquet;
- `regressor_array`: `randfor`, `dectree`, `huber`, `theil_sen`, `plsr`;
- `traintest` true, `kfold` false;
- `show_feature_importance` and `show_permutation_importance` true;
- the observed vs predicted plot keeps its default.

### Hyperparameters for few samples

`ai4sh/project_digit_soil/process/model/regressor_small_n.json`, passed as `model_parameters_fp` (format: [ML settings][ml_settings]):

| Regressor | Settings | Why |
|---|---|---|
| `randfor` | 500 trees, `min_samples_leaf` 3, `max_features` 0.5, `random_state` 42 | Larger leaves and feature subsampling against overfitting |
| `dectree` | `max_depth` 3, `min_samples_leaf` 4, `random_state` 42 | A shallow tree |
| `huber` | `epsilon` 1.35, `alpha` 0.001, `max_iter` 1000 | Robust to outliers |
| `theil_sen` | `max_subpopulation` 10000, `random_state` 42 | Robust; limits the number of subsets drawn |
| `plsr` | `n_components` 3, `scale` false | Few components; the numeric covariates are already standardised (mean and standard deviation of the training samples) |

### Tuning

- Drop the regressors that perform poorly from `regressor_array`.
- A skewed target can be log-transformed with `indicator_transformation`.
## Results

One figure per enzyme, from the notebook output of cells 6.1.1–6.1.5 (`regression_modeling` does not save these plots in this job). Click a figure to enlarge it.

**How to read a grid.** One row per regressor (randfor, dectree, huber, theil_sen, plsr). The columns are:

1. **Observed vs predicted** for the test samples, with the 1:1 line. The box gives r², RMSE, RPIQ and n_train / n_test.
2. **Importance [tt]:** the model importance of each feature (impurity, |coefficient| or PLS loading).
3. **Permutation [tt]:** the drop in score on the test samples when a feature is permuted, with its spread.

The figure title is the model name. It contains the features, or a hash when they are too many.

[![6.1 leu activity rate]({{ "/assets/media/project_digit_soil/enzyme_model_default_leu.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_model_default_leu.png" | relative_url }})

**6.1.1 leu activity rate.** Three fungal ASVs, the cap for the small leu sample set (n_train 18, n_test 6). r² ranges from slightly positive (huber, randfor) to clearly negative (dectree). With six test samples, one sample changes these scores a lot.

[![6.1 gla activity rate]({{ "/assets/media/project_digit_soil/enzyme_model_default_gla.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_model_default_gla.png" | relative_url }})

**6.1.2 gla activity rate.** Nine features: fungal ASVs and the predicted ectomycorrhizal fungi. Every regressor has a negative test r²: the predictions are worse than the mean of the test samples.

[![6.1 gls activity rate]({{ "/assets/media/project_digit_soil/enzyme_model_default_gls.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_model_default_gls.png" | relative_url }})

**6.1.3 gls activity rate.** Ten features, mostly fungal ASVs, plus one prokaryote ASV and the ectomycorrhizal fungi. Test r² is close to zero for all regressors, slightly positive for huber, theil_sen and randfor. The prokaryote ASV ranks high in most importance panels.

[![6.1 pho activity rate]({{ "/assets/media/project_digit_soil/enzyme_model_default_pho.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_model_default_pho.png" | relative_url }})

**6.1.4 pho activity rate.** Ten features: fungal and prokaryote ASVs, plus organic C and extractable P (`c-org@ai4sh-agrolab`, `p-ext@ai4sh-agrolab`). Every regressor has a negative test r². The two laboratory covariates rank high in the permutation importance of huber and plsr.

[![6.1 xyl activity rate]({{ "/assets/media/project_digit_soil/enzyme_model_default_xyl.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_model_default_xyl.png" | relative_url }})

**6.1.5 xyl activity rate.** Five features, fungal and prokaryote ASVs. The test r² is strongly negative for every regressor: the models do not predict xyl.

### Reading

- **The default models do not predict the enzymes.** Test r² is negative for gla, pho and xyl with every regressor, and close to zero for leu and gls.
- **The test sets are small** (six to twelve samples), so a single test r² is a noisy estimate. The independence of the test set (it was used neither for feature selection nor for training) makes the scores honest, not precise.
- **The permutation importance bars have wide error bars,** often crossing zero. Which feature "matters" changes between regressors.
- **Robust linear regressors (huber, theil_sen) do at least as well as the trees.** This fits the few-samples setup.

This is the reason for the [6.2 tweaked models][tweaked], which use fewer covariates.

The printed metric tables and the lists of kept, left-out and cut features are in the notebook output; they are not reproduced here.

## Next step

[Modelling the enzymes: tweaked models (6.2)][tweaked]


[overview]: {{ site.baseurl }}/project_digit_soil/enzyme_modeling/
[overview_holdout]: {{ site.baseurl }}/project_digit_soil/enzyme_modeling/#holdout
[inspect_job]: {{ site.baseurl }}/project_digit_soil/enzyme_inspect/
[sample_set]: {{ site.baseurl }}/project_digit_soil/enzyme_compile/
[ml_model]: {{ site.baseurl }}/machine_learning/ml_model/
[ml_model_holdout]: {{ site.baseurl }}/machine_learning/ml_model/#how-a-run-works
[ml_settings]: {{ site.baseurl }}/machine_learning/ml_settings/
[tweaked]: {{ site.baseurl }}/project_digit_soil/enzyme_model_tweaked/
[smc]: {{ site.baseurl }}/machine_learning/select_model_covariates/
[smc_read]: {{ site.baseurl }}/machine_learning/select_model_covariates/#how-to-read-the-result

