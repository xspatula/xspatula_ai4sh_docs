---
title: "Group Scatter Plot"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "plot_group_scatter plots a select_observations Parquet coloured and marked by group (instrument serial nr, observation log, sampling log, campaign or dataset), as indicator-vs-indicator scatter or strip plot, with values below the detection limit drawn hollow."
permalink: /project_digit_soil/plot_group_scatter/
author_profile: false
date: 2026-12-09 08:00:00 +0100
last_modified_at: 2026-12-09 08:00:00 +0100
---

The process `plot_group_scatter` (root `plot`, stratum 1) plots a [select_observations][select_observations] Parquet file with every observation coloured and marked by a group. Grouped by serial nr (the default) it compares instruments; grouped by observation log, sampling log, campaign or dataset it compares those with the same process.

**Definition**: `setup/zzz/ai4sh/setup_processes/json/plot/plot_group_scatter_v10_sql.json`<br>
**Code** (in `xspatula_ai4sh`): `_Plot_group_scatter`, `_Group_styles` and `_Scatter_group` in `src/ai4sh/plot.py`

## Job file

`ai4sh/project_digit_soil/process/plot/plot_bob_serial_loennstorp.json`:

```json
{
  "process": [
    {
      "process": "plot_group_scatter",
      "parameters": {
        "project_root_fp": "./project_digit_soil/data/observation/digit-soil-bob/ai4sh",
        "dataframe": "raw",
        "plot_type": "indicator_scatter",
        "group_by": "serial_nr",
        "indicator_array": [
          "leu activity rate",
          "gla activity rate",
          "gls activity rate",
          "pho activity rate",
          "xyl activity rate"
        ],
        "observation_log_array": ["ai4sh_se_loennstorp_2024@digit-soil-bob.s4"],
        "mark_below_dl": true,
        "log_scale": false,
        "show": true,
        "save": true
      }
    }
  ]
}
```

The other two job files in `process/plot/` differ only in `plot_type` and `observation_log_array`:

| Job file | `plot_type` | `observation_log_array` |
|---|---|---|
| `plot_bob_serial_indicator_scatter.json` | `indicator_scatter` | empty (all sites) |
| `plot_bob_serial_strip.json` | `strip` | empty (all sites) |
| `plot_bob_serial_loennstorp.json` | `indicator_scatter` | se-loennstorp 2024 |

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `project_root_fp` | — | The folder of the selection |
| `dataframe` | `raw` | `raw` = the selection in `project_root_fp`, `previous` = the latest registered dataframe, or a Parquet file name |
| `plot_type` | `indicator_scatter` | `indicator_scatter` or `strip`, see below |
| `group_by` | `serial_nr` | `serial_nr`, `observation_log`, `sampling_log`, `campaign` or `dataset` |
| `indicator_array` | empty | Indicators to plot (columns of the Parquet); empty = all indicators of the selection |
| `observation_log_array` | empty | Only these observation logs (names or tags), e.g. one site |
| `mark_below_dl` | `true` | Draw values that replace a below-detection-limit recording as hollow markers |
| `log_scale` | `false` | Log axes; values ≤ 0 are left out |
| `targetfeaturesymbols` | `default` | Symbol set for the axis labels; indicators without a symbol are labelled by column name |
| `show` | `true` | Show the plot on screen |
| `save` | `false` | Save the plot as PNG |

`group_by` maps to a column of the selection:

| `group_by` | Column |
|---|---|
| `serial_nr` | `provision_serial_nr` (observations without a serial nr form the group `none`) |
| `observation_log` | `observation_log_tag` |
| `sampling_log` | `sampling_log_tag` |
| `campaign` | `campaign_tag` |
| `dataset` | `dataset_tag` |

## Plot types

- **`indicator_scatter`** (default): one panel per pair of indicators in `indicator_array`, the first on x and the second on y, up to three panels per row; five indicators give ten panels. It needs at least two indicators. An instrument with a bias shows up as a shifted cloud. A point is hollow if either of its two values is below the detection limit.
- **`strip`**: one panel per indicator, the values per group side by side (jittered sideways), with the group median as a black bar. The median includes the values that replace `<DL` recordings.

Each panel shows its number of observations (`n=`) top right. A figure has one legend: each group as `group (n)`, n being the number of observations of the group in the plot, plus the key for hollow markers.

## Colours and markers

Each group gets a colour from a fixed order of eight categorical hues, plus a marker shape as a second cue, assigned by the sorted group value. With more than eight groups the hues repeat, but the combination of colour and marker stays unique up to 24 groups. The styles are assigned over all groups in the file before `observation_log_array` is applied, so a filtered plot does not repaint a group: `bob-04` has the same colour and marker on every plot.

## Detection limit and uncertain values

With `mark_below_dl`, values flagged `below_dl__<indicator>` are drawn hollow in the colour of their group. These are values that replace a `<DL` (or `<number`) recording, see [Below the detection limit][dl]. They sit on a horizontal or vertical line at the replacement value (e.g. 0.35 pmol·min⁻¹ for leu with the solve function `half`).

Values flagged `uncertain` (negative recordings stored as their absolute value, see [Negative values][absolute]) are **not** marked in the plot; they are drawn like any other value. The flags are in the Parquet columns `uncertain__<indicator>`.

## Output

With `save`, the plot is written to `plot/` under `project_root_fp`:

```
group_{plot_type}_{group_by}_{stem}[__{logs}].png
```

`{stem}` is the name of the Parquet file and `{logs}` the `observation_log_array` entries, lower case, joined by `+` and with other characters than `a-z 0-9 . -` replaced by `-` (at most 60 characters). The three Digit Soil job files give:

```
project_digit_soil/data/observation/digit-soil-bob/ai4sh/plot/
    group_indicator_scatter_serial_nr_bob_enzymes.png
    group_strip_serial_nr_bob_enzymes.png
    group_indicator_scatter_serial_nr_bob_enzymes__ai4sh-se-loennstorp-2024-digit-soil-bob.s4.png
```

## Examples

The strip plot over all sites. The spread between instruments mixes instrument and site (see the caution on [Project Digit Soil][project]): `bob-02` has the widest range, but it is also the only reader at four sites (es-arkaute, nl-boermarke-zeijen and the two gb sites).

[![Values per serial nr, strip plot, all sites]({{ "/assets/media/project_digit_soil/bob_strip_serial_all.png" | relative_url }})]({{ "/assets/media/project_digit_soil/bob_strip_serial_all.png" | relative_url }})

The indicator scatter for se-loennstorp 2024 alone, where five readers analysed samples from the same site. Leu is below the detection limit in almost every sample (the hollow markers on the line at 0.35), so the leu panels carry little information there.

[![Indicator vs indicator by serial nr, se-loennstorp 2024]({{ "/assets/media/project_digit_soil/bob_scatter_serial_loennstorp.png" | relative_url }})]({{ "/assets/media/project_digit_soil/bob_scatter_serial_loennstorp.png" | relative_url }})

[project]: {{ site.baseurl }}/project_digit_soil/
[select_observations]: {{ site.baseurl }}/project_digit_soil/select_observations/
[dl]: {{ site.baseurl }}/observation/insert_digitsoil/#below-the-detection-limit-dl
[absolute]: {{ site.baseurl }}/observation/insert_digitsoil/#negative-values-absolute-and-uncertain
