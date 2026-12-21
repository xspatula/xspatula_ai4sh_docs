---
title: "Enzymes vs eDNA: Part 2 Overview"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Part 2 (enzyme_modeling.ipynb) models the five enzyme activity rates: it selects the eDNA features and other covariates, finds the sample set that has all of them, and fits one regression per enzyme, keeping the Part 1 test samples."
permalink: /project_digit_soil/enzyme_modeling/
author_profile: false
date: 2026-12-18 07:00:00 +0100
last_modified_at: 2026-12-21 07:00:00 +0100
---

Part 2 models the five enzyme activity rates. It selects the eDNA features from the [Part 1 correlations][correlation] and the other covariates in the database (3), finds the set of samples that has all of them (4), and fits one regression per enzyme (6, [Modelling the enzymes][model]).

The notebook was renumbered on 2026-12-21: step 3 selects the features, step 4 compiles the sample set. Older notes use the former step labels: 2a = 3.1.1, 2b = 3.2.1, 2c = 3.2.2 and 3.2.3, 2d = 4. The process `identify_covariates` was then called `search_covariates`.

**Notebook**: `ai4sh/project_digit_soil/enzyme_modeling.ipynb`

## Steps

| Notebook cell | Step | Process | Job file (`ai4sh/project_digit_soil/process/…`) |
|---|---|---|---|
| 3.1.1 | [Select best correlated eDNA biodiversity][select_correlated] | `select_correlated` | `select/select_correlated_edna.json` |
| 3.2.1 | [Identify covariates (overview)][identify_covariates] | `identify_covariates` | `identify/identify_covariates_enzyme_overview.json` |
| 3.2.2 | [Correlate covariates and enzymatic activity][covariate_correlation] | `correlate_features` | `correlation/correlate_enzyme_covariates.json` |
| 3.2.3 | [Select covariates][covariate_correlation] | `select_correlated` | `select/select_correlated_covariates.json` |
| 4 | [Compile: the sample set per enzyme][sample_set] | `identify_covariates` | `identify/identify_covariates_enzyme_samples.json` |
| 5 | [Inspect the parquet files (optional)](#5-inspect-the-parquet-files-optional) | `inspect_pandas_dataset` | `inspect/inspect_enzyme_covariates.json` |
| 6.1.1–6.1.5 | [Modelling, one cell per enzyme][model] | `compile_model_data`, `regression_modeling` | `model/model_{leu,gla,gls,pho,xyl}.json` |

**3 Select features.** Only features related to the enzymatic activity go into the models. They come from two sources: the eDNA features that correlated with the enzymes in Part 1 (3.1), and the other covariates in the database (3.2: identified, correlated with the enzymes, then selected). Only significant correlations (Benjamini–Hochberg q < `alpha`) are used, computed without the Part 1 test samples, so the test samples never influence the selection.

**4 Compile.** The notebook heading says "Compile", but this step writes only the **sample set** per enzyme (the rows and `is_test`), not the modelling parquet. In the docs it is the sample-set step of `identify_covariates`; "compile" belongs to `compile_model_data` (section 6), which builds the modelling parquet on this sample set.

**6 Modelling.** One regression per enzyme, set up for few samples: significant features only and capped, simple or robust regressors, and the fixed Part 1 test set. See [Modelling the enzymes][model].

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
                               5 (optional) inspect_pandas_dataset: look at the files
                                                                │
                                                                ▼
                          6.1.1–6.1.5 per enzyme: compile_model_data → regression_modeling
```

- **3.1.1** picks the significant eDNA features per enzyme from the Part 1 outputs and prints them as a `"covariate_array": [...]` block.
- **3.2.1** lists every covariate the enzyme samples have (laboratory measurements, classes, spectra, eDNA) with its sample overlap per enzyme, and saves the numeric covariate values.
- **3.2.2** correlates the enzymes with those values and **3.2.3** selects the significant covariates, printed the same way.
- **4** takes the two arrays (merged and pasted into its job), counts the samples that have the enzyme and all covariates, drops covariates if that is too few, and saves the sample set per enzyme.
- **6.1.1–6.1.5** build the modelling parquet of each enzyme on its sample set and fit the regressors.

Pasting the printed arrays is the intended way. Editing the array by hand stays possible, e.g. to add a covariate or to merge two laboratories into an OR-group.

## 5 Inspect the parquet files (optional)

Notebook section 5 shows how the files written by steps 3.2.1 and 4 look, before the modelling. It uses the existing process `inspect_pandas_dataset`, see [Inspect the dataset][inspect].

The job `ai4sh/project_digit_soil/process/inspect/inspect_enzyme_covariates.json` has **seven** `inspect_pandas_dataset` entries, one per file in `data/identify/`. They run in order, so the outputs appear one after the other in the same cell. This works for any process: a job file may list several entries of the same process.

Each entry sets only `project_root_fp` (`./project_digit_soil/data/identify`) and `parquet_file`:

```json
{
  "process": [
    {
      "process": "inspect_pandas_dataset",
      "parameters": {
        "project_root_fp": "./project_digit_soil/data/identify",
        "parquet_file": "enzyme_covariates_presence.parquet"
      }
    },
    {
      "process": "inspect_pandas_dataset",
      "parameters": {
        "project_root_fp": "./project_digit_soil/data/identify",
        "parquet_file": "enzyme_covariates_values.parquet"
      }
    }
  ]
}
```

(Shortened: the job continues with the five `enzyme_covariates__{enzyme}-activity-rate_samples.parquet` files.) Everything else uses the registered defaults: `columns_units_data` true, `max_rows` 0 (pandas chooses) and `show_size` true. Display options such as `column_array` or `columns_only` can be added to any entry. Each file's output starts with a blank line and the title `##### {file name} #####`, so the files are easy to tell apart.

### The seven files

| File | Written by | Layout |
|---|---|---|
| `enzyme_covariates_presence.parquet` | 3.2.1 and 4 (`_Ic_query`) | **Long, unfiltered database rows**: one row per sample and indicator/provision, with `sample_id`, indicator name and alias, provision tag, name and alias, provider name and alias, analysis method, and `kind` |
| `enzyme_covariates_values.parquet` | 3.2.1 (`_Ic_values`, `save_values`) | **Wide**: `sample_id` plus one numeric column per `{indicator}@{provision}`, the mean per sample. Below-DL and uncertain values are left out by default. Input of step 3.2.2 |
| `enzyme_covariates__{enzyme}_samples.parquet` (5 files: leu, gla, gls, pho, xyl) | 4 (`_Ic_sample_set`) | One row per selected sample: the key columns (`sample_id`, `sample_name`, `campaign_tag`, `sampling_log_tag`, `latitude_dd`, `longitude_dd`, `profile_min`, `profile_max`), `is_test`, and `source__{indicator}` for each OR-group (the first member present). Usable as `sample_source` |

The presence file is **not** the boolean sample × covariate matrix. It holds the database rows before filtering, so that changing a filter or the covariate key (`feature_level`) needs no new database query. `identify_covariates` applies the filters, builds the keys and builds the matrix each time it reads the file (`_Ic_filter`); see [Presence matrix][presence].

Made-up schematic of the values file (illustrative column names and numbers only):

| sample_id | ph-water@lab-a | c-org@lab-a | c-org@lab-b |
|---|---|---|---|
| 1001 | 6.4 | 2.1 | |
| 1002 | 5.9 | | 1.8 |

And of a samples file, with an OR-group `["c-org@lab-a", "c-org@lab-b"]` (key columns shortened):

| sample_id | sample_name | … | is_test | source__c-org |
|---|---|---|---|---|
| 1001 | site-x@0-20 | … | false | c-org@lab-a |
| 1002 | site-y@0-20 | … | true | c-org@lab-b |

The results will be published later.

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

The results will be published later.

[model]: {{ site.baseurl }}/project_digit_soil/enzyme_model/
[model_holdout]: {{ site.baseurl }}/project_digit_soil/enzyme_model/#fixed-test-set-is_test
[correlation]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_correlation/
[correlation_holdout]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_correlation/#holdout
[select_correlated]: {{ site.baseurl }}/project_digit_soil/enzyme_select_correlated/
[identify_covariates]: {{ site.baseurl }}/project_digit_soil/identify_covariates/
[sample_set]: {{ site.baseurl }}/project_digit_soil/identify_covariates/#sample-set
[covariate_correlation]: {{ site.baseurl }}/project_digit_soil/enzyme_covariate_correlation/
[inspect]: {{ site.baseurl }}/machine_learning/parquet_files/#inspect-the-dataset
[presence]: {{ site.baseurl }}/project_digit_soil/identify_covariates/#presence-matrix
