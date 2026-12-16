---
title: "Utility Schema"
layout: single
sidebar:
  nav: "setup_db"
excerpt: "The utility schema holds general support tables used across the entire AI4SH database. It is a default Xspatula framework schema and is required by the community schema."
permalink: /setup_db/utility/
author_profile: false
date: 2026-03-31 08:00:00 +0200
last_modified_at: 2026-12-16 08:00:00 +0100
---

The `utility` schema holds general support tables shared across the entire database. It is one of the default Xspatula framework schemas and must be populated before the `community` schema, because the `community.user` table references `utility.territory`.

## Process files

Two process files create the utility schema content:

| File | Purpose |
|---|---|
| `utility/utility_v10_sql.json` | Creates the utility tables |
| `utility/territory_v10_sql.json` | Inserts territory reference records |

## Tables

### territory

The `territory` table holds country/territory codes used as reference data for users and observations. It provides a standardised way to associate any record with a geographic territory without duplicating geographic metadata in every table.

Key columns:

| Column | Type | Description |
|---|---|---|
| `id` | SERIAL | Primary key |
| `name` | TEXT | territory name in small letters |
| `display_name` | TEXT | Territory name to display |
| `iso_code_a2` | TEXT | Territory iso code (or equivalent) |
| `iso_code_a2_ext` | TEXT | Territory iso code or extended iso-code (or equivalent) |

The `territory_v10_sql.json` file pre-loads standard territory records so that the community user table can immediately reference valid territory IDs.

### foreign_key

When a process requires a foreign key (fk), the default parameter for identifying a foreign key includes a double underscore:

```
source_table_name__fk-table_fk-column
```

For example, to find the foreign key for the column _dataset_id_, the parameter:

```
"dataset_id__dataset_name": "AI4SH"
```

will search the table _dataset_ column _name_ (and _alias_ for tables with an alias column) for the value _AI4SH_ and return the _id_ of that records, and the _id_ will be used as the foreign key. This syntax is not possible to use in all cases, for instance when a process requires more than one foreign key from the same destination table.

#### How the target table is found

`_Check_get_foreign_key` (`src/postgres/pg_common.py`) finds the table of a key `<x>_id__<y>` in three steps (since 2026-12-16):

1. **From the prefix**: `observation_log_id__observation_log_name` → table `observation_log`.
2. **From the suffix**, when the prefix holds a role and is not a table: `dst_unit_id__unit_name`, `bulk_density_unit_id__unit_name`, `ring_diameter_unit_id__unit_name` → table `unit`; `parent_landuse_id__landuse_alias` → table `landuse`. The trailing `_<column>` is dropped, and the longest name that is an existing table wins.
3. **From `utility.foreign_key`**, for keys whose suffix names no table.

In steps 1 and 2 the value is searched in all unique text columns of the table (e.g. `name`, `alias`, `tag`), then as a composed name. The column part of the key (`_name`, `_alias`) does not choose the column: `parent_landuse_id__landuse_alias` also matches a land use name. The column part matters only in [auto naming][auto_naming] concat rules, where e.g. `provision_id__provision_tag` returns the tag of the record found. If the table is found but the value is not in it, the lookup stops with a warning that names the table and the searched columns; the later steps are not tried.

A role-prefixed key, i.e. `<role>_<table>_id__<table>_<column>`, therefore needs **no** row in `foreign_key.xlsx`. The `foreign_key` table is still needed when neither the prefix nor the suffix names a table.

Key columns:

| Column | Type | Description |
|---|---|---|
| `foreign_key` | TEXT | Primary key |
| `dst_schema` | TEXT | The schema where the foreign key is found |
| `dst_table` | TEXT | The table where the foreign key is found |
| `dst_search_column` | TEXT | The column where the foreign key is found |
| `dst_alt_search_column` | TEXT | Alternative columns where the foreign key is found |

The rows for the self references of the ranked land classifications in `landscape_utility` (see [Landscape schema][setup_db_landscape]) and for `src_unit_id` / `dst_unit_id` are still in `foreign_key.xlsx`. Since the suffix lookup (step 2) they are no longer needed for keys written as `parent_landcover_id__landcover_alias` or `dst_unit_id__unit_name`, but they do no harm:

| `foreign_key` | `dst_schema` | `dst_table` | `dst_search_column` | `dst_alt_search_column` |
|---|---|---|---|---|
| `parent_landcover_id` | `landscape_utility` | `landcover` | `alias` | `tag` |
| `parent_landuse_id` | `landscape_utility` | `landuse` | `alias` | `tag` |
| `src_unit_id`, `dst_unit_id` | `observation_utility` | `unit` | `name` | `alias` |

#### Empty and unresolved values

When a record is imported, each foreign key parameter is resolved to an id (`_Convert_id_code` in `src/postgres/pg_common.py`):

- An empty `parent_*` key (e.g. the parent of a land cover order, the top rank) is inserted as NULL.
- Every other empty foreign key resolves to id `0`, the "none" row of catalogues such as `observation_utility.setting_system` (`0`, `no setting`).
- A value that is not found stops that record with `❌ ERROR Can not find foreign key value <value> for <parameter>`. Earlier, the unresolved key reached the INSERT and Postgres reported a confusing `column "..." does not exist`.

See [Foreign key][core_foreign_key] in the core documentation for the general rules.

## Role in the database

The utility schema is referenced by:

- `community.user` — links users to a territory
- `observation.campaign_location` — territory, site and geographic extent of a campaign
- Potentially any other table that needs geographic context
- Any process where the foreign_key definition does not adhere to standard syntax

For the full table specification of the default utility schema, see the [core framework documentation][setup_core_db_docs_schemas].

[setup_core_db_docs_schemas]: https://xspatula.github.io/xspatula_core_docs/setup_db/schemas_tables/
[setup_db_landscape]: {{ site.baseurl }}/setup_db/landscape/
[core_foreign_key]: https://xspatula.github.io/xspatula_core_docs/setup_db/foreign_key/
[auto_naming]: {{ site.baseurl }}/setup_process/auto_naming/
