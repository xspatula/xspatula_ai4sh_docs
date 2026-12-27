---
title: "Projects"
layout: single
sidebar:
  nav: "projects"
excerpt: "Projects that use the AI4SoilHealth database: each has its own folder of notebooks, job files and output in the code repo, and shares the generic select, plot and settings processes."
permalink: /projects/
author_profile: false
date: 2026-12-09 08:00:00 +0100
last_modified_at: 2026-12-17 08:00:00 +0100
---

Once the database is loaded (see [Loading data][loading_data]), the data is used in projects. Each project has its own folder in the code repo `xspatula_ai4sh/ai4sh/`:

```
ai4sh/project_<name>/
    *.ipynb      notebooks; set scheme_file = '../scheme_ai4sh.json'
    process/     job files (process JSON), one subfolder per process family (select, plot, ...)
    data/        output of the job files (Parquet + JSON, plots, models)
```

The analysis projects do not change the loaded observations; what they write back to the database is limited to ML settings and registered models (Project Soil Hydraulics writes nothing back, only files). Project DB CRUD is the exception in purpose: it collects examples of how to create, read, update and delete database content (searches and summaries, which are read-only, and a first housekeeping process that can correct the provisions listed for a campaign).

## Projects

| Project | Folder | Purpose |
|---|---|---|
| [Project NeoSpectra][neospectra] | `project_neospectra/` | Predict soil indicators from NeoSpectra near-infrared spectra with machine learning |
| [Project Digit Soil][digit_soil] | `project_digit_soil/` | Digit Soil enzymatic activity: instrument bias of the readers (BOB) by serial nr, and enzymatic activity vs eDNA |
| [Project DB CRUD][db_crud] | `project_db_crud_examples/` | Examples of how to work with the database: create, read (search, summarise), update and delete (housekeeping) |
| [Project Soil Hydraulics][soil_hydraulics] | `project_soil_hydraulics/` | Field capacity, wilting point and plant available water from Beerkan infiltration tests (BEST) with Monte Carlo uncertainty, compared to the euptfv2 pedotransfer functions |

## Shared processes

These processes are generic and used by every project. The first four pages use Project NeoSpectra files as examples, the last two Project Digit Soil files.

| Page | Content |
|---|---|
| [Select data][select_data] | Select spectra, indicators and covariates from the database |
| [Parquet files][parquet_files] | What a selection saves: Parquet file, companion JSON, the previous dataframe |
| [Plot data][plot_data] | Plot indicators, class distributions and spectra |
| [ML settings][ml_settings] | Named, versioned ML parameter sets in the database |
| [Select observations][select_observations] | Numeric indicators unaggregated, one row per observation, with instrument serial nr and detection-limit flags (introduced with Project Digit Soil) |
| [Group scatter plot][plot_group_scatter] | Observations coloured by instrument, observation log, sampling log, campaign or dataset (introduced with Project Digit Soil) |

[loading_data]: {{ site.baseurl }}/loading_data/
[neospectra]: {{ site.baseurl }}/machine_learning/
[digit_soil]: {{ site.baseurl }}/project_digit_soil/
[db_crud]: {{ site.baseurl }}/project_db_crud/
[soil_hydraulics]: {{ site.baseurl }}/project_soil_hydraulics/
[select_data]: {{ site.baseurl }}/machine_learning/select_data/
[parquet_files]: {{ site.baseurl }}/machine_learning/parquet_files/
[plot_data]: {{ site.baseurl }}/machine_learning/plot_data/
[ml_settings]: {{ site.baseurl }}/machine_learning/ml_settings/
[select_observations]: {{ site.baseurl }}/project_digit_soil/select_observations/
[plot_group_scatter]: {{ site.baseurl }}/project_digit_soil/plot_group_scatter/
