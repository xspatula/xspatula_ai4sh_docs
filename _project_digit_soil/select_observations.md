---
title: "Select Observations"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "select_observations saves numeric indicators unaggregated, one row per observation, with the group columns (dataset, campaign, sampling log, observation log, provision serial nr) and the below_dl and uncertain flags per indicator."
permalink: /project_digit_soil/select_observations/
author_profile: false
date: 2026-12-09 08:00:00 +0100
last_modified_at: 2026-12-09 08:00:00 +0100
---

The process `select_observations` (root `select_data`, stratum 1) saves numeric indicators as they were observed: one row per observation, not per sample. Each row carries the columns that group observations — dataset, campaign, sampling log and observation log tags, and the serial nr of the instrument — plus a `below_dl` and an `uncertain` flag per indicator. It is the input of [plot_group_scatter][plot_group_scatter], for comparing instruments or logs. It is not meant for machine learning.

**Definition**: `setup/zzz/ai4sh/setup_processes/json/select/select_observations_v10_sql.json`<br>
**Code** (in `xspatula_ai4sh`): `_Select_observations` in `src/ai4sh/select.py`, `_Retrieve_observations_for_scope` in `src/postgres/pg_ai4sh.py`

## Difference from the ML select processes

| | `select_indicator_only` (see [Select data][select_data]) | `select_observations` |
|---|---|---|
| Rows | one per sample | one per observation |
| Several observations of a sample in one log (subsamples, replicates) | aggregated (`aggregate`) | kept as separate rows |
| Instrument serial nr | no | `provision_serial_nr` |
| Observation log | no | `observation_log_name`, `observation_log_tag` |
| `<DL` and negative recordings | values only | values plus `below_dl__` and `uncertain__` flags |
| Indicators | numeric | numeric only; nominal indicators are skipped with a warning |

## Job file

`ai4sh/project_digit_soil/process/select/select_bob_observations.json`:

```json
{
  "process": [
    {
      "process": "select_observations",
      "overwrite": true,
      "parameters": {
        "dataset": "ai4sh",
        "campaign": "",
        "sampling_log": "",
        "min_profile": 0,
        "max_profile": 100,
        "provision": "digit soil sear bob",
        "indicator_array": [
          "leu activity rate",
          "gla activity rate",
          "gls activity rate",
          "pho activity rate",
          "xyl activity rate"
        ],
        "observation_log_array": "",
        "output_root_fp": "./project_digit_soil/data",
        "output_name": "bob_enzymes"
      }
    }
  ]
}
```

Without `overwrite`, an existing output file is left alone (`Subset already exists, skipping`).

## Parameters

The scope is the same as for the ML select processes: `dataset` (required), `campaign`, `sampling_log`, `sample_array`, `min_profile`, `max_profile`, `data_range`, `targetfeaturesymbols`, the class filters (`texture_class_array` with `texture_classification`, `landuse_array`, `landcover_array`, `biogeo16_array`, `juxtaposition_array`, `composition_array`, `proximity_array`) and `sample_source`. See [Select data → Scope][select_scope] and [Class filters][select_filters]. In addition:

| Parameter | Default | Description |
|---|---|---|
| `indicator_array` | — (required) | Numeric indicators, names or aliases |
| `provision` | empty | Only the observation logs of one provision (name, tag or alias), e.g. `digit soil sear bob` |
| `observation_log_array` | empty | Only these observation logs (names or tags); empty = all |
| `max_profile` | `20` | As in the other select processes. The Digit Soil job uses `100`, because one sample is 50–70 cm |
| `output_root_fp` | `./data` | Root folder, relative to the project root |
| `output_sub_fp` | `default` | `observation/{provision tag}/{scope tag}`, or `observation/{scope tag}` without `provision` |
| `output_name` | `default` | `{indicator aliases joined by -}_{min_profile}-{max_profile}` |
| `output_suffix` | `default` | Appended as `__{output_suffix}`; default = the class filter, `none` = nothing |

There is no `aggregate` parameter: nothing is aggregated.

The values are first translated to the target unit and screened for missing-value codes and invalid ranges, as in the other select processes (see [Parquet files → Invalid values][parquet_invalid]). Then, in this order: the depth filter drops observations whose sample lies outside `min_profile`–`max_profile` (only where the sample has profile data); `data_range` sets a value outside its range to missing; an observation with no value left is dropped.

## Output

The job file above saves

```
project_digit_soil/data/observation/digit-soil-bob/ai4sh/bob_enzymes.parquet
project_digit_soil/data/observation/digit-soil-bob/ai4sh/bob_enzymes.json
```

and registers the Parquet file as the latest ("previous") dataframe, like the other selections (see [The previous dataframe][parquet_previous]). The log reports the number of observations and samples, the distinct values per group column and the number of below-detection-limit (and uncertain) values per indicator.

### Parquet columns

| Columns | Content |
|---|---|
| `observation_id`, `sample_id`, `sample_name` | The observation and its sample |
| `dataset_tag`, `campaign_tag`, `sampling_log_tag` | The scope of the sample |
| `observation_log_name`, `observation_log_tag` | The observation log, e.g. `ai4sh_se_loennstorp_2024@digit-soil-bob.s4` |
| `provision_serial_nr` | The instrument, e.g. `bob-04`; empty when no serial nr was recorded |
| `subsample`, `replicate`, `observed_at` | As in `observation.observation` |
| `latitude_dd`, `longitude_dd`, `profile_min`, `profile_max` | Position and depth of the sample |
| one column per indicator | The value, in the target unit |
| `below_dl__<indicator>` | True where the value replaces a recording below the detection limit (`<DL` or `<number`), see [Below the detection limit][dl] |
| `uncertain__<indicator>` | True where a negative recording was stored as its absolute value, see [Negative values][absolute] |

### Companion JSON

Besides the scope and parameters (`dataset_tag`, `provision_tag`, `min_profile`, `max_profile`, `indicator_array`, `indicator_units`, `data_range`, `sample_filter`, `observation_log_array`, `output_name`), the JSON holds:

| Key | Content |
|---|---|
| `group_counts` | Distinct values of `provision_serial_nr`, `observation_log_tag`, `sampling_log_tag` and `campaign_tag` |
| `below_dl_columns`, `uncertain_columns` | The flag column names |
| `n_observations`, `n_samples` | Number of rows and of distinct samples |

Current result for `bob_enzymes`: 300 observations of 300 samples, 10 serial nrs, 10 observation logs, 10 sampling logs and 10 campaigns.

## Next step

Plot the selection with [plot_group_scatter][plot_group_scatter].

[plot_group_scatter]: {{ site.baseurl }}/project_digit_soil/plot_group_scatter/
[select_data]: {{ site.baseurl }}/machine_learning/select_data/
[select_scope]: {{ site.baseurl }}/machine_learning/select_data/#scope
[select_filters]: {{ site.baseurl }}/machine_learning/select_data/#class-filters
[parquet_invalid]: {{ site.baseurl }}/machine_learning/parquet_files/#invalid-values
[parquet_previous]: {{ site.baseurl }}/machine_learning/parquet_files/#the-previous-dataframe-previous_dataframe
[dl]: {{ site.baseurl }}/observation/insert_digitsoil/#below-the-detection-limit-dl
[absolute]: {{ site.baseurl }}/observation/insert_digitsoil/#negative-values-absolute-and-uncertain
