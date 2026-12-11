---
title: "Project Digit Soil"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Comparing Digit Soil enzymatic activity readers (BOB) by instrument serial nr, to look for instrument bias: data flow, notebook and the confounding of instrument with site."
permalink: /project_digit_soil/
author_profile: false
date: 2026-12-09 08:00:00 +0100
last_modified_at: 2026-12-09 08:00:00 +0100
---

Project Digit Soil compares the Digit Soil enzymatic activity readers (BOB) by instrument serial nr, to look for instrument bias. Eleven readers, `bob-01` … `bob-11`, were used across the AI4SH pilot sites. Each reading carries the serial nr of the instrument that made it, so the activity rates of the five enzymes can be plotted per instrument.

**Caution: instrument is largely confounded with site.** Most sites used one or two readers (e.g. hr-neretva only `bob-04`, es-arkaute and nl-boermarke-zeijen only `bob-02`). A difference between instruments over all sites is therefore mostly a difference between sites and soils. Compare instruments within one observation log (site) that used several readers.
{: .notice--warning}

Observations per site and instrument (the selection described below, 300 observations):

| Observation log (site) | bob-01 | bob-02 | bob-03 | bob-04 | bob-05 | bob-06 | bob-07 | bob-08 | bob-09 | bob-11 |
|---|---|---|---|---|---|---|---|---|---|---|
| fi-jokioinen 2024 | 19 | | 19 | | 8 | 5 | 19 | | 7 | 17 |
| gr-zazari 2025 | 6 | 4 | 5 | 5 | | | 5 | 5 | | 2 |
| se-loennstorp 2024 | 5 | | 10 | 15 | | | 6 | | | 6 |
| dk-foulum 2024 | 3 | | 4 | | | | 2 | | | 2 |
| gr-ktima-gerovassiliou 2023 | | 44 | 14 | | | | | | | |
| es-arkaute 2024 | | 12 | | | | | | | | |
| gb-eng-woodoaks 2025 | | 10 | | | | | | | | |
| gb-wls-plynlimon 2025 | | 9 | | | | | | | | |
| hr-neretva 2024 | | | | 12 | | | | | | |
| nl-boermarke-zeijen 2025 | | 20 | | | | | | | | |

The sites suited for comparing instruments are fi-jokioinen (6 readers), gr-zazari (7), se-loennstorp (5) and dk-foulum (4); gr-ktima-gerovassiliou has two. `bob-10` is registered but not used.

## Data flow

```
AI4SH_SEAR_tg_bob-id.xlsx          one row per sample, with the serial nr of the reader
  → AI4SH database                 cell 3.2.6 of insert_ai4sh_data.ipynb
  → select_observations            one row per observation, serial nr and below_dl/uncertain flags
  → bob_enzymes.parquet (+ .json)
  → plot_group_scatter             coloured and marked by serial nr
```

## Prerequisites

The Digit Soil data is loaded as described on [Insert Digit Soil data][insert_digitsoil], with the instrument serial nrs, the detection limits (so that `<DL` recordings are stored and flagged `below_dl`) and `absolute` (negative recordings stored as absolute values, flagged `uncertain`).

## Project folder and notebook

```
xspatula_ai4sh/ai4sh/project_digit_soil/
    instrument_bias.ipynb
    process/select/select_bob_observations.json
    process/plot/plot_bob_serial_indicator_scatter.json
    process/plot/plot_bob_serial_strip.json
    process/plot/plot_bob_serial_loennstorp.json
    data/observation/digit-soil-bob/ai4sh/          bob_enzymes.parquet, bob_enzymes.json, plot/
```

The notebook `instrument_bias.ipynb` has an init cell, the cell `scheme_file = '../scheme_ai4sh.json'`, and four run cells:

| Cell | Process | Job file | Page |
|---|---|---|---|
| Select observations | `select_observations` | `process/select/select_bob_observations.json` | [Select observations][select_observations] |
| Indicator vs indicator, all sites | `plot_group_scatter` (`indicator_scatter`) | `process/plot/plot_bob_serial_indicator_scatter.json` | [Group scatter plot][plot_group_scatter] |
| Values per serial nr (strip), all sites | `plot_group_scatter` (`strip`) | `process/plot/plot_bob_serial_strip.json` | same |
| Indicator vs indicator, one site | `plot_group_scatter` (`indicator_scatter`, se-loennstorp) | `process/plot/plot_bob_serial_loennstorp.json` | same |

Each run cell starts with the line `#%script false --no-raise-error`. As delivered, the line is commented out (`#`) and the cell runs. Remove the `#` to skip a cell, e.g. the selection once the Parquet file exists. For another site, edit `observation_log_array` in `plot_bob_serial_loennstorp.json` (or a copy of it).

Both processes are generic: `select_observations` works for any provision with numeric indicators, and `plot_group_scatter` also compares observation logs, sampling logs, campaigns or datasets.

[insert_digitsoil]: {{ site.baseurl }}/observation/insert_digitsoil/
[select_observations]: {{ site.baseurl }}/project_digit_soil/select_observations/
[plot_group_scatter]: {{ site.baseurl }}/project_digit_soil/plot_group_scatter/
