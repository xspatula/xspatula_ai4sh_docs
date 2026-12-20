---
title: "Enzymes vs eDNA: Select Data"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Block 1 of enzyme_edna_correlation.ipynb selects the enzyme activity rates, the eDNA diversity and functional indexes, and the eDNA ASV abundances (new process select_edna_asv, long format) for the correlations."
permalink: /project_digit_soil/enzyme_edna_select/
author_profile: false
date: 2026-12-18 07:00:00 +0100
last_modified_at: 2026-12-18 07:00:00 +0100
---

Block 1 of `ai4sh/project_digit_soil/enzyme_edna_correlation.ipynb` selects the three inputs of the [correlations][correlation]. It has three select cells. Each writes a Parquet file and a companion JSON under `ai4sh/project_digit_soil/data/`.

| Cell | Process | Job file | Output |
|---|---|---|---|
| 1.1 Enzyme activity (BOB) | `select_observations` | `process/select/select_bob_observations.json` | `bob_enzymes`, `bob_enzymes_good` |
| 1.2 eDNA diversity and functional indexes | `select_indicator_only` | `process/select/select_edna_indexes.json` | `edna_indexes_0-100` |
| 1.3 eDNA ASV abundances | `select_edna_asv` (new) | `process/select/select_edna_asv.json` | `asv_prokaryotes_0-100`, `asv_fungi_0-100` |

Every run cell starts with the line `#%%script false --no-raise-error`. As delivered, the line is commented out (`#`) and the cell runs. Remove the `#` to skip a cell, e.g. a selection whose Parquet file already exists.

## 1.1 Enzyme activity

This cell uses the existing process [select_observations][select_observations] with the job `process/select/select_bob_observations.json`, the same job as in `instrument_bias.ipynb` (see [Instrument bias][intro]). If you have already run it there, rerun it only if the database has changed.

- The five rates are the `leu`, `gla`, `gls`, `pho` and `xyl activity rate`.
- The correlations use `bob_enzymes_good`, which leaves out values below the detection limit and uncertain values (`exclude_below_dl`, `exclude_uncertain`). To keep them, set `target_dataframe` to `bob_enzymes` in the correlation jobs.
- `select_observations` gives one row per observation. The replicates are averaged per sample later, in the correlation step.

## 1.2 eDNA diversity and functional indexes

This cell uses the existing process `select_indicator_only` (see [Select data][select_data]) with the job `process/select/select_edna_indexes.json`. It writes one wide file, one row per sample, `data/indicator/ai4sh/edna_indexes_0-100.parquet`, with 19 indicators:

| Group | Prokaryotes | Fungi |
|---|---|---|
| Alpha diversity (6 per kingdom) | observed richness, chao1 estimated richness, dominance, Pielou evenness, Shannon diversity, Simpson diversity | the same six |
| Functional prediction | chemoheterotrophy, human pathogens all, nitrogen fixation | ectomycorrhizal fungi, arbuscular mycorrhizal fungi, fungal saprotrophs, fungal plant pathogens |

These are ordinary indicators in `observation.observation_measurement`. Each column name is the full indicator name, e.g. `prokaryotes alpha shannon diversity` or `fungi functional prediction fungal saprotrophs`. This is what lets the correlation jobs pick a group with a glob pattern such as `fungi alpha *`.

The job sets `min_profile` 0, `max_profile` 100 and `aggregate: average`.

## 1.3 eDNA ASV abundances: `select_edna_asv`

A new process, `select_edna_asv` (root `select_data`, stratum 1). It selects the eDNA ASV (amplicon sequence variant) abundances of one method pipeline for the samples in scope.

**Definition**: `setup/zzz/ai4sh/setup_processes/json/select/select_edna_asv_v10_sql.json`<br>
**Code** (in `xspatula_ai4sh`): `src/ai4sh/select_edna.py` (`Select_edna_mixin`); database query `_Retrieve_edna_asv_for_scope` in `src/postgres/pg_ai4sh.py`

### Job file

`ai4sh/project_digit_soil/process/select/select_edna_asv.json` has two blocks, one per method pipeline. The second block is the same as the first, with `"method_pipeline": "ai4sh-its"` (fungi) and `"output_name": "asv_fungi_0-100"`:

```json
{
  "process": [
    {
      "process": "select_edna_asv",
      "overwrite": true,
      "parameters": {
        "dataset": "ai4sh",
        "campaign": "",
        "sampling_log": "",
        "min_profile": 0,
        "max_profile": 100,
        "method_pipeline": "ai4sh-16s",
        "observation_log_array": "",
        "output_root_fp": "./project_digit_soil/data",
        "output_name": "asv_prokaryotes_0-100"
      }
    }
  ]
}
```

The files are saved as `data/edna_asv/ai4sh-16s/ai4sh/asv_prokaryotes_0-100.parquet` and `data/edna_asv/ai4sh-its/ai4sh/asv_fungi_0-100.parquet`, each with a companion `.json`.

### Parameters

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `dataset` | text | (required) | Name, tag or alias of the dataset |
| `campaign` | text | empty | Optional: restrict to one campaign of the dataset |
| `sampling_log` | text | empty | Optional: restrict to one sampling log |
| `sample_array` | array | empty | Optional: restrict to a list of sample names (the output sub path then ends with `sample_select`) |
| `min_profile` | integer | 0 | Samples with `profile_min` shallower than this (cm) are excluded |
| `max_profile` | integer | 20 | Samples with `profile_max` deeper than this (cm) are excluded |
| `method_pipeline` | text | (required) | Method pipeline of the ASVs (`observation_utility.method_pipeline`), e.g. `ai4sh-16s` (prokaryotes) or `ai4sh-its` (fungi) |
| `observation_log_array` | array | empty | Optional: observation logs (names or tags) to take the observations from |
| `sample_source` | text | empty | Optional: a saved selection (Parquet, relative to the project root) whose samples are reused |
| `output_root_fp` | text | `./data` | Root folder (relative to the project root) |
| `output_sub_fp` | text | `default` | Sub path; `default` = `edna_asv/{method pipeline}/{scope tag}` |
| `output_name` | text | `default` | File name; `default` = `asv_{method pipeline}_{min_profile}-{max_profile}` |

With the defaults, the file path is `{output_root_fp}/edna_asv/{pipeline}/{scope tag}/asv_{pipeline}_{min}-{max}.parquet`. The project job sets its own `output_name`.

### Long format, and why

The file has one row per observation and ASV, and only for the ASVs actually recorded in that observation:

| Column | Content |
|---|---|
| `observation_id`, `sample_id`, `sample_name`, `sampling_log_tag`, `observation_log_tag`, `profile_min`, `profile_max` | Sample keys |
| `asv_key` | ASV identifier |
| `lineage` | Taxonomy from kingdom to species, e.g. <code>k__…&#124;p__…&#124;…&#124;g__…&#124;s__…</code> |
| `rel_abundance` | Relative abundance in the observation (fraction) |
| `read_count`, `raw_read_count` | Rarefied and raw read counts |

A wide table, with one row per sample and one column per ASV, would have tens of thousands or more columns for prokaryotes, and almost every cell would be zero. The long table holds only the recorded abundances.

The work that depends on the analysis is therefore done when the file is read, by [correlate_features][correlation]: summing to a taxon rank, the prevalence filter, the centred log-ratio, and averaging replicate observations per sample. One selection serves every taxon rank and every filter.

### Companion JSON

Besides the scope and the parameters, the companion JSON holds:

- `role: edna_asv` and `format: long`. `correlate_features` uses `role` to recognise an ASV file.
- `method_pipeline` and its version.
- Counts of rows, observations, samples, samples with replicates and ASVs.
- `rel_abundance_sum_range`: the smallest and largest sum of `rel_abundance` per observation. This is a sanity check. Each sum should be about 1, which shows that all ASVs of each observation are stored. The same range is printed when the cell runs.

## Results

The results will be published later.

## Next step

[Enzymes vs eDNA: correlations][correlation]

[intro]: {{ site.baseurl }}/project_digit_soil/instrument_bias/
[select_observations]: {{ site.baseurl }}/project_digit_soil/select_observations/
[select_data]: {{ site.baseurl }}/machine_learning/select_data/
[correlation]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_correlation/
