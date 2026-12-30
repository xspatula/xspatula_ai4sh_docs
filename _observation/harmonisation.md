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
last_modified_at: 2026-12-30 20:40:00 +0100
---

## Why

The same indicator is often measured by more than one provision (laboratory, instrument, method). Before such values are combined, they must be on **one analysis method and one unit** per indicator.

- **gr-zazari 2025** was analysed by two laboratories: Agrolab (provision `ai4sh-agrolab`, mostly 20–50 cm) and i-bec, the Interbalkan Environment Center in Greece (`ai4sh-ibec`, almost all samples, both depths).
- Their methods differ, e.g.:
  - pH in water at 1:5 (ISO 10390) against 1:2 (i-bec `ph-h2o-mod-2to1`);
  - EC in a 1:5 water extract (ISO 11265) against a saturated paste extract (ECe, its own indicator `ec-e`), see [EC](#ec-saturated-paste-is-not-ec-15);
  - texture by ISO 11277/13320 (five classes) against the Bouyoucos hydrometer (clay, silt, sand).
- **se-loennstorp 2024** was analysed by Agrolab and SLU, the Swedish University of Agricultural Sciences (`ai4sh-slu`), on the same 42 samples. Their methods differ for pH, total N, organic C and extractable P and K.
- **gr-ktima-gerovassiliou 2023** was analysed only by Veltia Labs, Thessaloniki (`ai4sh-veltia`). Its values are still translated to the Agrolab methods, so that they can be combined with the other sites.

Harmonisation does two things:
- it translates every value to a **target** method and unit;
- a **provision priority** decides which provision's value a sample gets when several have one.

**Code:** `src/ai4sh/harmonise.py` (`Harmoniser`, `Values_by_priority`). It is used by `src/ai4sh/select.py` (`_Translate_units`, `_Provision_priority`), `src/ai4sh/calculate_soil_hydraulics.py` (`_Texture_by_priority`, `_Support_predictors`; soil_water_capacity) and `calculate_best_infiltration` (the same texture priority).

The **SLU → Agrolab** translations are fitted on the 42 Lönnstorp sample pairs, see [Fitted translations](#fitted-translations-slu--agrolab). The **i-bec → Agrolab** translations are still 1:1 (factor 1, addon 0, exponent 1). They are **placeholders** until the 20 gr-zazari samples analysed by both laboratories have been compared. Until then an i-bec value equals the recorded one; only the report says which method it came from. The **Veltia → Agrolab** translations are 1:1 as well, and they will stay so: no sample was analysed by both Veltia and Agrolab.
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
    "ec": {"analysis_method": "ec iso 11265:1994", "unit": "us*cm^-1", "source_indicators": ["ec-e"]},
    "k+": {"analysis_method": "k+ iso 11260:2018", "unit": "cmol*kg^-1",
           "source_indicators": {"k-ext": {"method_unit": "mg*hg^-1"}}},
    "p-ext": {"analysis_method": "p-ext iso 11263:1994", "unit": "mg*kg^-1"},
    "ph-h2o": {"analysis_method": "iso ph 10390:2005", "unit": "ph"},
    "sand": {"analysis_method": "iso sand 11277:1998", "unit": "weight percent"},
    ...
  }
}
```

The keys of the default file are the indicator **aliases** (`clay`, `sand`, `ph-h2o`). A harmonise JSON can list an indicator under its name or its alias, and a job can select it by either: the lookup also tries the name and alias from the database (`Harmoniser._Indicator_names`). The file covers 17 indicators: texture (clay, silt, sand and the fine/coarse fractions), pH, EC, organic C, total N, extractable P, CEC and the exchangeable cations.

**Source indicators.** A target can list `source_indicators`: other indicators whose values are also harmonised to it by their method translation. This is how a different quantity reaches the target indicator.
- `ec` takes `ec-e`, the saturated paste EC of Veltia (and, for now, i-bec, see the [warning](#ec-saturated-paste-is-not-ec-15)).
- `k+` takes `k-ext`, the AL-K of SLU.

Select retrieves a source indicator under the target label, so a job that selects `ec` also gets the ECe values, translated to EC 1:5. The report marks such a source with `"source_indicator": "ec-e"`.
- A source indicator that the job **also selects itself** stays its own column and is not harmonised. The explicit request wins.
- A source group **without a method translation** is dropped with a warning, not a prompt. An example is the NH4OAc k-ext of LUCAS.
- **A list** (`"source_indicators": ["ec-e"]`) means that the method row is defined in the target unit, as usual. The unit is translated first, and a source group without a unit translation is dropped with a warning.
- **A dict** gives options per source indicator. `method_unit` is the unit the method row is defined from, for a row that converts the unit itself:

  ```json
  "k+": {"analysis_method": "k+ iso 11260:2018", "unit": "cmol*kg^-1",
         "source_indicators": {"k-ext": {"method_unit": "mg*hg^-1"}}}
  ```

  The values are translated to `method_unit`, the row is applied, and the result is in the target unit. The report shows `method_unit`.

## Translation

For each source group of values (one analysis method and unit), harmonisation:

1. translates the **unit** (`observation_utility.unit_translate`);
2. then translates the **method** (`observation_utility.analysis_method_translate`, for the species `harmonise_species`).

Both are applied as **(value · factor + addon) ^ exponent**. Because the unit comes first, a method translation is defined in the target unit.

**Function translations.** A method translation row can also name a function in its column `translate_function`, for a translation that one formula cannot express. The default is `none`, which means the formula.
- The functions are in `src/ai4sh/translate_functions.py` (`TRANSLATE_FUNCTIONS`).
- A function gets the sample of each value, so it can use other measurements of the same sample, e.g. the texture.
- The row's factor, addon and exponent are the fallback for values the function cannot handle.
- The report's `method_translation` gives the function name, the row formula and the function's details.
- Two functions exist: `ece_to_ec15_texture` and its inverse `ec15_to_ece_texture`, see [EC](#ec-saturated-paste-is-not-ec-15).

A missing translation stops the process with a prompt: `y` continues without that indicator, `n` stops. The message names the row to add and the xlsx to add it to, e.g. `Add a row to import_data/utility/observation/excel/analysis_method_translate.xlsx and re-run the utility data import`.

### The translation tables

Both are in `ai4sh/import_data/utility/observation/excel/` and are loaded with the observation utilities (cell 1.2 of [insert_ai4sh_data.ipynb][all_data]).

The two tables below are complete (2026-12-30). The labs in brackets are the provisions that use the method (`provision_indicator.xlsx`).
- **Formula rows** apply value·factor + addon (all exponents are 1).
- **Function rows** name a function; their factor and addon are the fallback for a sample without texture.

#### Analysis method translations (species soil)

`analysis_method_translate.xlsx`, 30 rows:

| # | source method (lab) | target method (lab) | factor | addon | exponent | function | basis |
|---|---|---|---|---|---|---|---|
| 1 | `ph-h2o-mod-2to1` (i-bec) | `iso ph 10390:2005` (Agrolab) | 1 | 0 | 1 |  | 1:1 (no paired samples) |
| 2 | `bouyoucos hydrometer` (Veltia, i-bec) | `clay iso 13320:2009` (Agrolab) | 1 | 0 | 1 |  | 1:1 (no paired samples) |
| 3 | `bouyoucos hydrometer` (Veltia, i-bec) | `iso sand 11277:1998` (Agrolab) | 1 | 0 | 1 |  | 1:1 (no paired samples) |
| 4 | `bouyoucos hydrometer` (Veltia, i-bec) | `iso silt 11277:1998` (Agrolab) | 1 | 0 | 1 |  | 1:1 (no paired samples) |
| 5 | `ph-h2o slu` (SLU) | `iso ph 10390:2005` (Agrolab) | 0.9932 | −0.0722 | 1 |  | fitted (42 pairs) |
| 6 | `n-tot iso 13878:1998` (SLU) | `n-tot iso 11261:1995` (Agrolab, i-bec) | 0.9263 | 0 | 1 |  | fitted (42 pairs) |
| 7 | `c-org fao sop 13:2021` (SLU) | `c-org iso 10694:1995` (Agrolab, i-bec) | 0.9454 | 0 | 1 |  | fitted (42 pairs) |
| 8 | `p-ext al ss 028310:1993 mod` (SLU) | `p-ext iso 11263:1994` (Agrolab) | 0.2599 | 0 | 1 |  | fitted (42 pairs) |
| 9 | `k-ext al ss 028310:1993 mod` (SLU) | `k+ iso 11260:2018` (Agrolab) | 0.0290916 | 0 | 1 |  | fitted (42 pairs, through origin) |
| 10 | `veltia labs gc-tcd-dumas method` (Veltia) | `n-tot iso 11261:1995` (Agrolab, i-bec) | 1 | 0 | 1 |  | 1:1 (no paired samples) |
| 11 | `cec afnor nf x31-132 modified` (Veltia) | `cec iso 11260:1994` (Agrolab) | 1 | 0 | 1 |  | 1:1 (no paired samples) |
| 12 | `ph veltia` (Veltia) | `iso ph 10390:2005` (Agrolab) | 1 | 0 | 1 |  | 1:1 (no paired samples) |
| 13 | `c-org from som van bemmelen 1.724` (Veltia) | `c-org iso 10694:1995` (Agrolab, i-bec) | 1 | 0 | 1 |  | 1:1 (no paired samples) |
| 14 | `P-tot Discrete Analyzer Olsen O.01.307` (Veltia) | `p-ext iso 11263:1994` (Agrolab) | 1 | 0 | 1 |  | 1:1 (no paired samples) |
| 15 | `ec Saturated paste O.B. 1.2.311` (Veltia, i-bec) | `ec iso 11265:1994` (Agrolab) | 0.125 | 0 | 1 | `ece_to_ec15_texture` | texture function (Slavich & Petterson 1993); factor = fallback |
| 16 | `iso ph 10390:2005` (Agrolab) | `ph-h2o-mod-2to1` (i-bec) | 1 | 0 | 1 |  | inverse of row 1 |
| 17 | `clay iso 13320:2009` (Agrolab) | `bouyoucos hydrometer` (Veltia, i-bec) | 1 | 0 | 1 |  | inverse of row 2 |
| 18 | `iso sand 11277:1998` (Agrolab) | `bouyoucos hydrometer` (Veltia, i-bec) | 1 | 0 | 1 |  | inverse of row 3 |
| 19 | `iso silt 11277:1998` (Agrolab) | `bouyoucos hydrometer` (Veltia, i-bec) | 1 | 0 | 1 |  | inverse of row 4 |
| 20 | `iso ph 10390:2005` (Agrolab) | `ph-h2o slu` (SLU) | 1.00685 | 0.0726943 | 1 |  | inverse of row 5 |
| 21 | `n-tot iso 11261:1995` (Agrolab, i-bec) | `n-tot iso 13878:1998` (SLU) | 1.07956 | 0 | 1 |  | inverse of row 6 |
| 22 | `c-org iso 10694:1995` (Agrolab, i-bec) | `c-org fao sop 13:2021` (SLU) | 1.05775 | 0 | 1 |  | inverse of row 7 |
| 23 | `p-ext iso 11263:1994` (Agrolab) | `p-ext al ss 028310:1993 mod` (SLU) | 3.84763 | 0 | 1 |  | inverse of row 8 |
| 24 | `k+ iso 11260:2018` (Agrolab) | `k-ext al ss 028310:1993 mod` (SLU) | 34.3742 | 0 | 1 |  | inverse of row 9 |
| 25 | `n-tot iso 11261:1995` (Agrolab, i-bec) | `veltia labs gc-tcd-dumas method` (Veltia) | 1 | 0 | 1 |  | inverse of row 10 |
| 26 | `cec iso 11260:1994` (Agrolab) | `cec afnor nf x31-132 modified` (Veltia) | 1 | 0 | 1 |  | inverse of row 11 |
| 27 | `iso ph 10390:2005` (Agrolab) | `ph veltia` (Veltia) | 1 | 0 | 1 |  | inverse of row 12 |
| 28 | `c-org iso 10694:1995` (Agrolab, i-bec) | `c-org from som van bemmelen 1.724` (Veltia) | 1 | 0 | 1 |  | inverse of row 13 |
| 29 | `p-ext iso 11263:1994` (Agrolab) | `P-tot Discrete Analyzer Olsen O.01.307` (Veltia) | 1 | 0 | 1 |  | inverse of row 14 |
| 30 | `ec iso 11265:1994` (Agrolab) | `ec Saturated paste O.B. 1.2.311` (Veltia, i-bec) | 8 | 0 | 1 | `ec15_to_ece_texture` | inverse of row 15 |

- **Inverse rows (16–30).** Every row has its inverse, so any method in either column can be the target, e.g. `harmonise: provision:ai4sh-slu`. The inverse of v·f + a is v/f − a/f. Fitted rows are inverted algebraically, not refitted. The inverse of the EC function is `ec15_to_ece_texture`.
- **One step only.** A translation is never chained. SLU pH to `ph veltia` would need SLU → ISO → Veltia, so it stops at the missing-translation prompt.
- **Veltia** uses the `bouyoucos hydrometer` rows for sand, silt and clay, the same as i-bec. Its Olsen P method is named "P-tot" by the laboratory, but it is extractable P. Veltia's CaCO3 (total and active), N-NO3 and soil organic matter have no target and stay native.
- **Dumas N may read high.** In the SLU comparison, Dumas total N was about 7 % above Agrolab's (factor 0.926). Veltia's N is also by Dumas, so its harmonised n-tot may read a little high. With no paired samples, it is translated 1:1.
- **No row for the Xspectre penetrometer EC** (`xspectre npkphcth-s`, `mcu physciochemical soil penetrometer`, mS/cm). A harmonised select of `ec` that includes it stops at the missing-translation prompt.

#### Unit translations

`unit_translate.xlsx`, 14 rows (rows 8–14 are the inverses):

| # | source unit | target unit | factor | addon | exponent |
|---|---|---|---|---|---|
| 1 | `mm` | `m` | 0.001 | 0 | 1 |
| 2 | `cm` | `m` | 0.01 | 0 | 1 |
| 3 | `dm` | `m` | 0.1 | 0 | 1 |
| 4 | `km` | `m` | 1000 | 0 | 1 |
| 5 | `mg*hg^-1` | `mg*kg^-1` | 10 | 0 | 1 |
| 6 | `mg*kg^-1` | `weight percent` | 0.0001 | 0 | 1 |
| 7 | `ms*cm^-1` | `us*cm^-1` | 1000 | 0 | 1 |
| 8 | `m` | `mm` | 1000 | 0 | 1 |
| 9 | `m` | `cm` | 100 | 0 | 1 |
| 10 | `m` | `dm` | 10 | 0 | 1 |
| 11 | `m` | `km` | 0.001 | 0 | 1 |
| 12 | `mg*kg^-1` | `mg*hg^-1` | 0.1 | 0 | 1 |
| 13 | `weight percent` | `mg*kg^-1` | 10000 | 0 | 1 |
| 14 | `us*cm^-1` | `ms*cm^-1` | 0.001 | 0 | 1 |

A unit translation whose `process` column is `none` (any case; also `null` or empty) is a plain formula.

### Fitted translations (SLU → Agrolab)

The fits use the 42 se-loennstorp 2024 samples that both laboratories analysed. Below-DL and uncertain (`?`) values are excluded. Each fit is made in the target unit, because the unit is translated first.

| source → target | n | r | RMSE at 1:1 | translation | RMSE |
|---|---|---|---|---|---|
| pH SLU → ISO 10390 | 41 | 0.905 | 0.363 | 0.9932·v − 0.0722 | 0.343 |
| total N ISO 13878 → ISO 11261 | 42 | 0.997 | 0.021 % | 0.9263·v | 0.012 % |
| organic C FAO SOP 13 → ISO 10694 | 42 | 0.998 | 0.186 % | 0.9454·v | 0.114 % |
| P-AL → Olsen P (ISO 11263) | 42 | 0.904 | 61.5 mg/kg | 0.2599·v | 5.41 mg/kg |
| AL-K (mg/100 g) → K+ (cmol/kg) | 42 | 0.873 | 0.112 cmol/kg (1/39.1) | 0.0290916·v (1/34.37) | 0.104 cmol/kg |

- **Contents go through the origin.** Their RMSE is within 5 % of a free linear fit, and a translated content cannot go negative.
- **pH is linear**, because the two methods differ by an offset.
- Power fits gave exponents of 1.02–1.05 and were no better.
- **P-AL is about four times Olsen P.** The AL solution extracts more of the soil P. The correlation is high (0.90), so one factor is enough.
- **AL-K converts the unit as well.** The row goes from mg/100 g straight to cmol/kg. The theoretical factor would be 1/39.1, since 1 cmol/kg K = 39.1 mg/100 g; the fit gives 1/34.37, so AL-K extracts a little less K than the exchangeable K+. For that row the RMSE at 1:1 is the one of the theoretical factor. The row is used when a job selects `k+` but not `k-ext`: SLU's `k-ext` is then a [source indicator](#targets-the-parameter-harmonise) of `k+`, with `method_unit: mg*hg^-1`.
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

## EC: saturated paste is not EC 1:5

- Veltia measured EC in a **saturated paste** extract (ECe, method `ec Saturated paste O.B. 1.2.311`). Agrolab's `ec iso 11265:1994` is a **1:5 water** extract.

**i-bec EC is probably not saturated paste.** It is stored as `ec-e` with Veltia's method, but there are two reasons to doubt that:
- i-bec's method description (`import_data/wetlab/i-bec/method/method_zaz.docx`) gives EC in a **1:2** soil:water suspension at 20 °C.
- On the 20 gr-zazari samples analysed by both laboratories, i-bec EC is 1.13 × Agrolab's EC 1:5 (median; least squares 1.31, r 0.96). A saturated paste would be 6–10 ×.

The texture function therefore makes i-bec EC about 8 × too low (RMSE 335 µS/cm against Agrolab, 149 at 1:1). Until this is fixed, do not use i-bec EC from a harmonised select.
{: .notice--danger}

- The two are different quantities, so ECe has its own indicator, `ec-e` (`electrical conductivity saturated paste`, display ECe), like `som`. Veltia and i-bec EC are stored as `ec-e`; Agrolab EC stays `ec`.
- ECe is about 6–23 × EC 1:5, depending on the texture, so a 1:1 translation was wrong.
- **To EC 1:5.** `ec-e` is a [source indicator](#targets-the-parameter-harmonise) of `ec`. The method row `ec Saturated paste O.B. 1.2.311` → `ec iso 11265:1994` uses the function `ece_to_ec15_texture`: EC 1:5 = ECe / f. The unit is translated first, e.g. Veltia's mS/cm → µS/cm.
- **f** comes from the USDA texture class of the same sample, after Slavich & Petterson (1993). Their Australian field texture classes are mapped approximately to USDA classes:

| USDA class | f |
|---|---|
| sand, loamy sand | 23 |
| sandy loam | 14 |
| loam, silt loam, silt, sandy clay loam | 9.5 |
| clay loam, silty clay loam, sandy clay | 8.6 |
| silty clay, clay | 7.5 |
| heavy clay (clay ≥ 60 %) | 5.8 |

- **The texture** of a sample comes from any provision; the provision of the EC values is tried first. Sand and silt can be direct or fine + coarse. The fractions are normalised to 100 % before the class is set (`harmonise._Sample_texture`).
- **A sample without a texture** gets the row formula, factor 0.125 (ECe / 8).
- **The report** gives the number of values per texture class, the factors used and `n_default`, the count that got ECe / 8.
- The factors are in `ai4sh/default/harmonise/ec_saturated_paste_factors.json`.
- With `harmonise: none`, or a job that selects `ec-e` itself, ECe stays native.

Slavich P.G. & Petterson G.H. (1993) Estimating the electrical conductivity of saturated paste extracts from 1:5 soil:water suspensions and texture. *Australian Journal of Soil Research* 31: 73–81.

Veltia's own scope list gives conductivity in 1:5 water (O.01.311), but its reports give the saturated paste. This has been asked to Veltia.
{: .notice--info}

## Organic matter: store what the lab reports

- Veltia reports **soil organic matter** (Modified Walkley-Black), not organic carbon. It is stored as reported, in the indicator `soil organic matter` (alias `som`, method `Walkley-Black veltia`).
- `c-org` is stored as well, as som / 1.724 (van Bemmelen), with its own method `c-org from som van bemmelen 1.724`. That method is translated 1:1 to `c-org iso 10694:1995`.
- **The rule:** store the value the laboratory reports. A derived value gets a method that says how it was derived, like `derived` for the texture classes.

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

Example job: `ai4sh/project_db_crud_examples/process/select/select_zazari_wetlab_harmonised.json` selects 11 wet laboratory indicators of gr-zazari 2025 (0–50 cm) with `harmonise: default`. Its report gives, e.g., clay from Agrolab (20 values) and i-bec (66, translated 1:1). Since 2026-12-29 (`56f008c1d`) each source of `select_observations` also has `provision`. So two laboratories with the same method (organic C, total N) are two sources, e.g. `{"analysis_method": "c-org iso 10694:1995", "provision": "ai4sh agrolab", "n": …}` and the same with `"provision": "ai4sh ibec"`. The output quoted above is from before that change, when organic C was one source of 87 values. The job now selects `ec`, which takes Agrolab's EC 1:5 (20 values) and i-bec's `ec-e` (67) translated by texture. In the rerun of 2026-12-30 20:27, the i-bec values average 17 µS/cm against 187 for Agrolab, because i-bec EC is probably 1:2 and not a saturated paste (see the [warning](#ec-saturated-paste-is-not-ec-15)).

### A Lönnstorp example: Agrolab + SLU

`ai4sh/project_db_crud_examples/db_search_examples.ipynb`, cell "Select harmonised indicator (example Lönnstorp, Agrolab + SLU)", runs `process/select/select_loennstorp_wetlab_harmonised.json`. It selects nine indicators of se-loennstorp 2024 at 0–50 cm with `harmonise: default`. Output: `data/observation/ai4sh_se_loennstorp_2024/loennstorp_wetlab_harmonised.json` and `.parquet`, with 84 observations (42 per laboratory) for 42 samples (run 2026-12-30 15:40; the rerun at 20:27 gives the same values). The job selects `k-ext` itself, so SLU's AL-K stays its own column and `k+` has Agrolab only. A job that selects `k+` without `k-ext` would also get SLU's AL-K ÷ 34.37.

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

### A Ktima example: Veltia only

The cell "Select harmonised indicator (example Ktima Gerovassiliou, Veltia)" in the same notebook runs `process/select/select_ktima_wetlab_harmonised.json`. It selects 12 indicators of gr-ktima-gerovassiliou 2023 at 0–50 cm with `harmonise: default`. It also selects `ec`, which takes Veltia's `ec-e` as a source indicator. Output: `data/observation/ai4sh_gr_ktima-gerovassiliou_2023/ktima_wetlab_harmonised.json` and `.parquet`, with 28 observations for 28 samples (rerun 2026-12-30 20:27).

| Indicator | Translation | Mean |
|---|---|---|
| `n-tot` | unit mg/kg → % (×0.0001), then 1:1 | 0.036 % (364 mg/kg) |
| `som` | native | 1.725 % |
| `c-org` | 1:1 (derived from som) | 1.00 % |
| `ph-h2o` | 1:1 | 8.24 |
| `cec` | 1:1 | 22.1 cmol/kg |
| `p-ext` | 1:1 | 8.1 mg/kg (15 of 28 below the DL of 5 mg/kg, stored as 2.5) |
| `sand` / `silt` / `clay` | 1:1 | 47.1 / 17.9 / 34.9 % |
| `caco3-tot`, `caco3-act`, `n-no3` | native | 4.71 %, 2.27 %, 7.8 mg/kg |
| `ec` (from `ec-e`) | mS/cm → µS/cm (×1000), then `ece_to_ec15_texture` | 133 µS/cm (EC 1:5) |

The EC source in the report:

```json
{
  "analysis_method": "ec saturated paste o.b. 1.2.311", "unit": "ms*cm^-1", "n": 28,
  "unit_translation": {"factor": 1000.0, "addon": 0.0, "exponent": 1.0},
  "method_translation": {
    "function": "ece_to_ec15_texture", "factor": 0.125, "addon": 0.0, "exponent": 1.0,
    "n_by_texture_class": {"clay": 5, "clay loam": 5, "sandy clay": 4, "sandy clay loam": 14},
    "factors": {"clay": 7.5, "clay loam": 8.6, "sandy clay": 8.6, "sandy clay loam": 9.5},
    "n_default": 0
  },
  "provision": "ai4sh veltia", "source_indicator": "ec-e"
}
```

All 28 samples have a Veltia texture, so none gets the fallback ECe / 8. The other values are the same as in the run without EC (17:05).

- **Sample 840:** its 0–20 and 20–50 cm reports have identical n-tot, CEC, sand/silt/clay, total CaCO3 and pH. That looks like a copy error, so these values are stored as uncertain at both depths (2 per indicator in the parquet). Veltia has been asked.
- **Bulk density** from Veltia is not imported. It equals the soil cylinder bulk density already in the database for all 28 samples, and a second copy would be counted twice.

## Updating an existing database (2026-12-30)

A new database gets `ec-e`, the function column and the EC row from the setup and the utility insert. An existing one needs, in this order:

1. `ai4sh/project_db_crud_examples/sql/add_translate_function_20261231.sql` (as the table owner). It adds the column `translate_function` and sets the fitted AL-K factor on the existing row. The import is insert-only, so it cannot update that row.
2. `setup/setup_processes.ipynb`, which re-registers `manage_analysis_method_translate` with the new parameter.
3. The utility insert (cell 1.2): `ec-e`, its provision rows, the EC function row and the inverse rows.
4. `ai4sh/project_db_crud_examples/sql/move_ec_saturated_paste_20261230.sql` (as the table owner). It moves the 28 Veltia and 67 i-bec EC measurements to `ec-e`, then deletes the old `ec` provision rows of Veltia and i-bec and the Veltia bulk density row.

`fix_veltia_utility_20261230.sql` (moves the Veltia c-org row to the derived method) is needed only on a database loaded before 2026-12-30, not on a rebuilt one.
{: .notice--info}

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
