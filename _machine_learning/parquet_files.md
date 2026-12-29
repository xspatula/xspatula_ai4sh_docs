---
title: "Parquet Files"
layout: single
sidebar:
  nav: "projects"
excerpt: "What an AI4SoilHealth selection saves: Parquet file and companion JSON, output names, columns, units, invalid values, the .previous_dataframe history and inspecting a dataset."
permalink: /machine_learning/parquet_files/
author_profile: false
date: 2026-10-19 08:00:00 +0200
last_modified_at: 2026-12-29 19:50:00 +0100
---

**Shared process:** the Parquet and JSON output described here is used by every project, not only NeoSpectra. The examples use the files of [Project NeoSpectra]({{ site.baseurl }}/machine_learning/) (`ai4sh/project_neospectra/`); in another project, replace the folder with that project's own (see [Projects]({{ site.baseurl }}/projects/)).
{: .notice--info}

Every [select process][select_data] saves its result locally as a Parquet file. This page explains what
is in it, how it is named, and how to inspect it. Joining selections into one dataset is described under
[Compile dataframe][compile]. The
code is the same as for LUCAS ([LUCAS Parquet Files][lucas_parquet]).

## What a select process saves

Two files with the same name:

- `<name>.parquet`: the data, with the unit of each column embedded as column metadata.
- `<name>.json`: the companion file, recording how the selection was made.

The selection is also registered in the folder's [.previous_dataframe](#the-previous-dataframe-previous_dataframe).

## Output names

Output paths are built from tags (`_Ml_output_paths` in `select.py`):

```
{output_root_fp}/{role}/{provision tag}/{preparation alias}/{scope tag}/{begin}-{end}_{bandwidth}[__{filter}].parquet   spectra
{output_root_fp}/{role}/{scope tag}/{aliases}_{min}-{max}[__{filter}].parquet                                        indicator, covariate
{output_root_fp}/compiled/{output_name}/{output_name}.parquet                                                         compiled
```

- The **scope tag** is the most specific one given: sampling_log > campaign > dataset. For all AI4SH
  samples it is `ai4sh`, for one site e.g. `ai4sh_dk_foulum`.
- An indicator or covariate list longer than 60 characters is cut and given an 8-character hash of the
  full list.
- `output_root_fp` is the AI4SH project's data folder, e.g. `./project_neospectra/data`.
- Set `output_sub_fp` and/or `output_name` to override the defaults.

**Filter part.** A class filtered selection gets `__<filter part>` appended to the default name: per
filter its abbreviation and entries, lower-cased, every character outside `a-z0-9.` replaced by `-`,
filters joined by `_`. Longer than 60 characters, it is cut and given an 8-character hash. Examples:

| Filter | Name part |
|---|---|
| `juxtaposition_array: ["furrow", "plant row"]` | `jx-furrow-plant-row` |
| `composition_array: ["individual"]` | `cp-individual` |
| `proximity_array: ["central", "peripheral"]` | `px-central-peripheral` |
| `composition_array` + `proximity_array` above | `cp-individual_px-central-peripheral` |

The indicator selection on [Select data][select_indicators] (`cec`, `clay`, 0–100 cm, furrow/plant row,
all sites) is saved as:

```
data/indicator/ai4sh/cec-clay_0-100__jx-furrow-plant-row.parquet
```

`output_suffix` replaces the automatic filter part. With a given `output_name` there is no filter part,
but an `output_suffix` is still appended (`__<suffix>`). `none` leaves it out. Default `default`.

## Columns

**Key columns**, in every output: `sample_id` (the join key; sample names are only unique within a
sampling log), `sample_name`, `campaign_tag`, `sampling_log_tag`, `latitude_dd`, `longitude_dd`,
`profile_min`, `profile_max`.

**Class columns**: one `class_<filter>` column per class filter, e.g. `class_juxtaposition`. The value is
the filter entry the sample matched (`furrow` or `plant row`).

**Data columns**: the spectral bands, indicators or covariates.

`campaign_tag` and `sampling_log_tag` let a model pooled over all sites be plotted or evaluated per site
and survey round. ML preprocessing and modelling treat key and `class_*` columns as metadata, never as
features.

## The companion JSON

Records the scope, the filters and the result. Shortened (the real file also has the `*_name` fields,
`covariate_array`, `covariate_rank`, `class_labels` and `n_samples`, the number of samples saved):

```json
{
  "role": "indicator",
  "dataset_tag": "ai4sh",
  "campaign_tag": "",
  "sampling_log_tag": "",
  "min_profile": 0,
  "max_profile": 100,
  "indicator_array": ["cec", "clay"],
  "indicator_units": {"cec": "cmol*kg^-1", "clay": "weight percent"},
  "data_range": {},
  "sample_filter": {"juxtaposition": ["furrow", "plant row"]},
  "sample_source": "",
  "class_columns": ["class_juxtaposition"],
  "output_name": "cec-clay_0-100__jx-furrow-plant-row"
}
```

With `harmonise` or `provision_array` (since 2026-12-29) the JSON also has `harmonise`, `harmonisation` (the method and unit translations that were applied, per indicator and source; each source has `analysis_method`, `unit`, `provision`, `n`, `unit_translation` and `method_translation`), `provision_array`, `provision_scope`, `provision_used` (samples per provision for each indicator) and three counts: `provision_competing_samples` (samples where two listed provisions report a common indicator), `provision_mixed_samples` (scope `indicator`: samples whose kept values come from two competing provisions) and `provision_incomplete_passed_over` (scope `sample`: samples where a higher-priority provision was passed over as less complete), see [Harmonisation of provisions][harmonise]. Example job: `ai4sh/project_db_crud_examples/process/select/select_zazari_wetlab_harmonised.json`.

`sample_filter` is the record of how the file was made (with `texture_classification` added when texture
is filtered). A selection made with [`sample_source`][sample_source] inherits the source's
`sample_filter`.

The companion JSON of a **compiled** dataset also has `column_blocks`, which columns hold what:

```json
"column_blocks": {
  "indicator": ["cec", "clay", "ca2+", "ec", "n-tot", "c-org", "ph-water"],
  "covariate": ["soil texture usda", "soil texture usda major group"],
  "spectra": ["wl_nm_1350", "…", "wl_nm_2500"]
}
```

[ML modeling][ml_model_covariates] reads the covariates from here (`covariate_array: ["all"]`). The whole
compiled companion JSON is described under [Compile dataframe][compiled_json].

## Indicator units

Different provisions and laboratories can record the same indicator in different units. The select
processes harmonise them at extraction, so every value in the saved `.parquet` is in one unit per
indicator.

**Where the target unit comes from**: the plot symbol set `targetfeaturesymbols`
([ML settings][ml_settings]), keyed by indicator alias, e.g.:

```json
"c-org": {
  "color": "dimgray",
  "alpha": 0.2,
  "label": "Organic carbon (C)",
  "unit": "native"
}
```

All indicators in the preset use `"unit": "native"`. Set `targetfeaturesymbols` to your own custom set (or
a JSON file path) instead of `"default"` to use your own per-indicator units. A new indicator gets a grey
placeholder symbol with `"unit": "native"` until you give it a real one. The same set drives the axis units and
colours of the [plots][plot_data].

**Two ways to set an indicator's `unit`:**

- `"native"`: keep the unit the DB recorded, no translation. If the DB has mixed native units for one
  indicator, the process prints a warning and uses the first one as the saved unit label. The values are
  left untouched, so check that this isn't silently mixing units.
- A specific unit name (e.g. `"percent"`): every record is translated via
  `observation_utility.unit_translate`. If the translation is missing, the process raises an error naming
  the project folder and the row to add to
  `ai4sh/import_data/utility/observation/excel/unit_translate.xlsx` (source unit, destination unit). Add
  the row, then re-run cell 1.2 (Load observation utilities) of [insert_ai4sh_data.ipynb][all_data].

**Combining selections**: if you compile selections from different provisions or sites, set the *same*
target unit for every indicator they share. Different analysis methods of the same indicator are handled by
`harmonise`, see [Harmonisation of provisions][harmonise].

**Where it ends up**: in the `.json`'s `indicator_units` and as column metadata in the `.parquet` (see
[Inspect the dataset](#inspect-the-dataset)). Nominal columns get the unit `class`.

## Invalid values

Two safety nets keep invalid values out of the models.

**Selection** (`_Screen_values` in `select.py`): every numeric indicator or covariate is checked after
unit translation. A value is set to missing if it is

- a missing-value code: `-9999`, `-999`, `-888` (`MISSING_VALUE_CODES`), or
- outside the physical range of its unit (`Valid_unit_range`): percent 0–100, permill 0–1000,
  `g*kg^-1` 0–1000, `mg*kg^-1` 0–1e6, pH 0–14, and no negative contents, concentrations,
  conductivities, lengths or areas.

Each removal is printed per indicator, e.g.
`⚠️  clay: <n> value(s) are missing codes or outside the valid range for weight percent, set to missing: [-999.0]`.

**Transformation** (`chemometrics.py`): log of values ≤ 0, square root of values < 0 and the reciprocal
of 0 give a missing value with a warning, instead of ±inf that crashes the plots.

## The previous dataframe (`.previous_dataframe`)

Every select process, `compile_dataset` and every ML preprocessing step appends a record to the hidden
file `.previous_dataframe` in the folder it saved to: process, time, note and file.

- The last record is **the previous dataframe**. Inspect reads it when `parquet_file` is empty, plot
  reads the latest selected file in it, and ML preprocessing reads it with `"dataframe": "previous"`.
  A notebook thus runs select → inspect → plot → preprocess without repeating file names.
- The earlier records are the folder's history, oldest first.
- Spectra, indicator and covariate folders each keep their own history.

Example (shortened):

```json
{
  "history": [
    {"process": "select_indicator_only", "created_at": "<timestamp>",
     "note": "indicator: <n> samples",
     "entries": [{"dataframe": "clay-c-org_0-20.parquet", "indicator": null, "regressor": null, "selector": null}]},
    {"process": "select_indicator_only", "created_at": "<timestamp>",
     "note": "indicator: <n> samples, filter {'landcover': ['cropland']}",
     "entries": [{"dataframe": "clay-c-org_0-20__lc-cropland.parquet", "indicator": null, "regressor": null, "selector": null}]}
  ]
}
```

Each record also holds the **provenance** of the step: the process parameters, the process file, every
settings set or file it read (set id and version, or file path, with sha256 and content), the software
versions and the git commit. A meancentring step, for example, records the colormap set it read:

```json
"provenance": {
  "process": "spectra_scaling",
  "parameters": {"project_root_fp": "./project_neospectra/data/compiled/neospectra_10nm",
                 "dataframe": "previous", "method": "meancentring", "colormap": "default"},
  "configs": {
    "db:ml_setting.parameter_set/spectra_plot/standard@1": {
      "set_id": "<id>", "category": "preset", "sha256": "…", "content": {"colormap": "jet"}}
  },
  "environment": {"python": "…", "scikit-learn": "…", "git_commit": "…", "git_dirty": false}
}
```

A [registered model][ml_predict] collects the parameter sets of all steps behind its input from these
records, and freezes them.

A folder without a `.previous_dataframe` has no history until a select runs there. Inspect then says
`ERROR: no .previous_dataframe found in ...`.

[Plot data][plot_data] picks the latest *selected* (not derived) file from the history. Without a
history it falls back to the newest file by date, and lists the others in a warning
(`Find_selected_parquet`). Derived (pre-processed) files are never candidates: a file is derived when its name has a pre-processing
suffix (`.olif`, `.mc`, `.snv.sg5.d1` …) or its companion JSON
has a non-empty `preprocessing_chain` (`Is_derived_parquet`). See [ML pre-processing 1][ml_preprocess].

## Inspect the dataset

`inspect_pandas_dataset` shows any `.parquet` along the pipeline: column names and units, a sample of the
data, and the dataframe's full size. With an empty `parquet_file` (or `none`/`previous`) it reads the
previous dataframe:

```json
{
  "process": [
    {
      "process": "inspect_pandas_dataset",
      "parameters": {
        "project_root_fp": "./project_neospectra/data/indicator/ai4sh",
        "parquet_file": "",
        "column_array": "",
        "max_rows": 10
      }
    }
  ]
}
```

It first names what it read, e.g.
`Previous: select_indicator_only — cec-clay_0-100__jx-furrow-plant-row.parquet (...)`. Give
`parquet_file` a file name to inspect a specific file.

| Parameter | Description |
|---|---|
| `project_root_fp` | Folder of the parquet file |
| `parquet_file` | File relative to `project_root_fp`; empty, `none` or `previous` reads `.previous_dataframe` |
| `column_array` | CSV list of columns to show; empty shows every column |
| `columns_units_data` | Show column names, units and data (default `true`) |
| `columns_data` | Show column names and data, without units |
| `columns_only` | Show only the column names |
| `columns_units_only` | Show only the column names and units |
| `max_rows` | Maximum number of rows to print; `0` lets Pandas decide (default) |
| `show_size` | Print the dataframe's full row/column count (default `true`) |

Set only one of the four `columns_*` views at a time. A name in `column_array` that isn't a column is
skipped with a warning, and the available columns are listed.

### Title line and several files in one job

Every entry's output starts with a blank line and the title `##### {file name} #####`. It is printed
first, so every entry gets one, also an entry that fails (unknown `project_root_fp`, missing file, or no
previous dataframe). An empty `parquet_file` (or `none`, `previous`) is titled
`##### previous dataframe #####`; the `Previous: …` line that follows names the file it resolved to.

A job file may list several `inspect_pandas_dataset` entries, one per file. They run in order, so the
outputs appear one after the other in one notebook cell, and the titles keep them apart. A made-up
example:

```json
{
  "process": [
    {
      "process": "inspect_pandas_dataset",
      "parameters": {
        "project_root_fp": "./project_x/data/identify",
        "parquet_file": "a.parquet"
      }
    },
    {
      "process": "inspect_pandas_dataset",
      "parameters": {
        "project_root_fp": "./project_x/data/identify",
        "parquet_file": "b.parquet"
      }
    }
  ]
}
```

Schematic of the output:

```
##### a.parquet #####
    (columns, units, data and size of a.parquet)

##### b.parquet #####
    (columns, units, data and size of b.parquet)
```

All other parameters take their defaults here: `columns_units_data` true, `max_rows` 0 and `show_size`
true. A real example is [section 5 of Enzymes vs eDNA, Part 2][enzyme_inspect], with seven files in one job.

## Compile

Joining several selections into one dataset (`compile_dataset`) has its own page:
[Compile dataframe][compile].

## Next step

[Plot data][plot_data]: look at the selection before preprocessing.

[select_data]: {{ site.baseurl }}/machine_learning/select_data/
[select_indicators]: {{ site.baseurl }}/machine_learning/select_data/#select-indicators
[sample_source]: {{ site.baseurl }}/machine_learning/select_data/#reuse-a-selections-samples-sample_source
[plot_data]: {{ site.baseurl }}/machine_learning/plot_data/
[all_data]: {{ site.baseurl }}/all_data/
[lucas_parquet]: https://xspatula.github.io/xspatula_lucas_docs/lucas_2009/machine_learning/parquet_files/
[ml_settings]: {{ site.baseurl }}/machine_learning/ml_settings/
[ml_predict]: {{ site.baseurl }}/machine_learning/ml_predict/
[ml_preprocess]: {{ site.baseurl }}/machine_learning/ml_preprocess1/
[chain_from]: {{ site.baseurl }}/machine_learning/ml_preprocess1/chain/#from-exploration-to-the-model
[pp1_range]: {{ site.baseurl }}/machine_learning/ml_preprocess1/range/
[ml_model_covariates]: {{ site.baseurl }}/machine_learning/ml_model/covariates/
[select_covariates]: {{ site.baseurl }}/machine_learning/select_data/#select-covariates
[compile]: {{ site.baseurl }}/machine_learning/compile/
[compiled_json]: {{ site.baseurl }}/machine_learning/compile/#the-compiled-companion-json
[enzyme_inspect]: {{ site.baseurl }}/project_digit_soil/enzyme_inspect/
[harmonise]: {{ site.baseurl }}/observation/harmonisation/
