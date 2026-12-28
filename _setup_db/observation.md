---
title: "Observation Schema"
layout: single
sidebar:
  nav: "setup_db"
excerpt: "The observation schema stores actual soil property data, organised hierarchically through data source, datasets, campaigns, sampling logs, samples and observations. All observation records depend on the observation_utility reference catalogues."
permalink: /setup_db/observation/
author_profile: false
date: 2026-03-31 08:00:00 +0200
last_modified_at: 2026-12-27 08:00:00 +0100
---

The `observation` schema stores actual soil property data. Data is organised in a strict hierarchy: an observation belongs to a sample, a sample belongs to a sampling log, a sampling log belongs to a campaign, a campaign belongs to a dataset. Every step in this chain must exist before the next can be created. All observation values link to reference records in `observation_utility`, and taxon-resolved records (macrofauna, eDNA ASVs) also to `organism_utility.taxon`.

## Process files

| File | Tables created | Description |
|---|---|---|
| `observation/data_source_v10_sql.json` | `data_source` | Simplified copy of `community.organisation` — passive data suppliers who need not be full system users |
| `observation/person_v10_sql.json` | `person` | Simplified copy of `community.user` with no login credentials — allows attributing data to non-registered persons (GDPR consideration) |
| `observation/dataset_v10_sql.json` | `dataset`, `dataset_meta`, `dataset_tag`, `dataset_method_tier`, `dataset_location`, `dataset_setting_system` | Top-level grouping of related data (e.g. LUCAS, AI4SoilHealth), with companion tables mirroring those of campaign |
| `observation/campaign_v10_sql.json` | `campaign`, `campaign_meta`, `campaign_tag`, `campaign_method_tier`, `campaign_location`, `campaign_provision`, `campaign_provision_depth_limit`, `campaign_setting_system` | Child of dataset; the place (territory and optional site) where data are collected |
| `observation/sampling_log_v10_sql.json` | `sampling_log`, `sampling_log_setting_system` | One sampling of a campaign at a given time (`datetime_tag`) — one or multiple samples taken with consistent methods over a period |
| `observation/sample_geolocation_v10_sql.json` | `geolocation` | Named spatial point (x/y, lat/lon, elevation, spatial reference). Note: file name and table name differ — the table is `geolocation`, not `sample_geolocation` |
| `observation/sample_v10_sql.json` | `sample`, `sample_juxtaposition`, `sample_profile`, `sample_geotag`, `sample_composition`, `sample_proximity` | An individual sample acquired under a sampling log, with companion tables for setting, depth profile, link to a `geolocation`, composition and proximity |
| `observation/sample_z_profile_v10_sql.json` | `sample_profile` | Stand-alone definition of the depth profile table (also created by `sample_v10_sql.json`); not in the pilot file |
| `observation/sample_image_v10_sql.json` | `sample_image`, `sample_image_orientation` | Image records associated with samples, plus their orientation metadata |
| `observation/observation_log_v10_sql.json` | `observation_log`, `observation_log_algorithm`, `observation_log_meta`, `observation_log_method_tier`, `observation_log_provision` | Links a sampling log directly to a provision; companion tables record the provenance of a calculated log, the logistics (preparation, preservation, storage, transportation), method-tier flags, and — since a log's main `provision_id` is one column — any additional provisions used |
| `observation/observation_v10_sql.json` | `observation`, `observation_temperature`, `observation_provision_serial_nr` | One observation event for a specific sample and provision, plus companion tables for temperature context and the specific provision serial number used |
| `observation/spectra_v10_sql.json` | `spectra_scan` | Spectral scan metadata — signal statistics, spectroscopy method, and quality flags linked to an observation |
| `observation/measurement_v10_sql.json` | `observation_measurement`, `observation_measurement_array`, `observation_classification` | Indicator values per observation (`observation_id`, `indicator_id`, `value`, `standard_deviation`, `n_repeat`, and the flags `below_dl` and `uncertain`, both default false — see [Below the detection limit]({{ site.baseurl }}/observation/insert_digitsoil/#below-the-detection-limit-dl) and [Negative values]({{ site.baseurl }}/observation/insert_digitsoil/#negative-values-absolute-and-uncertain)); `observation_measurement` is the table filled by `manage_observation`, the `_array` variant holds array values, and `observation_classification` holds nominal classes (`value_id` → `observation_utility.nominal_classification`). Bulk tables: audited on `UPDATE`/`DELETE` only |
| `observation/microbiometer_measurement_v10_sql.json` | `microbiometer_measurement` | Microbiometer carbon content measurements linked to an observation |
| `observation/infiltration_beerkan_v10_sql.json` | `infiltration_beerkan` | Raw BeerKan single-ring infiltration tests, one row per test: soil moisture and bulk density before and after, ring diameter, water volume and the infiltration time of each pour (`INTEGER[]`); replaces the former `infiltration_beerkan` and `infiltration_beerkan_time` (2026-12-16), see [Insert Beerkan raw infiltration data]({{ site.baseurl }}/observation/insert_beerkan_infiltration/) |
| `observation/slakes_v10_sql.json` | `app_aggregate_stability` | Aggregate stability measurements from the SLAKES app |
| `observation/macrofauna_v10_sql.json` | `monolith`, `macrofauna` | Excavated monoliths and the macrofauna counted in them; `macrofauna.taxon_id` references `organism_utility.taxon` |
| `observation/macrofauna_image_v10_sql.json` | `observation_utility.macrofauna_image_setting` | Image settings for automated macrofauna detection (note: created in the `observation_utility` schema although the file sits here) |
| `observation/edna_asv_v10_sql.json` | `edna_asv`, `edna_asv_abundance` | eDNA amplicon sequence variants and their abundance per observation — see below |
| `observation/edna_run_step_v10_sql.json` | `edna_run_step` | eDNA reads in/out per bioinformatics step per observation — see below |

## eDNA observation tables

eDNA metabarcoding results use the normal hierarchy — dataset → campaign → sampling log → observation log → observation. The 19 summary indicators per sample (richness, Shannon, Simpson, Pielou, Chao1, functional predictions) are ordinary indicator values in `observation_measurement`. What is new is the community composition — which organisms were found and how abundant they were — held in three dedicated tables:

| Table | Columns | Constraints | Description |
|---|---|---|---|
| `edna_asv` | `method_pipeline_id`, `asv_key`, `taxon_id`, `lineage`, `sequence`, `sequence_md5` | `UNIQUE (method_pipeline_id, asv_key)`; `sequence_md5` UNIQUE; index on `taxon_id` | One row per amplicon sequence variant (ASV) and pipeline. `taxon_id` is the deepest resolved taxon of the lineage |
| `edna_asv_abundance` | `observation_id`, `edna_asv_id`, `rel_abundance`, `read_count`, `raw_read_count` | PK `(observation_id, edna_asv_id)`; index on `edna_asv_id` | Abundance of an ASV in one observation. Only non-zero values are stored. `read_count` is the **rarefied** count; `raw_read_count` is empty until the lab delivers unrarefied counts |
| `edna_run_step` | `observation_id`, `method_pipeline_step_id`, `reads_in`, `reads_out` | PK `(observation_id, method_pipeline_step_id)` | Reads entering and leaving each bioinformatics step per observation (e.g. DADA2 denoising stats). Created but empty |

[![eDNA observation tables]({{ "/assets/media/observation/edna.png" | relative_url }})]({{ "/assets/media/observation/edna.png" | relative_url }})

All three are audited on `UPDATE` and `DELETE` only — the bulk `INSERT` of hundreds of thousands of abundance rows is not written to the audit log.

The *method* behind these results (primers, kits, software versions, reference databases, parameters) is not repeated per record — it is reached through `edna_asv.method_pipeline_id` → `observation_utility.method_pipeline` → `method_pipeline_step`. See [eDNA metabarcoding][setup_db_edna] for the full picture.

The `organism` folder also holds `observation_measurement_taxon_v10_sql.json`, which creates `observation.taxon_observation_measurement` (taxon-level indicator values). It is not in the pilot file and must be inserted as a utility beforehand — see [Organism][setup_db_organism].

## Table hierarchy

`sample` and `observation_log` are **siblings** — both children of `sampling_log`, not one
nested inside the other. This is needed because several different types of observations (each defined by its own `observation_log`) can be made on the same sample; it is also possible to repeat an observation of the same type on the same sample at a later time, again requiring a separate `observation_log`. To solve this in the database both `sample` and `observation_log` converge as parallel foreign keys on `observation`:

```
data_source
dataset (→ data_source)
  campaign (→ dataset)
    campaign_meta (→ campaign, observation_utility.*)
    campaign_tag (→ campaign)
    campaign_method_tier (→ campaign)
    campaign_location (→ campaign, utility.territory, observation_utility.spatial_reference)
    campaign_provision (→ campaign, observation_utility.provision)
    campaign_provision_depth_limit (→ campaign, observation_utility.provision)
    campaign_setting_system (→ campaign, observation_utility.setting_system)
    sampling_log (→ campaign)
      sample (→ sampling_log)                                    ─┐
        sample_geotag (→ sample, geolocation)                     │
      observation_log (→ sampling_log, observation_utility.provision)  ├─ siblings
        observation_log_algorithm / _meta / _method_tier / _provision (→ observation_log) ─┘

geolocation (→ observation_utility.spatial_reference)

observation (→ sample, observation_log, observation_utility.provision)
  observation_temperature, observation_provision_serial_nr (→ observation)
  observation_measurement (→ observation, observation_utility.indicator)
  observation_classification (→ observation, observation_utility.indicator, observation_utility.nominal_classification)
  edna_asv_abundance (→ observation, edna_asv)
    edna_asv (→ observation_utility.method_pipeline, organism_utility.taxon)
  edna_run_step (→ observation, observation_utility.method_pipeline_step)
```

See the diagram below for the same shape drawn visually.

[![Sample and observation_log both feed observation]({{ "/assets/media/observation/sampling_log.png" | relative_url }})]({{ "/assets/media/observation/sampling_log.png" | relative_url }})

{% capture notice-2 %}
## Key tables in detail

### dataset

A dataset is a coherent collection of data from one or more campaigns — for example, LUCAS 2009–2022 or the AI4SoilHealth project. Datasets are associated with a `data_source`.

Key columns: `id`, `data_source_id`, `name`, `alias`, `tag`, `status_code`.

### campaign

A campaign is a child of a dataset and represents a **place**: a territory and, optionally, a site. Each AI4SH pilot site is a separate campaign. The time of sampling is not part of the campaign; it belongs to the [sampling log](#sampling_log). For example, LUCAS 2009 and LUCAS 2015 are two sampling logs of the single campaign `lucas european union`.

Besides `name`, a campaign has a globally unique `tag`. Both are composed automatically from the dataset, the territory and the optional site (e.g. `ai4sh_se_loennstorp`), see [Automatic naming and tags]({{ "/setup_process/auto_naming/" | relative_url }}). A campaign has no `datetime_tag`.

The `campaign` table has seven companion meta tables:

- **campaign_meta** — abstract, DOI, URL, keywords, time series flag, license, taxonomic scope
- **campaign_tag** — free-text tags (substance or keyword), one row per tag — the junction-table replacement for what used to be array columns, see [Schema conventions]({{ "/setup_process/schema_conventions/" | relative_url }})
- **campaign_method_tier** — boolean flags for which method tiers (in-situ, in-home, in-lab, from-drone, from-satellite, etc.) are used in the campaign
- **campaign_location** — territory, site, geographic bounding box and spatial reference
- **campaign_provision** — which provisions (instrument+provider+method_tier combinations) are used
- **campaign_provision_depth_limit** (since 2026-12-26) — the provisions applied to the top layer only, see below
- **campaign_setting_system** — which setting systems (field, forest, lake, etc.) apply

#### campaign_provision_depth_limit

The provisions of a campaign that are applied to the top layer only (e.g. Beerkan infiltration, eDNA, enzymes, aggregate stability, microbiometer). A sample is in scope if its `profile_min = 0`, or if it has no profile. No row means the provision is applied at all depths.

| Column | Type | Meaning |
|---|---|---|
| `campaign_id` | INTEGER, FK → `observation.campaign (id)` | The campaign |
| `provision_id` | INTEGER, FK → `observation_utility.provision (id)` | The depth limited provision |
| `depth_limit` | INTEGER | Nominal depth (cm) of the top layer; a top sample with a deeper `profile_max` is flagged, not excluded |

- Primary key `(campaign_id, provision_id)`. Audited on `UPDATE` and `DELETE`.
- The foreign keys point to `campaign` and `provision`, not to `campaign_provision`, because the import does not guarantee that `campaign_provision` is written first. A limited provision that is not listed for its campaign is reported by [Check campaign provisions]({{ "/project_db_crud/check_campaign_provision/" | relative_url }}) instead.
- Defined in `setup/zzz/ai4sh/setup_db/json/observation/campaign_v10_sql.json`, right after `campaign_provision`. `setup_db` creates it on an existing database (the block has `overwrite: false`); run the audit cell afterwards.
- Filled from the `campaign.xlsx` columns `depth_limited_provision_array` and `depth_limit`, see [Manage campaign]({{ "/dataset_meta/manage_campaign/#depth-limited-provisions" | relative_url }}).

### sampling_log

A sampling log is one sampling of a campaign at a given time, covering one or multiple samples taken with consistent methods. It records the responsible person and time window, and a `datetime_tag` (`TEXT NOT NULL`: `YYYY`, `YYYYMM`, `YYYYMMDD` or `YYYYMMDDhhmmss`, `0` for no date) that is the time part of its name and tag. It also has a `display_name` and a `url` (e.g. the data release of the sampling year). Its `name` is unique within the campaign; its `tag` (`<campaign tag>_<datetime_tag>`, e.g. `ai4sh_se_loennstorp_2024`) is globally unique.

### sample and geolocation

`sample` represents an individual physical sample. `geolocation` is a named spatial point (x/y, latitude/longitude, elevation, spatial reference), and `sample_geotag` links a sample to one. Decoupled from `sample` so that non-geolocated samples are still representable, and so that several samples (e.g. depths) can share one point.

### observation_log and observation

`observation_log` links directly to `sampling_log` (not to `sample`) and to a provision (instrument + service + method tier); its companion tables record the sample handling chain (preparation, preservation, storage, transportation via `observation_log_meta`), method-tier flags, and any additional provisions used beyond the log's own `provision_id`. Its `tag` (`<sampling log tag>@<provision tag>`, plus `.<preparation alias>` and `.<rescan nr>` when given) is unique per sampling log.

`sample` and `observation_log` are **siblings**, both children of `sampling_log` — `observation_log` is not a child of `sample`. `observation` itself carries three foreign keys — `sample_id`, `observation_log_id`, and `provision_id` — converging both branches: it's the actual numeric or text result for a specific sample, recorded under a specific observation log, from a specific provision. There is no `provision_indicator` column on `observation` itself; which indicator a value represents is determined by the `provision_id` in context of that provision's registered `provision_indicator` records.


### Measured and calculated observations

Some observations are calculated by an algorithm from other observations, e.g. BEST from the Beerkan tests, or euptfv2 from texture and soil properties. The design:

- **Calculated values are stored in the same table** as measured ones (`observation_measurement`), so all searches, summaries and ML selections work unchanged.
- **A provenance row at observation-log level** (`observation_log_algorithm`) is what makes a log calculated. **No row means a measured log.**
- **The user iterates on files first.** The calculating processes write import files; nothing reaches the database before they are inserted.
- **Calculated results can be replaced** when the calculation is re-run, with `insert_tabular_data` `replace_calculated` ([Insert][insert_replace]). Measured data cannot.
- A value may carry a **standard deviation** (`observation_measurement.standard_deviation`), written as `value±sd` in the import file, see [The `@` prefix][at_sd].

#### observation_log_algorithm

| Column | Type | Meaning |
|---|---|---|
| `observation_log_id` | INTEGER, PK, FK → `observation.observation_log (id)` ON DELETE CASCADE | The calculated log |
| `algorithm_software` | TEXT | e.g. `xspatula` |
| `algorithm_version` | TEXT | The git short hash of the code; `-modified` is appended when `src/` had uncommitted changes |
| `algorithm_settings` | JSONB | Settings and inputs of the run, as in the sidecar json of the calculating process |
| `calculated_at` | TIMESTAMPTZ, default `now()` | |

- Defined in `setup/zzz/ai4sh/setup_db/json/observation/observation_log_v10_sql.json`. Audited on `UPDATE` and `DELETE`.
- Filled by `manage_observation_log` from the columns `algorithm_software`, `algorithm_version` and `algorithm_settings` of an observation-log import file, see [Observation processes][obs_processes]. The calculating processes write these columns; users do not type them.

Which logs are calculated, and with what:

```sql
SELECT L.name, A.algorithm_software, A.algorithm_version,
       A.algorithm_settings->'settings'->>'variant' AS variant
FROM observation.observation_log_algorithm A
JOIN observation.observation_log L ON L.id = A.observation_log_id;
```

### Spectral data

Spectral scans are a different shape from a regular scalar observation — one row holds a whole
signal array, not a single value:

- **spectra_scan** — `signal_mean` and `signal_standard_deviation` array columns plus
  `spectroscopy_method_id`, linked directly to `observation`. Covers the FOSS DS2500,
  Neospectra, FTIR, and LIBS instrument families documented in the [Spectra]({{ "/spectra/" | relative_url }})
  collection.

### Specialised observation tables

Additional tables cover other non-standard observation types:

- **infiltration_beerkan** — raw BeerKan ring infiltration tests, one row per test with the pour times as an array
- **monolith** and **macrofauna** — excavated monoliths and macrofauna counts and biomass, resolved to `organism_utility.taxon`
- **observation_measurement** — indicator values per observation, for all scalar results (wet chemistry, eDNA summary indicators etc.)
- **observation_classification** — nominal classes per observation and indicator (e.g. a soil texture class), referencing `observation_utility.nominal_classification`
- **edna_asv**, **edna_asv_abundance**, **edna_run_step** — eDNA metabarcoding community composition, see [eDNA observation tables](#edna-observation-tables) above

[insert_replace]: {{ site.baseurl }}/setup_process/insert/#replacing-calculated-results-replace_calculated
[at_sd]: {{ site.baseurl }}/observation/#observation-values-the--prefix
[obs_processes]: {{ site.baseurl }}/setup_process/observation/#manage_observation_log-and-manage_observation
{% endcapture %}

<div class="notice">{{ notice-2 | markdownify }}</div>

[setup_db_observation_utility]: {{ site.baseurl }}/setup_db/observation_utility/
[setup_process_observation]: {{ site.baseurl }}/setup_process/observation/
[setup_process_schema_conventions]: {{ site.baseurl }}/setup_process/schema_conventions/
[spectra]: {{ site.baseurl }}/spectra/
[setup_db_edna]: {{ site.baseurl }}/setup_db/edna_metabarcoding/
[setup_db_organism]: {{ site.baseurl }}/setup_db/organism/
