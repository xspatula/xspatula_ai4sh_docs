---
title: "Insert Process"
layout: single
sidebar:
  nav: "setup_processes"
excerpt: "insert_tabular_data collapses the translate-then-manage 2-step route into one notebook cell: it reads a spreadsheet and applies it to the database immediately. INSERT-only by default; replace_calculated replaces the measurements of calculated observation logs."
permalink: /setup_process/insert/
author_profile: false
date: 2026-08-21 08:00:00 +0200
last_modified_at: 2026-12-27 08:00:00 +0100
---

`insert_tabular_data` is a single-step alternative to the [translate][setup_process_translate] process: it reads a spreadsheet and inserts its rows into the database in one notebook cell, with no manual pilot-file hand-off. It's registered under the same `translate_data` root as `translate_tabular_data`, and shares the same 3 parameters — but where `translate_tabular_data` only ever writes a JSON file, `insert_tabular_data` writes that file and then immediately applies it to the database.

## Process file

**File**: `./setup/zzz/ai4sh/setup_processes/json/translate/insert_tabular_data_v10_sql.json`

## Registered process

### insert_tabular_data

```json
{
  "process": [
    {
      "process": "add_process",
      "overwrite": false,
      "parameters": {
        "root_process": "translate_data",
        "process": "insert_tabular_data",
        "min_user_stratum": 3,
        "title": "Insert tabular data from spreadsheet directly into the database",
        "label": "Translate tabular data recorded as csv or excel files to xSpatula json command process files, and immediately apply them to the database in one step."
      },
      "nodes": [
        {
          "parent": "process",
          "element": "parameters",
          "parameter": [
            {
              "parameter": "process",
              "parameter_type": "text",
              "required": true,
              "default_value": "",
              "hint": "The target process."
            },
            {
              "parameter": "tabular_data_path",
              "parameter_type": "text",
              "required": true,
              "default_value": "",
              "hint": "Absolute or relative path of the spreadsheet source data"
            },
            {
              "parameter": "dst_path",
              "parameter_type": "text",
              "required": true,
              "default_value": "",
              "hint": "Absolute or relative destination path for writing the staging json process file"
            },
            {
              "parameter": "replace_calculated",
              "parameter_type": "boolean",
              "required": false,
              "default_value": false,
              "hint": "For calculated results (observation logs with a provenance row in observation_log_algorithm, e.g. BEST, euptfv2): true updates existing records and replaces the measurements of every observation in the file (values, standard deviations, flags), so a re-run can be stored again. Measured logs keep insert-only measurements; use only on calculated result files"
            }
          ]
        }
      ]
    }
  ]
}
```

Registered right after `translate_tabular_data_v10_sql.json` in the pilot list, under a
`### IMPORT DATA ###` section header.

## Parameters

### General parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `process` | text | yes | The target process that the row data is applied through (e.g. `manage_territory`) |
| `tabular_data_path` | text | yes | Path to the source CSV or Excel file — resolved relative to the project root, see [Path resolution][setup_process_path_resolution] |
| `dst_path` | text | yes | Destination path for the generated **staging** JSON file — resolved relative to the project root, see [Path resolution][setup_process_path_resolution] |
| `replace_calculated` | boolean | no (default `false`) | Rows may update existing records, and the measurements of every observation of a **calculated** log in the file are replaced, see [Replacing calculated results](#replacing-calculated-results-replace_calculated) |

### eDNA metabarcoding parameters

Three optional parameters are used only when the target `process` is one of the bulk eDNA loaders:

| Parameter | Type | Required | Target process | Description |
|---|---|---|---|---|
| `taxonomy_reference` | text | no | `manage_taxon` | Default taxonomy reference name (e.g. `silva`); overridden per row by a `taxonomy_reference` column |
| `taxonomy_reference_version` | text | no (default `unspecified`) | `manage_taxon` | Default taxonomy reference version; overridden per row by a `taxonomy_reference_version` column |
| `method_pipeline` | text | no | `manage_edna_asv` | Name of the `method_pipeline` that produced the ASVs (e.g. `ai4sh-16s`) |

**Side note:**
For `manage_taxon` and `manage_edna_asv` the output is not one process call per row. The tabular file is converted into a canonical CSV (lineages or abundances) under `dst_path`, and the generated process call points to that CSV. The target process then loads it with PostgreSQL `COPY`. See [Organism utility processes][setup_process_organism_utility] and [Observation processes][setup_process_observation].
{: .notice}

## How it works

When `insert_tabular_data` is called, the framework:

1. Reads the tabular source file (CSV or Excel) at `tabular_data_path` — identical to `translate_tabular_data`. Leading and trailing white space is stripped from the headers and text cells (since 2026-12-16), so a stray blank such as `infiltration depth ` no longer breaks a foreign key lookup. In `@` columns of a `manage_observation` file, `<DL` and `<value` mark values below the detection limit, and a leading `?` (e.g. `?4.61`, `?<DL`) marks an uncertain value, see [Load observation data]({{ site.baseurl }}/observation/).
2. Writes a staging JSON file to `dst_path`, one process call per row — identical in shape to `translate_tabular_data`'s output, but this file is a **debug/audit trail, not something you're meant to hand-edit**. That's the key difference from the 2-step route: there, the generated JSON is the thing you're expected to inspect or fix by hand before it's applied; here, it's applied immediately, before you'd ever get the chance.
3. **Immediately** loads and applies that staging file to the database, row by row, calling the same underlying insert logic the 2-step route's `manage_<table>` processes use — no separate cell, no pilot-file hand-off.
4. By default every row is generated with `overwrite: false, delete: false`, as the 2-step route's generated JSON always is. The `overwrite` of the process block in the job file does not change this: it only allows the staging file to be rewritten. So **by default the route is INSERT-only**: if a row already exists (matched on its natural key, the same lookup the manage step uses), it is silently left alone, never updated, never duplicated. Re-running the same insert cell twice is safe. The one exception is `replace_calculated`, below.

## Array cells in an import xlsx

Some columns hold several values in one cell, e.g. the pour times `water_unit_infiltration_time_seconds_array` of a [Beerkan test][beerkan_import], or the provisions of a campaign (`provision_id__provision_name_array`, `depth_limited_provision_array`). A wrongly typed array cell makes the whole row fail, and Excel produces such cells silently.

**Rules for an array cell:**

- **Format the cell as Text before typing.** In a General cell Excel may turn `106,204` into the number 106204, because some locales read the comma as a thousands separator. A lone `3600` in a General cell becomes a number too.
- **Commas only.** No spaces, semicolons or dots between the values, and no `{ }`: the import adds them.
- **The values must fit the database column.** `water_unit_infiltration_time_seconds_array` is `INTEGER[]`, so whole seconds: `3.7` or `18.22.25` make the row fail with `invalid input syntax for type integer`.
- **Order matters for ordered series.** One value per pour, in pour order. A single value is fine.

| Cell | Result |
|---|---|
| `31,55,79,83,89,79` (Text) | ✅ 6 pours |
| `3600` (Text) | ✅ 1 pour |
| `106,204` (General) | ❌ may become the number 106204 |
| `31, 55; 79` | ❌ semicolon |
| `18.22.25` | ❌ not an integer |

**How the import splits an array cell** (`Split_arrays` in `src/ai4sh/import_data/import_data.py`):

- The cell is split on commas.
- A metadata-driven array (one with `array_column` in its parameter definition, e.g. `depth_limited_provision_array`) gives one database row per value. Since 2026-12-26 the scalar values of the same table are copied into each row: that is how the campaign's `depth_limit` reaches every row of `campaign_provision_depth_limit`.
- An empty array cell writes no rows.

## Replacing calculated results (`replace_calculated`)

Some observation logs are calculated by an algorithm from other observations, e.g. BEST from the Beerkan tests or euptfv2 from texture. Such a log has a provenance row in `observation.observation_log_algorithm`, see [Measured and calculated observations][db_calculated]. A calculation is re-run whenever its settings change. A plain insert would silently skip every measurement that already exists, so a re-run would never reach the database. `replace_calculated: true` solves this:

- The staged rows get `overwrite: true`, so existing records (observation log, provenance, observation) are updated.
- For an observation whose log has a provenance row, its existing scalar measurements (`observation_measurement`) are deleted, then the file's values are inserted. New values, standard deviations and flags are stored, and indicators a re-run no longer gives do not linger. The deletes are recorded by the audit triggers.
- **One transaction per observation.** The delete and the inserts of one calculated observation are committed together. If an insert fails, the transaction is rolled back, the old measurements are kept and an error is reported.
- **Once per run.** Each observation is replaced once per run, i.e. per notebook cell run, over all stacked processes of the job (the set is kept on the database session). A second row for the same observation adds to the first instead of deleting it.
- **Measured logs keep insert-only measurements**, even with the flag.

Use `replace_calculated` only on the result files of calculating processes (`calculate_best_infiltration`, `soil_water_capacity`). With the flag the other records of the file (observation log, observation) are updated, whatever their kind.
{: .notice--warning}

With overwrite, a table whose supplied columns are all key columns (e.g. `observation_provision_serial_nr`) has nothing to update. Since 2026-12-27 it is left unchanged without an error; before, it was reported as a failed update.

Tested on a copy of the database (Lönnstorp): the insert was run twice, the measurement counts were unchanged and the audit held the replaced rows. The job is section 3 of [Soil water capacity][swc_store].

## When to use

Use `insert_tabular_data` when you just want a spreadsheet's rows in the database and don't need to inspect or edit the generated JSON, and don't need to `UPDATE` an existing record (except calculated results, with `replace_calculated`).

Use `translate_tabular_data` plus a separate manage step (the existing 2-step route, see [Translate][setup_process_translate]) when you need to:

- `UPDATE` existing measured records (`insert_tabular_data` is INSERT-only for them)
- Load from a JSON source that has no spreadsheet at all
- Manually inspect or edit the generated JSON before it's applied — e.g. to fix a bad row without touching the source spreadsheet

## Access level

Minimum user stratum: 3

[setup_process_translate]: {{ site.baseurl }}/setup_process/translate/
[beerkan_import]: {{ site.baseurl }}/observation/insert_beerkan_infiltration/
[setup_process_path_resolution]: {{ site.baseurl }}/setup_process/path_resolution/
[setup_process_organism_utility]: {{ site.baseurl }}/setup_process/organism_utility/
[setup_process_observation]: {{ site.baseurl }}/setup_process/observation/
[db_calculated]: {{ site.baseurl }}/setup_db/observation/#measured-and-calculated-observations
[swc_store]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#cell-3-store-the-results-in-the-database
