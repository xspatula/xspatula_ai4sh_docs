---
title: "3.2.2–3.2.3 Correlate and Select Covariates"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Steps 3.2.2 and 3.2.3: correlate_features with the identify_covariates values as features, then select_correlated for both signs; the printed covariate_array goes into the sample-set job."
permalink: /project_digit_soil/enzyme_covariate_correlation/
author_profile: false
date: 2026-12-18 07:00:00 +0100
last_modified_at: 2026-12-21 17:00:00 +0100
---

Cells **3.2.2 Correlate covariates and enzymatic activity** and **3.2.3 Select covariates** of [Part 2][overview] correlate the enzyme rates with the covariates identified in [step 3.2.1][identify_covariates] and select the significant ones. Both processes are documented elsewhere; this page gives only what differs.

## 3.2.2 Correlate covariates and enzymatic activity

**Process**: `correlate_features`

Process: [correlate_features][correlation] (as in Part 1). Job: `ai4sh/project_digit_soil/process/correlation/correlate_enzyme_covariates.json`.

What differs from the Part 1 jobs:

- **Features**: the values file of step 3.2.1, `feature_root_fp` `./project_digit_soil/data/identify`, `feature_dataframe` `enzyme_covariates_values`. One column per covariate key `{indicator}@{provision}`, e.g. `ph-water@lab-a` (made up). Its companion json has `role: covariate_values`.
- **`exclude_feature_array`**: glob patterns that leave out the eDNA indexes, which step 3.1.1 already covers. A made-up example: `["prokaryotes *", "fungi alpha *"]`.
- **`report: top`**, `top_n` 10.
- **`positive_correlations_first` and `positive_only` false**. The reason, in the user's words: negative correlations are often meaningful for enzyme activity, so they are kept.
- `plot_format` png and pdf; output name `enzyme_covariates`.

Target, `test_size`, `min_n`, `alpha` and `fdr` are the same as in Part 1, so the holdout gives the same test samples.

## 3.2.3 Select covariates

**Process**: `select_correlated`

Process: [select_correlated][select_correlated]. Job: `ai4sh/project_digit_soil/process/select/select_correlated_covariates.json`.

- `select_group_array`: `["enzyme_covariates"]`, the output of 3.2.2;
- `only_positives` false, so both signs are kept, ranked by \|r\|;
- output `data/selection/enzyme_covariates_selected.json`.

The covariate keys are passed to the printed `covariate_array` unchanged. Merge this array with the one from step 3.1.1 and paste the result into the [sample-set job][sample_set] (step 4).

## Possible refinement

One correlation run per provider (a `feature_array` glob per laboratory, e.g. `*@lab-a`, made up) makes each provider its own group. `select_n_best` then applies per provider, so a laboratory with many indicators cannot crowd out the others.

## Results

[![Enzymes vs covariates]({{ "/assets/media/project_digit_soil/enzyme_covariates.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_covariates.png" | relative_url }})

**Enzymes vs the identified covariates** (step 3.2.2, `report: top`). One panel per enzyme. The title of each panel gives the range of n over the covariates, and the number of significant covariates (and of positives) out of those tested. Bars: Spearman r, red negative, blue positive. Dots: Pearson r. The covariates were correlated without the Part 1 test samples (holdout 20 %).

What the figure shows:

- **leu**: many significant covariates, but on very few samples (n 13–25 per covariate, see the panel title).
  - Positive: the Microbiometer bacteria share, fine silt, pH, Ca²⁺, EC and clay.
  - Negative: the Microbiometer fungi share and microbial carbon, fine sand, and the water content of the soil cylinders.
  - With so few samples, these are candidates, not findings.
- **pho**: significant covariates on many more samples, with weaker correlations.
  - Positive: extractable P, organic C, total N, and some sand and silt fractions.
  - Negative: clay and Mg²⁺.
- **gla, gls and xyl**: no significant covariate. Step 3.2.3 therefore selects no laboratory covariate for them, and their models rely on the eDNA features of step 3.1.1 only.

The Microbiometer provision label in the figure reads `…biometer-classic`; it is the `microbiometer-classic` provision.

The printed tables of the selection (3.2.3) are in the notebook output; they are not reproduced here.

## Next step

[4 Compile enzymatic activity with selected eDNA and covariates][sample_set]

[overview]: {{ site.baseurl }}/project_digit_soil/enzyme_modeling/
[correlation]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_correlation/
[select_correlated]: {{ site.baseurl }}/project_digit_soil/enzyme_select_correlated/
[identify_covariates]: {{ site.baseurl }}/project_digit_soil/identify_covariates/
[sample_set]: {{ site.baseurl }}/project_digit_soil/enzyme_compile/
