---
title: "Project DB CRUD"
layout: single
sidebar:
  nav: "project_db_crud"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Examples of how to work with the AI4SH database: Create, Read, Update, Delete (CRUD). Searches and summaries (read) with the root process search_data, and housekeeping (update, delete) with the root process housekeeping."
permalink: /project_db_crud/
author_profile: false
date: 2026-12-16 08:00:00 +0100
last_modified_at: 2026-12-27 08:00:00 +0100
---

Project DB CRUD collects examples of how to work with the AI4SH database once it is loaded: Create, Read, Update and Delete (CRUD). The other projects analyse the data; this one shows how to look up, add, change and remove it. The examples are searches (read), e.g. checking what is stored for a sample before or after an import or summarising what a campaign holds, and a first housekeeping process (update, delete) that corrects the provisions listed for a campaign.

## CRUD in the Xspatula framework

| | Operation | How | Documentation |
|---|---|---|---|
| **C** | Create | The import process `insert_tabular_data` and the `manage_*` processes (2-step route) | [Insert process][insert], [Single-step vs dual-step][insert_vs_translate], [Load all data][all_data] |
| **R** | Read | The root process `search_data` (new 2026-12-16) | [Search sample observations][search_sample_observations], [Search observation values][search_observation_values], [Search campaign provisions][search_campaign_provisions], [Summarise available indicators][summarise_indicators] |
| **U** | Update | The `manage_*` processes, with `overwrite`; the root process `housekeeping` (new 2026-12-27) | [Translate process][translate], [Load all data][all_data], [Check campaign provisions][check_campaign_provision] |
| **D** | Delete | The root process `housekeeping`, with `apply` (only campaign provisions so far) | [Check campaign provisions][check_campaign_provision] |

**Search vs select.** A `select_data` process saves a Parquet selection for plots and ML; a `search_data` process only reads the database, prints the result and can save it as csv for inspection.

## Project folder and notebook

```
xspatula_ai4sh/ai4sh/project_db_crud_examples/
    db_search_examples.ipynb                 notebook with the search examples
    process/search/                          job files of the search processes
        search_sample_observations_zazari.json
        search_dataset_provision_euptfv2-xspatula.json
        search_campaign_provisions+indicators_ai4sh.json
    process/summarise/                       job files of summarise_indicators, one per level
        summarise_indicators_{dataset,campaign,sampling_log,observation_log}.json
    process/housekeeping/                    job files of the housekeeping processes
        check_campaign_provision_ai4sh.json
    data/                                    output of the searches (gitignored)
        observation/sample/<sampling log tag>/<output_name>.csv
        observation/values/<top level tag>/<output_name>.json|.xlsx
        summary/<top level tag>/<output_name>.json|.xlsx
        housekeeping/<dataset or campaign tag>/check_campaign_provision.json|.xlsx
    sql/                                     the same searches as plain SQL (psql)
        search_sample_observations.sql
```

The notebook `db_search_examples.ipynb`:

| Cell | Content | Job file | Page |
|---|---|---|---|
| Init | Imports `Initiate_process` and `Run_process` | | |
| Scheme | `scheme_file = '../scheme_ai4sh.json'` | | |
| Search individual samples and observed measurements | `search_sample_observations` | `process/search/search_sample_observations_zazari.json` | [Search sample observations][search_sample_observations] |
| Search provision and/or indicator observations and values | `search_observation_values` | `process/search/search_dataset_provision_euptfv2-xspatula.json` | [Search observation values][search_observation_values] |
| Search provisions and indicators for a campaign | `summarise_indicators` (campaign level, `depth: 0`) | `process/search/search_campaign_provisions+indicators_ai4sh.json` | [Search campaign provisions][search_campaign_provisions] |
| Summarise available indicators: dataset | `summarise_indicators` | `process/summarise/summarise_indicators_dataset.json` | [Summarise available indicators][summarise_indicators] |
| Summarise available indicators: campaign | `summarise_indicators` | `process/summarise/summarise_indicators_campaign.json` | [Summarise available indicators][summarise_indicators] |
| Summarise available indicators: sampling log | `summarise_indicators` | `process/summarise/summarise_indicators_sampling_log.json` | [Summarise available indicators][summarise_indicators] |
| Summarise available indicators: observation log | `summarise_indicators` | `process/summarise/summarise_indicators_observation_log.json` | [Summarise available indicators][summarise_indicators] |
| Housekeeping: check campaign provisions | `check_campaign_provision` | `process/housekeeping/check_campaign_provision_ai4sh.json` | [Check campaign provisions][check_campaign_provision] |

Each run cell starts with the line `#%%script false --no-raise-error`. As delivered, the line is commented out (`#`) and the cell runs. Remove the `#` to skip the cell.

## Prerequisites

- The database is loaded (see [Loading data][loading_data]).
- The search processes are registered: the definition files are listed in `setup/zzz/ai4sh/setup_processes/setup_processes.txt` under `### SEARCH (READ) DATABASE ###`, the housekeeping process under `### HOUSEKEEPING ###`. A database set up before 2026-12-16 (search), 2026-12-26 (`summarise_indicators`) or 2026-12-27 (housekeeping, `search_observation_values`) must run [setup processes][setup_process] again before the first run.
- For the depth limits: the table `observation.campaign_provision_depth_limit` exists ([setup DB][setup_db_observation] on the existing database) and the campaign metadata is re-imported with the columns `depth_limited_provision_array` and `depth_limit` ([Manage campaign][manage_campaign_depth]). Without the table both processes run, but treat every provision as applied at all depths.

[insert]: {{ site.baseurl }}/setup_process/insert/
[translate]: {{ site.baseurl }}/setup_process/translate/
[insert_vs_translate]: {{ site.baseurl }}/insert_vs_translate/
[all_data]: {{ site.baseurl }}/all_data/
[loading_data]: {{ site.baseurl }}/loading_data/
[setup_process]: {{ site.baseurl }}/setup_process/
[search_sample_observations]: {{ site.baseurl }}/project_db_crud/search_sample_observations/
[search_campaign_provisions]: {{ site.baseurl }}/project_db_crud/search_campaign_provisions/
[summarise_indicators]: {{ site.baseurl }}/project_db_crud/summarise_indicators/
[check_campaign_provision]: {{ site.baseurl }}/project_db_crud/check_campaign_provision/
[setup_db_observation]: {{ site.baseurl }}/setup_db/observation/
[manage_campaign_depth]: {{ site.baseurl }}/dataset_meta/manage_campaign/#depth-limited-provisions
[search_observation_values]: {{ site.baseurl }}/project_db_crud/search_observation_values/
