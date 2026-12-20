---
title: "Insert Digit Soil Data"
layout: single
sidebar:
  nav: "observation"
  nav2: "loading_data"
excerpt: "Cell 3.2.6 of insert_ai4sh_data.ipynb inserts the Digit Soil enzymatic activity observation log and the activity rates of five soil enzymes per sample, translate and insert together in one cell."
permalink: /observation/insert_digitsoil/
author_profile: false
date: 2026-10-17 08:00:00 +0200
last_modified_at: 2026-12-16 08:00:00 +0100
---

Cell **3.2.6 Load Digit Soil enzymatic observation data** of `./ai4sh/import_data/insert_ai4sh_data.ipynb` (see [Load all data][all_data]) loads the soil enzymatic activity measured with the [Digit Soil](https://www.digit-soil.com) Soil Enzymatic Activity Reader (SEAR), model BOB. The reader measures the activity rate of five extracellular soil enzymes, which reflect the microbial turnover of carbon, nitrogen and phosphorus.

The cell follows the common pattern of block 3.2 — an observation log, then one row of indicator values per sample. See [Load observation data][observation].

## Prerequisites

- [Load sample data] (cell 3.1) must be complete.
- The provision `digit soil enzymatic activity reader bob` (alias `digit soil sear bob`, tag `digit-soil-bob`), its five provision indicators, the instrument serial numbers `bob-01` … `bob-11` (`provision_serial_nr.xlsx`) and the detection limits (`detection_limit_solve.xlsx`, `detection_limit.xlsx`) must exist from [Load utility data] (block 1, cell 1.3 — utility with inheritance). Without the detection limits every `<DL` value is skipped, see [Below the detection limit](#below-the-detection-limit-dl).

## Notebook cell

In `insert_ai4sh_data.ipynb`, block **3.2**, cell **3.2.6** runs:

```python
process_file = 'import_data/digit_soil/insert_process/insert_digitsoil_observation_log+observation.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:
    Run_process(structured_process_D, scheme_params_D)
```

## Process file

**Path**: `./ai4sh/import_data/digit_soil/insert_process/insert_digitsoil_observation_log+observation.json`

```json
{
  "process": [
    {
      "process": "insert_tabular_data",
      "overwrite": true,
      "parameters": {
        "process": "manage_observation_log",
        "tabular_data_path": "import_data/digit_soil/excel/AI4SH_observation_log_digitsoil.xlsx",
        "dst_path": "import_data/digit_soil/insert_process/staging"
      }
    },
    {
      "process": "insert_tabular_data",
      "overwrite": true,
      "parameters": {
        "process": "manage_observation",
        "tabular_data_path": "import_data/digit_soil/excel/AI4SH_SEAR_tg_bob-id.xlsx",
        "dst_path": "import_data/digit_soil/insert_process/staging"
      }
    }
  ]
}
```

The observation log is inserted first, as the observations reference it by name. The observations-only process file `insert_digitsoil_observation.json` (same folder) reads the same `AI4SH_SEAR_tg_bob-id.xlsx`.

## Source files

Source directory: `./ai4sh/import_data/digit_soil/excel/`

**`AI4SH_observation_log_digitsoil.xlsx`** — 13 rows, one per sampling log analysed (all pilot sites and sampling years). Columns:

| Column | Description |
|---|---|
| `sampling_log_id__sampling_log_name` | FK lookup: the sampling log (name or tag) |
| `provision_id__provision_name` | FK lookup: the provision (name, alias or tag), here `digit soil sear bob` |
| `contact_name`, `contact_email` | The person responsible for the observations |
| `name` | `auto` composes `<sampling log>@<provision>[#<preparation alias>]`, see [Automatic naming and tags][auto_naming] |
| `abstract` | Optional free text |
| `preparation_id__preparation_name`, `preservation_id__preservation_name`, `storage_id__storage_name`, `transportation_id__transportation_name` | FK lookups: sample handling; `none` if not applicable |
| `laboratory` | Method tier flag, `true` |

The samples are sieved to < 4 mm (preparation `sieving<4mm`, alias `s4`), and preserved, stored and transported cold (`cold`). The preparation alias is appended to the observation log name, e.g. `ai4sh-se-loennstorp 2024@digit soil enzymatic activity reader bob#s4` (tag `ai4sh_se_loennstorp_2024@digit-soil-bob.s4`).

**`AI4SH_SEAR_tg_bob-id.xlsx`** — 300 rows, one per sample, spread over 10 observation logs (nine pilot sites from 2023–2024 plus gr-zazari, nl-boermarke-zeijen and the two gb sites from 2025). Columns:

| Column | Description |
|---|---|
| `observation_log_id__observation_log_name` | FK lookup: the observation log, e.g. `ai4sh-se-loennstorp 2024@digit soil enzymatic activity reader bob#s4` |
| `provision_serial_nr_id__provision_serial_nr_name` | FK lookup: the instrument that made the reading, `bob-01` … `bob-11` (registered in `provision_serial_nr.xlsx`), stored in `observation.observation_provision_serial_nr` |
| `sample_id__sample_name` | FK lookup: the sample, e.g. `4-a@0-20` (looked up within the sampling log of the observation log) |
| `observed_at` | Date of the analysis (`YYYYMMDD`) |
| `@leu activity rate` … `@xyl activity rate` | Indicator values, see below. Values below the reader's detection limit are recorded as `<DL` |
| `absolute` | `TRUE` on every row: negative values are stored as absolute values and flagged uncertain, see [Negative values](#negative-values-absolute-and-uncertain) |

## Indicators

| Excel column | Indicator | Unit | Analysis method |
|---|---|---|---|
| `@leu activity rate` | `leu activity rate` | pmol·min⁻¹ | `digitsoil soil enzymatic activity reader` |
| `@gla activity rate` | `gla activity rate` | pmol·min⁻¹ | same |
| `@gls activity rate` | `gls activity rate` | pmol·min⁻¹ | same |
| `@pho activity rate` | `pho activity rate` | pmol·min⁻¹ | same |
| `@xyl activity rate` | `xyl activity rate` | pmol·min⁻¹ | same |

The indicator, unit and analysis method of each `@` column come from `provision_indicator.xlsx` (block 1); the Excel file only carries the values. Each sample becomes one row in `observation.observation` and five rows in `observation.observation_measurement`.

## Below the detection limit (DL)

The Digit Soil reader records a value below its detection limit as `<DL`, without a number. The source file is left as it is. Instead, the detection limit and how to replace `<DL` are registered in the database, per provision (optionally per instrument), indicator and unit.

### Two utility tables

Schema `observation_utility`, created by `setup_db` (`setup/zzz/ai4sh/setup_db/json/observation_utility/detection_limit_v10_sql.json`):

| Table | Columns | Purpose |
|---|---|---|
| `detection_limit_solve` | `name`, `alias`, `function` | Catalogue of replacement functions |
| `detection_limit` | `provision_id`, `provision_serial_nr_id` (default 0), `indicator_id`, `unit_id`, `detection_limit`, `detection_limit_solve_id` | The limit per provision (optionally per serial nr), indicator and unit, and the function to apply. UNIQUE (provision, serial nr, indicator, unit) |

The manage processes are `manage_detection_limit_solve` and `manage_detection_limit` (`setup/zzz/ai4sh/setup_processes/json/observation_utility/detection_limit_v10_sql.json`). In `manage_detection_limit` the solve function defaults to `half` and the serial nr to `0`, the generic limit for all instruments of the provision.

### Excel files

Both are loaded in the utility block with inheritance (cell 1.3 of `insert_ai4sh_data.ipynb`), listed in `insert_observation_utility_inherit.txt` and `translate_observation_utility_inherit.txt` after `provision_serial_nr.json`, the solve catalogue first as the limits reference it. Process files: `process/detection_limit*.json` and `insert_process/detection_limit*.json`.

`ai4sh/import_data/utility/observation/excel/detection_limit_solve.xlsx`:

| `name` | `alias` | `function` |
|---|---|---|
| `dl` | `dl` | `dl` |
| `half` | `dl/2` | `dl/2` |
| `third` | `dl/3` | `dl/3` |
| `quarter` | `dl/4` | `dl/4` |

`ai4sh/import_data/utility/observation/excel/detection_limit.xlsx`, columns `provision_id__provision_name`, `provision_serial_nr_id__provision_serial_nr_name` (empty = generic), `indicator_id__indicator_name`, `unit_id__unit_name`, `detection_limit` and `detection_limit_solve_id__detection_limit_solve_name`. Current content, all for provision `digit soil enzymatic activity reader bob`, unit `pmol*min^-1`, solve `half`, generic (no serial nr):

| Indicator | Detection limit | Stored for `<DL` |
|---|---|---|
| `leu activity rate` | 0.7 | 0.35 |
| `gla activity rate` | 1.9 | 0.95 |
| `gls activity rate` | 2.3 | 1.15 |
| `pho activity rate` | 7 | 3.5 |
| `xyl activity rate` | 1.2 | 0.6 |

### How a `<DL` value is resolved

- `<DL` is matched with case and spaces ignored (`<dl`, `< DL`).
- The limit is looked up by the observation's provision, the indicator, and the unit the provision records the indicator in (`provision_indicator.unit_id`). The unit in `detection_limit.xlsx` must therefore match `provision_indicator.xlsx`.
- A limit registered for the observation's instrument (`observation.observation_provision_serial_nr`) wins over the generic one (serial nr 0). For this to work the loader writes the measurements last, after the serial nr row of the same observation.
- The solve function is parsed, never evaluated. Only `dl`, `dl/<number>` and `dl*<number>` are accepted; an empty function means `dl/2`. Anything else, or `dl/0`, gives a warning and the value is skipped.
- No registered limit: one warning per provision, serial nr and indicator, the value is skipped (not stored) and the import continues. Add the limit to `detection_limit.xlsx` and re-run.
- The stored value is flagged `below_dl = true` in `observation.observation_measurement` (column default false). A value given with its own limit, e.g. `<0.10`, is still stored as half that number and gets the same flag.

Code (in `xspatula_ai4sh`): `src/postgres/pg_ai4sh.py`, `_Retrieve_quantity_indicator_id_from_provision`, `_Retrieve_detection_limit`, `_Solve_detection_limit` and the module function `Apply_dl_function`.

## Negative values: absolute and uncertain

Some Digit Soil recordings are negative (e.g. leu activity at nl-boermarke-zeijen). An enzyme activity rate cannot be negative, so these are questionable recordings. Other indicators can be genuinely negative (temperature in °C), so the correction is opt-in.

- `manage_observation` has a boolean parameter `absolute`, default false (`setup/zzz/ai4sh/setup_processes/json/observation/observation_v10_sql.json`; it has no schema table, it is read in code).
- When true, a negative single (`@`) value is stored as its absolute value and flagged `uncertain = true` in `observation.observation_measurement` (column default false). Zero and positive values are unchanged; arrays (spectra) are not touched.
- On the `insert_tabular_data` route each row only gets what is in the Excel file, so `absolute` is a column: `AI4SH_SEAR_tg_bob-id.xlsx` has `absolute` = `TRUE` on every row.
- `manage_observation_reference` does not apply it; neither `<DL` nor `absolute` is handled there.

Code: `_Apply_absolute` in `src/ai4sh/import_data/import_data.py`.

A value can also be flagged uncertain in the source file itself: a value that starts with `?` (e.g. `?4.61`, `?<DL`) is stored without the `?` and with `uncertain = true`, for any `manage_observation` import (since 2026-12-16; `_Retrieve_quantity_indicator_id_from_provision` in `src/postgres/pg_ai4sh.py`).

### Result

The rebuilt database holds 1498 Digit Soil measurements:

| Flag | Measurements |
|---|---|
| `below_dl` | 596 |
| `uncertain` | 15 |
| neither | 887 |

List the flagged values per observation log:

```sql
SELECT ool.name AS observation_log,
       i.name AS indicator,
       sum(oom.below_dl::int) AS below_dl,
       sum(oom.uncertain::int) AS uncertain,
       count(*) AS n
FROM observation.observation_measurement oom
JOIN observation.observation oo ON oo.id = oom.observation_id
JOIN observation.observation_log ool ON ool.id = oo.observation_log_id
JOIN observation_utility.indicator i ON i.id = oom.indicator_id
WHERE ool.name LIKE '%digit soil%'
GROUP BY 1, 2
ORDER BY 1, 2;
```

## Two-step route

The two-step route (translate, then manage) works as described for Agrolab on [Translate Agrolab data][translate_agrolab], with the folder `import_data/digit_soil/` and the two Excel files above. On this route too, `absolute` must be set per observation (the `absolute` column is carried into each generated manage process).


## Next

Instrument comparison by serial nr → [Project Digit Soil: instrument bias][project_digit_soil].


[observation]: {{ site.baseurl }}/observation/
[project_digit_soil]: {{ site.baseurl }}/project_digit_soil/instrument_bias/
[insert_agrolab]: {{ site.baseurl }}/observation/insert_agrolab/
[translate_agrolab]: {{ site.baseurl }}/observation/translate_agrolab/
[setup_process_insert]: {{ site.baseurl }}/setup_process/insert/
[auto_naming]: {{ site.baseurl }}/setup_process/auto_naming/
[Load sample data]: {{ site.baseurl }}/sample/
[Load utility data]: {{ site.baseurl }}/utility/
[all_data]: {{ site.baseurl }}/all_data/
