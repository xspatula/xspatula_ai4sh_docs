---
title: "Search Observation Values"
layout: single
sidebar:
  nav: "project_db_crud"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "search_observation_values lists every scalar value stored below a dataset, campaign, sampling log or observation log, with unit, standard deviation, flags and the provenance of calculated logs, optionally filtered by provision, indicator and sample. Read-only: printed as a summary per observation log, saved as json and xlsx. With the equivalent plain SQL."
permalink: /project_db_crud/search_observation_values/
author_profile: false
date: 2026-12-27 20:00:00 +0100
last_modified_at: 2026-12-29 19:00:00 +0100
---

The process `search_observation_values` (root `search_data`, stratum 1) lists the values the database holds below a dataset, campaign, sampling log or observation log. Use it to check what an insert stored, e.g. the calculated BEST and euptfv2 results of [Soil water capacity][swc_search].

| Process | Gives | Scope |
|---|---|---|
| [Summarise available indicators][summarise_indicators] | Counts only | Dataset, campaign, sampling log or observation log |
| [Search sample observations][search_sample_observations] | Values | One sampling log and a list of samples |
| `search_observation_values` | Values, with sd, flags and provenance | Dataset, campaign, sampling log or observation log |

## Code and definition

- **Definition**: `setup/zzz/ai4sh/setup_processes/json/search/search_observation_values_v10_sql.json` (`add_process` under the root `search_data`). Listed in `setup_processes.txt` under `### SEARCH (READ) DATABASE ###`; a database set up before 2026-12-27 must run [setup processes][setup_process] again.
- **Method**: `_Search_observation_values` in `src/ai4sh/search.py`. The levels are resolved as in `summarise_indicators` (`_Si_resolve_top`).
- **SQL**: `_Retrieve_scope_values` and `_Retrieve_log_algorithms` in `src/postgres/pg_ai4sh.py`.

## Parameters

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `dataset`, `campaign`, `sampling_log`, `observation_log` | text | "" | Give the lowest level wanted; the levels above it are looked up. A level given above must contain the one below, or the process stops with an error |
| `provision_array` | array | "" | Provisions (name, alias or tag); empty = all |
| `indicator_array` | array | "" | Indicators (name or alias); empty = all |
| `sample_array` | array | "" | Samples (name or tag); empty = all |
| `output_format` | text | `both` | `json`, `xlsx` or `both` |
| `output_root_fp` | text | `./data` | Root of the output, relative to the project root |
| `output_name` | text | `default` | File name without extension, see below |

- The filter values are lower-cased before the search. A filter prints what it found, e.g. `provision filter: [...] -> found [...]`, so a misspelt name shows up as an empty `found`.
- **Output path.** `{output_root_fp}/observation/values/{top tag}/{output_name}.json|.xlsx`. An existing file is kept unless `overwrite` is `true` in the process block.
- **Default name.** `values`, followed by `__<provisions>`, `__<indicators>` and `__<samples>` (each joined by `+`) when those filters are set. Every run of other characters than `a-z0-9._+-` becomes one `-` (so spaces become `-`), cut at 120 characters. E.g. `values__best-steady-xspatula+euptfv2-xspatula`.

## Job file

`ai4sh/project_db_crud_examples/process/search/search_dataset_provision_euptfv2-xspatula.json`: all euptfv2 results of the dataset.

```json
{
  "process": [
    {
      "process": "search_observation_values",
      "overwrite": true,
      "parameters": {
        "dataset": "ai4sh",
        "campaign": "",
        "sampling_log": "",
        "observation_log": "",
        "provision_array": [
          "euptfv2 xspatula"
        ],
        "indicator_array": "",
        "sample_array": "",
        "output_format": "both",
        "output_root_fp": "./project_db_crud_examples/data",
        "output_name": "default"
      }
    }
  ]
}
```

Notebook cell in `db_search_examples.ipynb`, section *Search provision and/or indicator observations and values*:

```python
#%%script false --no-raise-error
process_file = 'project_db_crud_examples/process/search/search_dataset_provision_euptfv2-xspatula.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:

    Run_process(structured_process_D, scheme_params_D)
```

The Soil Hydraulics project has a second job with both calculated provisions, see [Soil water capacity, cell 4][swc_search].

## Output

One row per scalar measurement (`observation_measurement`):

| Column | Content |
|---|---|
| `dataset`, `campaign`, `sampling_log`, `observation_log` | The hierarchy |
| `provision`, `indicator` | Names |
| `value`, `unit` | The stored value, in the unit the provision records the indicator in (`provision_indicator`), as in the import |
| `sample`, `subsample`, `replicate` | Of the observation |
| `standard_deviation` | Empty if none is stored, see [The `@` prefix][at_prefix] (`value±sd`) |
| `uncertain`, `below_dl` | The flags stored with the value |
| `calculated` | `<software> <version>` from `observation_log_algorithm`, e.g. `xspatula a0a6ca2ba`; empty for a measured log, see [Measured and calculated observations][db_calculated] |
| `missing_code` | `true` if the value is a missing-value code (-9999, -999, -888) |

- Rows are sorted by campaign, sampling log, observation log, sample, subsample, replicate and indicator.
- Arrays (spectra), classifications and eDNA are **not** listed.
- A missing-value code (-9999, -999, -888; `select.MISSING_VALUE_CODES`) is kept in the rows and flagged `missing_code`. In the summary, `n` counts all rows, `n_missing_code` the coded ones, and `mean`, `min` and `max` are computed without them, as in [summarise_indicators][summarise_indicators] (since 2026-12-28).

**Printed:**
- a line with the number of values, samples and observation logs;
- per observation log its name, with `(calculated: <software> <version>)` for a calculated log, then one line per indicator: unit, `n`, `n_missing_code`, `mean`, `min`, `max` (without the coded values), `n_sd` (values with a standard deviation), `n_uncertain` and `n_samples`.

**Saved:**
- xlsx: sheet **values** (all rows) and sheet **summary** (one row per observation log × indicator, the printed columns);
- json: `{query, summary, values}`.

The `standard_deviation` of saturated hydraulic conductivity from BEST and euptfv2 is the sd of log10(Ks), not in m/day, see [Import files][swc_import].
{: .notice--warning}

## Plain SQL

The core of `_Retrieve_scope_values`, simplified to one dataset and one provision:

```sql
SELECT OC.name AS campaign, OOL.name AS observation_log, OUI.name AS indicator, OOM.value, OUU.name AS unit,
       OS.name AS sample, OOM.standard_deviation, OOM.uncertain
FROM observation.dataset OD
JOIN observation.campaign OC ON OC.dataset_id = OD.id
JOIN observation.sampling_log OSL ON OSL.campaign_id = OC.id
JOIN observation.observation_log OOL ON OOL.sampling_log_id = OSL.id
JOIN observation_utility.provision OUP ON OUP.id = OOL.provision_id
JOIN observation.observation OO ON OO.observation_log_id = OOL.id
JOIN observation.sample OS ON OS.id = OO.sample_id
JOIN observation.observation_measurement OOM ON OOM.observation_id = OO.id
JOIN observation_utility.indicator OUI ON OUI.id = OOM.indicator_id
LEFT JOIN observation_utility.provision_indicator OUPI
       ON OUPI.provision_id = OOL.provision_id AND OUPI.indicator_id = OOM.indicator_id
LEFT JOIN observation_utility.unit OUU ON OUU.id = OUPI.unit_id
WHERE OD.name = 'ai4sh' AND OUP.name = 'euptfv2 xspatula'
ORDER BY OC.name, OOL.name, OS.name, OUI.name;
```

The process filters on the provision of the observation log (`observation_log.provision_id`).

## Result: the calculated soil water capacity

Run 2026-12-29 18:40, on the database rebuilt from scratch, after the SWC rerun with the gr-zazari texture from Agrolab and i-bec, with the job of [Soil water capacity, cell 4][swc_search] (`best-steady xspatula` and `euptfv2 xspatula`, dataset ai4sh). 1 373 values in 10 observation logs, all `calculated: xspatula a35c4ed01-modified` (a working tree with changes not yet committed when the results were computed):

| Sampling log | BEST: values (with sd, uncertain), samples | euptfv2: values (all with sd), samples |
|---|---|---|
| ai4sh-se-loennstorp 2024 | 175 (84, 32), 13 | 65, 13 |
| ai4sh-fi-jokioinen 2024 | 84 (42, 31), 6 | 30, 6 |
| ai4sh-hr-neretva 2024 | 81 (28, 6), 8 | 30, 6 |
| ai4sh-nl-boermarke-zeijen 2025 | 303 (133, 94), 24 | 120, 24 |
| ai4sh-gr-zazari 2025 | 345 (147, 109), 28 | 140, 28 |

- The counts equal the rows of the import files of that run, so cell 3 stored everything it was given. `n_missing_code` is 0 for every indicator.
- Against the run of 2026-12-29 11:11 (1 071 values) only gr-zazari changed: with the i-bec texture it has BEST fits and euptfv2 values for 28 samples instead of 4 (see [Harmonisation of provisions][harmonise]). hr-neretva has one more uncertain value, the final infiltration rate of 5-r (`min_pour_seconds`).

[summarise_indicators]: {{ site.baseurl }}/project_db_crud/summarise_indicators/
[search_sample_observations]: {{ site.baseurl }}/project_db_crud/search_sample_observations/
[setup_process]: {{ site.baseurl }}/setup_process/
[swc_search]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#cell-4-search-the-stored-results
[swc_import]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#import-files-import_files
[at_prefix]: {{ site.baseurl }}/observation/#observation-values-the--prefix
[db_calculated]: {{ site.baseurl }}/setup_db/observation/#measured-and-calculated-observations
[harmonise]: {{ site.baseurl }}/observation/harmonisation/
