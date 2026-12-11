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
last_modified_at: 2026-12-11 08:00:00 +0100
---

Cell **3.2.7 Load soil cylinder observation data** of `./ai4sh/import_data/insert_ai4sh_data.ipynb` (see [Load all data][all_data]) loads the results of undisturbed soil samples taken in the field with a cylinder of known volume. The cylinder is dried at 105 °C and weighed: the weight loss divided by the volume gives the volumetric water content, the dry weight divided by the volume the bulk density, and the porosity is calculated from the bulk density with a mineral density of 2.65 g·cm⁻³.

The cell follows the common pattern of block 3.2 — an observation log, then one row of indicator values per sample. See [Load observation data][observation].

**Not yet run:** the soil cylinder data is not in the database yet, and the cell and the source files need fixes before it can load. See [Before the cell can run](#before-the-cell-can-run).
{: .notice--warning}

## Prerequisites

- [Load sample data] (cell 3.1) must be complete.
- The provision `soil cylinder bulk density and volumetric water content` (alias `soil cylinder`, tag `soil-cylinder`, method tier `field`), its three provision indicators and their analysis methods must exist from [Load utility data] (block 1).

## Notebook cell

In `insert_ai4sh_data.ipynb`, block **3.2**, cell **3.2.7** runs a process file of the form:

```python
process_file = 'import_data/soil_cylinder/insert_soil_cylinder_observation_log+observation.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:
    Run_process(structured_process_D, scheme_params_D)
```

## Process file

**Path**: `./ai4sh/import_data/soil_cylinder/insert_soil_cylinder_observation_log+observation.json`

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

Source directory: `./ai4sh/import_data/soil_cylinder/excel/`. The per-site files (`AI4SH_Bulkdensity_<site>.xlsx`, `.ods`, `.csv`) and `AI4SH_Bulkdensity_all_results.xlsx` are the delivered results; only the two files below are loaded.

**`AI4SH_observation_log_bulk-density+sm.xlsx`** — 12 rows, one per sampling log (twelve pilot sites, 2023–2025, including fr-estrees-mons and ch-lens). Columns:

| Column | Description |
|---|---|
| `sampling_log_id__sampling_log_name` | FK lookup: the sampling log |
| `provision_id__provision_name` | FK lookup: the provision, here `soil cylinder` |
| `contact_name`, `contact_email` | The person responsible for the observations |
| `name` | `auto` composes `<sampling log>@<provision>`, see [Automatic naming and tags][auto_naming] |
| `in-situ` | Meant as method tier flag, `true` (see below) |

There are no sample handling columns, so preparation, preservation, storage and transportation default to `none` and the observation log name has no preparation part.

**`AI4SH_Bulkdensity_all_results_tg.xlsx`** — 397 rows, one per sample, over 12 observation logs (fi-jokioinen 93, gr-zazari 70, nl-boermarke-zeijen 56, se-loennstorp 43, gr-ktima-gerovassiliou 28, gb-eng-woodoaks 27, hr-neretva 24, fr-estrees-mons 22, es-arkaute 12, dk-foulum 11, gb-wls-plynlimon 10, ch-lens 1). Columns:

| Column | Description |
|---|---|
| `observation_log_id__observation_log_name` | FK lookup: the observation log |
| `sample_id` | The sample, e.g. `1-sand@0-20` |
| `@water volumetric content`, `@bulk density`, `@porosity` | Indicator values, see below |

There is no `observed_at` column.

## Indicators

| Excel column | Indicator (alias) | Unit | Analysis method |
|---|---|---|---|
| `@water volumetric content` | `water volumetric content` (`water content`) | volume percent | `soil cylinder water volumetric content` |
| `@bulk density` | `bulk density` | g·ml⁻¹ | `soil cylinder bulk density` |
| `@porosity` | `porosity` (`porspace`) | unitless | `soil cylinder porosity` |

The indicator, unit and analysis method of each `@` column come from `provision_indicator.xlsx` (block 1); the Excel file only carries the values. Each sample becomes one row in `observation.observation` and up to three rows in `observation.observation_measurement`.

## Before the cell can run

Checked against the code repo on 2026-12-11 (not by running the cell):

| Where | Issue | Fix |
|---|---|---|
| Notebook cell 3.2.7 | The cell points to `import_data/digit_soil/insert_process/insert_soil_cylinder_observation_log+observation.json`, which does not exist | Point it to `import_data/soil_cylinder/insert_soil_cylinder_observation_log+observation.json` (or move the file to `soil_cylinder/insert_process/`, as for the other sources) |
| Observation log file | `in-situ` is not a parameter of `manage_observation_log`, so the method tier flag is not set; the field flag is `field` | Rename the column to `field` |
| Observation file | The observation log names end in `@soil cylinder` (the provision alias), but `auto` composes them from the provision name: `<sampling log>@soil cylinder bulk density and volumetric water content` | Use the composed name, or the tag `<sampling log tag>@soil-cylinder` |
| Observation file | The sample column is `sample_id`; the other sources use `sample_id__sample_name` | Rename the column |
| `@water volumetric content` | The values are fractions (0.03–0.9, v/v), but the provision unit is `volume percent`: 0.25 would be stored as 0.25 % | Either set the unit to a volume fraction in `provision_indicator.xlsx` or multiply the values by 100 |
| `@water volumetric content` | 51 cells are `unknown` or empty | Fine: they are skipped with a warning |
| `@bulk density` | 7 values have a decimal comma (`1,22`) and are skipped as not a number | Replace the commas |

Values worth a second look: a bulk density of 0.1 g·ml⁻¹ (porosity 0.96), and two samples with the depth `20-20`.

## Two-step route

The two-step route (translate, then manage) works as described for Agrolab on [Translate Agrolab data][translate_agrolab], with the folder `import_data/soil_cylinder/` and the two Excel files above.

[observation]: {{ site.baseurl }}/observation/
[translate_agrolab]: {{ site.baseurl }}/observation/translate_agrolab/
[auto_naming]: {{ site.baseurl }}/setup_process/auto_naming/
[Load sample data]: {{ site.baseurl }}/sample/
[Load utility data]: {{ site.baseurl }}/utility/
[all_data]: {{ site.baseurl }}/all_data/
