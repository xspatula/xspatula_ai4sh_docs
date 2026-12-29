---
title: "Root Processes"
layout: single
sidebar:
  nav: "setup_processes"
excerpt: "Root processes are named families that group related processes together. The AI4SH database registers two root processes: manage_table_data for all data management operations, and translate_data for data format translation — with one deliberate, named exception that does write to the database."
permalink: /setup_process/root_process/
author_profile: false
date: 2026-03-31 08:00:00 +0200
last_modified_at: 2026-12-18 08:00:00 +0100
---

Root processes are named families that group related processes. Every process in the `process` schema must belong to a root process. Root processes themselves are stored in `process.root_process` and registered before any other processes in the setup_processes workflow.

## Process file

**File**: `./setup/zzz/ai4sh/setup_processes/json/root_process/root_processes_v10_sql.json`

## Registered root processes

The process file registers two root processes:

### manage_table_data

```json
{
  "process": "add_root_process",
  "parameters": {
    "root_process": "manage_table_data",
    "title": "Manage table data",
    "label": "Root for processes for inserting, updating and deleting table data"
  }
}
```

All data management operations — inserting, updating, and deleting records in any schema — belong to this root. Every process registered in the subsequent community, utility, observation_utility, organism_utility, observation, and landscape process files will reference `manage_table_data` as its root.

### translate_data

```json
{
  "process": "add_root_process",
  "parameters": {
    "root_process": "translate_data",
    "title": "Translate data",
    "label": "Process for translating data between different formats — note that translate data does not affect the database, it prepares data in different formats to be handled by other processes."
  }
}
```

**Side note:**  [`insert_tabular_data`][setup_process_insert] is registered under this same `translate_data` root, purely for dispatch convenience — `Run_process` routes anything under `translate_data` to the same handler class (`Process_import_JSON`), and that class's own internal dispatch is keyed off the process **name's prefix** (`translate_`, `insert_`, `manage_`), not the root it's registered under. So despite the root's label above, `insert_tabular_data` does write to the database — it reads a spreadsheet and applies it immediately, INSERT-only. `translate_tabular_data` itself is unaffected by this and still never touches the database.
{: .notice}

Translation processes convert data between formats (e.g. from a tabular spreadsheet to the JSON process file format expected by the framework). As a rule, translation processes do not write to the database directly — they prepare data for subsequent processes that do — with the one `insert_tabular_data` exception noted above.

## Root processes registered with their processes

Further roots are registered at the top of the process files that use them, rather than in `root_processes_v10_sql.json`:

| Root process | Registered in | Processes |
|---|---|---|
| `select_data` | each `select/*.json` file | `compile_dataset_from_db`, `select_indicator`, `select_spectra_only`, `select_indicator_only`, `select_covariate_only`, `compile_dataset`, `select_observations`, `select_edna_asv` (eDNA ASV abundances in long format — see [Enzymes vs eDNA: select data][edna_select]), `identify_covariates` (covariates and joint sample sets for a target — see [Identify covariates][identify_cov]), `select_correlated` (features from `correlate_features` outputs, no database — see [Select eDNA features][select_corr]), `compile_model_data` (the modelling Parquet of one target from an `identify_covariates` sample set and `select_correlated` selections, no database — see [Modelling the enzymes][enzyme_model]), `select_beerkan_tests` (`select/select_beerkan_tests_v10_sql.json`: the raw Beerkan test inputs, one row per test — see [Soil water capacity correlations][swc_corr]) |
| `calculate_data` | `calculate/calculate_best_infiltration_v10_sql.json` (root and process), `calculate/soil_water_capacity_v10_sql.json` | `calculate_best_infiltration` (stratum 1): reads from the database, writes import-format Excel files plus a JSON sidecar, nothing to the database; the results are inserted with `insert_tabular_data` — see [Calculate BEST][calc_best]. `soil_water_capacity` (stratum 1): BEST with Monte Carlo uncertainty compared to euptfv2; analysis files only, no import files — see [Soil water capacity][swc] |
| `search_data` | `search/search_sample_observations_v10_sql.json` (root and process), `search/summarise_indicators_v10_sql.json`, `search/search_observation_values_v10_sql.json` | `search_sample_observations` (stratum 1; read-only, printed and saved as csv) — see [Search sample observations][search_sample_observations]; `summarise_indicators` (stratum 1; read-only, the provisions and indicators below a dataset, campaign, sampling log or observation log, json/xlsx) — see [Summarise available indicators][summarise_indicators]; `search_observation_values` (stratum 1; read-only, the values with sd, flags and provenance below a dataset, campaign, sampling log or observation log, json/xlsx) — see [Search observation values][search_observation_values] |
| `housekeeping` | `housekeeping/housekeeping_v10_sql.json` | `check_campaign_provision` (stratum 3): checks the provisions listed per campaign against the data stored and the depth limits; reports by default, with `apply` corrects `observation.campaign_provision` after confirming each change — see [Check campaign provisions][check_campaign_provision] |
| `pandas` | `pandas/pandas_inspect_v10_sql.json` | `inspect_pandas_dataset` |
| `plot` | `plot/plot_v10_sql.json`, `plot/plot_group_scatter_v10_sql.json`, `plot/plot_soil_hydraulics_v10_sql.json`, `plot/plot_correlation_matrix_v10_sql.json`, `plot/correlate_features_v10_sql.json` | `plot_indicators`, `plot_spectra` and two scatter correction comparison plots; `plot_group_scatter` (observations by serial nr, log, campaign or dataset, with an `observation_log_array` filter); `plot_soil_hydraulics` (figures of the `soil_water_capacity` output) — see [Plot soil hydraulics][plot_swc]; `plot_correlation_matrix`; `correlate_features` (targets vs indicator features or eDNA taxa, with FDR and the top significant features per target) — see [Enzymes vs eDNA: correlations][edna_corr] |
| `machine_learning` | each `machine_learning/*.json` file | spectral preprocessing, outlier detection, feature selection, regression, `select_model_covariates` (covariates of a model dataset by importance, cross-validated inside the training samples, stratum 3 — see [Select model covariates][smc]) and `predict_independent` (applies saved models to new spectra, stratum 3) |
| `ml_setting` | `ml_setting/ml_setting_v10_sql.json` | `sync_indicator_parameter_sets` (stratum 4), `create_parameter_set` (stratum 4), `list_parameter_sets` (stratum 1) — see [ML settings][ml_settings] |
| `ml_model` | `ml_model/ml_model_v10_sql.json` | `register_model`, `retire_model` (both stratum 4) — see [Predict and register][ml_predict] |

See [Select, compile and inspect][setup_process_select] for one line per select process.

## Why root processes matter

The root process is part of the primary key structure for process lookup. When the framework receives a process call it uses both the `root_process_id` and the `process_id` to find the correct Python function to execute. Root processes serve as a grouping mechanism in the user interface — all processes under `manage_table_data` can be presented together as the "data management" operations for a given schema.

[setup_process_insert]: {{ site.baseurl }}/setup_process/insert/
[setup_process_select]: {{ site.baseurl }}/setup_process/#select-compile-and-inspect
[ml_settings]: {{ site.baseurl }}/machine_learning/ml_settings/
[ml_predict]: {{ site.baseurl }}/machine_learning/ml_predict/
[search_sample_observations]: {{ site.baseurl }}/project_db_crud/search_sample_observations/
[summarise_indicators]: {{ site.baseurl }}/project_db_crud/summarise_indicators/
[check_campaign_provision]: {{ site.baseurl }}/project_db_crud/check_campaign_provision/
[calc_best]: {{ site.baseurl }}/observation/calculate_best_infiltration/
[swc]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/
[plot_swc]: {{ site.baseurl }}/project_soil_hydraulics/plot_soil_hydraulics/
[edna_select]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_select/
[edna_corr]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_correlation/
[identify_cov]: {{ site.baseurl }}/project_digit_soil/identify_covariates/
[select_corr]: {{ site.baseurl }}/project_digit_soil/enzyme_select_correlated/
[enzyme_model]: {{ site.baseurl }}/project_digit_soil/enzyme_model/
[smc]: {{ site.baseurl }}/machine_learning/select_model_covariates/
[search_observation_values]: {{ site.baseurl }}/project_db_crud/search_observation_values/
[swc_corr]: {{ site.baseurl }}/project_soil_hydraulics/swc_correlations/
