---
title: "Harmonisation of Provisions"
layout: single
sidebar:
  nav: "observation"
  nav2: "loading_data"
excerpt: "When the same indicator is measured by different laboratories or methods, the values are translated to one target method and unit per indicator before they are combined, and a priority list of provisions decides which value of a sample is used. Used by the select processes and soil_water_capacity; every translation is reported in the output JSON."
permalink: /observation/harmonisation/
author_profile: false
date: 2026-12-29 19:00:00 +0100
last_modified_at: 2026-12-30 15:45:00 +0100
---

## Why

The same indicator is often measured by more than one provision (laboratory, instrument, method). Before such values are combined, they must be on **one analysis method and one unit** per indicator.

- **gr-zazari 2025** was analysed by two laboratories: Agrolab (provision `ai4sh-agrolab`, mostly 20–50 cm) and i-bec, the Interbalkan Environment Center in Greece (`ai4sh-ibec`, almost all samples, both depths).
- Their methods differ, e.g.:
  - pH in water at 1:5 (ISO 10390) against 1:2 (i-bec `ph-h2o-mod-2to1`);
  - EC by ISO 11265 against saturated paste;
  - texture by ISO 11277/13320 (five classes) against the Bouyoucos hydrometer (clay, silt, sand).
- **se-loennstorp 2024** was analysed by Agrolab and SLU, the Swedish University of Agricultural Sciences (`ai4sh-slu`), on the same 42 samples. Their methods differ for pH, total N, organic C and extractable P and K.

Harmonisation does two things:
- it translates every value to a **target** method and unit;
- a **provision priority** decides which provision's value a sample gets when several have one.

**Code:** `src/ai4sh/harmonise.py` (`Harmoniser`, `Values_by_priority`). It is used by `src/ai4sh/select.py` (`_Translate_units`, `_Provision_priority`), `src/ai4sh/calculate_soil_hydraulics.py` (`_Texture_by_priority`, `_Support_predictors`; soil_water_capacity) and `calculate_best_infiltration` (the same texture priority).

The **SLU → Agrolab** translations are fitted on the 42 Lönnstorp sample pairs, see [Fitted translations](#fitted-translations-slu--agrolab). The **i-bec → Agrolab** translations are still 1:1 (factor 1, addon 0, exponent 1). They are **placeholders** until the 20 gr-zazari samples analysed by both laboratories have been compared. Until then an i-bec value equals the recorded one; only the report says which method it came from.
{: .notice--warning}

## Targets: the parameter `harmonise`

| Value | Target method and unit per indicator |
|---|---|
| `none` (default) | No method harmonisation. In select the unit still follows `targetfeaturesymbols`, see [Indicator units][indicator_units] |
| `default` | `ai4sh/default/harmonise/harmonise_default.json`, built from the Agrolab provision |
| `provision:<name>` | The methods and units of that provision (name, alias or tag), read from the database (`provision_indicator`) |
| a path | Your own harmonise JSON, same format as the default |

`harmonise_species` (default `soil`) selects the method translations of that substance species.

An indicator that is not in the targets keeps its native method and unit. Excerpt of `harmonise_default.json`:

```json
{
  "harmonise": {
    "clay": {"analysis_method": "clay iso 13320:2009", "unit": "weight percent"},
    "ec": {"analysis_method": "ec iso 11265:1994", "unit": "us*cm^-1"},
    "p-ext": {"analysis_method": "p-ext iso 11263:1994", "unit": "mg*kg^-1"},
    "ph-h2o": {"analysis_method": "iso ph 10390:2005", "unit": "ph"},
    "sand": {"analysis_method": "iso sand 11277:1998", "unit": "weight percent"},
    ...
  }
}
```

The keys of the default file are the indicator **aliases** (`clay`, `sand`, `ph-h2o`). A harmonise JSON can list an indicator under its name or its alias, and a job can select it by either: the lookup also tries the name and alias from the database (`Harmoniser._Indicator_names`). The file covers 17 indicators: texture (clay, silt, sand and the fine/coarse fractions), pH, EC, organic C, total N, extractable P, CEC and the exchangeable cations.

## Translation

For each source group of values (one analysis method and unit), harmonisation:

1. translates the **unit** (`observation_utility.unit_translate`);
2. then translates the **method** (`observation_utility.analysis_method_translate`, for the species `harmonise_species`).

Both are applied as **(value · factor + addon) ^ exponent**. Because the unit comes first, a method translation is defined in the target unit.

A missing translation stops the process with a prompt: `y` continues without that indicator, `n` stops. The message names the row to add and the xlsx to add it to, e.g. `Add a row to import_data/utility/observation/excel/analysis_method_translate.xlsx and re-run the utility data import`.

### The translation tables

Both are in `ai4sh/import_data/utility/observation/excel/` and are loaded with the observation utilities (cell 1.2 of [insert_ai4sh_data.ipynb][all_data]).

`analysis_method_translate.xlsx` (all species soil, exponent 1):

| from | source method | target method | factor | addon |
|---|---|---|---|---|
| i-bec | `ph-h2o-mod-2to1` | `iso ph 10390:2005` | 1 | 0 |
| i-bec | `ec Saturated paste O.B. 1.2.311` | `ec iso 11265:1994` | 1 | 0 |
| i-bec | `bouyoucos hydrometer` | `clay iso 13320:2009` | 1 | 0 |
| i-bec | `bouyoucos hydrometer` | `iso sand 11277:1998` | 1 | 0 |
| i-bec | `bouyoucos hydrometer` | `iso silt 11277:1998` | 1 | 0 |
| SLU | `ph-h2o slu` | `iso ph 10390:2005` | 0.9932 | −0.0722 |
| SLU | `n-tot iso 13878:1998` | `n-tot iso 11261:1995` | 0.9263 | 0 |
| SLU | `c-org fao sop 13:2021` | `c-org iso 10694:1995` | 0.9454 | 0 |
| SLU | `p-ext al ss 028310:1993 mod` | `p-ext iso 11263:1994` | 0.2599 | 0 |
| SLU | `k-ext al ss 028310:1993 mod` | `k+ iso 11260:2018` | 0.0255754 (1/39.1) | 0 |

`unit_translate.xlsx`:
- the length units mm, cm, dm and km → m, e.g. mm → m factor 0.001, addon 0, exponent 1;
- `mg*hg^-1` (mg/100 g) → `mg*kg^-1`, factor 10. It is used for extractable P, whose target unit is mg/kg.

A unit translation whose `process` column is `none` (any case; also `null` or empty) is a plain formula.

### Fitted translations (SLU → Agrolab)

The fits use the 42 se-loennstorp 2024 samples that both laboratories analysed. Below-DL and uncertain (`?`) values are excluded. Each fit is made in the target unit, because the unit is translated first.

| source → target | n | r | RMSE at 1:1 | translation | RMSE |
|---|---|---|---|---|---|
| pH SLU → ISO 10390 | 41 | 0.905 | 0.363 | 0.9932·v − 0.0722 | 0.343 |
| total N ISO 13878 → ISO 11261 | 42 | 0.997 | 0.021 % | 0.9263·v | 0.012 % |
| organic C FAO SOP 13 → ISO 10694 | 42 | 0.998 | 0.186 % | 0.9454·v | 0.114 % |
| P-AL → Olsen P (ISO 11263) | 42 | 0.904 | 61.5 mg/kg | 0.2599·v | 5.41 mg/kg |

- **Contents go through the origin.** Their RMSE is within 5 % of a free linear fit, and a translated content cannot go negative.
- **pH is linear**, because the two methods differ by an offset.
- Power fits gave exponents of 1.02–1.05 and were no better.
- **P-AL is about four times Olsen P.** The AL solution extracts more of the soil P. The correlation is high (0.90), so one factor is enough.
- **The AL-K row is theoretical.** 1 cmol/kg K = 39.1 mg/100 g, so the factor converts the unit and the method in one step. There is no unit translation before it. The row is in the database but **not used yet**: targets are per indicator, and `k-ext` has no target (SLU's AL-K is kept as `k-ext`, native). On the Lönnstorp pairs the median ratio AL-K / exchangeable K+ is about 37, so AL-K is about 5 % below exchangeable K+.
- **No translation** for `p-hcl`, `k-hcl` (SLU only) and `c-tot` (no Agrolab equivalent).

**Texture boundary.**
- The Bouyoucos sand starts at about 0.05 mm (USDA); the ISO indicators start at 0.06 mm.
- The i-bec values are stored in the ISO sand (0.06–2.0 mm) and silt (0.002–0.06 mm) indicators without correction.
- This small mismatch is accepted. It is stated in the abstract of the method `bouyoucos hydrometer` ("Floating sand/silt boundary").

## Provision priority

**Select** (`select_indicator_only`, `compile_dataset_from_db`, `select_covariate_only`):
- `provision_array` lists the provisions in priority order, as name, alias or tag. Unlisted provisions are dropped. Empty = all provisions.
- `provision_scope` (since 2026-12-29; only with `provision_array`) decides at which level the priority applies:

| `provision_scope` | Rule |
|---|---|
| `indicator` (default) | Per sample and indicator, the first listed provision that has the indicator. A sample can then combine competing laboratories, e.g. clay from Agrolab and sand from i-bec. Such samples are counted and a warning is printed: `provision_scope indicator: <n> samples combine indicators of competing provisions …` |
| `sample` | Per sample, the provisions that report a common indicator compete, and the highest-priority one is kept for **all** its indicators. A provision that shares no indicator with a kept one stays, e.g. the soil cylinder for bulk density |

- **Completeness with `sample`.** A higher-priority provision is passed over for a sample when a lower-priority competitor is more complete:
  - its selected indicators are a strict subset of the competitor's; or
  - the competitor has a complete texture and it has not.

  A passed-over provision is dropped for that sample with **all** its selected indicators.
- **The texture rule** is the same in select and in soil_water_capacity / calculate_best_infiltration (`harmonise.Texture_complete`): clay, silt and sand, each directly or as fine + coarse.
- With `sample`, a laboratory is dropped for a sample as soon as it shares **any** selected indicator with a higher-priority laboratory. Select one indicator group per job, e.g. texture + bulk density, not texture together with pH.
- The counts in the companion JSON:

| Key | Scope | Meaning |
|---|---|---|
| `provision_competing_samples` | both | Samples where two listed provisions report a common indicator; with `sample` these are the samples where a laboratory was dropped |
| `provision_mixed_samples` | `indicator` | Samples whose kept values come from two competing provisions |
| `provision_incomplete_passed_over` | `sample` | Samples where a higher-priority provision was passed over as less complete |

- Either rule also avoids the stop on [one observation log per sample][one_log] when two laboratories analysed the same indicator.

**soil_water_capacity** ([parameters][swc_params]) and **calculate_best_infiltration** ([parameters][best_params]; without the PTF support):
- `texture_provision_array` lists the texture provisions in priority order.
- `texture_combine` decides how they are used:
  - `first` (default): per sample, the first provision with a **complete** texture: clay, silt and sand, each directly or as fine + coarse;
  - `mean`: the mean of all provisions with a complete texture. Where their classes differ, the mean is taken as clay/silt/sand.
- `ptf_support_provision_array` sets the provisions of the euptfv2 support predictors (OC, pH, CEC, CaCO3). It applies per sample and predictor; empty = the texture provisions.

At gr-zazari 2025 (`["ai4sh-agrolab", "ai4sh-ibec"]`, `first`), 4 tests get their texture from Agrolab, 26 from i-bec and 1 none (`59@0-20`, no i-bec topsoil sample).

## The report

Every translation that was applied is written to the output JSON: the params JSON of a selection, and the JSON and the provenance (`observation_log_algorithm`) of soil_water_capacity and calculate_best_infiltration.
- `harmonise` and `harmonise_species`;
- `harmonisation`: per indicator the target `analysis_method`, `unit` and `species`, and a list of `sources`. Each source has its `analysis_method`, `unit`, `provision`, `n`, `unit_translation` and `method_translation` (`null` = not translated);
- the select processes also save `provision_array`, `provision_scope`, `provision_used` (the samples per provision for each indicator) and the three counts of [Provision priority](#provision-priority).

Only the values that were used are counted. From `swc_gr-zazari_2025.json` (run 2026-12-29), shortened:

```json
"harmonise": "default",
"harmonisation": {
  "clay": {
    "analysis_method": "clay iso 13320:2009", "unit": "weight percent", "species": "soil",
    "sources": [
      {"analysis_method": "clay iso 13320:2009", "unit": "weight percent", "n": 4,
       "unit_translation": null, "method_translation": null, "provision": "ai4sh agrolab"},
      {"analysis_method": "bouyoucos hydrometer", "unit": "weight percent", "n": 26,
       "unit_translation": null,
       "method_translation": {"factor": 1.0, "addon": 0.0, "exponent": 1.0}, "provision": "ai4sh ibec"}
    ]
  },
  "PH_H2O": {
    "analysis_method": "iso ph 10390:2005", "unit": "ph", "species": "soil",
    "sources": [
      {"analysis_method": "iso ph 10390:2005", "unit": "ph", "n": 4,
       "unit_translation": null, "method_translation": null, "provision": "ai4sh agrolab"},
      {"analysis_method": "ph-h2o-mod-2to1", "unit": "ph", "n": 26,
       "unit_translation": null,
       "method_translation": {"factor": 1.0, "addon": 0.0, "exponent": 1.0}, "provision": "ai4sh ibec"}
    ]
  }
}
```

The Agrolab values are already on the target method, so they are not translated. The i-bec values are translated 1:1.

### A select example

`select_swc_soil_features.json` (Soil Hydraulics, cell 5.1) selects the texture and bulk density at 0–50 cm with `provision_array: ["ai4sh-agrolab", "ai4sh-ibec", "soil cylinder"]`, `provision_scope: sample` and `harmonise: default`. Its report in `swc_soil_0-50.json` (rerun 2026-12-29 19:43):

| Indicator | Target method | Sources (n) |
|---|---|---|
| `clay (<0.002 mm)` | `clay iso 13320:2009` | Agrolab 345 (not translated), i-bec 46 (Bouyoucos, 1:1) |
| `sand (0.06-2.0 mm)` | `iso sand 11277:1998` | i-bec 46 (Bouyoucos, 1:1) |
| `silt (0.002-0.06 mm)` | `iso silt 11277:1998` | i-bec 46 (Bouyoucos, 1:1) |
| fine/coarse silt and sand | `iso silt/sand 11277:1998` | Agrolab 345 |
| `bulk density` | native | soil cylinder 396 |

`provision_used` has the same counts. `provision_competing_samples` is 20, `provision_mixed_samples` 0 and `provision_incomplete_passed_over` 0 (rerun 2026-12-29 19:52).

- 20 gr-zazari samples (7 at 0–20 cm, 13 at 20–50 cm) were analysed by both laboratories. With `provision_scope: sample` they take their whole texture from Agrolab, the first in `provision_array`. i-bec gives clay, sand and silt for the other 46.
- With the default `indicator` the i-bec sand and silt of these 20 samples were kept as well (66 values), because Agrolab reports sand and silt only as fine and coarse fractions. Each such sample then had two sands.
- The order of the alternatives in `derived_features` of [correlate_features][corr_params] (`sand = fine sand … + coarse sand … | sand (0.06-2.0 mm)`) no longer matters for these samples. It still decides when one laboratory reports both forms.
- The correlation results did not change: with the fractions first, these samples already used Agrolab sand.

## Extractable P and K

- `p-ext` and `k-ext` are the **plant-available** pools. The extractant is part of the analysis method:
  - Olsen (sodium bicarbonate) for Agrolab, Veltia and LUCAS P;
  - ammonium lactate / acetic acid (AL) for SLU;
  - ammonium acetate for LUCAS K.
- The hot 2 M HCl extraction is a **reserve** pool. It has its own quantities and indicators: `p-hcl` and `k-hcl`.
- **Why not one indicator for all three?**
  - `provision_indicator` is unique per (provision, indicator), so SLU cannot report `p-ext` twice.
  - AL-P and HCl-P also measure different pools: their r with Agrolab's Olsen P is 0.90 and 0.79.

SLU names the HCl method "Potential ISO 14869-1:2001". That ISO is a total dissolution with HF, not an HCl extraction. The Swedish HCl method is SS 028311, which is the name used (`p-hcl ss 028311`, `k-hcl ss 028311`). This is still **to be confirmed with SLU**, and the method abstract says so.
{: .notice--info}

The Agrolab `p-ext` was first stored with the unit mg/g by mistake. It is mg/100 g (`mg*hg^-1`, alias `mg/100g`), and the stored values were always right.

## Keeping both values

`select_observations` writes one row per observation. So where a sample has values from both laboratories, both rows stay, each with its own observation log. That is the material for fitting translations, as done for SLU below.

Example job: `ai4sh/project_db_crud_examples/process/select/select_zazari_wetlab_harmonised.json` selects 11 wet laboratory indicators of gr-zazari 2025 (0–50 cm) with `harmonise: default`. Its report gives, e.g., clay from Agrolab (20 values) and i-bec (66, translated 1:1). Since 2026-12-29 (`56f008c1d`) each source of `select_observations` also has `provision`. So two laboratories with the same method (organic C, total N) are two sources, e.g. `{"analysis_method": "c-org iso 10694:1995", "provision": "ai4sh agrolab", "n": …}` and the same with `"provision": "ai4sh ibec"`. The output quoted above is from before that change, when organic C was one source of 87 values.

### A Lönnstorp example: Agrolab + SLU

`ai4sh/project_db_crud_examples/db_search_examples.ipynb`, cell "Select harmonised indicator (example Lönnstorp, Agrolab + SLU)", runs `process/select/select_loennstorp_wetlab_harmonised.json`. It selects nine indicators of se-loennstorp 2024 at 0–50 cm with `harmonise: default`. Output: `data/observation/ai4sh_se_loennstorp_2024/loennstorp_wetlab_harmonised.json` and `.parquet`, with 84 observations (42 per laboratory) for 42 samples (run 2026-12-30 15:40).

| Indicator | Target (unit) | Agrolab | SLU |
|---|---|---|---|
| `p-ext` | `p-ext iso 11263:1994` (mg/kg) | 42, unit ×10 | 42, unit ×10, then ×0.2599 |
| `ph-h2o` | `iso ph 10390:2005` | 41, native | 42, 0.9932·v − 0.0722 |
| `n-tot` | `n-tot iso 11261:1995` (%) | 42, native | 42, ×0.9263 |
| `c-org` | `c-org iso 10694:1995` (%) | 42, native | 42, ×0.9454 |
| `k+` | `k+ iso 11260:2018` (cmol/kg) | 42, native | — |
| `k-ext`, `p-hcl`, `k-hcl` (mg/100 g), `c-tot` (%) | native | — | 42, native |

One p-ext source in the report:

```json
{
  "analysis_method": "p-ext al ss 028310:1993 mod",
  "unit": "mg*hg^-1",
  "n": 42,
  "unit_translation": {"factor": 10.0, "addon": 0.0, "exponent": 1.0},
  "method_translation": {"factor": 0.2599, "addon": 0.0, "exponent": 1.0},
  "provision": "ai4sh slu"
}
```

After harmonisation the two laboratories agree on the same samples. These are the means of the paired samples in the parquet:

| Indicator | Agrolab | SLU (translated) | n |
|---|---|---|---|
| p-ext (mg/kg) | 18.26 | 18.59 | 42 |
| ph-h2o | 6.75 | 6.75 | 41 |
| n-tot (%) | 0.161 | 0.163 | 42 |
| c-org (%) | 1.76 | 1.78 | 42 |

The means agree closely because the factors were fitted on these same pairs. The RMSE in [Fitted translations](#fitted-translations-slu--agrolab) is the better measure of how well a single sample is translated.

## Two smaller rules

- **Micro sign.** A unit written with μ (Greek mu) or µ (micro sign) is also looked up with the ASCII `u` that the catalogues use (`pg_common.py`, foreign key lookup). So `μs*cm^-1` and `us*cm^-1` are one unit.
- **Insert-only.** `insert_tabular_data` only inserts. A changed row in a utility xlsx, e.g. a new factor in `analysis_method_translate.xlsx`, is **not** updated by running the insert again. Use the [two-step route][insert_vs_translate] (manage process with update) or delete the row first.

[indicator_units]: {{ site.baseurl }}/machine_learning/parquet_files/#indicator-units
[all_data]: {{ site.baseurl }}/all_data/
[one_log]: {{ site.baseurl }}/machine_learning/select_data/#observation-logs-subsamples-and-replicates
[swc_params]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#parameters
[insert_vs_translate]: {{ site.baseurl }}/insert_vs_translate/
[corr_params]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_correlation/#parameters
[best_params]: {{ site.baseurl }}/observation/calculate_best_infiltration/#parameters
