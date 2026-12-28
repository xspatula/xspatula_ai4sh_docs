---
title: "Search Sample Observations"
layout: single
sidebar:
  nav: "project_db_crud"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "search_sample_observations lists every stored measurement of one or more samples in a sampling log, optionally filtered by indicator and provision. Read-only: printed, and saved as csv. With the equivalent plain SQL."
permalink: /project_db_crud/search_sample_observations/
author_profile: false
date: 2026-12-16 08:00:00 +0100
last_modified_at: 2026-12-28 08:00:00 +0100
---

The process `search_sample_observations` (root `search_data`, stratum 1) lists every measurement stored for one or more samples in one sampling log: observation log, indicator, provision, unit, value and the `below_dl` and `uncertain` flags. Use it to check what the database holds for a sample, before or after an import. Example: did the soil cylinder values for `57@20-50` and `58@20-50` arrive?

For the values of whole datasets, campaigns or logs (not single samples), with standard deviations and the provenance of calculated logs, use [Search observation values][search_observation_values].

## Search vs select

| | `select_data` processes | `search_data` processes |
|---|---|---|
| Purpose | Data for plots and ML | Inspecting the database |
| Output | Parquet selection plus JSON sidecar | Printed table, optionally a csv |
| "previous" dataframe | Registered, for the next plot or ML process | Not registered |
| Writes to the database | No | No |

## Code and definition

- **Definition**: `setup/zzz/ai4sh/setup_processes/json/search/search_sample_observations_v10_sql.json`. The first block (`add_root_process`) creates the root process `search_data`, the second (`add_process`) adds `search_sample_observations`. The file is listed in `setup_processes.txt` under `### SEARCH (READ) DATABASE ###` and must be registered before first use.
- **Dispatch**: `src/ai4sh/process.py` sends `root_process == 'search_data'` to `Process_search` (`src/ai4sh/search.py`). `Process_search` subclasses `Process_select` and reuses its parameter and lookup helpers.
- **Method**: `_Search_sample_observations` in `search.py`; the SQL is `_Retrieve_sample_measurements` in `src/postgres/pg_ai4sh.py`.

## Parameters

| Parameter | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `sampling_log` | text | yes | | Name, tag or alias of the sampling log; must match exactly one |
| `sample_array` | array | yes | | Sample names or tags in that sampling log |
| `indicator_array` | array | no | empty = all | Indicator names or aliases |
| `provision_array` | array | no | empty = all | Provision names, aliases or tags |
| `output_root_fp` | text | no | `./data` | Root of the csv output, relative to the project root |
| `output_name` | text | no | `default` | Name of the csv; `default` = the sample names joined by `+`, followed by `__<indicators>` and `__<provisions>` when filters are set, see [Default csv name](#default-csv-name) |

- The sample, indicator and provision values are lower-cased before the search, as the import stores them in lower case. `sampling_log` is passed as given.
- `overwrite` (in the process block of the job file): an existing csv is kept unless `overwrite` is `true`. The table is printed either way.

## Job file

`ai4sh/project_db_crud_examples/process/search/search_sample_observations_zazari.json`:

```json
{
  "process": [
    {
      "process": "search_sample_observations",
      "overwrite": true,
      "parameters": {
        "sampling_log": "ai4sh-gr-zazari 2025",
        "sample_array": [
          "58@20-50",
          "57@20-50"
        ],
        "indicator_array": "",
        "provision_array": "",
        "output_root_fp": "./project_db_crud_examples/data",
        "output_name": "default"
      }
    }
  ]
}
```

Notebook cell in `db_search_examples.ipynb`:

```python
process_file = 'project_db_crud_examples/process/search/search_sample_observations_zazari.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:

    Run_process(structured_process_D, scheme_params_D)
```

### Filter variants

**Illustrations, not run.** Only bulk density:

```json
        "indicator_array": ["bulk density"],
        "provision_array": "",
```

Only the soil cylinder provision:

```json
        "indicator_array": "",
        "provision_array": ["soil cylinder bulk density and volumetric water content"],
```

With `"output_name": "default"` the filters are part of the csv name, so a filtered search does not overwrite the unfiltered one:

| Search | Default csv name |
|---|---|
| No filter | `58-20-50-57-20-50.csv` |
| `indicator_array: ["bulk density"]` | `58-20-50-57-20-50__bulk-density.csv` |
| `provision_array` with the provision name | `58-20-50-57-20-50__soil-cylinder-bulk-density-and-volumetric-water-content.csv` |

### Default csv name

`<samples joined by +>[__<indicators joined by +>][__<provisions joined by +>]`, built from the values as given in the job file (lower-cased), not from the names found in the database. Every run of characters other than `a-z0-9._-` becomes one `-`, and the name is cut at 120 characters. A provision given by its alias or tag gives a shorter name than the full provision name.

## Output

One row per stored measurement, with the columns:

| Column | Content |
|---|---|
| `sampling_log` | Sampling log name |
| `observation_log` | Observation log name |
| `sample_id`, `sample` | Sample id and name |
| `subsample`, `replicate` | Of the observation |
| `indicator`, `provision` | Indicator and provision names |
| `unit` | The unit the provision records the indicator in (`observation_utility.provision_indicator`), i.e. the unit the import uses; no unit translation is applied. Empty if the provision has no such entry |
| `value` | The stored value |
| `below_dl`, `uncertain` | The flags stored with the value, see [Select observations][select_observations] |
| `observed_at` | Time of the observation |

Rows are sorted by sample, provision, indicator, subsample and replicate.

**Printed:**

- A summary line: n measurements, n samples, n observation logs, and the sampling log.
- The table, without `sampling_log`, `sample_id` and `observed_at`.
- For requested samples with no measurements: `No measurements (or no such sample) in <sampling log> for: [...]`. With a filter set: `No measurements matching the filters (or no such sample) in <sampling log> for: [...]`.
- With a filter: `indicator filter: [...] -> found [...]` (and the same for provisions), also when nothing is found (`found []`). A misspelt indicator or provision thus shows up as an empty `found`, not as "no data".

**Saved:** `{output_root_fp}/observation/sample/{sampling log tag}/{output_name}.csv`, with all columns.

### Result of the example

Run 2026-12-16. File `ai4sh/project_db_crud_examples/data/observation/sample/ai4sh_gr_zazari_2025/58-20-50-57-20-50.csv`, 6 rows, all from the observation log `ai4sh-gr-zazari 2025@soil cylinder bulk density and volumetric water content` (porosity rounded here to 1 decimal):

| sample | indicator | unit | value |
|---|---|---|---|
| 57@20-50 | bulk density | g*ml^-1 | 1.18 |
| 57@20-50 | porosity | volume percent | 55.5 |
| 57@20-50 | water volumetric content | volume percent | 22.0 |
| 58@20-50 | bulk density | g*ml^-1 | 0.90 |
| 58@20-50 | porosity | volume percent | 66.0 |
| 58@20-50 | water volumetric content | volume percent | 31.0 |

So the soil cylinder values arrived (see [Insert soil cylinder data][insert_soil_cylinder]).

## SQL

With direct access to the database, the same search can be run as plain SQL. `ai4sh/project_db_crud_examples/sql/search_sample_observations.sql` is the psql version of the query. It is read-only and takes one sample:

```
psql -v sampling_log='ai4sh-gr-zazari 2025' -v sample='58@20-50' -f search_sample_observations.sql
```

Without `-v`, the defaults set by the two `\set` lines at the top of the file are used. Sampling log and sample may be given as name or tag. Unlike the process, the SQL does not lower-case the sample, so give it in lower case. The comments at the end of the file show the indicator and provision filters to add to the `WHERE` clause.

```sql
SELECT OSL.name AS sampling_log, OOL.name AS observation_log, OS.id AS sample_id, OS.name AS sample,
       OO.subsample, OO.replicate, OUI.name AS indicator, OUP.name AS provision, OUU.name AS unit,
       OOM.value, OOM.below_dl, OOM.uncertain, OO.observed_at
FROM observation.sample                         AS OS
JOIN observation.sampling_log                   AS OSL  ON OSL.id = OS.sampling_log_id
JOIN observation.observation                    AS OO   ON OO.sample_id = OS.id
JOIN observation.observation_log                AS OOL  ON OOL.id = OO.observation_log_id
JOIN observation_utility.provision              AS OUP  ON OUP.id = OOL.provision_id
JOIN observation.observation_measurement        AS OOM  ON OOM.observation_id = OO.id
JOIN observation_utility.indicator              AS OUI  ON OUI.id = OOM.indicator_id
LEFT JOIN observation_utility.provision_indicator AS OUPI
       ON OUPI.provision_id = OOL.provision_id AND OUPI.indicator_id = OOM.indicator_id
LEFT JOIN observation_utility.unit              AS OUU  ON OUU.id = OUPI.unit_id
WHERE :'sampling_log' IN (OSL.name, OSL.tag)
  AND :'sample'       IN (OS.name, OS.tag)
ORDER BY OUP.name, OUI.name, OO.subsample, OO.replicate;
```

The joins:

- sample → sampling_log;
- sample → observation → observation_log → provision;
- observation → observation_measurement → indicator;
- the unit through provision_indicator (provision + indicator), as a left join, so a measurement without a unit entry is still listed.

[select_observations]: {{ site.baseurl }}/project_digit_soil/select_observations/
[insert_soil_cylinder]: {{ site.baseurl }}/observation/insert_soil_cylinder/
[search_observation_values]: {{ site.baseurl }}/project_db_crud/search_observation_values/
