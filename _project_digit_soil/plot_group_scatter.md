---
title: "Group Scatter Plot"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "plot_group_scatter plots a select_observations Parquet coloured and marked by group (instrument serial nr, observation log, sampling log, campaign or dataset), as indicator-vs-indicator scatter or strip plot, with values below the detection limit drawn hollow, uncertain values hollow with a dashed edge and the mean of the detected values as a dashed line."
permalink: /project_digit_soil/plot_group_scatter/
author_profile: false
date: 2026-12-09 08:00:00 +0100
last_modified_at: 2026-12-11 08:00:00 +0100
---

The process `plot_group_scatter` (root `plot`, stratum 1) plots a [select_observations][select_observations] Parquet file with every observation coloured and marked by a group. It is generic: it works on any `select_observations` file. Grouped by serial nr (the default) it compares instruments, as in [Instrument bias][instrument_bias]; grouped by observation log, sampling log, campaign or dataset it compares those with the same process. Values below the detection limit and uncertain values are marked, and a dashed line shows the mean of the values above the detection limit.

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
        "dataframe": "bob_enzymes",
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

This is the first of two blocks. The second is the same, with `"dataframe": "bob_enzymes_good"` (see [Two sets per cell][two_sets]). Name the selection in `dataframe`: `raw` is ambiguous with two selections in the folder, and after the select cell `previous` is `bob_enzymes_good` for both blocks.

The other two job files in `process/plot/` differ only in `plot_type`, `observation_log_array` and `save`:

| Job file | `plot_type` | `observation_log_array` |
|---|---|---|
| `plot_bob_serial_indicator_scatter.json` | `indicator_scatter` | empty (all sites) |
| `plot_bob_serial_strip.json` | `strip` | empty (all sites) |
| `plot_bob_serial_loennstorp.json` | `indicator_scatter` | se-loennstorp 2024 |

`save` is a choice per job file; as delivered the all-sites scatter has `save` false, the others true.

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `project_root_fp` | — | The folder of the selection |
| `dataframe` | `raw` | `raw` = the selection in `project_root_fp` (only one), `previous` = the latest registered dataframe, or a Parquet file name in `project_root_fp` (`.parquet` optional) |
| `plot_type` | `indicator_scatter` | `indicator_scatter` or `strip`, see below |
| `group_by` | `serial_nr` | `serial_nr`, `observation_log`, `sampling_log`, `campaign` or `dataset` |
| `indicator_array` | empty | Indicators to plot (columns of the Parquet); empty = all indicators of the selection |
| `observation_log_array` | empty | Only these observation logs (names or tags), e.g. one site |
| `mark_below_dl` | `true` | Draw values that replace a below-detection-limit recording as hollow markers |
| `mark_uncertain` | `true` | Draw uncertain (imported as `?value`, or a negative recording stored as its absolute value, see [Uncertain values][uncertain_import]) as hollow markers with a dashed edge |
| `mean_detected` | `true` | Where below-DL values are in the data, draw the mean of the values above the DL as a dashed line |
| `log_scale` | `false` | Log axes; values ≤ 0 are left out |
| `targetfeaturesymbols` | `default` | Symbol set for the axis labels; indicators without a symbol are labelled by column name |
| `show` | `true` | Show the plot on screen |
| `save` | `false` | Save the plot as PNG |

`mark_below_dl`, `mark_uncertain` and `mean_detected` can also be given as text (`"true"`, `"false"`). Give `log_scale`, `show` and `save` as JSON booleans (`true`, `false`): the text `"false"` is read as true.

`group_by` maps to a column of the selection:

| `group_by` | Column |
|---|---|
| `serial_nr` | `provision_serial_nr` (observations without a serial nr form the group `none`) |
| `observation_log` | `observation_log_tag` |
| `sampling_log` | `sampling_log_tag` |
| `campaign` | `campaign_tag` |
| `dataset` | `dataset_tag` |

## Plot types

- **`indicator_scatter`** (default): one panel per pair of indicators in `indicator_array`, the first on x and the second on y, up to three panels per row; five indicators give ten panels. It needs at least two indicators. An instrument with a bias shows up as a shifted cloud. A point is marked if either of its two values is flagged; below DL wins over uncertain.
- **`strip`**: one panel per indicator, the values per group side by side (jittered sideways), with the group median as a solid black bar. The median is of all values, including those that replace `<DL` recordings.

Each panel shows its number of observations (`n=`) top right. A figure has one legend: each group as `group (n)`, n being the number of observations of the group in the plot, plus the keys that apply: below detection limit, uncertain, median of all values (strip) and mean of values above DL.

## Colours and markers

Each group gets a colour from a fixed order of eight categorical hues, plus a marker shape as a second cue, assigned by the sorted group value. With more than eight groups the hues repeat, but the combination of colour and marker stays unique up to 24 groups. The styles are assigned over all groups in the file before `observation_log_array` is applied, so a filtered plot does not repaint a group: `bob-04` has the same colour and marker on every plot.

## Detection limit and uncertain values

| Marker | Value | Parameter |
|---|---|---|
| Filled | A normal value | — |
| Hollow | Replaces a below-DL recording (`<DL`, `<number`, flag `below_dl__<indicator>`), see [Below the detection limit][dl] | `mark_below_dl` |
| Hollow, dashed edge | Uncertain: imported as `?value`, or a negative recording stored as its absolute value (flag `uncertain__<indicator>`), see [Negative values][absolute] | `mark_uncertain` |

Below-DL values sit on a line at the replacement value (e.g. 0.35 pmol·min⁻¹ for leu with the solve function `half`). Uncertain values are spread over the range, so without the dashed edge they would look like normal values.

### Mean of the detected values

With `mean_detected`, a dashed dark line shows the mean of the values above the detection limit:

- **`strip`**: per group, beside the solid median bar, and only for a group that has both below-DL and detected values.
- **`indicator_scatter`**: one vertical and one horizontal line per panel, the mean of the detected values of that axis's indicator over all groups, drawn only when that indicator has below-DL values in the panel.

The median is not changed. Where most values are `<DL`, as for leu at most sites, the median is the replacement value, while the dashed mean shows the level of the values that were detected. The gap between the two shows how much the replacement weighs.

A selection made with `exclude_below_dl` and `exclude_uncertain` (the "good" set) has no flagged values: the three parameters have nothing to draw, and the strip median is the median of the detected values.

## Output

With `save`, the plot is written to `plot/` under `project_root_fp`:

```
group_{plot_type}_{group_by}_{stem}[__{logs}].png
```

`{stem}` is the name of the Parquet file, so the two sets never overwrite each other, and `{logs}` the `observation_log_array` entries, lower case, joined by `+` and with other characters than `a-z 0-9 . -` replaced by `-` (at most 60 characters). The three Digit Soil job files give (with `save` true):

```
project_digit_soil/data/observation/digit-soil-bob/ai4sh/plot/
    group_indicator_scatter_serial_nr_bob_enzymes.png
    group_indicator_scatter_serial_nr_bob_enzymes_good.png
    group_strip_serial_nr_bob_enzymes.png
    group_strip_serial_nr_bob_enzymes_good.png
    group_indicator_scatter_serial_nr_bob_enzymes__ai4sh-se-loennstorp-2024-digit-soil-bob.s4.png
    group_indicator_scatter_serial_nr_bob_enzymes_good__ai4sh-se-loennstorp-2024-digit-soil-bob.s4.png
```

## Examples

Click a figure to enlarge it.

### Strip plot, all sites: all values and good values

All values (`bob_enzymes`). The spread between instruments mixes instrument and site (see the caution on [Instrument bias][project]): `bob-02` has the widest range, but it is also the only reader at four sites (es-arkaute, nl-boermarke-zeijen and the two gb sites). For leu, nearly all values are hollow at the replacement value, so the solid medians sit at 0.35 while the dashed means of the detected values are at 10–23 pmol·min⁻¹. The dashed hollow markers are the uncertain values, e.g. in the bob-02 leu column.

[![Values per serial nr, strip plot, all sites, all values]({{ "/assets/media/project_digit_soil/bob_strip_serial_all.png" | relative_url }})]({{ "/assets/media/project_digit_soil/bob_strip_serial_all.png" | relative_url }})

Good values only (`bob_enzymes_good`). Leu drops from 300 to 41 values, and five readers have no detected leu at all; gla (183) and xyl (132) also lose many values. There are no flagged values left, so the medians are of detected values only.

[![Values per serial nr, strip plot, all sites, good values]({{ "/assets/media/project_digit_soil/bob_strip_serial_all_good.png" | relative_url }})]({{ "/assets/media/project_digit_soil/bob_strip_serial_all_good.png" | relative_url }})

### Indicator scatter, all sites

[![Indicator vs indicator by serial nr, all sites, all values]({{ "/assets/media/project_digit_soil/bob_scatter_serial_all.png" | relative_url }})]({{ "/assets/media/project_digit_soil/bob_scatter_serial_all.png" | relative_url }})

[![Indicator vs indicator by serial nr, all sites, good values]({{ "/assets/media/project_digit_soil/bob_scatter_serial_all_good.png" | relative_url }})]({{ "/assets/media/project_digit_soil/bob_scatter_serial_all_good.png" | relative_url }})

### Indicator scatter, se-loennstorp 2024

Five readers analysed samples from the same site. Leu is below the detection limit in almost every sample (the hollow markers on the line at 0.35), so the leu panels carry little information there; the dashed lines show the means of the detected values per axis. In the good set, the leu panels keep one point or none (one sample had a detected leu value); the other panels lose the samples where xyl or gla was below the DL.

[![Indicator vs indicator by serial nr, se-loennstorp 2024, all values]({{ "/assets/media/project_digit_soil/bob_scatter_serial_loennstorp.png" | relative_url }})]({{ "/assets/media/project_digit_soil/bob_scatter_serial_loennstorp.png" | relative_url }})

[![Indicator vs indicator by serial nr, se-loennstorp 2024, good values]({{ "/assets/media/project_digit_soil/bob_scatter_serial_loennstorp_good.png" | relative_url }})]({{ "/assets/media/project_digit_soil/bob_scatter_serial_loennstorp_good.png" | relative_url }})

[project]: {{ site.baseurl }}/project_digit_soil/instrument_bias/
[select_observations]: {{ site.baseurl }}/project_digit_soil/select_observations/
[two_sets]: {{ site.baseurl }}/project_digit_soil/instrument_bias/#two-sets-per-cell-all-and-good
[dl]: {{ site.baseurl }}/observation/insert_digitsoil/#below-the-detection-limit-dl
[absolute]: {{ site.baseurl }}/observation/insert_digitsoil/#negative-values-absolute-and-uncertain
[uncertain_import]: {{ site.baseurl }}/observation/insert_digitsoil/#negative-values-absolute-and-uncertain
[instrument_bias]: {{ site.baseurl }}/project_digit_soil/instrument_bias/
