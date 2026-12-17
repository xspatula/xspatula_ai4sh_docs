---
title: "Insert BEST Infiltration Data"
layout: single
sidebar:
  nav: "observation"
  nav2: "loading_data"
excerpt: "Fallback cell 3.2.11 of insert_ai4sh_data.ipynb inserts ready-made BEST (Beerkan Estimation of Soil Transfer parameters) results: ten soil hydraulic properties and three fallback infiltration indicators per sample."
permalink: /observation/insert_best_infiltration/
author_profile: false
date: 2026-10-17 08:00:00 +0200
last_modified_at: 2026-12-16 08:00:00 +0100
---

**Fallback**: use this cell only when the raw Beerkan data (3.2.8) are not available for calculating BEST in xspatula (3.2.9–3.2.10) and the BEST soil hydraulic properties are supplied ready-made, with unknown BEST method and settings.
{: .notice--warning}

Cell **3.2.11 Load infiltration and soil hydraulic observation data** of `./ai4sh/import_data/insert_ai4sh_data.ipynb` (see [Load all data][all_data]) loads ready-made field infiltration results. Water infiltration is measured in the field with the Beerkan ring method, and the BEST algorithm (Beerkan Estimation of Soil Transfer parameters) derives the soil hydraulic properties from the infiltration curve and the soil texture. This cell loads only the derived properties, not the raw infiltration times.

Why a fallback: the results in `AI4SH_Infiltration_tg_cleaned.xlsx` were calculated by the partner with a BEST variant and settings that are not recorded. The preferred route is the raw data ([Insert Beerkan raw infiltration data][insert_beerkan], cell 3.2.8), followed by the BEST calculation in xspatula (cells 3.2.9–3.2.10, see [Calculate BEST soil hydraulic properties][calc_best]). The calculated results have their own provision (`best-steady xspatula`) and observation log, so they never overwrite the ready-made ones and the two can be compared.

The cell follows the common pattern of block 3.2 — an observation log, then one row of indicator values per sample. See [Load observation data][observation].

**Switched off:** cell 3.2.11 is shipped switched off (`%%script false`, without `#`). Comment the line out to run it.
{: .notice--info}

## Prerequisites

- [Load sample data] (cell 3.1) must be complete.
- The provision `beerkan estimation of soil hydraulic properties` (alias `best infiltration`, tag `best-infiltration`, display name "Beerkan Estimation of Soil Transfer parameters", abstract "Procedure for transforming beerkan infiltration data to soil hydraulic properties") and its 13 provision indicators must exist from [Load utility data] (block 1). Its provider is `best` (alias `best infiltration method`); the provider name `beerkan` belongs to the raw field test of cell 3.2.8.

## Notebook cell

In `insert_ai4sh_data.ipynb`, block **3.2**, cell **3.2.11** runs:

```python
%%script false --no-raise-error
process_file = 'import_data/infiltration/insert_process/insert_infiltration_observation_log+observation.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:
    Run_process(structured_process_D, scheme_params_D)
```

## Process file

**Path**: `./ai4sh/import_data/infiltration/insert_process/insert_infiltration_observation_log+observation.json`

```json
{
  "process": [
    {
      "process": "insert_tabular_data",
      "overwrite": true,
      "parameters": {
        "process": "manage_observation_log",
        "tabular_data_path": "import_data/infiltration/excel/AI4SH_observation_log_infiltration.xlsx",
        "dst_path": "import_data/infiltration/insert_process/staging"
      }
    },
    {
      "process": "insert_tabular_data",
      "overwrite": true,
      "parameters": {
        "process": "manage_observation",
        "tabular_data_path": "import_data/infiltration/excel/AI4SH_Infiltration_tg_cleaned.xlsx",
        "dst_path": "import_data/infiltration/insert_process/staging"
      }
    }
  ]
}
```

The observation log is inserted first, as the observations reference it by name.

## Source files

Source directory: `./ai4sh/import_data/infiltration/excel/`. The folder is in `.gitignore`, so the source files are not in the repo: place them in `excel/` before running the cell.

**`AI4SH_observation_log_infiltration.xlsx`** — 12 rows, one per sampling log. Columns:

| Column | Description |
|---|---|
| `sampling_log_id__sampling_log_name` | FK lookup: the sampling log (name or tag) |
| `provision_id__provision_name` | FK lookup: the provision (name, alias or tag), here `best infiltration` |
| `contact_name`, `contact_email` | The person responsible for the observations |
| `name` | `auto` composes `<sampling log>@<provision>[#<preparation alias>]`, see [Automatic naming and tags][auto_naming] |
| `abstract` | Optional free text |
| `preparation_id__preparation_name`, `preservation_id__preservation_name`, `storage_id__storage_name`, `transportation_id__transportation_name` | FK lookups: sample handling; `none` if not applicable |
| `field` | Method tier flag, `true` |

The sampling logs are given by their tags (e.g. `ai4sh_dk_foulum_2024`); a tag resolves like a name.

**`AI4SH_Infiltration_tg_cleaned.xlsx`** — 113 rows, one per infiltration measurement, over 10 sampling logs (gr-zazari 29, nl-boermarke-zeijen 21, se-loennstorp 13, fr-estrees-mons 11, dk-foulum 10, hr-neretva 2024 8, es-arkaute 6, fi-jokioinen 6, ch-lens 5, gb-wls-plynlimon 4). Columns:

| Column | Description |
|---|---|
| `observation_log_id__observation_log_name` | FK lookup: the observation log, given as `<sampling log tag>@<provision alias>`, e.g. `ai4sh_es_arkaute_2024@best infiltration` |
| `sample_id__sample_name` | FK lookup: the sample, e.g. `10-1@0-20` |
| `subsample` | `a` to `h`: repeated measurements at the same sample (up to `e` in the current file) |
| `@porosity` … `@infiltration suction` | Indicator values, see below |

There is no `observed_at` column, so the observation date is set to the date of loading.

## Indicators

| Excel column | Indicator | Unit |
|---|---|---|
| `@porosity` | `porosity` (alias `porspace`) | vol·vol⁻¹ |
| `@final infiltration rate` | `final infiltration rate` | m·day⁻¹ |
| `@sorptivity` | `sorptivity` | m·day⁻¹ᐟ² |
| `@saturated hydraulic conductivity` | `saturated hydraulic conductivity` | m·day⁻¹ |
| `@field capacity` | `field capacity` | vol·vol⁻¹ |
| `@plant available water` | `plant available water` | vol·vol⁻¹ |
| `@saturated water content` | `saturated water content` | vol·vol⁻¹ |
| `@hg water pressure head scale parameter` | `hg water pressure head scale parameter` | m |
| `@n shape parameter of retention curve` | `n shape parameter of retention curve` | unitless |
| `@m shape parameter of retention curve` | `m shape parameter of retention curve` | unitless |
| `@infiltration_depth_100s` | `infiltration depth 100s` (alias `infiltration_depth_100s`) | cm |
| `@infiltration_depth_1000s` | `infiltration depth 1000s` (alias `infiltration_depth_1000s`) | cm |
| `@infiltration suction` | `infiltration suction` | m·day⁻¹ᐟ² |

All indicators share the analysis method `beerkan estimation of soil transfer parameters`. The last three (quantities `infiltration depth` and `infiltration suction`) are fallback infiltration indicators for poor Beerkan results.

The raw-data process `manage_beerkan_observation` (cell 3.2.8) is not used here: the derived properties are ordinary indicator values loaded with `manage_observation`.

## Data notes

- Decimal commas in the results file are fixed. Five final infiltration rates had lost a thousands separator and were divided by 1000; they now read hr-neretva `5-r@0-20` 235.439, gr-zazari `46@0-20` 171.887 and `36@0-20` 66.514, nl-boermarke-zeijen `8@0-20` 22.084 and dk-foulum `191-c5@0-20` 228.455 m·day⁻¹.
- `@infiltration suction` has odd values: `a11-1@0-20` (fr-estrees-mons) is 101, and 11 values are negative.

## Two-step route

The two-step route (translate, then manage) works as described for Agrolab on [Translate Agrolab data][translate_agrolab], with the folder `import_data/infiltration/` and the two Excel files above.


[observation]: {{ site.baseurl }}/observation/
[insert_beerkan]: {{ site.baseurl }}/observation/insert_beerkan_infiltration/
[calc_best]: {{ site.baseurl }}/observation/calculate_best_infiltration/
[insert_agrolab]: {{ site.baseurl }}/observation/insert_agrolab/
[translate_agrolab]: {{ site.baseurl }}/observation/translate_agrolab/
[setup_process_insert]: {{ site.baseurl }}/setup_process/insert/
[auto_naming]: {{ site.baseurl }}/setup_process/auto_naming/
[Load sample data]: {{ site.baseurl }}/sample/
[Load utility data]: {{ site.baseurl }}/utility/
[all_data]: {{ site.baseurl }}/all_data/
