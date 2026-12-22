---
title: "5 Inspect the Parquet Files (optional)"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Step 5 of enzyme_modeling.ipynb (optional): seven inspect_pandas_dataset entries in one job show the presence, values and sample-set files of steps 3.2.1 and 4, one after the other."
permalink: /project_digit_soil/enzyme_inspect/
author_profile: false
date: 2026-12-21 07:00:00 +0100
last_modified_at: 2026-12-21 18:00:00 +0100
---

Notebook cell **5 Inspect the parquet files (optional)** of [Part 2][overview] shows how the files written by steps [3.2.1][identify] and [4][compile] look, before the modelling. It uses the existing process `inspect_pandas_dataset`, see [Inspect the dataset][inspect].

**Process**: `inspect_pandas_dataset`<br>
**Job file**: `ai4sh/project_digit_soil/process/inspect/inspect_enzyme_covariates.json`

## Job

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

## The seven files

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

## Results

The output of this cell is printed text (columns, units, data and size of each file). It is shown in the notebook output and is not reproduced here.

## Next step

[6.1 Default selected models][model]

[overview]: {{ site.baseurl }}/project_digit_soil/enzyme_modeling/
[identify]: {{ site.baseurl }}/project_digit_soil/identify_covariates/
[compile]: {{ site.baseurl }}/project_digit_soil/enzyme_compile/
[model]: {{ site.baseurl }}/project_digit_soil/enzyme_model/
[inspect]: {{ site.baseurl }}/machine_learning/parquet_files/#inspect-the-dataset
[presence]: {{ site.baseurl }}/project_digit_soil/identify_covariates/#presence-matrix
