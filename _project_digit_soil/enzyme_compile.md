---
title: "4 Compile Enzymatic Activity with Selected eDNA and Covariates"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Step 4 of enzyme_modeling.ipynb: identify_covariates with covariate_array filled finds, per enzyme, the samples that have the enzyme and all the selected covariates, drops covariates greedily if too few, and saves the sample set with is_test."
permalink: /project_digit_soil/enzyme_compile/
author_profile: false
date: 2026-12-21 07:00:00 +0100
last_modified_at: 2026-12-21 18:00:00 +0100
---

Notebook cell **4 Compile enzymatic activity with selected eDNA and covariates** of [Part 2][overview].

**Process**: [identify_covariates][identify] in its sample-set mode (`covariate_array` filled)<br>
**Job file**: `ai4sh/project_digit_soil/process/identify/identify_covariates_enzyme_samples.json`

For each enzyme, this step finds the samples that have the enzyme and all the selected covariates. If fewer than `min_samples` remain, covariates are dropped one at a time: each time the one whose removal regains the most samples. Covariates in `required_array` are never dropped. The drop path is printed.

The output per enzyme is `data/identify/enzyme_covariates__{enzyme}_samples.parquet`: the **sample set**, with `is_test` (the Part 1 test samples). This step does not write the modelling parquet. In [6.1][model], `compile_model_data` adds the enzyme values and the selected features (covariate values, eDNA taxa) to these rows, and writes `data/model/{enzyme}-activity-rate/enzyme_model.parquet`. In the code and the rest of the docs, this step is therefore called the sample-set step of `identify_covariates`; "compile" belongs to `compile_model_data`.

Paste the arrays printed by [3.1.1][select_edna] and [3.2.3][select_cov], merged, into `covariate_array`. Put the covariates that must stay into `required_array`.


## Job

Job `ai4sh/project_digit_soil/process/identify/identify_covariates_enzyme_samples.json`: the same parameters as the [3.2.1 overview][identify_overview], with `covariate_array` and `required_array` filled and `"overwrite": false`, so the [presence matrix][presence] of step 3.2.1 is reused, and this step is fast. A made-up example:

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

## Tokens

A token in `covariate_array` or `required_array` can be:

- **a covariate key**, e.g. `ph-water@lab-a`;
- **a glob pattern**, e.g. `texture-*@lab-a`, which expands to separate covariates;
- **an indicator name or alias without `@`**, which becomes all provisions of that indicator as **one** OR-group. This is how the index names printed by [select_correlated][select_correlated] are resolved;
- **a list**, an OR-group: present when any member is present. Use it for the same indicator from several laboratories, e.g. `["c-org@lab-a", "c-org@lab-b"]`.

Tokens that match nothing are reported as not found. Covariates in `required_array` are added to the covariates if they are not already listed, and are never dropped.

## Per target

For each target:

1. The number of target samples with each covariate (printed).
2. The joint n: target samples with **all** covariates.
3. If the joint n is below `min_samples`, **greedy backward elimination** (`Greedy_drop`): at each step, the covariate whose removal gains the most samples is dropped; on a tie, the rarest covariate. Required covariates are never dropped. The path continues until only the required ones remain, so the whole trade-off is shown.
4. The drop path is printed, with `*` on the first step that reaches `min_samples`. The covariates left at that step are selected. When all covariates already reach `min_samples`, nothing is dropped. When even the required covariates alone do not reach it, a warning is printed and the last step is used.

**Why greedy.** The best subset is a combinatorial problem: with k covariates there are 2^k subsets. Greedy needs at most k(k+1)/2 joint counts, each a fast operation on the boolean matrix. For tens of covariates it is good enough, and the printed path shows what each drop gains.

With a `holdout_source`, every count is shown as `n (train …, test …)`.

## Output

| File | Content |
|---|---|
| `{output_name}__{target}_samples.parquet` + `.json` | The selected samples: sample keys, `is_test`, and for each OR-group `source__{indicator}` (the first member present for that sample). The json (`role: sample_select`) lists the covariates, n and n test. Usable as `sample_source` in the select processes; that is how the modelling datasets will be built |
| `{output_name}.json` | All targets: covariates, drop path, stop step, selection and counts |

Characters other than letters, digits, `-` and `_` in the target name become `-` in the file name.

The parameters are those of [identify_covariates][identify_params].

## Results

The output of this step is printed text (counts and drop paths) and data files, not figures. It is shown in the notebook output and is not reproduced here. Section [5][inspect] shows how the sample files look.

## Next step

[5 Inspect the parquet files (optional)][inspect]

[overview]: {{ site.baseurl }}/project_digit_soil/enzyme_modeling/
[identify]: {{ site.baseurl }}/project_digit_soil/identify_covariates/
[identify_overview]: {{ site.baseurl }}/project_digit_soil/identify_covariates/#overview
[identify_params]: {{ site.baseurl }}/project_digit_soil/identify_covariates/#parameters
[presence]: {{ site.baseurl }}/project_digit_soil/identify_covariates/#presence-matrix
[select_edna]: {{ site.baseurl }}/project_digit_soil/enzyme_select_correlated/
[select_correlated]: {{ site.baseurl }}/project_digit_soil/enzyme_select_correlated/
[select_cov]: {{ site.baseurl }}/project_digit_soil/enzyme_covariate_correlation/#323-select-covariates
[model]: {{ site.baseurl }}/project_digit_soil/enzyme_model/
[inspect]: {{ site.baseurl }}/project_digit_soil/enzyme_inspect/
