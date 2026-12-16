---
title: "Insert Soil Cylinder Data"
layout: single
sidebar:
  nav: "observation"
  nav2: "loading_data"
excerpt: "Cell 3.2.7 of insert_ai4sh_data.ipynb inserts the soil cylinder observation logs and the volumetric water content, bulk density and porosity per sample."
permalink: /observation/insert_soil_cylinder/
author_profile: false
date: 2026-12-11 08:00:00 +0100
last_modified_at: 2026-12-16 08:00:00 +0100
---

Cell **3.2.7 Load soil cylinder observation data** of `./ai4sh/import_data/insert_ai4sh_data.ipynb` (see [Load all data][all_data]) loads the results of undisturbed soil samples taken in the field with a cylinder of known volume. The cylinder is dried at 105 °C and weighed: the weight loss divided by the volume gives the volumetric water content, the dry weight divided by the volume the bulk density, and the porosity is calculated from the bulk density with a mineral density of 2.65 g·cm⁻³.

The cell follows the common pattern of block 3.2 — an observation log, then one row of indicator values per sample. See [Load observation data][observation].

## Prerequisites

- [Load sample data] (cell 3.1) must be complete.
- The provision `soil cylinder bulk density and volumetric water content` (alias `soil cylinder`, tag `soil-cylinder`, method tier `field`), its three provision indicators and their analysis methods must exist from [Load utility data] (block 1).
- The porosity indicator was added on 2026-12-16: the analysis method `soil cylinder porosity` (`analysis_method.xlsx`) and the provision indicator `soil cylinder` / `porosity` / `volume percent` (`provision_indicator.xlsx`). In a database loaded before that date, run the observation utility cells of block 1 again before cell 3.2.7; otherwise the `@porosity` column has no provision indicator.

## Notebook cell

In `insert_ai4sh_data.ipynb`, block **3.2**, cell **3.2.7** runs a process file of the form:

```python
process_file = 'import_data/soil_cylinder/insert_process/insert_soil_cylinder_observation_log+observation.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:
    Run_process(structured_process_D, scheme_params_D)
```

## Process file

**Path**: `./ai4sh/import_data/soil_cylinder/insert_process/insert_soil_cylinder_observation_log+observation.json`

```json
{
  "process": [
    {
      "process": "insert_tabular_data",
      "overwrite": true,
      "parameters": {
        "process": "manage_observation_log",
        "tabular_data_path": "import_data/soil_cylinder/excel/AI4SH_observation_log_bulk-density+sm.xlsx",
        "dst_path": "import_data/soil_cylinder/insert_process/staging"
      }
    },
    {
      "process": "insert_tabular_data",
      "overwrite": true,
      "parameters": {
        "process": "manage_observation",
        "tabular_data_path": "import_data/soil_cylinder/excel/AI4SH_Bulkdensity_all_results_tg.xlsx",
        "dst_path": "import_data/soil_cylinder/insert_process/staging"
      }
    }
  ]
}
```

## Source files

Source directory: `./ai4sh/import_data/soil_cylinder/excel/`. The folder is in `.gitignore` (as for the other import folders), so the source files are not in the repo: place them in `excel/` before running the cell. The staging folder `insert_process/staging/` is also ignored. The per-site files (`AI4SH_Bulkdensity_<site>.xlsx`, `.ods`, `.csv`) and `AI4SH_Bulkdensity_all_results.xlsx` are the delivered results; only the two files below are loaded.

**`AI4SH_observation_log_bulk-density+sm.xlsx`** — 12 rows, one per sampling log (twelve pilot sites, 2023–2025, including fr-estrees-mons and ch-lens). Columns:

| Column | Description |
|---|---|
| `sampling_log_id__sampling_log_name` | FK lookup: the sampling log |
| `provision_id__provision_name` | FK lookup: the provision, here `soil cylinder` |
| `contact_name`, `contact_email` | The person responsible for the observations |
| `name` | `auto` composes `<sampling log>@<provision>`, see [Automatic naming and tags][auto_naming] |
| `field` | Method tier flag, `true` |

There are no sample handling columns, so preparation, preservation, storage and transportation default to `none` and the observation log name has no preparation part.

**`AI4SH_Bulkdensity_all_results_tg.xlsx`** — 397 rows, one per sample, over 12 observation logs (fi-jokioinen 94, gr-zazari 70, nl-boermarke-zeijen 56, se-loennstorp 42, gr-ktima-gerovassiliou 28, gb-eng-woodoaks 27, hr-neretva 24, fr-estrees-mons 22, es-arkaute 12, dk-foulum 11, gb-wls-plynlimon 10, ch-lens 1). Columns:

| Column | Description |
|---|---|
| `observation_log_id__observation_log_name` | FK lookup: the observation log, `<sampling log>@soil cylinder bulk density and volumetric water content` |
| `sample_id__sample_name` | FK lookup: the sample, e.g. `1-sand@0-20` |
| `@water volumetric content`, `@bulk density`, `@porosity` | Indicator values, see below |

There is no `observed_at` column.

## Indicators

| Excel column | Indicator (alias) | Unit | Analysis method |
|---|---|---|---|
| `@water volumetric content` | `water volumetric content` (`water content`) | volume percent | `soil cylinder water volumetric content` |
| `@bulk density` | `bulk density` | g·ml⁻¹ | `soil cylinder bulk density` |
| `@porosity` | `porosity` (`porspace`) | volume percent | `soil cylinder porosity` |

The indicator, unit and analysis method of each `@` column come from `provision_indicator.xlsx` (block 1); the Excel file only carries the values. Each sample becomes one row in `observation.observation` and up to three rows in `observation.observation_measurement`.

## Data notes

The data was imported on 2026-12-16. Stored in the database: **396 observations and 1147 values**, i.e. the 397 rows of the observation file minus the ch-lens row, with 3 values per observation minus 41 empty water contents.

| Sampling log | Observations |
|---|---|
| ch-lens 2025 | 0 (skipped, see below) |
| dk-foulum 2024 | 11 |
| es-arkaute 2024 | 12 |
| fi-jokioinen 2024 | 94 |
| fr-estrees-mons 2025 | 22 |
| gb-eng-woodoaks 2025 | 27 |
| gb-wls-plynlimon 2025 | 10 |
| gr-ktima-gerovassiliou 2023 | 28 |
| gr-zazari 2025 | 70 |
| hr-neretva 2024 | 24 |
| nl-boermarke-zeijen 2025 | 56 |
| se-loennstorp 2024 | 42 |

- **Missing water content.** No water content was delivered for es-arkaute (all 12 samples), gr-ktima-gerovassiliou (all 28) and one dk-foulum sample. Bulk density and porosity are stored for these samples.
- **Sample depth.** The cylinders were taken at other depths than the soil samples (e.g. 8–12 cm at dk-foulum). They are linked to the soil sample of the same point, mostly at 0–20 cm.
- **ch-lens.** `lens@0-20` has no sample in the database (the ch-lens samples are `lens@0-5`, `lens@5-10`, `lens@10-20` and deeper), so the row is skipped.
- **Under inquiry.** Two dk-foulum samples have a volumetric water content above their porosity: `307-c5@0-20` (water 72.2 %, porosity 54.0 %) and `256-c5@0-20` (water 56.3 %, porosity 41.9 %). The data provider has been asked; the values are stored as delivered.
- **Organic soils.** Nine of the ten gb-wls-plynlimon samples (all `@0-20`) have bulk densities of 0.10–0.47 g·ml⁻¹, and six of the 28 nl-boermarke-zeijen samples at 20–50 cm have 0.23–0.67 g·ml⁻¹. These fit organic or peaty soils. The porosity of these samples, calculated with a mineral density of 2.65 g·cm⁻³, is 75–96 %, which overestimates the porosity of organic soil. The values are kept as stored.

## Checking the stored values

To check what is stored for a sample, use [search_sample_observations][search_sample_observations] (Project DB CRUD). Its example, `57@20-50` and `58@20-50` at gr-zazari, lists the soil cylinder values of two samples.

## Two-step route

The two-step route (translate, then manage) works as described for Agrolab on [Translate Agrolab data][translate_agrolab], with the folder `import_data/soil_cylinder/` and the two Excel files above.

[observation]: {{ site.baseurl }}/observation/
[translate_agrolab]: {{ site.baseurl }}/observation/translate_agrolab/
[auto_naming]: {{ site.baseurl }}/setup_process/auto_naming/
[Load sample data]: {{ site.baseurl }}/sample/
[Load utility data]: {{ site.baseurl }}/utility/
[all_data]: {{ site.baseurl }}/all_data/
[search_sample_observations]: {{ site.baseurl }}/project_db_crud/search_sample_observations/
