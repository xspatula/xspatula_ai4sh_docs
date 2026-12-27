---
title: "Summarise Available Indicators"
layout: single
sidebar:
  nav: "project_db_crud"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "summarise_indicators answers 'what is in the database?' for a dataset, campaign, sampling log or observation log: the hierarchy down to the indicators, with provisions, observation and sample counts, depth limits and optionally the samples missing data. Read-only: printed, and saved as json and xlsx."
permalink: /project_db_crud/summarise_indicators/
author_profile: false
date: 2026-12-27 08:00:00 +0100
last_modified_at: 2026-12-27 08:00:00 +0100
---

The process `summarise_indicators` (root `search_data`, stratum 1) answers the question "what is in the database?" at 4 levels: dataset, campaign, sampling log and observation log. It shows the hierarchy

```
dataset → campaign → sampling_log → observation_log → indicator
```

with the provisions of each level and the number of observations and samples. It writes nothing to the database.

## Code and definition

- **Definition**: `setup/zzz/ai4sh/setup_processes/json/search/summarise_indicators_v10_sql.json` (`add_process` under the root `search_data`, which is created by `search_sample_observations_v10_sql.json`). Listed in `setup_processes.txt` after `search_sample_observations`.
- **Code**: `src/ai4sh/summarise_indicators.py` (`Summarise_indicators_mixin`), mixed into `Process_search` in `src/ai4sh/search.py`.
- **SQL**: `src/postgres/pg_ai4sh.py`: `SUMMARY_KINDS`, `_Summary_kinds`, `_Retrieve_summary_logs`, `_Retrieve_summary_counts`, `_Retrieve_summary_presence`.
- **Jobs**: `ai4sh/project_db_crud_examples/process/summarise/summarise_indicators_{dataset,campaign,sampling_log,observation_log}.json`.

## Parameters

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `dataset` | text | "" | Name, tag or alias of the dataset |
| `campaign` | text | "" | Name, tag or alias of the campaign |
| `sampling_log` | text | "" | Name or tag of the sampling log, e.g. `ai4sh-se-loennstorp 2024` |
| `observation_log` | text | "" | Name or tag of the observation log, e.g. `ai4sh-se-loennstorp 2024@ai4sh agrolab#ds2` |
| `depth` | integer | `1` | Levels shown below the top: campaign → sampling_log → observation_log → indicator. `0` = the top only, `-1` = all |
| `report_by` | text | `both` | `provision`, `indicator` or `both` |
| `list_samples` | boolean | `false` | List the samples with and without data for each observation log shown, see [Samples](#samples-list_samples) |
| `output_format` | text | `both` | `json` (nested), `xlsx` (flat sheets) or `both` |
| `output_root_fp` | text | `./data` | Root of the output, relative to the project root |
| `output_name` | text | `default` | File name without extension; `default` = `summary_d{depth}_{report_by}[_samples]` |

- **Which level.** Give the lowest level you want as the top of the summary. Its parents are looked up. A higher level given as well is checked against the hierarchy: a campaign that does not hold the sampling log given is an error.
- **Output path.** `{output_root_fp}/summary/{top tag}/{output_name}.json|.xlsx`. An existing file is kept unless `overwrite` is `true` in the process block. The tree is printed either way.
- An unknown name, a `depth` that is not an integer, or a wrong `report_by` / `output_format` stops the process with an error.

## What is counted

### Data kinds

The counts cover every kind of observation stored for an observation log (`SUMMARY_KINDS`). A table that does not exist in the database is skipped.

| Kind | Table | Reported as |
|---|---|---|
| measurement | `observation_measurement` | the indicator, with the unit of the provision |
| array | `observation_measurement_array` | the real indicator, e.g. `diffuse reflectance` (spectra), `optical emission` (LIBS) |
| classification | `observation_classification` | the indicator, unit `class` |
| eDNA | `edna_asv_abundance` | the pseudo-indicator `edna` (unit `asv`), not split per pipeline |
| Beerkan | `infiltration_beerkan` | the pseudo-indicator `beerkan infiltration`; one observation = one test |
| macrofauna | `macrofauna` | the pseudo-indicator `macrofauna` |
| spectra scan | `spectra_scan` | `spectra`, only if the table exists (not in the AI4SH database) |
| landscape | `landscape.<name>_observation` | the pseudo-indicator `<name>`, e.g. `landuse`, `landcover`, `biogeo16` (LUCAS) |

Landscape observations refer to a geolocation, not a sample. Their samples are those of the log's sampling log at the same geolocation.

### Counts per indicator

Each entry of the indicator summary is one **indicator @ provision**:

| Field | Meaning |
|---|---|
| `unit` | Unit(s) of the indicator for the provision |
| `n_observation_logs` | Observation logs with the indicator |
| `n_observations` | Distinct observations (Beerkan: tests) |
| `n_values` | Data rows (eDNA: ASV abundances) |
| `n_missing_code` | Measurement values equal to a missing-value code (-9999, -999, -888) |
| `n_samples` | Samples with at least one value that is not a missing-value code |

A missing-value code counts as `n_missing_code`, not as a sample with a value. This applies to measurements (`observation_measurement`); the other kinds have no missing-value codes.

### Where the indicator summary is

- The **top node** always carries the indicator summary of everything below it, whatever `depth`.
- **Observation logs** carry their own indicator summary when `depth` reaches the indicator level (e.g. `depth: 2` from a sampling log, `-1` from anywhere).

### Provisions

With `report_by` `provision` or `both`, every dataset, campaign and sampling log node lists its provisions:

| Field | Meaning |
|---|---|
| `alias` | The form used in `campaign.xlsx` |
| `listed` | `yes`/`no`: is the provision in the campaign's `provision_id__provision_name_array`? Empty at dataset level |
| `n_observation_logs` | Observation logs of the provision |
| `n_samples` | Samples with data |
| `depth_limit` | Only for a depth limited provision, see [Depth limits](#depth-limited-provisions) |

At campaign level the provisions listed in `campaign.xlsx` without any observation log are included with 0 logs. The print flags the two mismatches:

- `⚠️ not listed`: the provision has data, but is not in `campaign.xlsx`;
- `⚠️ listed, no data`: the provision is in `campaign.xlsx`, but no sample has data.

### Paste-ready provision string

The campaign node has the key `provision_id__provision_name_array`, named exactly like the `campaign.xlsx` column. It is comma separated without spaces, ready to paste into the xlsx, and holds the aliases of:

- the provisions **with data**;
- the **listed** provisions that have an observation log **without data**, as their data may not be imported yet (e.g. Beerkan tests).

Only a listed provision without any observation log is dropped. The key `listed_in_campaign_xlsx` holds what the xlsx says now. [Check campaign provisions][check_campaign_provision] builds its corrected string by the same rule and says what it kept and left out.

### Depth limited provisions

Some provisions are applied only to the top layer of a sampling site, e.g. Beerkan infiltration, often eDNA, enzymes, aggregate stability and microbiometer. They are listed per campaign in `depth_limited_provision_array` in `campaign.xlsx`, see [Manage campaign][manage_campaign_depth]. For such a provision:

- the expected samples are the top-layer samples, `profile_min = 0`, and samples without a profile (`n_samples_expected`);
- missing samples are counted against the expected samples, so deeper samples are not reported as missing;
- data from samples below the top layer is flagged (`n_samples_below_top`, ⚠️);
- top samples with a `profile_max` deeper than the campaign's `depth_limit` are flagged (`n_top_samples_beyond_limit`, ⚠️);
- the provision line in the print says "top layer only".

### Samples (`list_samples`)

With `list_samples: true`, every observation log shown lists:

- `samples_with_data` and `samples_missing` (of the samples in its sampling log, or of the expected samples for a depth limited provision);
- for a depth limited provision also `samples_below_top` and `top_samples_beyond_limit`;
- per indicator, `samples_missing`: the samples that have data in the log but lack that indicator. The samples with no data at all are in the log's own `samples_missing`.

## Output

- **Printed tree.** One line per node with its counts, then the provisions, the paste string (campaign), the missing samples and the indicators.
- **json.** The nested hierarchy: `campaigns` → `sampling_logs` → `observation_logs` → `indicators`, with the parameters of the run at the top.
- **xlsx.** Flat sheets. Only the levels within `depth` get a sheet.

| Sheet | Rows |
|---|---|
| `datasets`, `campaigns`, `sampling_logs`, `observation_logs` | One row per node of the level, with its parent names and counts |
| `provisions` | One row per provision of each dataset, campaign and sampling log node: `alias`, `listed`, `depth_limit`, logs, samples with data |
| `indicators` | One row per indicator @ provision of each observation log (when `depth` reaches the indicator level) |
| `samples_missing` | One row per missing sample (`list_samples`), per log or per indicator |
| `summary` | The indicator summary of the top node |

## Example: one sampling log

Print excerpt for the Lönnstorp sampling log (from the code log, 2026-12-27; illustration):

```
observation_log ai4sh-se-loennstorp 2024@ai4sh metabarcoding [ai4sh metabarcoding]: 43 samples, 21 expected (top layer), 21 with data, 0 missing
    depth limited to the top layer (profile_min 0, nominal 20 cm)
observation_log ai4sh-se-loennstorp 2024@digit soil enzymatic activity reader bob#s4 [...]: 43 samples, 21 expected (top layer), 42 with data, 0 missing
    ⚠️  21 samples with data below the top layer: 1-sand@20-50, ...
```

- Metabarcoding is limited to the top layer: the 22 deeper samples are not missing.
- BOB is limited too, but has data from 21 deeper samples. Either the limit is wrong, or the deeper data should not be there. [Check campaign provisions][check_campaign_provision] reports the same case.

## Notebook cells

`db_search_examples.ipynb`, section *Summarise available indicators*, 4 cells:

| Cell | Job file | Settings |
|---|---|---|
| Dataset | `summarise_indicators_dataset.json` | `dataset: ai4sh`, `depth: 1`: the campaigns with their provisions, and the indicator summary of the whole dataset |
| Campaign | `summarise_indicators_campaign.json` | `campaign: ai4sh-se-loennstorp`, `depth: 2`: sampling logs and observation logs |
| Sampling log | `summarise_indicators_sampling_log.json` | `sampling_log: ai4sh-se-loennstorp 2024`, `depth: 2`, `list_samples: true`: observation logs with their indicators and missing samples |
| Observation log | `summarise_indicators_observation_log.json` | one agrolab log, `report_by: indicator`, `list_samples: true` |

The dataset job:

```json
{
  "process": [
    {
      "process": "summarise_indicators",
      "overwrite": true,
      "parameters": {
        "dataset": "ai4sh",
        "campaign": "",
        "sampling_log": "",
        "observation_log": "",
        "depth": 1,
        "report_by": "both",
        "list_samples": false,
        "output_format": "both",
        "output_root_fp": "./project_db_crud_examples/data",
        "output_name": "default"
      }
    }
  ]
}
```

The run cell is the same for all 4, with its own `process_file`:

```python
#%%script false --no-raise-error
process_file = 'project_db_crud_examples/process/summarise/summarise_indicators_dataset.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:

    Run_process(structured_process_D, scheme_params_D)
```

**Tip.** The full dataset run with `depth: -1` and `list_samples: true` is large (some 600 indicator rows and 3 000 missing-sample rows for AI4SH). Use `depth: 1` at dataset level for the overview, and the sampling log or observation log level for sample lists.
{: .notice--info}

[check_campaign_provision]: {{ site.baseurl }}/project_db_crud/check_campaign_provision/
[manage_campaign_depth]: {{ site.baseurl }}/dataset_meta/manage_campaign/#depth-limited-provisions
