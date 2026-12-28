---
title: "Insert Beerkan Raw Infiltration Data"
layout: single
sidebar:
  nav: "observation"
  nav2: "loading_data"
excerpt: "Cell 3.2.8 of insert_ai4sh_data.ipynb inserts the raw Beerkan single-ring infiltration tests: the infiltration time of each pour, ring diameter, water volume, and initial and final soil moisture and bulk density, one row per test."
permalink: /observation/insert_beerkan_infiltration/
author_profile: false
date: 2026-12-16 08:00:00 +0100
last_modified_at: 2026-12-27 08:00:00 +0100
---

Cell **3.2.8 Load Beerkan raw infiltration data** of `./ai4sh/import_data/insert_ai4sh_data.ipynb` (see [Load all data][all_data]) loads the raw Beerkan single-ring infiltration test. A ring (in the simplest case an empty beer can) is pressed into the soil, and a fixed volume of water is poured into it again and again. The time each pour takes to infiltrate is recorded. Ring diameter, initial and final soil moisture, and initial and final bulk density are stored with the times.

The raw data are the input for the BEST calculation of soil hydraulic properties in xspatula (cells 3.2.9–3.2.10, see [Calculate BEST soil hydraulic properties][calc_best]). Where no raw data exist, ready-made BEST results can be loaded with the fallback cell 3.2.11, see [Insert BEST infiltration data][insert_best].

- Texture, the other BEST input, comes from the wetlab data (e.g. [Insert Agrolab data][insert_agrolab]).
- Bulk density and soil moisture are entered here for now. They may later come from elsewhere (e.g. [soil cylinder][insert_soil_cylinder]).

Unlike the other cells in block 3.2, the test is not stored as indicator values in `observation_measurement`, but as one row per test in its own table.

## Prerequisites

- [Load sample data] (cell 3.1) must be complete.
- The utility records from [Load utility data] (block 1), in `ai4sh/import_data/utility/observation/excel/`:

| File | Record |
|---|---|
| `provider.xlsx` | provider `beerkan`, full name "beerkan single ring infiltration" |
| `apparatus.xlsx` | apparatus `beerkan` |
| `provision.xlsx` | provision `beerkan infiltration` (alias and tag `beerkan`, method tier `field`) |

- The table `observation.infiltration_beerkan` in its new layout (see below) and the process `manage_beerkan_observation`. A database set up before 2026-12-16 must be rebuilt; the old tables `infiltration_beerkan` (old layout) and `infiltration_beerkan_time` are replaced.

## Notebook cell

In `insert_ai4sh_data.ipynb`, block **3.2**, cell **3.2.8** runs:

```python
#%%script false --no-raise-error
process_file = 'import_data/infiltration/insert_process/insert_beerkan_observation_log+infiltration.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:
    Run_process(structured_process_D, scheme_params_D)
```

## Process file

**Path**: `./ai4sh/import_data/infiltration/insert_process/insert_beerkan_observation_log+infiltration.json`

```json
{
  "process": [
    {
      "process": "insert_tabular_data",
      "overwrite": true,
      "parameters": {
        "process": "manage_observation_log",
        "tabular_data_path": "import_data/infiltration/excel/beerkan_observation_log.xlsx",
        "dst_path": "import_data/infiltration/insert_process/staging"
      }
    },
    {
      "process": "insert_tabular_data",
      "overwrite": true,
      "parameters": {
        "process": "manage_beerkan_observation",
        "tabular_data_path": "import_data/infiltration/excel/se_beerkan_infiltration_tg.xlsx",
        "dst_path": "import_data/infiltration/insert_process/staging"
      }
    },
    ...
  ]
}
```

1. `manage_observation_log` inserts the observation logs.
2. `manage_beerkan_observation` inserts one row per test. The job has one such block per country workbook: `se_`, `fi_`, `hr_`, `nl_` and `gr_beerkan_infiltration_tg.xlsx`, all with the same pattern as the Swedish one above.

## Source files

Source directory: `./ai4sh/import_data/infiltration/excel/`. The folder is in `.gitignore`, so the source files are not in the repo: place them in `excel/` before running the cell. The importer reads only the first sheet of each file.

Five sites have raw tests (2026-12-27):

| Workbook | Sampling log | Tests |
|---|---|---|
| `se_beerkan_infiltration_tg.xlsx` | se-loennstorp 2024 | 13 |
| `fi_beerkan_infiltration_tg.xlsx` | fi-jokioinen 2024 | 6 |
| `hr_beerkan_infiltration_tg.xlsx` | hr-neretva 2024 | 8 |
| `nl_beerkan_infiltration_tg.xlsx` | nl-boermarke-zeijen 2025 | 28 |
| `gr_beerkan_infiltration_tg.xlsx` | gr-zazari 2025 | 31 |

The workbooks have the same columns. The example below is se-loennstorp 2024.

**`beerkan_observation_log.xlsx`** — one row per sampling log of the AI4SH campaigns (12), so the observation logs exist before the tests of a site arrive. Columns:

| Column | Value |
|---|---|
| `sampling_log_id__sampling_log_name` | e.g. `ai4sh_se_loennstorp_2024` (the sampling log tag) |
| `provision_id__provision_name` | `beerkan` (looked up to the provision `beerkan infiltration`) |
| `contact_name`, `contact_email` | The person responsible for the observations |
| `name` | `auto`, see [Automatic naming and tags][auto_naming] |
| `abstract` | Empty |
| `preparation_id__preparation_name`, `preservation_id__preservation_name`, `storage_id__storage_name`, `transportation_id__transportation_name` | `none` |
| `field` | `true` |

**`se_beerkan_infiltration_tg.xlsx`** — 13 rows, one per test. Columns, in the order of the file:

| Column | Example (`4-a@0-20`) |
|---|---|
| `observation_log_id__observation_log_name` | `ai4sh_se_loennstorp_2024@beerkan` (the observation log tag) |
| `sample_id__sample_name` | `4-a@0-20` |
| `observed_at` | `20240815` |
| `ring_diameter_unit_id__unit_name`, `ring_diameter` | `cm`, 8 |
| `initial_soil_moisture_volume_fraction`, `final_soil_moisture_volume_fraction` | 0.16, 0.38 |
| `bulk_density_unit_id__unit_name`, `initial_bulk_density`, `final_bulk_density` | `g*cm^-3`, 1.36, 1.70 |
| `water_volume_unit_id__unit_name`, `water_volume` | `ml`, 60 |
| `water_unit_infiltration_time_seconds_array` | `31,55,79,83,89,79` |

All 13 tests use an 8 cm ring and 60 ml per pour, with 3 to 11 pours per test.

Format the `water_unit_infiltration_time_seconds_array` cells as **Text**, with whole seconds separated by commas only. A General cell can turn `106,204` into the number 106204. Dots instead of commas (`18.22.25`, `204.233`) or decimals (`3.7`) make the row fail with `invalid input syntax for type integer`; both occurred in the 2026-12 workbooks. See [Array cells in an import xlsx]({{ "/setup_process/insert/#array-cells-in-an-import-xlsx" | relative_url }}).
{: .notice--warning}

The three unit columns (`ring_diameter_unit_id__unit_name` etc.) are role-prefixed keys: their table, `unit`, is found from the suffix, so they need no `foreign_key.xlsx` row (see [How the target table is found][setup_db_fk]).

The sample is looked up within the sampling log of the observation log, as for ordinary observations (`SPECIAL_SEARCH_TABLES_D` in `src/ai4sh/import_data/import_data.py`). This matters because sample names like `4-a@0-20` are not unique across sites.

## Process manage_beerkan_observation

Root `manage_table_data`, stratum 2. Definition: `setup/zzz/ai4sh/setup_processes/json/observation/beerkan_infiltration_v10_sql.json`, listed in `setup_processes.txt` after `observation_v10_sql.json`.

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `observation_log_id__observation_log_name` | text | yes | | Observation log (name or tag) |
| `sample_id__sample_name` | text | yes | | Sample, looked up within the sampling log of the observation log |
| `subsample` | text | no | `a` | `a` … `h`, if the same sample is observed more than once in the log |
| `replicate` | integer | no | `0` | `0` … `9`, replicate of the same sample/subsample |
| `initial_soil_moisture_volume_fraction` | float | yes | | Soil moisture before the test (volume fraction) |
| `final_soil_moisture_volume_fraction` | float | yes | | Soil moisture after the test (volume fraction) |
| `bulk_density_unit_id__unit_name` | text | no | `g*cm^-3` | Unit of the bulk densities |
| `initial_bulk_density` | float | yes | | Bulk density before the test |
| `final_bulk_density` | float | yes | | Bulk density after the test |
| `ring_diameter_unit_id__unit_name` | text | no | `cm` | Unit of the ring diameter |
| `ring_diameter` | float | yes | | Inner diameter of the ring |
| `water_volume_unit_id__unit_name` | text | no | `ml` | Unit of the water volume |
| `water_volume` | float | yes | | Water volume of each pour |
| `water_unit_infiltration_time_seconds_array` | integer array | yes | | Infiltration time of each pour in seconds, in Excel as comma-separated values, e.g. `31,55,79,83,89,79` |
| `observed_at` | timestamp | no | now | Time of the test |
| `abstract` | text | no | | Free text |

The times are per pour, not cumulative: in the example the third pour took 79 s, and the first three together 165 s.

## Table observation.infiltration_beerkan

Definition: `setup/zzz/ai4sh/setup_db/json/observation/infiltration_beerkan_v10_sql.json`. One row per test:

| Column | Type |
|---|---|
| `id` | BIGSERIAL, primary key |
| `observation_log_id` | INTEGER → `observation.observation_log` |
| `sample_id` | INTEGER → `observation.sample` |
| `subsample`, `replicate` | TEXT, INTEGER |
| `initial_soil_moisture_volume_fraction`, `final_soil_moisture_volume_fraction` | FLOAT |
| `bulk_density_unit_id` | INTEGER → `observation_utility.unit` |
| `initial_bulk_density`, `final_bulk_density` | FLOAT |
| `ring_diameter_unit_id`, `ring_diameter` | INTEGER → `observation_utility.unit`, FLOAT |
| `water_volume_unit_id`, `water_volume` | INTEGER → `observation_utility.unit`, FLOAT |
| `water_unit_infiltration_time_seconds_array` | INTEGER[] |
| `observed_at` | TIMESTAMPTZ, default now |
| `abstract` | TEXT |

`UNIQUE (observation_log_id, sample_id, subsample, replicate)`: one test per sample, subsample and replicate in a log. The table is audited on `UPDATE` and `DELETE`.

## Two-step route

The two-step route (translate, then manage) works as described for Agrolab on [Translate Agrolab data][translate_agrolab], with the folder `import_data/infiltration/` and the two Excel files above.

[observation]: {{ site.baseurl }}/observation/
[insert_best]: {{ site.baseurl }}/observation/insert_best_infiltration/
[calc_best]: {{ site.baseurl }}/observation/calculate_best_infiltration/
[insert_agrolab]: {{ site.baseurl }}/observation/insert_agrolab/
[insert_soil_cylinder]: {{ site.baseurl }}/observation/insert_soil_cylinder/
[translate_agrolab]: {{ site.baseurl }}/observation/translate_agrolab/
[auto_naming]: {{ site.baseurl }}/setup_process/auto_naming/
[Load sample data]: {{ site.baseurl }}/sample/
[Load utility data]: {{ site.baseurl }}/utility/
[all_data]: {{ site.baseurl }}/all_data/
[setup_db_fk]: {{ site.baseurl }}/setup_db/utility/#how-the-target-table-is-found
