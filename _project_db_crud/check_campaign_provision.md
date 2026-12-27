---
title: "Check Campaign Provisions"
layout: single
sidebar:
  nav: "project_db_crud"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Housekeeping: check_campaign_provision compares, per campaign, the provisions listed in campaign.xlsx with the provisions that hold data, checks the depth limited provisions, prints corrected strings for campaign.xlsx and, with apply, corrects observation.campaign_provision after confirming each change."
permalink: /project_db_crud/check_campaign_provision/
author_profile: false
date: 2026-12-27 08:00:00 +0100
last_modified_at: 2026-12-27 08:00:00 +0100
---

The process `check_campaign_provision` (root `housekeeping`, stratum 3) checks the provisions of each campaign. It compares the provisions listed as applied in `observation.campaign_provision` (the column `provision_id__provision_name_array` of `campaign.xlsx`) with the provisions that actually hold data. It also checks the depth limited provisions.

By default it only reports. With `apply: true` it corrects `observation.campaign_provision`, asking for each change. This is the first process of the CRUD **update/delete** kind in this project.

## Code and definition

- **Definition**: `setup/zzz/ai4sh/setup_processes/json/housekeeping/housekeeping_v10_sql.json`: `add_root_process` creates the new root `housekeeping`, `add_process` adds `check_campaign_provision` (`min_user_stratum` 3). Listed in `setup_processes.txt` after the search processes.
- **Dispatch**: `src/ai4sh/process.py` sends `root_process == 'housekeeping'` to `Process_housekeeping` (`src/ai4sh/housekeeping.py`), a subclass of `Process_search`.
- **SQL**: `src/postgres/pg_ai4sh.py`: the summary queries of [`summarise_indicators`][summarise_indicators], plus `_Retrieve_campaign_depth_limits`, `_Insert_campaign_provision` and `_Delete_campaign_provision`.
- **Job**: `ai4sh/project_db_crud_examples/process/housekeeping/check_campaign_provision_ai4sh.json`.

## Parameters

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `dataset` | text | "" | Name, tag or alias of a dataset: all its campaigns are checked |
| `campaign` | text | "" | Name, tag or alias of one campaign (looked up within `dataset` if both are given) |
| `apply` | boolean | `false` | `false` = report only. `true` = correct `observation.campaign_provision` after the report |
| `remove_unapplied` | boolean | `false` | With `apply`: remove listed provisions without data, and their depth limit |
| `add_applied` | boolean | `false` | With `apply`: add provisions that have data but are not listed |
| `output_root_fp` | text | `./data` | Root of the output, relative to the project root |
| `output_name` | text | `default` | File name without extension; `default` = `check_campaign_provision` |

The report is saved as `{output_root_fp}/housekeeping/{dataset or campaign tag}/check_campaign_provision.json|.xlsx` (sheets `campaigns` and `provisions`). An existing file is kept unless `overwrite` is `true`.

## What "applied" means

A provision is **applied** in a campaign if at least one of its observation logs in the campaign has a sample with data. All data kinds count (measurements, arrays, classifications, eDNA, Beerkan tests, landscape, ...), as in [summarise_indicators][summarise_indicators_kinds]. A value equal to a missing-value code (-9999, -999, -888) does not count as data.

## What it reports per campaign

| Check | Counted as issue | Meaning |
|---|---|---|
| listed and applied | no | All is well |
| listed, but no data | yes | In `campaign.xlsx`, but no data |
| data, but not listed | yes | Has data, but missing from `campaign.xlsx` |
| observation logs without data | yes | A log exists but holds no data |
| depth limited, but not listed | yes | In `depth_limited_provision_array`, but not in the provisions |
| depth limited, but data below the top layer | yes | Data from samples with `profile_min > 0`. The top layer is `profile_min = 0`, or no profile, as in [summarise_indicators][summarise_indicators_depth] |
| top samples deeper than `depth_limit` | yes | A top sample with `profile_max` > `depth_limit` |
| 💡 data only in the top layer | no | The sampling log has deeper samples, but the provision has data only in the top layer: a candidate for `depth_limited_provision_array` |

For a campaign with issues it then prints two corrected strings to paste into `campaign.xlsx`:

- `provision_id__provision_name_array`: the aliases of the applied provisions, plus the listed provisions that have an observation log without data (data perhaps not imported yet);
- `depth_limited_provision_array`: the depth limited provisions among those kept, that have no data below the top layer.

Below the strings it says what was kept and what was left out, and why (json: `kept_listed_with_empty_logs` and `left_out`):

| Printed line | Meaning |
|---|---|
| `kept although without data (observation log exists, data perhaps not imported yet): …` | Listed, with an empty observation log: kept in the provision string |
| `left out (listed, no observation log): …` | Listed, but never used in the campaign: dropped |
| `left out (depth limit, data below the top layer): …` | Depth limited, but has deeper data: dropped from `depth_limited_provision_array` |
| `left out (depth limit, provision left out): …` | Depth limited, but the provision itself is dropped |

A limit left out for "data below the top layer" needs a decision: either the limit or the deeper data is wrong.
{: .notice--warning}

## Correcting the database (`apply`)

With `apply: true` and at least one of `remove_unapplied` / `add_applied`, the process lists the changes after the report and asks for each one in the notebook:

| Answer | Effect |
|---|---|
| `y` | Make this change |
| `n` | Skip it |
| `a` | Yes to this and all remaining changes |
| `q` | Stop; no further changes |

A removal says why it is proposed:

- **"no observation log"**: the provision was never used in the campaign; usually safe to remove;
- **"observation log(s) without data"**: the log exists but is empty. This can be data that is not imported yet (e.g. Beerkan tests). **Answer `n`** unless you know the data will not come.

A removal also deletes the provision's depth limit, in one transaction. Both deletes are recorded by the audit triggers of `campaign_provision` and `campaign_provision_depth_limit`, see [Auditing][auditing] and [Audit queries][auditing_queries].

After the changes the process prints, for each changed campaign, `provision_id__provision_name_array` and `depth_limited_provision_array` **as they now are in the database**. After `apply`, paste these strings into `campaign.xlsx`, not the ones from the report: they match the database whatever you answered. A re-import of the campaign metadata with `overwrite` otherwise adds the old listed provisions back, because the import may insert and update, but not delete.
{: .notice--danger}

## Recommended workflow

1. Run with `apply: false` (the job as delivered).
2. Read the report, and the `provisions` sheet of the xlsx.
3. Either fix `campaign.xlsx` with the corrected strings from the report and re-import the campaign metadata ([Manage campaign][manage_campaign]), or run with `apply: true` for the clear cases and paste the post-apply strings into `campaign.xlsx`.
4. Rerun with `apply: false` until the report is clean.

## Job file and notebook cell

```json
{
  "process": [
    {
      "process": "check_campaign_provision",
      "overwrite": true,
      "parameters": {
        "dataset": "ai4sh",
        "campaign": "",
        "apply": false,
        "remove_unapplied": false,
        "add_applied": false,
        "output_root_fp": "./project_db_crud_examples/data",
        "output_name": "default"
      }
    }
  ]
}
```

`db_search_examples.ipynb`, section *Housekeeping: check campaign provisions*:

```python
#%%script false --no-raise-error
# All campaigns of the ai4sh dataset (give campaign for one); report only, nothing is written to the DB
process_file = 'project_db_crud_examples/process/housekeeping/check_campaign_provision_ai4sh.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:

    Run_process(structured_process_D, scheme_params_D)
```

## Findings on the AI4SH database (2026-12-26)

The first report-only run gave 92 issues in 12 campaigns. The main ones:

- `ai4sh slu` is listed in all 12 campaigns but has no data.
- `beerkan estimation of soil hydraulic properties` and `beerkan infiltration` were listed everywhere without data, because the Beerkan tests had been dropped by a `setup_db` run and not yet re-imported.
- bruker invenio s ftir, foss micral and proxiscout (alias neospectra) have data but were not listed in nearly every campaign.
- Lens: 7 of 9 listed provisions had no data. Ktima: agrolab and metabarcoding listed without data.
- Lönnstorp: best-steady xspatula applied but not listed, and a 💡 top-layer candidate.

A run on 2026-12-27, on the rebuilt database with the depth limits, gave 32 issues.

[summarise_indicators]: {{ site.baseurl }}/project_db_crud/summarise_indicators/
[summarise_indicators_kinds]: {{ site.baseurl }}/project_db_crud/summarise_indicators/#data-kinds
[summarise_indicators_depth]: {{ site.baseurl }}/project_db_crud/summarise_indicators/#depth-limited-provisions
[manage_campaign]: {{ site.baseurl }}/dataset_meta/manage_campaign/
[auditing]: {{ site.baseurl }}/auditing/
[auditing_queries]: {{ site.baseurl }}/auditing/queries/
