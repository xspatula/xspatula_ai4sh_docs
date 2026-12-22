---
title: "6.2 Tweaked Models"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Section 6.2 of enzyme_modeling.ipynb: per enzyme, select_model_covariates chooses fewer covariates by cross-validated importance inside the training samples, then regression_modeling fits huber on the reduced dataset."
permalink: /project_digit_soil/enzyme_model_tweaked/
author_profile: false
date: 2026-12-21 07:00:00 +0100
last_modified_at: 2026-12-21 17:00:00 +0100
---

Section 6.2 of [Part 2][overview] runs the models of [6.1][default] with fewer covariates, because the 6.1 models perform poorly. The process [select_model_covariates][smc] chooses the covariates by their importance in one regressor. It uses only a repeated k-fold cross-validation inside the training samples, so the test samples stay independent of the selection.

## 6.2.1–6.2.5 One cell per enzyme

| Notebook cell | Enzyme | Job file (`ai4sh/project_digit_soil/process/…`) |
|---|---|---|
| 6.2.1 | leu activity rate | `model/tweak_leu.json` |
| 6.2.2 | gla activity rate | `model/tweak_gla.json` |
| 6.2.3 | gls activity rate | `model/tweak_gls.json` |
| 6.2.4 | pho activity rate | `model/tweak_pho.json` |
| 6.2.5 | xyl activity rate | `model/tweak_xyl.json` |

Each job has two entries:

1. `select_model_covariates` on `enzyme_model`, with the settings below. It writes `enzyme_model_sel.parquet` and `.json` next to `enzyme_model`.
   - `regressor` `huber`, with `regressor_small_n.json`;
   - `importance` `permutation`;
   - `iterate` true, `stop_rule` `cv_best`;
   - 5 folds × 10 repeats.
2. `regression_modeling` on `enzyme_model_sel`, with:
   - `regressor_array` `["huber"]`;
   - `traintest` true;
   - both importance plots.

   To compare, add regressors to its `regressor_array`.

The pho job, shortened:

```json
{
  "process": [
    {
      "process": "select_model_covariates",
      "overwrite": false,
      "parameters": {
        "project_root_fp": "./project_digit_soil/data/model/pho-activity-rate",
        "dataframe": "enzyme_model",
        "indicator_array": ["pho activity rate"],
        "covariate_array": ["all"],
        "regressor": "huber",
        "model_parameters_fp": "./project_digit_soil/process/model/regressor_small_n.json",
        "importance": "permutation",
        "iterate": true,
        "stop_rule": "cv_best",
        "cv_folds": 5,
        "cv_repeats": 10,
        "indicator_transformation": "./project_digit_soil/process/model/indicator_transformation_enzymes.json",
        "output_name": "enzyme_model_sel"
      }
    },
    {
      "process": "regression_modeling",
      "overwrite": false,
      "parameters": {
        "project_root_fp": "./project_digit_soil/data/model/pho-activity-rate",
        "dataframe": "enzyme_model_sel",
        "indicator_array": ["pho activity rate"],
        "covariate_array": ["all"],
        "regressor_array": ["huber"],
        "model_parameters_fp": "./project_digit_soil/process/model/regressor_small_n.json",
        "traintest": true,
        "kfold": false,
        "show_feature_importance": true,
        "show_permutation_importance": true,
        "indicator_transformation": "./project_digit_soil/process/model/indicator_transformation_enzymes.json"
      }
    }
  ]
}
```

## Indicator transformation

Both entries point to `ai4sh/project_digit_soil/process/model/indicator_transformation_enzymes.json`, which sets log for pho only; the other enzymes stay linear:

```json
{
  "transformation": {
    "pho activity rate": {"log": true}
  }
}
```

The format is that of `ai4sh/default/transform/indicator_transformation_default.json`.

- **The dataset is not transformed.** The transformation is part of the model, in both processes.
- **Scores are in the original units.** The target is transformed before the fit and the predictions are transformed back.
- **Use the same file in both entries.** Otherwise the covariates are selected for a different model than the one fitted.

## Run order

1. `setup/setup_processes.ipynb`, to register `select_model_covariates`;
2. 6.1.x, which writes `enzyme_model`;
3. 6.2.x.

## How to read the result

Run the selection with both `cv_best` and `cv_max`:

- report `cv_max` as the optimistic best case;
- report `cv_best` as the honest one.

A large gap between the two means the sets are statistically tied. At this sample size, and with a skewed target, covariate selection is then not reliable, and that is itself the finding. See [How to read the result][smc_read] on the process page for the reasons.

The Part 1 correlations that chose the candidate covariates used the same training samples. The cross-validation in 6.2 is therefore still somewhat optimistic about them.

## Results

### Selection paths

One figure per enzyme, from `select_model_covariates` (`cv_best`, huber, permutation importance, 5 × 10 cross-validation inside the training samples).

- **x-axis:** the number of covariates, from all candidates (left) down to one (right).
- **y-axis:** the mean cross-validated r² of the training samples, with error bars of one standard error.
- **Red point:** the set chosen by the one-standard-error rule.
- **Dotted line:** r² = 0, a model no better than the training mean.

[![leu: covariate selection path]({{ "/assets/media/project_digit_soil/enzyme_model_selection_leu.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_model_selection_leu.png" | relative_url }})

**leu activity rate.** Only three candidates: on the small leu sample set, the feature cap of `compile_model_data` keeps few features. The path stays above zero, and the highest mean is reached before the last step, but the error bars of all steps overlap widely. The rule chooses one covariate.

[![gla: covariate selection path]({{ "/assets/media/project_digit_soil/enzyme_model_selection_gla.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_model_selection_gla.png" | relative_url }})

**gla activity rate.** The curve stays close to zero along the whole path, and the error bars span far below and above it. The rule chooses one covariate, at a mean near zero.

[![gls: covariate selection path]({{ "/assets/media/project_digit_soil/enzyme_model_selection_gls.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_model_selection_gls.png" | relative_url }})

**gls activity rate.** A slight rise above zero as covariates are dropped, but the error bars are many times wider than the differences along the path. The rule chooses one covariate.

[![pho: covariate selection path]({{ "/assets/media/project_digit_soil/enzyme_model_selection_pho.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_model_selection_pho.png" | relative_url }})

**pho activity rate.** Close to zero with all candidates, slightly above zero with fewer, and very wide error bars. The rule chooses one covariate.

[![xyl: covariate selection path]({{ "/assets/media/project_digit_soil/enzyme_model_selection_xyl.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_model_selection_xyl.png" | relative_url }})

**xyl activity rate.** Below zero along the whole path: no covariate set predicts xyl better than its training mean. The warning of the process applies. The rule chooses one covariate, but this model is not useful.

### Reading

- **The one-standard-error rule picks a single covariate for every enzyme.** In every figure the error bars are much wider than the differences along the path. The covariate sets are therefore statistically tied, and the rule falls back to the simplest model.
- **cv_max, the optimistic best case**, would be the highest point of each curve: a few covariates for leu, gla, gls and pho. It is inside the error bars of the single-covariate set, so it is not a better model in any reliable sense.
- **This gap between the rules is the finding.** At these sample sizes and with skewed enzyme rates, covariate selection is not reliable (see [How to read the result](#how-to-read-the-result)).
- **xyl is not predicted** by the candidate covariates at all.

The figures show only what the cross-validation path looks like. The cross-validated values themselves and the chosen covariates are printed in the notebook output, which is not reproduced here.

**Caveat:** these runs date from after the pooled permutation importance (`c1e61db8e`), and the selection plots saved in `data/` match those in the saved notebook.

### Models on the reduced dataset

One figure per enzyme, from the notebook output of cells 6.2.1–6.2.5: huber on the reduced dataset `enzyme_model_sel`, with one covariate each. The columns are as on [6.1][default_results].

[![6.2 leu activity rate]({{ "/assets/media/project_digit_soil/enzyme_model_tweaked_leu.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_model_tweaked_leu.png" | relative_url }})

**6.2.1 leu activity rate.** One fungal ASV. The test r² is worse than for huber with three features in 6.1. On six test samples, this does not mean much either way.

[![6.2 gla activity rate]({{ "/assets/media/project_digit_soil/enzyme_model_tweaked_gla.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_model_tweaked_gla.png" | relative_url }})

**6.2.2 gla activity rate.** One fungal ASV. Still a negative test r², but much closer to zero than the 6.1 models.

[![6.2 gls activity rate]({{ "/assets/media/project_digit_soil/enzyme_model_tweaked_gls.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_model_tweaked_gls.png" | relative_url }})

**6.2.3 gls activity rate.** One prokaryote ASV, the one that ranked high in 6.1. The test r² is positive and the highest of all gls models, but still low.

[![6.2 pho activity rate]({{ "/assets/media/project_digit_soil/enzyme_model_tweaked_pho.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_model_tweaked_pho.png" | relative_url }})

**6.2.4 pho activity rate.** One prokaryote ASV. Close to zero, better than every 6.1 model. Many test samples get the same prediction (a horizontal row of points): they share one value of the single feature.

[![6.2 xyl activity rate]({{ "/assets/media/project_digit_soil/enzyme_model_tweaked_xyl.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_model_tweaked_xyl.png" | relative_url }})

**6.2.5 xyl activity rate.** One prokaryote ASV. The test r² is much less negative than in 6.1, but still below zero, as the selection path predicted.

### Reading the models

- **One covariate does about as well as, or better than, all of them** for gla, gls, pho and xyl. This is the expected result when most features are noise at this n. It is not evidence that the single covariate is a strong predictor.
- **No enzyme is predicted well.** The best test r² is for gls, and it is low. With six to twelve test samples, the differences between 6.1 and 6.2 are within the noise, as the wide error bars of the [selection paths](#selection-paths) already showed.


[overview]: {{ site.baseurl }}/project_digit_soil/enzyme_modeling/
[default]: {{ site.baseurl }}/project_digit_soil/enzyme_model/
[default_results]: {{ site.baseurl }}/project_digit_soil/enzyme_model/#results
[smc]: {{ site.baseurl }}/machine_learning/select_model_covariates/
[smc_read]: {{ site.baseurl }}/machine_learning/select_model_covariates/#how-to-read-the-result
