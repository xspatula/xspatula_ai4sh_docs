---
title: "Project DB CRUD"
layout: single
sidebar:
  nav: "project_db_crud"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Examples of how to work with the AI4SH database: Create, Read, Update, Delete (CRUD). The first examples are searches (read) with the new root process search_data."
permalink: /project_db_crud/
author_profile: false
date: 2026-12-16 08:00:00 +0100
last_modified_at: 2026-12-16 08:00:00 +0100
---

Project DB CRUD collects examples of how to work with the AI4SH database once it is loaded: Create, Read, Update and Delete (CRUD). The other projects analyse the data; this one shows how to look up, add, change and remove it. The first examples are searches (read), e.g. checking what is stored for a sample before or after an import. Create, update and delete examples come later.

## CRUD in the Xspatula framework

| | Operation | How | Documentation |
|---|---|---|---|
| **C** | Create | The import process `insert_tabular_data` and the `manage_*` processes (2-step route) | [Insert process][insert], [Single-step vs dual-step][insert_vs_translate], [Load all data][all_data] |
| **R** | Read | The root process `search_data` (new 2026-12-16) | [Search sample observations][search_sample_observations] |
| **U** | Update | The `manage_*` processes, with `overwrite` | [Translate process][translate], [Load all data][all_data] |
| **D** | Delete | Comes later | |

**Search vs select.** A `select_data` process saves a Parquet selection for plots and ML; a `search_data` process only reads the database, prints the result and can save it as csv for inspection.

## Project folder and notebook

```
xspatula_ai4sh/ai4sh/project_db_crud_examples/
    db_search_examples.ipynb                 notebook with the search examples
    process/search/                          job files of the search processes
        search_sample_observations_zazari.json
    data/                                    csv output of the searches
        observation/sample/<sampling log tag>/<output_name>.csv
    sql/                                     the same searches as plain SQL (psql)
        search_sample_observations.sql
```

The notebook `db_search_examples.ipynb`:

| Cell | Content | Job file | Page |
|---|---|---|---|
| Init | Imports `Initiate_process` and `Run_process` | | |
| Scheme | `scheme_file = '../scheme_ai4sh.json'` | | |
| Search individual samples and observed measurements | `search_sample_observations` | `process/search/search_sample_observations_zazari.json` | [Search sample observations][search_sample_observations] |

The run cell starts with the line `#%%script false --no-raise-error`. As delivered, the line is commented out (`#`) and the cell runs. Remove the `#` to skip the cell.

## Prerequisites

- The database is loaded (see [Loading data][loading_data]).
- The search processes are registered: the definition files are listed in `setup/zzz/ai4sh/setup_processes/setup_processes.txt` under `### SEARCH (READ) DATABASE ###`. A database set up before 2026-12-16 must run [setup processes][setup_process] again (or register the new file) before the first search.

[insert]: {{ site.baseurl }}/setup_process/insert/
[translate]: {{ site.baseurl }}/setup_process/translate/
[insert_vs_translate]: {{ site.baseurl }}/insert_vs_translate/
[all_data]: {{ site.baseurl }}/all_data/
[loading_data]: {{ site.baseurl }}/loading_data/
[setup_process]: {{ site.baseurl }}/setup_process/
[search_sample_observations]: {{ site.baseurl }}/project_db_crud/search_sample_observations/
