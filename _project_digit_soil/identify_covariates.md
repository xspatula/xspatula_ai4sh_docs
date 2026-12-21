---
title: "Identify Covariates"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "The process identify_covariates (root select_data) lists the covariates available for the samples of a target with their sample overlap (overview), and for a chosen set finds the joint sample set, dropping covariates greedily to reach min_samples (sample set)."
permalink: /project_digit_soil/identify_covariates/
author_profile: false
date: 2026-12-18 07:00:00 +0100
last_modified_at: 2026-12-21 07:00:00 +0100
---

The process `identify_covariates` (root `select_data`, stratum 1) answers two questions for a target, e.g. an enzyme activity rate:

- **Overview**: which covariates do the target samples have, and how many samples does each share with the target?
- **Sample set**: for a chosen set of covariates, how many samples have the target and all of them, and which covariates should be dropped when that is too few?

The process is generic. The enzymes of [Part 2][overview] (steps 3.2.1 and 4) are the example here; it will be reused for other targets and later for satellite covariates.

**Definition**: `setup/zzz/ai4sh/setup_processes/json/select/identify_covariates_v10_sql.json`<br>
**Code** (in `xspatula_ai4sh`): `src/ai4sh/identify_covariates.py` (`Identify_covariates_mixin`, `Greedy_drop`); database queries `_Retrieve_presence_for_scope` and `_Retrieve_values_for_scope` in `src/postgres/pg_ai4sh.py`

## Target

The target samples are the samples with a target value. They come from either:

- **`target_source`**: a selected Parquet file (relative to the project root), with the target columns in `target_array`. Empty `target_array` = all numeric columns that are not keys or flags. The enzyme jobs use `bob_enzymes_good`, so values below the detection limit and uncertain values do not count.
- **`target_array` alone**: target indicators (names or aliases) looked up in the database.

## Presence matrix

The core idea is to query the database once and do everything else in memory:

1. The database is queried **once per data kind** (`kind_array`: `measurement`, `classification`, `spectra`, `edna`; empty = all), for the target samples only. The unfiltered rows (one per sample, indicator and provision) are saved as `{output_name}_presence.parquet`.
2. The filters are applied to these rows: `provider_array`, `provision_array`, `analysis_method_array`, `indicator_array` and `exclude_indicator_array`. The covariate key is built (`feature_level`).
3. The result is a boolean matrix, samples × covariates. Every later step works on it, without the database.

The stored rows are reused while the query is unchanged and the job has `"overwrite": false`. The query depends only on the scope, the target samples, `kind_array`, `match_level` and the two exclude flags (`query_hash` in `{output_name}_presence.json`). Changing a filter or `feature_level` therefore needs no new query, and the sample-set step is fast.

A measurement does not count as present when its value is missing (equal to a missing-value code), and by default not when it is below the detection limit or uncertain (`exclude_below_dl`, `exclude_uncertain`, both true). This matches the target side, e.g. `bob_enzymes_good`.

### Covariate keys

The key of a covariate depends on `feature_level`:

| `feature_level` | Key | Example (made up) |
|---|---|---|
| `provision` (default) | `{indicator alias}@{provision tag}` | `ph-water@lab-a` |
| `provider` | `{indicator alias}@{provider alias}` | `ph-water@provider-a` |
| `indicator` | `{indicator alias}`, all provisions merged | `ph-water` |

The indicator name is used when there is no alias. With `provision`, the same indicator from two laboratories is two covariates.

Spectra and eDNA always keep their source, whatever `feature_level`:

- spectra: `spectra@{provision}`; a sample can have spectra from several provisions;
- eDNA: `edna@{method pipeline}`, e.g. `edna@pipeline-x`.

### Matching

`match_level` sets how a covariate is matched to a target value. Only `sample` is implemented: the covariate must be on the same `sample_id`. Matching on site or location is prepared for (`_Match_key`) but not available yet.

## Overview (step 3.2.1) {#overview}

Job `ai4sh/project_digit_soil/process/identify/identify_covariates_enzyme_overview.json`, with an empty `covariate_array`:

```json
{
  "process": [
    {
      "process": "identify_covariates",
      "overwrite": true,
      "parameters": {
        "dataset": "ai4sh",
        "min_profile": 0,
        "max_profile": 100,
        "target_source": "./project_digit_soil/data/observation/digit-soil-bob/ai4sh/bob_enzymes_good.parquet",
        "target_array": ["leu activity rate", "gla activity rate", "gls activity rate",
                         "pho activity rate", "xyl activity rate"],
        "kind_array": "",
        "exclude_indicator_array": ["leu activity rate", "gla activity rate", "gls activity rate",
                                    "pho activity rate", "xyl activity rate"],
        "exclude_below_dl": true,
        "exclude_uncertain": true,
        "feature_level": "provision",
        "match_level": "sample",
        "min_samples": 30,
        "holdout_source": "./project_digit_soil/data/correlation/enzyme_fungi_asv.json",
        "save_values": true,
        "output_root_fp": "./project_digit_soil/data",
        "output_name": "enzyme_covariates",
        "covariate_array": "",
        "required_array": ""
      }
    }
  ]
}
```

(Empty filter parameters left out.) `exclude_indicator_array` keeps the targets themselves out of the covariates.

**Output**:

- Printed, grouped by kind: each covariate with the number of samples it shares with each target. Counts below `min_samples` are flagged ⚠️.
- `{output_name}_overlap.csv`: per covariate the kind, indicator, provider, provision and analysis method, and for each target the number (`n …`) and percentage (`pct …`) of target samples shared.
- With `save_values` (default true): the numeric values of the measurement covariates, the mean per sample, one column per `{indicator}@{provision}`. Below-DL and uncertain values are left out here too, with the same two flags. Saved as `{output_name}_values.parquet` and `.json` (`role: covariate_values`). The values file has its own hash, which also covers the filters and `feature_level`, because they choose its columns; it is reused while that hash is unchanged and `overwrite` is false. This needs `feature_level` `provision`, so that one column is one provision and one unit. The values file is the feature input of [step 3.2.2][covariate_correlation].

The files are written in `{output_root_fp}/{output_sub_fp}`; the default sub path is `identify`.

## Sample set (step 4) {#sample-set}

Job `ai4sh/project_digit_soil/process/identify/identify_covariates_enzyme_samples.json`: the same parameters as the overview, with `covariate_array` and `required_array` filled and `"overwrite": false`, so the presence matrix of step 3.2.1 is reused. A made-up example:

```json
        "covariate_array": [
          "edna@pipeline-x",
          "example index name",
          "ph-water@lab-a",
          ["c-org@lab-a", "c-org@lab-b"],
          "texture-*@lab-a"
        ],
        "required_array": ["edna@pipeline-x"]
```

### Tokens

A token in `covariate_array` or `required_array` can be:

- **a covariate key**, e.g. `ph-water@lab-a`;
- **a glob pattern**, e.g. `texture-*@lab-a`, which expands to separate covariates;
- **an indicator name or alias without `@`**, which becomes all provisions of that indicator as **one** OR-group. This is how the index names printed by [select_correlated][select_correlated] are resolved;
- **a list**, an OR-group: present when any member is present. Use it for the same indicator from several laboratories, e.g. `["c-org@lab-a", "c-org@lab-b"]`.

Tokens that match nothing are reported as not found. Covariates in `required_array` are added to the covariates if they are not already listed, and are never dropped.

### Per target

For each target:

1. The number of target samples with each covariate (printed).
2. The joint n: target samples with **all** covariates.
3. If the joint n is below `min_samples`, **greedy backward elimination** (`Greedy_drop`): at each step, the covariate whose removal gains the most samples is dropped; on a tie, the rarest covariate. Required covariates are never dropped. The path continues until only the required ones remain, so the whole trade-off is shown.
4. The drop path is printed, with `*` on the first step that reaches `min_samples`. The covariates left at that step are selected. When all covariates already reach `min_samples`, nothing is dropped. When even the required covariates alone do not reach it, a warning is printed and the last step is used.

**Why greedy.** The best subset is a combinatorial problem: with k covariates there are 2^k subsets. Greedy needs at most k(k+1)/2 joint counts, each a fast operation on the boolean matrix. For tens of covariates it is good enough, and the printed path shows what each drop gains.

With a `holdout_source`, every count is shown as `n (train …, test …)`.

### Output

| File | Content |
|---|---|
| `{output_name}__{target}_samples.parquet` + `.json` | The selected samples: sample keys, `is_test`, and for each OR-group `source__{indicator}` (the first member present for that sample). The json (`role: sample_select`) lists the covariates, n and n test. Usable as `sample_source` in the select processes; that is how the modelling datasets will be built |
| `{output_name}.json` | All targets: covariates, drop path, stop step, selection and counts |

Characters other than letters, digits, `-` and `_` in the target name become `-` in the file name.

## Holdout

`holdout_source` is a `correlate_features` json. Its `holdout.test_sample_ids` are the test samples. The counts are reported as train/test, and the sample files flag `is_test`, so the modelling keeps the Part 1 test set. See [Holdout][overview_holdout] on the overview page for why the ids are read and not recomputed.

## Parameters

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `dataset` | text | (required) | Name, tag or alias of the dataset |
| `campaign` | text | empty | Optional: restrict to one campaign |
| `sampling_log` | text | empty | Optional: restrict to one sampling log |
| `sample_array` | array | empty | Optional: restrict to a list of sample names |
| `min_profile` | integer | 0 | Samples with `profile_min` shallower than this (cm) are excluded |
| `max_profile` | integer | 20 | Samples with `profile_max` deeper than this (cm) are excluded |
| `target_source` | text | empty | Selected Parquet whose rows with a target value define the target samples |
| `target_array` | array | empty | Target columns of `target_source`, or target indicators looked up in the database when `target_source` is empty |
| `kind_array` | array | empty | `measurement`, `classification`, `spectra`, `edna`; empty = all |
| `provider_array` | array | empty | Only covariates from these providers (name or alias) |
| `provision_array` | array | empty | Only covariates from these provisions (name, tag or alias) |
| `analysis_method_array` | array | empty | Only covariates measured with these analysis methods |
| `indicator_array` | array | empty | Only these indicators (name or alias) |
| `exclude_indicator_array` | array | empty | Indicators never offered as covariates, e.g. the targets |
| `exclude_below_dl` | boolean | true | Leave out covariate values that replace a below-detection-limit recording: they count as absent and are not in the values |
| `exclude_uncertain` | boolean | true | Leave out uncertain covariate values (imported as `?value`, or a negative recording stored as its absolute value, see [Uncertain values][uncertain_import]): they count as absent and are not in the values |
| `feature_level` | text | `provision` | Covariate key: `provision`, `provider` or `indicator` |
| `match_level` | text | `sample` | Only `sample` is implemented |
| `covariate_array` | array | empty | Empty = overview; else the covariates of the sample set (see [Tokens](#tokens)) |
| `required_array` | array | empty | Covariates (same syntax) never dropped |
| `min_samples` | integer | 30 | Minimum samples with the target and all covariates |
| `holdout_source` | text | empty | `correlate_features` json with `holdout.test_sample_ids` |
| `save_values` | boolean | true | Overview only: also save the numeric covariate values; needs `feature_level` `provision` |
| `output_root_fp` | text | `./data` | Root folder (relative to the project root) |
| `output_sub_fp` | text | `default` | Sub path; `default` = `identify` |
| `output_name` | text | `default` | Output stem; `default` = `covariates_{targets}` (first word of each target) |

## Results

The results will be published later.

[overview]: {{ site.baseurl }}/project_digit_soil/enzyme_modeling/
[overview_holdout]: {{ site.baseurl }}/project_digit_soil/enzyme_modeling/#holdout
[select_correlated]: {{ site.baseurl }}/project_digit_soil/enzyme_select_correlated/
[covariate_correlation]: {{ site.baseurl }}/project_digit_soil/enzyme_covariate_correlation/
[uncertain_import]: {{ site.baseurl }}/observation/insert_digitsoil/#negative-values-absolute-and-uncertain
