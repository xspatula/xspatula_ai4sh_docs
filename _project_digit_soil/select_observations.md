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
last_modified_at: 2026-12-29 19:35:00 +0100
---

The process `select_observations` (root `select_data`, stratum 1) saves numeric indicators as they were observed: one row per observation, not per sample. Each row carries the columns that group observations — dataset, campaign, sampling log and observation log tags, and the serial nr of the instrument — plus a `below_dl` and an `uncertain` flag per indicator. It is the input of [plot_group_scatter][plot_group_scatter], for comparing instruments or logs. It is generic: it works for any provision with numeric indicators, not only Digit Soil (here it selects the BOB enzyme rates for [Instrument bias][instrument_bias]). It is not meant for machine learning. With `exclude_below_dl` and `exclude_uncertain` it can also save a screened selection with only the "good" values.

**Definition**: `setup/zzz/ai4sh/setup_processes/json/select/select_observations_v10_sql.json`

## Difference from the ML select processes

| | `select_indicator_only` (see [Select data][select_data]) | `select_observations` |
|---|---|---|
| Rows | one per sample | one per observation |
| Several observations of a sample in one log (subsamples, replicates) | aggregated (`aggregate`) | kept as separate rows |
| Instrument serial nr | no | `provision_serial_nr` |
| Observation log | no | `observation_log_name`, `observation_log_tag` |
| `<DL`, `?value` and negative recordings | values only | values plus `below_dl__` and `uncertain__` flags |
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

This is the first of the two blocks in the job file. The second block repeats all parameters, with `output_name` `bob_enzymes_good` and `exclude_below_dl` and `exclude_uncertain` set to `true`; see [Two sets per cell][two_sets].

Without `overwrite`, an existing output file is left alone.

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
| `exclude_below_dl` | `false` | Leave out values that replace a below-detection-limit recording (`<DL`, `<number`) |
| `exclude_uncertain` | `false` | Leave out uncertain (imported as `?value`, or a negative recording stored as its absolute value, see [Uncertain values][uncertain_import]) |
| `harmonise` | `none` | Put the values of different provisions on one analysis method and unit: `none`, `default`, `provision:<name>` or a harmonise JSON path, see [Harmonisation of provisions][harmonise] (since 2026-12-29) |
| `harmonise_species` | `soil` | Substance species of the method translations |

There is no `aggregate` parameter: nothing is aggregated. There is no `provision_array` either: where a sample has values from two provisions, both observations are kept, see [Keeping both values][harmonise_both]. The companion JSON then also has `harmonise` and `harmonisation`; each source in `harmonisation` names its `provision` (since 2026-12-29), so two laboratories on the same method are two sources.

The output name does not change with `exclude_below_dl` or `exclude_uncertain`. Give an excluded selection its own `output_name`, or it overwrites the full one.
{: .notice--warning}

The values are first translated to the target unit and screened for missing-value codes and invalid ranges, as in the other select processes (see [Parquet files → Invalid values][parquet_invalid]). Then, in this order:

1. **Exclude flagged values** (only with `exclude_below_dl` or `exclude_uncertain`): a flagged value is set to missing and its flag is cleared. The exclusion is per value, not per observation: the other indicators of the observation are kept. The log prints `Excluded by <parameter>: <n> values`.
2. The depth filter drops observations whose sample lies outside `min_profile`–`max_profile` (only where the sample has profile data).
3. `data_range` sets a value outside its range to missing.
4. An observation with no value left is dropped.

On the Digit Soil selection:

| `exclude_below_dl` | `exclude_uncertain` | Values left | Observations left |
|---|---|---|---|
| false | false | 1498 | 300 |
| true | false | 902 | 292 |
| false | true | 1483 | 300 |
| true | true | 887 | 292 |

Most of the excluded values are below the detection limit (596 of 611); leu loses the most.

## Output

The job file saves both selections in the same folder:

```
project_digit_soil/data/observation/digit-soil-bob/ai4sh/bob_enzymes.parquet
project_digit_soil/data/observation/digit-soil-bob/ai4sh/bob_enzymes.json
project_digit_soil/data/observation/digit-soil-bob/ai4sh/bob_enzymes_good.parquet
project_digit_soil/data/observation/digit-soil-bob/ai4sh/bob_enzymes_good.json
```

Each block registers its Parquet file as the latest ("previous") dataframe, like the other selections (see [The previous dataframe][parquet_previous]); after the cell, "previous" is `bob_enzymes_good`. The log reports the number of observations and samples, the distinct values per group column and the number of below-detection-limit (and uncertain) values per indicator.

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
| `uncertain__<indicator>` | True where a value is uncertain: imported as `?value`, or a negative recording stored as its absolute value, see [Negative values][absolute] |

### Companion JSON

Besides the scope and parameters (`dataset_tag`, `provision_tag`, `min_profile`, `max_profile`, `indicator_array`, `indicator_units`, `data_range`, `sample_filter`, `observation_log_array`, `output_name`), the JSON holds:

| Key | Content |
|---|---|
| `group_counts` | Distinct values of `provision_serial_nr`, `observation_log_tag`, `sampling_log_tag` and `campaign_tag` |
| `below_dl_columns`, `uncertain_columns` | The flag column names |
| `n_observations`, `n_samples` | Number of rows and of distinct samples |
| `exclude_below_dl`, `exclude_uncertain` | The exclude parameters |
| `n_values_excluded` | Values left out per exclude parameter, e.g. `{"exclude_below_dl": 596, "exclude_uncertain": 15}` |

Current result for `bob_enzymes`: 300 observations of 300 samples, 10 serial nrs, 10 observation logs, 10 sampling logs and 10 campaigns. `bob_enzymes_good` has 292 observations.

## Next step

[Instrument bias][instrument_bias]: compare the readers by plotting the selection with [plot_group_scatter][plot_group_scatter].

[plot_group_scatter]: {{ site.baseurl }}/project_digit_soil/plot_group_scatter/
[two_sets]: {{ site.baseurl }}/project_digit_soil/instrument_bias/#two-sets-per-cell-all-and-good
[select_data]: {{ site.baseurl }}/machine_learning/select_data/
[select_scope]: {{ site.baseurl }}/machine_learning/select_data/#scope
[select_filters]: {{ site.baseurl }}/machine_learning/select_data/#class-filters
[parquet_invalid]: {{ site.baseurl }}/machine_learning/parquet_files/#invalid-values
[parquet_previous]: {{ site.baseurl }}/machine_learning/parquet_files/#the-previous-dataframe-previous_dataframe
[dl]: {{ site.baseurl }}/observation/insert_digitsoil/#below-the-detection-limit-dl
[absolute]: {{ site.baseurl }}/observation/insert_digitsoil/#negative-values-absolute-and-uncertain
[uncertain_import]: {{ site.baseurl }}/observation/insert_digitsoil/#negative-values-absolute-and-uncertain
[instrument_bias]: {{ site.baseurl }}/project_digit_soil/instrument_bias/
[harmonise]: {{ site.baseurl }}/observation/harmonisation/
[harmonise_both]: {{ site.baseurl }}/observation/harmonisation/#keeping-both-values
