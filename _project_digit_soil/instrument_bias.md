---
title: "Instrument Bias"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Compare the Digit Soil enzymatic activity readers (BOB) by instrument serial nr: data flow, notebook instrument_bias.ipynb, two process blocks per job file (all and good values), and the confounding of instrument with site."
permalink: /project_digit_soil/instrument_bias/
author_profile: false
date: 2026-12-20 07:00:00 +0100
last_modified_at: 2026-12-20 07:00:00 +0100
---

The enzymatic activity method and the five enzymes are described on [Project Digit Soil][intro]. The observations are selected with [Select observations][select_observations] (notebook cell 1).

Project Digit Soil compares the Digit Soil enzymatic activity readers (BOB) by instrument serial nr, to look for instrument bias. Eleven readers, `bob-01` … `bob-11`, were used across the AI4SH pilot sites. Each reading carries the serial nr of the instrument that made it, so the activity rates of the five enzymes can be plotted per instrument. Each step is run twice, on all values and on only the "good" values (above the detection limit and not uncertain), to see how much the screening changes the picture.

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
  → bob_enzymes.parquet (+ .json)       all values
  → bob_enzymes_good.parquet (+ .json)  exclude_below_dl + exclude_uncertain
  → plot_group_scatter             coloured and marked by serial nr, one figure per selection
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
    data/observation/digit-soil-bob/ai4sh/          bob_enzymes(_good).parquet, .json, plot/
```

The notebook `instrument_bias.ipynb` has an init cell, the cell `scheme_file = '../scheme_ai4sh.json'`, and four run cells. Each job file holds two process blocks, so each cell gives two outputs, one for all values and one for the good values:

| Cell | Process | Job file | Block 1 (all) | Block 2 (good) | Page |
|---|---|---|---|---|---|
| Select observations | `select_observations` | `process/select/select_bob_observations.json` | `bob_enzymes` | `bob_enzymes_good` | [Select observations][select_observations] |
| Indicator vs indicator, all sites | `plot_group_scatter` (`indicator_scatter`) | `process/plot/plot_bob_serial_indicator_scatter.json` | plot of `bob_enzymes` | plot of `bob_enzymes_good` | [Group scatter plot][plot_group_scatter] |
| Values per serial nr (strip), all sites | `plot_group_scatter` (`strip`) | `process/plot/plot_bob_serial_strip.json` | same | same | same |
| Indicator vs indicator, one site | `plot_group_scatter` (`indicator_scatter`, se-loennstorp) | `process/plot/plot_bob_serial_loennstorp.json` | same | same | same |

Each run cell starts with the line `#%%script false --no-raise-error`. As delivered, the line is commented out (`#`) and the cell runs. Remove the `#` to skip a cell, e.g. the selection once the Parquet file exists. For another site, edit `observation_log_array` in both blocks of `plot_bob_serial_loennstorp.json` (or a copy of it).

## Two sets per cell: all and good

A job file's `"process"` list can hold several process blocks, run in order. The project uses this to compare a full and a screened dataset without doubling the notebook: block 1 works on all values, block 2 on the good values only. The select job file:

```json
{
  "process": [
    {
      "process": "select_observations",
      "overwrite": true,
      "parameters": {
        "dataset": "ai4sh",
        "min_profile": 0,
        "max_profile": 100,
        "provision": "digit soil sear bob",
        "indicator_array": ["leu activity rate", "gla activity rate", "gls activity rate",
                            "pho activity rate", "xyl activity rate"],
        "output_root_fp": "./project_digit_soil/data",
        "output_name": "bob_enzymes"
      }
    },
    {
      "process": "select_observations",
      "overwrite": true,
      "parameters": {
        "dataset": "ai4sh",
        "min_profile": 0,
        "max_profile": 100,
        "provision": "digit soil sear bob",
        "indicator_array": ["leu activity rate", "gla activity rate", "gls activity rate",
                            "pho activity rate", "xyl activity rate"],
        "output_root_fp": "./project_digit_soil/data",
        "output_name": "bob_enzymes_good",
        "exclude_below_dl": true,
        "exclude_uncertain": true
      }
    }
  ]
}
```

(The empty `campaign`, `sampling_log` and `observation_log_array` of the delivered file are left out here.)

Rules for such a job file:

- **Each block is complete.** Parameters are not inherited from the block before; repeat them all.
- **Different `output_name`s.** Both selections are saved in the same folder (`project_digit_soil/data/observation/digit-soil-bob/ai4sh/`). The exclude flags do not change the file name, so with the same name the second would overwrite the first.
- **"All" first.** The blocks run in order; put the full selection first.
- **Name the selection in the plot blocks**: `"dataframe": "bob_enzymes"` and `"dataframe": "bob_enzymes_good"` (a file name in `project_root_fp`, `.parquet` optional). Do not use `raw`, as there are two selections in the folder, nor `previous`: after the select cell, `previous` is the last block's output, `bob_enzymes_good`, for both plots.
- **No overwritten plots.** The plot file name contains the selection name: `group_<plot_type>_serial_nr_bob_enzymes[__<logs>].png` and `group_<plot_type>_serial_nr_bob_enzymes_good[__<logs>].png`.
- `save` and `show` are set per block, as needed; as delivered, the all-sites scatter is not saved.

Expected counts: all = 300 observations, 1498 values; good = 292 observations, 887 values. In the good set there are no flagged values, so the hollow and dashed markers and the dashed mean line of [plot_group_scatter][plot_group_scatter] have nothing to draw.

For leu, most values are gone in the good set (300 → 41):

[![Strip plot, all values]({{ "/assets/media/project_digit_soil/bob_strip_serial_all.png" | relative_url }})]({{ "/assets/media/project_digit_soil/bob_strip_serial_all.png" | relative_url }})

[![Strip plot, good values]({{ "/assets/media/project_digit_soil/bob_strip_serial_all_good.png" | relative_url }})]({{ "/assets/media/project_digit_soil/bob_strip_serial_all_good.png" | relative_url }})

## Generic processes

Both processes used here are generic and are listed under the shared processes: [Select observations][select_observations] works for any provision with numeric indicators, and [Group scatter plot][plot_group_scatter] also compares observation logs, sampling logs, campaigns or datasets. Each page states this in its introduction.

## Next step

[Group scatter plot][plot_group_scatter]

[intro]: {{ site.baseurl }}/project_digit_soil/
[insert_digitsoil]: {{ site.baseurl }}/observation/insert_digitsoil/
[select_observations]: {{ site.baseurl }}/project_digit_soil/select_observations/
[plot_group_scatter]: {{ site.baseurl }}/project_digit_soil/plot_group_scatter/
