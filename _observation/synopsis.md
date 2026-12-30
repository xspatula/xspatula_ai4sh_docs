---
title: "Load Observation Data"
layout: single
sidebar:
  nav: "observation"
  nav2: "loading_data"
excerpt: "Block 3.2 of the loading notebook: all AI4SH observations except spectra and eDNA — wet laboratory, enzymatic activity, soil cylinder, infiltration, microbiometer and aggregate stability. Every source is loaded the same way, with an observation log and a table of indicator values."
permalink: /observation/
author_profile: false
date: 2026-06-10 08:00:00 +0200
last_modified_at: 2026-12-30 20:40:00 +0100
---

This collection covers block **3.2** of the single loading notebook (see [Load all data][all_data]): all AI4SH observations except spectra and eDNA. Spectra need spectrometer records and signal arrays, and eDNA needs taxa and method pipelines, so they have their own collections ([Load spectral data][spectra], [Load eDNA data][edna]). Everything in block 3.2 is a set of indicator values per sample, and every source is loaded the same way.

```
./ai4sh/import_data/insert_ai4sh_data.ipynb   block 3.2, cells 3.2.1–3.2.13
```

## One pattern for all sources

Each cell runs one process file with two (or more) `insert_tabular_data` entries — see [Insert process][setup_process_insert]:

1. **Observation log** — `manage_observation_log` reads an Excel file with one row per sampling log, linking it to the provision (instrument, kit, app or laboratory) and recording the sample handling (preparation, preservation, storage, transportation). The observation log name is composed automatically as `<sampling log>@<provision>`, followed by `#<preparation alias>` (and `#<rescan nr>`) unless the preparation is `none`, see [Automatic naming and tags][auto_naming].
2. **Observations** — `manage_observation` reads an Excel file with one row per sample (or subsample). The identifier columns name the observation log and the sample; every column starting with `@` is an indicator value, e.g. `@ph-h2o`. Each `@` column must match an indicator registered for that provision in `observation_utility.provision_indicator`, see [the `@` prefix](#observation-values-the--prefix).

The observation log must be loaded first, as the observation rows reference it by name. Both are INSERT-only and safe to re-run. The `@` convention and all columns are described in detail for Agrolab on [Translate Agrolab data][translate_agrolab]; the other sources only differ in folder, provision and indicators.

When the same indicator comes from two laboratories (e.g. Agrolab and i-bec at gr-zazari 2025), the values are put on one method and unit before they are combined, see [Harmonisation of provisions]({{ site.baseurl }}/observation/harmonisation/).

Soil texture classes are derived during any observation load whose provision has texture fractions and registered texture indicators — see [Derived soil texture classes](#derived-soil-texture-classes).

## Cells in block 3.2

{% capture notice-2 %}
| Cell | Source | Provision | Indicators | Page |
|---|---|---|---|---|
| 3.2.1 | Agrolab wet laboratory | `ai4sh-agrolab` | 15 (pH, EC, organic C, total N, cations, CEC, P, texture fractions) | [Insert Agrolab data]({{ site.baseurl }}/observation/insert_agrolab/) |
| 3.2.3 | i-bec (Interbalkan Environment Center) wet laboratory, gr-zazari 2025 | `ai4sh-ibec` | pH, EC (stored as `ec-e`, but probably 1:2, see [harmonisation]({{ site.baseurl }}/observation/harmonisation/#ec-saturated-paste-is-not-ec-15)), organic C, total N, CaCO3, texture (clay, silt, sand; Bouyoucos) | jobs in `import_data/wetlab/i-bec/`; combining with Agrolab: [Harmonisation of provisions]({{ site.baseurl }}/observation/harmonisation/) |
| 3.2.4 | SLU (Swedish University of Agricultural Sciences) wet laboratory, se-loennstorp 2024 (the same 42 samples as Agrolab) | `ai4sh-slu` | pH, total N, total C, organic C, P-AL, K-AL, P-HCl, K-HCl | jobs in `import_data/wetlab/slu/`; observation log `ai4sh-se-loennstorp 2024@ai4sh slu#ds2`; combining with Agrolab: [Harmonisation of provisions]({{ site.baseurl }}/observation/harmonisation/#fitted-translations-slu--agrolab) |
| 3.2.2 | Veltia Labs (Thessaloniki) wet laboratory, gr-ktima-gerovassiliou 2023 (28 samples) | `ai4sh-veltia` | total N, CEC, texture (sand, silt, clay; Bouyoucos), pH, soil organic matter, organic C (derived), EC (saturated paste, `ec-e`), CaCO3 total and active, N-NO3, Olsen P | jobs in `import_data/wetlab/veltia/`; an existing database needs the [update steps]({{ site.baseurl }}/observation/harmonisation/#updating-an-existing-database-2026-12-30); combining with Agrolab: [Harmonisation of provisions]({{ site.baseurl }}/observation/harmonisation/#organic-matter-store-what-the-lab-reports) |
| 3.2.5 | Neiker wet laboratory | — | — | pending, see below |
| 3.2.6 | Digit Soil enzymatic activity | `digit soil sear bob` | 5 enzyme activity rates | [Insert Digit Soil data]({{ site.baseurl }}/observation/insert_digitsoil/) |
| 3.2.7 | Soil cylinder | `soil cylinder` | water content, bulk density, porosity | [Insert soil cylinder data]({{ site.baseurl }}/observation/insert_soil_cylinder/) |
| 3.2.8 | Beerkan raw infiltration | `beerkan infiltration` | raw test (table `infiltration_beerkan`): pour times, ring, soil moisture, bulk density | [Insert Beerkan raw infiltration data]({{ site.baseurl }}/observation/insert_beerkan_infiltration/) |
| 3.2.9, 3.2.10 | BEST calculated in xspatula from 3.2.8 (calculate, then insert) | `best-steady xspatula` | 10 soil hydraulic properties, 3 infiltration indicators | [Calculate BEST soil hydraulic properties]({{ site.baseurl }}/observation/calculate_best_infiltration/) |
| 3.2.11 | BEST infiltration results (fallback) | `best infiltration` | 10 soil hydraulic properties, 3 fallback infiltration indicators | [Insert BEST infiltration data]({{ site.baseurl }}/observation/insert_best_infiltration/) |
| 3.2.12 | Microbiometer | `microbiometer-classic`, `microbiometer-pro` | microbial carbon (and nitrogen), fungi and bacteria share | [Insert Microbiometer data]({{ site.baseurl }}/observation/insert_microbiometer/) |
| 3.2.13 | Aggregate stability | `slakes` | aggregate stability index | [Insert aggregate stability data]({{ site.baseurl }}/observation/insert_aggregate_stability/) |
{% endcapture %}

<div class="notice">{{ notice-2 | markdownify }}</div>

**Pending — 3.2.5:** the Neiker wet laboratory data are not yet ready for loading (the metadata is missing). They will follow the Agrolab pattern and get one page each when they are added to the notebook.
{: .notice--warning}

## Single step or two steps

The cells above use the single-step `insert_tabular_data` route. If you need to `UPDATE` an existing record or want to hand-inspect the generated JSON before it is applied, use the two-step route: translate the Excel files to manage process files, then run them. The two-step route is documented once, for Agrolab, with the notebook `./ai4sh/import_data/more_notebooks/load_ai4sh_wetlab_data.ipynb`:

1. **[Translate Agrolab data][translate_agrolab]** — translate both Excel files to JSON in one call
2. **[Manage Agrolab observation log][manage_agrolab_obs_log]** — insert the observation log records
3. **[Manage Agrolab observation][manage_agrolab_obs]** — insert the indicator values

For any other source in block 3.2, use the same three steps with that source's folder and Excel files. See [Single-step vs dual-step][insert_vs_translate] for the full comparison.

## Prerequisites

- [Load sample data][Load sample data] (cell 3.1) must be complete; the observations reference samples by name.
- The sampling logs must exist from [Load dataset metadata][dataset_meta] (cell 2.1).
- The provisions, their indicators (`provision_indicator`) and the handling catalogues (preparation, preservation, storage, transportation) must exist from [Load utility data][Load utility data] (block 1).

## Observation values: the `@` prefix

Every column (or process-file parameter) whose name starts with `@` is an observation value, not a column of `observation.observation`. The full description is on [Translate Agrolab data → The @ prefix][at_prefix]. In short:

- The text after `@` must be the **name or alias** of an indicator registered for the observation's provision in `observation_utility.provision_indicator` (`provision_indicator.xlsx`). An unregistered `@` key **stops the import** with `No indicator found for name/alias: <key>`.
- A number is stored as is. A below-detection string such as `"<0.10"` is stored as **half the limit**, `0.05` (a number), flagged `below_dl`. Any other non-numeric string gives the warning `⚠️ Value for indicator … is not a number` and is skipped. A missing or empty value stores nothing.
- `<DL` (case and spaces ignored) is replaced by the detection limit registered for the provision, run through its solve function (e.g. `dl/2`), and flagged `below_dl`. Without a registered limit the value is skipped with a warning. See [Below the detection limit][dl].
- With the `manage_observation` parameter `absolute` set to true, a negative value is stored as its absolute value and flagged `uncertain`. Use it only for indicators that cannot be negative. See [Negative values][absolute].
- A value that starts with `?` (e.g. `?4.61`, also `?<DL` or `?<0.5`) is stored without the `?` and flagged `uncertain` (since 2026-12-16). The rest is parsed as any other value, so `?<DL` is also flagged `below_dl`. The BEST calculation uses it for the results of short tests, see [Calculate BEST][calc_best].
- `value±sd` (or `value+-sd`), e.g. `0.43±0.05`, stores the value in `value` and the standard deviation in `observation_measurement.standard_deviation` (since 2026-12-27). It combines with the uncertain prefix: `?0.43±0.05` is flagged `uncertain` and stores the sd. A non-numeric sd is skipped with a warning; the value is still stored. The import files of [Soil water capacity][swc_import] use it.
- A single value is stored in `observation.observation_measurement` (one row per observation × indicator), a list (spectra) in `observation.observation_measurement_array`.
- The unit is not in the observation record. It comes from the provision's `provision_indicator` row.

## Derived soil texture classes

After an observation's `@` values are written to `observation_measurement`, the loader derives soil texture classes from the same `@` values and stores them. There is no extra cell or process file: it runs inside the normal observation load (e.g. **3.2.1 Load Agrolab**), on both the single-step `insert_tabular_data` route and the two-step translate → manage route.

**Code** (in `xspatula_ai4sh`): `_Insert_derived_classifications` in `src/ai4sh/import_data/import_data.py`; the classifiers are in `src/ai4sh/import_data/nominal_classification.py`.

### Four derived indicators

| Indicator name | Alias | Classes | Meaning |
|---|---|---|---|
| `soil texture class usda` | `soil texture usda` | 12 | USDA texture triangle |
| `soil texture class usda major group` | `soil texture usda major group` | 4 | aggregation of the 12 USDA classes |
| `soil texture class iuss` | `soil texture iuss` | 12 | IUSS texture triangle |
| `soil texture class iuss major group` | `soil texture iuss major group` | 4 | aggregation of the 12 IUSS classes |

The classes, and how they aggregate to the four major groups (as in `ai4sh/import_data/utility/observation/excel/nominal_classes.xlsx` and the classifier):

| Major group | USDA classes | IUSS classes |
|---|---|---|
| heavy clayey soils | clay, silty clay | clay, silty clay, light clay |
| light clayey soils | sandy clay, silty clay loam, clay loam, sandy clay loam | sandy clay, silty clay loam, clay loam, sandy clay loam |
| loamy soils | silt loam, silt, loam, sandy loam | silt loam, loam, sandy loam |
| sandy soils | loamy sand, sand | loamy sand, sand |

Sand, silt and clay ranges per class (%, from the `abstract` column of `nominal_classes.xlsx`). They are the outer limits of each class; inside the triangle the class edges are sloping lines, so a sample within a class's ranges can still belong to a neighbouring class. IUSS sand starts at 0.02 mm, so it includes what USDA counts as coarse silt.

| Class | USDA sand | USDA silt | USDA clay | IUSS sand | IUSS silt | IUSS clay |
|---|---|---|---|---|---|---|
| sand | 85–100 | 0–15 | 0–10 | 85–100 | 0–15 | 0–5 |
| loamy sand | 70–91 | 0–30 | 0–15 | 85–95 | 0–15 | 0–15 |
| sandy loam | 43–80 | 0–50 | 0–20 | 65–85 | 0–35 | 0–15 |
| loam | 23–52 | 28–50 | 7–27 | 40–65 | 20–45 | 0–15 |
| silt loam | 0–50 | 50–100 | 0–27 | 0–55 | 45–100 | 0–15 |
| silt | 0–20 | 80–100 | 0–12 | — | — | — |
| sandy clay loam | 45–80 | 0–28 | 20–35 | 55–85 | 0–20 | 15–25 |
| clay loam | 20–45 | 15–53 | 27–40 | 30–65 | 20–45 | 15–25 |
| silty clay loam | 0–20 | 40–73 | 27–40 | 0–40 | 45–85 | 15–25 |
| sandy clay | 45–65 | 0–20 | 35–55 | 55–75 | 0–20 | 25–45 |
| silty clay | 0–20 | 40–60 | 40–60 | 0–30 | 45–75 | 25–45 |
| light clay | — | — | — | 10–55 | 0–45 | 25–45 |
| clay | 0–45 | 0–40 | 40–100 | 0–55 | 0–55 | 45–100 |

### Inputs and formulas

Inputs are the `@` values of the same observation:

| Source | Texture `@` values |
|---|---|
| Agrolab | `@clay`, `@fine silt`, `@coarse silt`, `@fine sand`, `@coarse sand` |
| Veltia, iBEC (Bouyoucos hydrometer) | `@clay`, `@silt`, `@sand` |

- **USDA**: sand = `@sand` (else `@fine sand` + `@coarse sand`), silt = `@silt` (else `@fine silt` + `@coarse silt`), clay = `@clay`.
- **IUSS**: the IUSS silt/sand boundary is 0.02 mm, so coarse silt (0.02–0.06 mm) counts as sand.
  - All four split fractions present (**Agrolab**): sand = coarse silt + fine sand + coarse sand, silt = fine silt. Exact.
  - Otherwise (**Veltia, iBEC**): approximation sand = SAND + SILT/2, silt = SILT/2. Half the measured silt is assumed to be coarse silt.
- **Sanity check**: if any of sand, silt or clay is missing, or sand + silt + clay (before the IUSS transform) is outside **98–102 %**, no class is derived for that observation. This is not an error; the observation simply gets no texture class.
- A below-detection value (`"<x"`) has already been halved when the classifier sees it (see [the `@` prefix](#observation-values-the--prefix)), so the class is derived from the halved value.

Example, the Agrolab sample `366-2-c5@0-20` (clay 11, fine silt 7, coarse silt 7, fine sand 51, coarse sand 24):

| System | sand / silt / clay | Class | Major group |
|---|---|---|---|
| USDA | 75 / 14 / 11 | loamy sand | sandy soils |
| IUSS | 82 / 7 / 11 | sandy loam | loamy soils |

### Accuracy

- **USDA, sand ≥ 70 % corner**: the decision tree uses box limits there (sand > 85 and clay < 8 → sand; clay < 12 → loamy sand; else sandy loam) instead of the true diagonal lines of the triangle. A small number of samples near the sand / loamy sand / sandy loam boundaries can get the neighbouring class. Elsewhere the USDA tree matches the reference table.
- **IUSS** is exact against the IUSS polygon vertices (tested on all 5151 integer sand + silt + clay = 100 points). For sources with only sand, silt and clay the input is approximate (the SILT/2 split above), which is a larger uncertainty than the classifier.

### Opt-in per provision

A derived class is stored only if its indicator is registered for the observation's provision in `provision_indicator.xlsx`, with analysis method `derived` and unit `class`. All four indicators are registered for `ai4sh-agrolab`, `ai4sh-veltia` and `ai4sh-ibec`. Removing a row (e.g. a major group) switches that indicator off for that provision.

Database prerequisites, all from [Load utility data][Load utility data] (block 1):

| Prerequisite | Excel file | Cell |
|---|---|---|
| quantity `class`, unit `class` | `quantity.xlsx`, `unit.xlsx` | 1.2 |
| the four indicators, quantity `class` | `indicator.xlsx` | 1.2 |
| analysis method `derived` | `analysis_method.xlsx` | 1.2 |
| the 32 classes in `observation_utility.nominal_classification` | `nominal_classes.xlsx` (via `nominal_classes.json`) | 1.2 |
| the `provision_indicator` rows | `provision_indicator.xlsx` | 1.3 |

### Where it is stored

`observation.observation_classification` — **not** `observation_measurement`:

| Column | Content |
|---|---|
| `id` | BIGSERIAL |
| `observation_id` | → `observation.observation(id)` |
| `indicator_id` | → `observation_utility.indicator(id)`, e.g. `soil texture usda` |
| `value_id` | → `observation_utility.nominal_classification(id)`, the class, e.g. `sandy loam` |

`UNIQUE (observation_id, indicator_id)`: one class per observation and texture system, so an observation with valid texture gets up to four rows. The table is audited for UPDATE and DELETE.

List the classes per observation:

```sql
SELECT oc.observation_id,
       i.alias AS indicator,
       nc.name AS class
FROM observation.observation_classification oc
JOIN observation_utility.indicator i ON i.id = oc.indicator_id
JOIN observation_utility.nominal_classification nc ON nc.id = oc.value_id
ORDER BY oc.observation_id, i.alias;
```

### Re-runs and errors

- Re-running an observation cell on observations that already exist derives and stores missing classes. Existing rows are left alone unless `overwrite` is set. No delete is needed after fixing the utility data.
- If texture can be derived but none of the four indicators is registered for the provision, the loader prints an ERROR at every verbosity level, **once per provision per run**, lists what is missing, and continues. Example, utility insert run without quantity `class`:

```
.  ❌ ERROR: soil texture can be derived for provision ai4sh-agrolab but no derived class indicator is registered - no observation_classification will be stored for this provision (reported once per run, import continues):
.      - quantity "class" missing in observation_utility.quantity (quantity.xlsx) - every derived class indicator depends on it
.      - indicator "soil texture iuss" missing in observation_utility.indicator (indicator.xlsx)
...
```

- The same once-per-run ERROR is printed for a `provision_indicator` row without analysis method, and for a derived class missing in `nominal_classes.xlsx`.

### Selection

The derived classes are what class-filtered selection uses: `texture_class_array` in the select process, with the classification given by `texture_classification` (default `soil texture usda`). See [Select data → Texture][select_texture].

[all_data]: {{ site.baseurl }}/all_data/
[spectra]: {{ site.baseurl }}/spectra/
[edna]: {{ site.baseurl }}/edna/
[setup_process_insert]: {{ site.baseurl }}/setup_process/insert/
[auto_naming]: {{ site.baseurl }}/setup_process/auto_naming/
[insert_agrolab]: {{ site.baseurl }}/observation/insert_agrolab/
[translate_agrolab]: {{ site.baseurl }}/observation/translate_agrolab/
[manage_agrolab_obs_log]: {{ site.baseurl }}/observation/manage_agrolab_obs_log/
[manage_agrolab_obs]: {{ site.baseurl }}/observation/manage_agrolab_obs/
[insert_digitsoil]: {{ site.baseurl }}/observation/insert_digitsoil/
[insert_best_infiltration]: {{ site.baseurl }}/observation/insert_best_infiltration/
[insert_microbiometer]: {{ site.baseurl }}/observation/insert_microbiometer/
[insert_aggregate_stability]: {{ site.baseurl }}/observation/insert_aggregate_stability/
[insert_vs_translate]: {{ site.baseurl }}/insert_vs_translate/
[Load sample data]: {{ site.baseurl }}/sample/
[dataset_meta]: {{ site.baseurl }}/dataset_meta/
[Load utility data]: {{ site.baseurl }}/utility/
[dl]: {{ site.baseurl }}/observation/insert_digitsoil/#below-the-detection-limit-dl
[absolute]: {{ site.baseurl }}/observation/insert_digitsoil/#negative-values-absolute-and-uncertain
[calc_best]: {{ site.baseurl }}/observation/calculate_best_infiltration/
[at_prefix]: {{ site.baseurl }}/observation/translate_agrolab/#the--prefix-for-observation-values
[select_texture]: {{ site.baseurl }}/machine_learning/select_data/#texture
[swc_import]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#import-files-import_files
