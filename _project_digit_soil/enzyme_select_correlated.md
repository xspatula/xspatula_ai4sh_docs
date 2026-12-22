---
title: "3.1 Select eDNA Correlated Features"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Step 3.1.1: the process select_correlated (root select_data, no database) selects features from correlate_features outputs and prints them as a covariate_array for identify_covariates."
permalink: /project_digit_soil/enzyme_select_correlated/
author_profile: false
date: 2026-12-18 07:00:00 +0100
last_modified_at: 2026-12-21 07:00:00 +0100
---

Cells **3.1 Select eDNA correlated features** and **3.1.1 Select best correlated eDNA biodiversity** of [Part 2][overview] select the eDNA features per enzyme from the [Part 1 correlations][correlation]. It uses a new process, `select_correlated` (root `select_data`, stratum 1). It reads only files; it does not use the database. Step 3.2.3 uses the same process for the [covariates][covariate_correlation].

**Definition**: `setup/zzz/ai4sh/setup_processes/json/select/select_correlated_v10_sql.json`<br>
**Code** (in `xspatula_ai4sh`): `src/ai4sh/select_correlated.py` (`Select_correlated`, `Select_correlated_mixin`)

## 3.1.1 Select best correlated eDNA biodiversity

`ai4sh/project_digit_soil/process/select/select_correlated_edna.json`:

```json
{
  "process": [
    {
      "process": "select_correlated",
      "parameters": {
        "correlation_root_fp": "./project_digit_soil/data/correlation",
        "select_group_array": [
          "enzyme_prokaryotes_diversity",
          "enzyme_fungi_diversity",
          "enzyme_prokaryotes_function",
          "enzyme_fungi_function",
          "enzyme_prokaryotes_asv",
          "enzyme_fungi_asv"
        ],
        "select_n_best": 0,
        "only_positives": true,
        "select_specific_array": "",
        "target_array": "",
        "output_root_fp": "./project_digit_soil/data/selection",
        "output_name": "enzyme_edna_selected"
      }
    }
  ]
}
```

To use the taxa at genus level instead of ASV level, list `enzyme_prokaryotes_genus` and `enzyme_fungi_genus` in place of the two `*_asv` groups.

## Groups

Each `correlate_features` output, `{name}.csv` plus `{name}.json` in `correlation_root_fp`, is one group. The job lists the six Part 1 groups: prokaryotes and fungi × diversity, function and taxa. An empty `select_group_array` takes every output in the folder.

## Selection

Per enzyme and group (function `Select_correlated`):

- **`select_specific_array` set**: exactly these features, matched on the `feature` or `label` column, significant or not. This overrides the other settings.
- **Otherwise**: the significant features (csv column `significant`, i.e. q of the primary method < `alpha` of the correlation run).
  - `only_positives` (default true) keeps only r > 0.
  - The features are ranked by r when only positives are kept, otherwise by \|r\|.
  - At most `select_n_best` are kept per group and enzyme; 0 = all significant.

r, q and n are those of the primary method of the correlation run (Spearman, unless it was switched off).

## Output

- **Printed**, per enzyme: one line per selected feature with group, label, r, q and n. A group with nothing selected prints "(none selected)".
- **`{output_root_fp}/{output_name}.json`**: the selection per enzyme and group (feature, label, r, q, n), plus `covariate_array` (union over the enzymes) and `covariate_array_by_target`. The modelling will read the selected features from here, including the individual taxa.
- **Printed copy-paste block** `"covariate_array": [...]`, the union over the enzymes, ready to paste into the job of [step 4 Compile][sample_set].

## Translation into identify_covariates tokens

The `covariate_array` uses the tokens that [identify_covariates][identify_covariates] understands:

| Group | Token | Meaning in identify_covariates |
|---|---|---|
| eDNA taxa (`feature_role` `edna_asv`) | one token `edna@{method_pipeline}`, e.g. `edna@pipeline-x` (made up) | `identify_covariates` only knows whether a sample has eDNA from that pipeline. The individual taxa stay in the json |
| eDNA index or other indicator | the indicator name | Resolved by `identify_covariates` to all provisions of that indicator, as one OR-group |
| Covariate from 3.2.3 | the key `{indicator}@{provision}`, e.g. `ph-water@lab-a` (made up) | Passed through unchanged |

An eDNA taxa group whose json has no `method_pipeline` stops the process with an error. Rerun that Part 1 job once; it now records the pipeline.

## Parameters

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `correlation_root_fp` | text | `./data/correlation` | Folder (relative to the project root) with the `correlate_features` outputs |
| `select_group_array` | array | empty | Output names to select from, each one group; empty = all outputs in the folder |
| `select_n_best` | integer | 0 | Maximum features per group and target, from the significant ones; 0 = all significant |
| `only_positives` | boolean | true | Only significant features with r > 0, ranked by r; false = both signs, ranked by \|r\| |
| `select_specific_array` | array | empty | Exactly these features (feature or label), significant or not; overrides `select_n_best` and `only_positives` |
| `target_array` | array | empty | Targets to select for; empty = all targets in the groups |
| `output_root_fp` | text | empty | Folder for `{output_name}.json`; empty = `{correlation_root_fp}/selection` |
| `output_name` | text | `selected` | Output stem |

## Results

The output of this step is printed text and data files, not figures. It is shown in the notebook output and is not reproduced here.

## Next step

[Identify covariates (3.2.1)][identify_covariates]

[overview]: {{ site.baseurl }}/project_digit_soil/enzyme_modeling/
[correlation]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_correlation/
[covariate_correlation]: {{ site.baseurl }}/project_digit_soil/enzyme_covariate_correlation/
[identify_covariates]: {{ site.baseurl }}/project_digit_soil/identify_covariates/
[sample_set]: {{ site.baseurl }}/project_digit_soil/enzyme_compile/
