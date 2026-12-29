---
title: "Soil Water Capacity"
layout: single
sidebar:
  nav: "project_soil_hydraulics"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "soil_water_capacity (root calculate_data) re-runs BEST on the raw Beerkan tests, adds a Monte Carlo of the field inputs for 5–95 % ranges of the retention curve, field capacity, wilting point and plant available water, and compares them to the euptfv2 pedotransfer functions. Writes files, including import files; cell 3 stores BEST and euptfv2 results, with standard deviations, in the database, and cell 4 lists what was stored."
permalink: /project_soil_hydraulics/soil_water_capacity/
author_profile: false
date: 2026-12-17 08:00:00 +0100
last_modified_at: 2026-12-29 19:35:00 +0100
---

The process `soil_water_capacity` (root `calculate_data`, stratum 1) estimates the water retention curve, field capacity (FC), wilting point (WP) and plant available water (PAW) from the raw Beerkan tests, with uncertainty, and compares them to the European pedotransfer functions euptfv2. The process itself writes nothing to the database, only files. With `import_files` (default true) it also writes import files, which [cell 3](#cell-3-store-the-results-in-the-database) inserts once you are satisfied with the results.

## Steps

### 1. BEST central value

BEST (`best_infiltration.Run_best`) is re-run on every raw Beerkan test, with the same settings as `calculate_best_infiltration` (its parameters are repeated here). The result is compared to the stored BEST values of `best_provision` (default `best-steady xspatula`), and the largest relative deviation per property is printed. On the se-loennstorp 2024 run, the largest deviation was 0.002 % (hg); all others were below 0.001 %. The print shows three significant digits, e.g. `Max deviation from stored BEST values: theta_s 0 %, ks 6.91e-05 %, hg 0.00239 %, ...`.

### 2. Monte Carlo uncertainty

BEST is re-run `mc_runs` times (default 500) with normally distributed errors on the inputs. Each test has its own random stream: test i (in the order retrieved) uses seed `mc_seed` + i (default 42, 43, …), so the results are reproducible and the draws are independent between tests. The seed of each test is recorded in the JSON sidecar under `monte_carlo.seed`.

| Input | σ (default) | Parameter |
|---|---|---|
| Initial soil moisture θ₀ | 0.02 m³ m⁻³ | `mc_sigma_theta_0` |
| Final soil moisture θ<sub>final</sub> | 0.02 m³ m⁻³ | `mc_sigma_theta_final` |
| Bulk density | 0.05 g cm⁻³ | `mc_sigma_bulk_density` |
| Each texture class | 2 percentage points, renormalised to 100 | `mc_sigma_texture` |
| Each pour time | 2 s | `mc_sigma_pour_s` |

The 5 %, 50 % and 95 % quantiles of θs, Ksat, hg, n, FC, WP, PAW and of the whole retention curve are saved.

- If a test records a measured standard deviation (`theta_0_sd`, `theta_final_sd`, `bulk_density_sd`), it replaces the default σ for that test. None is recorded yet; the hook is there for bulk density errors later. The σ used and its source (`default` or `measured`) are in the JSON sidecar.
- Short tests (3–4 pours, flagged uncertain by BEST) are included.
- A test without a BEST fit (9-sand) gets no Monte Carlo; its row has status `partial`.
- A draw for which BEST fails is dropped. The number of successful runs is in `mc_n_ok`; below 80 % of `mc_runs` the test is flagged. For se-loennstorp, all tests had 500 of 500, except 5-a with 497.

### 3. Texture conversion for euptfv2

euptfv2 uses USDA classes (sand > 0.05 mm). The database texture (ISO classes with sand > 0.06 mm) is converted by interpolating the cumulative particle size distribution linearly in log(D) between 0.02 and 0.06 mm (`Usda_texture`). With only three classes (clay, silt, sand), the interpolation is between 0.002 and 0.06 mm.

**Texture from several laboratories.** The texture of each test comes from the first provision in `texture_provision_array` that has a complete texture for its sample (`texture_combine: first`). With `harmonise` the values are first put on one method and unit. A test with three classes only (i-bec) gets the BEST PSD fit from clay, silt and sand instead of five classes, with the flag `five texture classes not available, three used`.

gr-zazari 2025: the texture comes from two laboratories, Agrolab (4 tests) and i-bec (26 tests), with different methods (i-bec: Bouyoucos hydrometer, three classes). The i-bec values are translated to the Agrolab methods, for now 1:1, see [Harmonisation of provisions][harmonise]. The column `texture_provision` gives, per test, the laboratory that was used.
{: .notice--info}

### 4. euptfv2

Inputs per sample:

| Predictor | Unit | Source |
|---|---|---|
| USSAND, USSILT, USCLAY | % | converted texture (step 3) |
| DEPTH_M | **cm**, despite the name (the package example data confirm it) | mean of the sample profile (0–20 cm → 10 cm), or `ptf_depth_cm` |
| BD | g cm⁻³ | initial bulk density of the Beerkan test |
| OC | weight % | `ptf_support_provision_array`, per sample and predictor (default: the texture provisions) |
| PH_H2O | – | same |
| CEC | cmol kg⁻¹ | same |
| CACO3 | weight % | same |

The first four are required, the others optional (limit them with `ptf_predictor_array`). A support value in another unit than the one euptfv2 expects is skipped with a warning.

For each sample, euptfv2's own `suggested_PTF` table picks the recommended PTF for each target, based on the predictors that sample has. For se-loennstorp (no CaCO3):

| Predictors | Samples | THS | FC | WP | AWC | KS | VG |
|---|---|---|---|---|---|---|---|
| texture, depth, OC, BD, pH, CEC | 12 | PTF03 | PTF07 | PTF07 | PTF03 | PTF02 | PTF29 |
| texture, depth, OC, BD, CEC (no pH) | 1 (5-a) | PTF03 | PTF07 | PTF07 | PTF03 | PTF02 | PTF13 |

The PTFs used are recorded in the JSON sidecar and per row in `ptf_id_*`.

Targets, each as prediction and 5/50/95 % quantiles of the random forest:

- THS (θs), FC (330 cm), WP (15 000 cm), AWC (FC − WP);
- KS, converted from cm/day to m/day;
- the van Genuchten parameters θr, θs, α (1/cm) and n (VG).

## Retention models

The two methods use different forms of the van Genuchten curve:

- **BEST**: θ(h) = θs · [1 + (h/hg)ⁿ]<sup>−m</sup>, with m = 1 − 2/n (Burdine) and θr = 0;
- **euptfv2**: θ(h) = θr + (θs − θr) · [1 + (αh)ⁿ]<sup>−m</sup>, with m = 1 − 1/n (Mualem).

The curves are therefore not expected to coincide, even for the same soil.

## Cell 1: calculate

```python
#%%script false --no-raise-error
process_file = 'project_soil_hydraulics/process/calculate/soil_water_capacity_se+fi+hr+nl+gr.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:

    Run_process(structured_process_D, scheme_params_D)
```

As delivered, the first line is commented out (`#`) and the cell runs. Remove the `#` to skip the cell.

The job file `ai4sh/project_soil_hydraulics/process/calculate/soil_water_capacity_se+fi+hr+nl+gr.json` stacks one process per site with Beerkan tests:

| Sampling log | Differs from the Lönnstorp block |
|---|---|
| `ai4sh-se-loennstorp 2024` | (shown below) |
| `ai4sh-fi-jokioinen 2024` | `theta_s: porosity` (see [Why tests fail](#why-tests-fail)) |
| `ai4sh-hr-neretva 2024` | |
| `ai4sh-nl-boermarke-zeijen 2025` | |
| `ai4sh-gr-zazari 2025` | `texture_provision_array: ["ai4sh-agrolab", "ai4sh-ibec"]` |

Each block has its own `output_name` (`swc_{site}_{year}`). All five run; `"execute": false` in a block skips that site. All five use `short_steady_points: 3`, `texture_combine: first` and `harmonise: default`. The settings per site are the same as in the BEST calculation job (`calculate_best_steady_se+fi+hr+nl+gr.json`), including `theta_s: porosity` for fi-jokioinen and `final` for the others, and the texture provisions. The Lönnstorp block:

```json
{
  "process": [
    {
      "process": "soil_water_capacity",
      "overwrite": true,
      "parameters": {
        "sampling_log": "ai4sh-se-loennstorp 2024",
        "beerkan_observation_log": "",
        "sample_array": "",
        "texture_provision_array": ["ai4sh-agrolab"],
        "texture_combine": "first",
        "harmonise": "default",
        "harmonise_species": "soil",
        "variant": "best-steady",
        "theta_s": "final",
        "psd_classes": "all",
        "particle_density": 2.65,
        "steady_points": 4,
        "min_pours": 5,
        "short_min_pours": 3,
        "short_steady_points": 3,
        "depth_beyond_test": "uncertain",
        "min_pour_seconds": 5,
        "short_max_nrmse": 0.06,
        "best_provision": "best-steady xspatula",
        "mc_runs": 500,
        "mc_seed": 42,
        "mc_sigma_theta_0": 0.02,
        "mc_sigma_theta_final": 0.02,
        "mc_sigma_bulk_density": 0.05,
        "mc_sigma_texture": 2.0,
        "mc_sigma_pour_s": 2.0,
        "ptf": "euptfv2",
        "ptf_predictor_array": ["OC", "BD", "PH_H2O", "CEC", "CACO3"],
        "ptf_support_provision_array": [],
        "ptf_depth_cm": 0,
        "r_library": "",
        "best_json": true,
        "best_plot": true,
        "import_files": true,
        "ptf_provision": "euptfv2 xspatula",
        "output_root_fp": "./project_soil_hydraulics/data",
        "output_name": "swc_se-loennstorp_2024"
      }
    },
    ...
  ]
}
```

With `overwrite` false, an existing `{output_name}.parquet` is not overwritten and the process stops with a message.

## Parameters

**Selection**

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `sampling_log` | text | (required) | Name or tag of the sampling log with the Beerkan tests, e.g. `ai4sh-se-loennstorp 2024` |
| `beerkan_observation_log` | text | empty | Observation log of the raw Beerkan tests; empty = all Beerkan tests of the sampling log |
| `sample_array` | array | empty | Sample names or tags; empty = all samples with a Beerkan test |
| `texture_provision_array` | array | empty | Texture provisions in priority order (name, alias or tag), e.g. `["ai4sh-agrolab", "ai4sh-ibec"]`. Five or three classes |
| `texture_combine` | text | `first` | `first`: per sample the first provision with a complete texture (clay, silt and sand, directly or as fine + coarse); `mean`: the mean of all provisions with a complete texture (as clay/silt/sand when their classes differ) |
| `texture_provision` | text | `ai4sh-agrolab` | The older single form; read only when `texture_provision_array` is empty |
| `harmonise` | text | `none` | Harmonise the methods and units of the texture and PTF support values: `none`, `default`, `provision:<name>` or a harmonise JSON path, see [Harmonisation of provisions][harmonise] |
| `harmonise_species` | text | `soil` | Substance species of the method translations |

**BEST** (as in [calculate_best_infiltration][calc_best_params])

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `variant` | text | `best-steady` | `best-steady` (Bagarello et al. 2014) or `best-slope` (Lassabatère et al. 2006) |
| `theta_s` | text | `final` | θs: `final` (final soil moisture of the test) or `porosity` (1 − initial bulk density / particle density) |
| `psd_classes` | text | `all` | Texture classes for the PSD fit: `all` (five, falls back to three) or `three` |
| `particle_density` | float | 2.65 | Particle density (g cm⁻³) for the porosity |
| `beta` | float | 0.6 | Integral shape parameter β |
| `gamma` | float | 0.75 | Proportionality constant γ for the lateral flow |
| `min_pours` | integer | 5 | Fewest pours for the BEST fit |
| `short_min_pours` | integer | 3 | Tests with `short_min_pours` ≤ pours < `min_pours` get the BEST fit if nRMSE ≤ `short_max_nrmse`; flagged uncertain |
| `short_steady_points` | integer | 3 | Short test: the steady line and its nRMSE on the last k pours, k = max(3, min(`short_steady_points`, pours)). 3 leaves out the first pour of a 4-pour test; 4 = all pours of a short test; see [Short tests][calc_best_short] |
| `short_max_nrmse` | float | 0.06 | Highest nRMSE for a short test; 0 = short tests get no BEST fit |
| `min_pour_seconds` | float | 5 | Pours of the steady line that take less than this on average (s): the rate-based values (final infiltration rate, sorptivity, Ks, hg, FC, WP, PAW) are stored uncertain, because a hand-timed pour of ~3 s has a ±0.5–1 s timing error (15–30 % of the rate). The values themselves are kept. 0 = off (since 2026-12-29); flag `fast pours: the last 4 pours take 2.8 s on average (< 5 s), timing error large: uncertain` |
| `depth_beyond_test` | text | `uncertain` | Infiltration depth at a time (100 s, 1000 s) after the end of the test, extrapolated from the two-term fit: `uncertain` = stored as `?value` (default, since 2026-12-29), `extrapolate` = stored as is (as in the partner results, the behaviour before), `none` = left out |
| `steady_points` | integer | 4 | Steady state = the last `steady_points` points; 0 = automatic |
| `steady_min_points` | integer | 3 | Automatic steady state: fewest points of the tail |
| `steady_r2` | float | 0.98 | Automatic steady state: lowest r² of the linear fit |
| `transient_min_points` | integer | 3 | best-slope: fewest early points for the sorptivity fit |
| `transient_tmax_check` | boolean | true | best-slope: keep only transient fits whose last point is within t<sub>max</sub> |
| `best_provision` | text | `best-steady xspatula` | Provision of the stored BEST results for the cross-check; empty = no cross-check |

**Monte Carlo**

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `mc_runs` | integer | 500 | Monte Carlo runs per test |
| `mc_seed` | integer | 42 | Random seed; test i uses `mc_seed` + i (reproducible, independent draws per test) |
| `mc_sigma_theta_0` | float | 0.02 | σ (m³ m⁻³) of the initial soil moisture; a measured sd of the test replaces it |
| `mc_sigma_theta_final` | float | 0.02 | σ (m³ m⁻³) of the final soil moisture; a measured sd replaces it |
| `mc_sigma_bulk_density` | float | 0.05 | σ (g cm⁻³) of the bulk density; a measured sd replaces it |
| `mc_sigma_texture` | float | 2.0 | σ (percentage points) of each texture class, renormalised to 100 |
| `mc_sigma_pour_s` | float | 2.0 | σ (s) of each pour time |

**Pedotransfer function**

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `ptf` | text | `euptfv2` | `euptfv2` or `none` |
| `ptf_predictor_array` | array | empty (= all) | Support predictors used when available per sample: `OC`, `BD`, `PH_H2O`, `CEC`, `CACO3`. Texture and depth are always used |
| `ptf_support_provision_array` | array | empty | Provisions of OC, pH, CEC, CaCO3 in priority order, per sample and predictor; empty = `ptf_support_provision`, else the texture provisions |
| `ptf_support_provision` | text | empty | The older single form; read only when `ptf_support_provision_array` is empty |
| `ptf_depth_cm` | float | 0 | Depth (cm) for euptfv2: 0 = mean of the sample profile; > 0 = this depth for all samples |
| `r_library` | text | empty | R library with euptf2, if not in the default; see [Setup: R and euptf2][setup_r] |

**Output**

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `output_root_fp` | text | `./project_soil_hydraulics/data` | Folder (relative to the project root) of the result files |
| `output_name` | text | `default` | Base name of the result files; `default` = `soil-water-capacity_{sampling log tag}` |
| `best_json` | boolean | true | Write `{output_name}_best.json`, the BEST model-consistency file |
| `best_plot` | boolean | true | Write `{output_name}_best.png`, I(t) per test with the BEST fit |
| `import_files` | boolean | true | Write the 3 import files, see [Import files](#import-files-import_files) |
| `ptf_provision` | text | `euptfv2 xspatula` | Provision the euptfv2 results are stored under |

`best_json`, `best_plot` and `import_files` count as true when missing, e.g. in an older registration or job file.

Defaults: `setup/zzz/ai4sh/setup_processes/json/calculate/soil_water_capacity_v10_sql.json` (code repo). A database set up before 2026-12-29 must run [setup processes][setup_process] again for the new parameters.

## Output

In `output_root_fp`:

| File | Content |
|---|---|
| `{output_name}.parquet`, `.xlsx` | One row per test (see below) |
| `{output_name}_curves.parquet` | Retention curves, long format: `label`, `source` (`best` or `euptfv2`), `h_m`, `theta`, and for BEST `theta_p05/_p50/_p95` |
| `{output_name}_infiltration.parquet` | Cumulative infiltration per test: `label`, `t_s`, `I_mm` |
| `{output_name}.json` | All settings, Monte Carlo σ, R and euptf2 versions, PTFs used, per-test inputs and flags. The texture keys are `texture_provision` (the joined names, e.g. `ai4sh agrolab+ai4sh ibec`), `texture_provision_array`, `texture_combine`, `ptf_support_provision_array`, `texture_provision_per_sample` (sample id → provision), `harmonise`, `harmonise_species` and `harmonisation` (the translations used, see [Harmonisation of provisions][harmonise]). The same keys are in the provenance row (`observation_log_algorithm`) |
| `{output_name}_best.json` | BEST model consistency (`best_json`): settings, inputs, diagnostics, values and status of every test, see below |
| `{output_name}_best.png` | I(t) per test with the steady line and the two-term fit (`best_plot`), see below |
| `{output_name}_best_observation.xlsx`, `_euptfv2_observation.xlsx`, `_observation_log.xlsx` | Import files (`import_files`), see below |

Columns of the main file:

| Columns | Content |
|---|---|
| `label`, `sample`, `sample_id`, `subsample`, `replicate` | Test identity; `label` is the sample name (with subsample and replicate if a sample has several tests) |
| `USSAND`, `USSILT`, `USCLAY`, `bulk_density` | USDA texture (%) and initial bulk density |
| `texture_provision` | The provision the texture of the test came from; empty without texture |
| `status`, `uncertain`, `flags`, `n_pours` | `ok`, `uncertain` (short test), `partial` (no BEST fit) or `failed` |
| `best_theta_s`, `best_ks`, `best_hg`, `best_n`, `best_fc`, `best_wp`, `best_paw`, `m` | BEST central values (Ksat in m/day, hg in m) |
| `best_*_p05`, `_p50`, `_p95`, `mc_n_ok` | Monte Carlo quantiles and number of successful runs |
| `db_*` | Stored BEST values of `best_provision` (cross-check) |
| `two_term_a_mm_s05`, `two_term_b_mm_s` | Philip two-term fit I = a√t + b·t |
| `ptf_in_*` | euptfv2 inputs other than texture: depth, OC, BD, pH, CEC (CaCO3) |
| `ptf_ths`, `ptf_fc`, `ptf_wp`, `ptf_awc`, `ptf_ks`, `ptf_vg_thr`, `ptf_vg_ths`, `ptf_vg_alp`, `ptf_vg_n` | euptfv2 predictions (Ksat in m/day, α in 1/cm) |
| `ptf_*_p05`, `_p50`, `_p95` | euptfv2 quantiles |
| `ptf_id_*` | PTF used per target |

The euptfv2 retention curves in `_curves.parquet` are computed from the predicted van Genuchten parameters (median prediction, no band). They are drawn with `ptf_curves: true` in [plot_soil_hydraulics][plot].

### BEST model consistency (`_best.json`, `_best.png`)

These are the same json and png that [calculate_best_infiltration][calc_best_output] writes, so the BEST fit of every test can be checked without running that process. They come from one extra central BEST fit per test, cheap next to the Monte Carlo.

**`{output_name}_best.json`** has the keys `process` (`soil_water_capacity`), `sampling_log`, `best_observation_log` (`{sampling log}@{best_provision}`), `texture_provision`, `settings` and `tests`. Each test has:

| Key | Content |
|---|---|
| `sample`, `subsample`, `replicate`, `beerkan_observation_log` | Test identity |
| `flags` | Why a test is short, uncertain, partial or failed, see [Why tests fail](#why-tests-fail) |
| `input` | Pour times, water volume, ring diameter, θ₀, θ<sub>final</sub>, bulk density, texture |
| `diagnostics` | `n_pours`, `steady_nrmse`, k, r², i<sub>s</sub>, b, S, Ks, hg, the two-term a and b, … |
| `values` | The BEST indicators |
| `status` | `ok`, `uncertain`, `partial` or `failed` |

Against the json of `calculate_best_infiltration` only one key differs: `best_observation_log` here, `dst_observation_log` there. With the same settings the content is the same: for se-loennstorp 2024 (both with `short_steady_points: 4`) the settings, inputs, values and status of all 13 tests were equal in the two files.

**`{output_name}_best.png`**: cumulative infiltration I(t) per test, with the measured points, the steady-state line and the two-term fit. The panel title gives the sample and the status. se-loennstorp 2024 (click to enlarge):

[![BEST fit per test, se-loennstorp 2024]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_best.png" | relative_url }})]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_best.png" | relative_url }})

### Import files (`import_files`)

Three files for storing the results with `insert_tabular_data`, see [Cell 3](#cell-3-store-the-results-in-the-database):

| File | Content |
|---|---|
| `{output_name}_observation_log.xlsx` | The 2 calculated logs, `{sampling log}@best-steady xspatula` and `{sampling log}@{ptf_provision}`, each with its provenance: `algorithm_software` xspatula, `algorithm_version` (git hash) and `algorithm_settings` (BEST settings + Monte Carlo; or the euptfv2 info: R and euptf2 versions, the PTF used per target). See [Measured and calculated observations][db_calculated] |
| `{output_name}_best_observation.xlsx` | BEST results of every test with a fit, in the import format of `calculate_best_infiltration`. The 7 Monte Carlo indicators (θs, Ks, hg, n, field capacity, wilting point, plant available water) are written as `value±sd`; the uncertain prefix `?` is kept. Partial tests (no Monte Carlo) carry no sd. Failed tests have no row |
| `{output_name}_euptfv2_observation.xlsx` | euptfv2 point predictions (`pred`) of θs, field capacity, wilting point, plant available water and Ks, with the sd from the euptfv2 quantiles |

The standard deviation is derived from the 5–95 % range, which spans 2 × 1.645 = 3.29 sd of a normal distribution:

> **sd = (p95 − p05) / 3.29**
>
> **Ks: sd of log10(Ks) = (log10 p95 − log10 p05) / 3.29**

Ks is strongly skewed: the euptfv2 p05–p95 of one Lönnstorp sample is 0.12–9.1 m/day. The rule is also written in the provenance settings (`standard_deviation`).

The `standard_deviation` stored for saturated hydraulic conductivity is in **log10 units**, not m/day. E.g. `0.73±0.57` means Ks = 0.73 m/day with log10(Ks) ± 0.57, i.e. roughly a factor 3.7 either way.
{: .notice--warning}

**Not stored**: the euptfv2 van Genuchten set (θs, θr, α, n, m). It is only meaningful as a complete set, θr and α have no indicators, and its curve form differs from BEST's (see [Retention models](#retention-models)). It stays in the parquet and curve files. If it is wanted later, it would get its own provision, e.g. `euptfv2 vg xspatula`, with α and θr indicators.

Rows in the import files of the 5-site run (2026-12-29 18:32–18:34, database rebuilt, gr-zazari with Agrolab and i-bec texture):

| Site | BEST tests | BEST values (with sd, uncertain) | euptfv2 tests (values, all with sd) |
|---|---|---|---|
| se-loennstorp 2024 | 13 | 175 (84, 32) | 13 (65) |
| fi-jokioinen 2024 | 6 | 84 (42, 31) | 6 (30) |
| hr-neretva 2024 | 8 | 81 (28, 6) | 6 (30) |
| nl-boermarke-zeijen 2025 | 24 | 303 (133, 94) | 24 (120) |
| gr-zazari 2025 | 28 | 345 (147, 109) | 28 (140) |

- **gr-zazari** now has texture for 30 of its 31 tests (i-bec 26, Agrolab 4). Its BEST values rose from 163 to 345 and its euptfv2 tests from 4 to 28. The other four sites are unchanged.
- **A test without texture** gets the texture-independent values (since 2026-12-29): porosity, θs, infiltration suction and the infiltration depths. This is `best_infiltration.Run_no_texture`, with the flag `no texture: texture-independent values only (no BEST fit)`. Such a test is in the BEST import file (hr-neretva `1-r`, `10-r`), but in the parquet and the Monte Carlo it stays `failed`, because without texture there is no curve.
- **Uncertain values:** the depths beyond the end of the test (`depth_beyond_test`), the short tests and, at hr-neretva, the final infiltration rate of 5-r (fast pours, `min_pour_seconds`).

For Lönnstorp: 12 fitted tests × 7 indicators = 84 values with sd; the partial test 9-sand has none.

## Why tests fail

Each cause is visible in `_best.json` → `flags` (and in `flags` of the main file). Status:

- `ok`: BEST fit on a full test;
- `uncertain`: a short test, or a flagged fit;
- `partial`: only the values that do not need the fit (porosity, θs, n, m, the infiltration depths). At gr-zazari these are the 7 tests with texture but no BEST fit: 5 short tests whose steady line is too poor or too short (`2`, `4`, `6`, `49`, `52`) and 2 with intercept b ≤ 0 (`1`, `46`);
- `failed`: no BEST at all.

Status per site, run of 2026-12-29 18:3x (database rebuilt from scratch, `short_steady_points: 3`, fi-jokioinen with `theta_s: porosity`, gr-zazari with Agrolab and i-bec texture):

| Site | Tests | ok | uncertain | partial | failed |
|---|---|---|---|---|---|
| se-loennstorp 2024 | 13 | 9 | 3 | 1 | 0 |
| fi-jokioinen 2024 | 6 | 2 | 4 | 0 | 0 |
| hr-neretva 2024 | 8 | 4 | 0 | 2 | 2 |
| nl-boermarke-zeijen 2025 | 28 | 8 | 11 | 5 | 4 |
| gr-zazari 2025 | 31 | 9 | 12 | 7 | 3 |

Causes:

| Flag | Cause | Example | What to do |
|---|---|---|---|
| `theta_s <= theta_0` | Final soil moisture equals the initial one (Δθ = 0). BEST divides by θs − θ0, and with `theta_s: final` θs is the final moisture | fi-jokioinen 2024 with `theta_s: final`: 5 of 6 tests have final = initial moisture in the source workbook (probably copied) | Get the real final moisture; or `theta_s: porosity` for that site (θs = 1 − BD/2.65, a different method). Both jobs now use `porosity` for fi-jokioinen, and all 6 tests get BEST |
| `no texture from the texture provision` | BEST needs the particle size distribution of the same sample | hr-neretva `1-r`, `10-r` (not analysed); gr-zazari `59@0-20` (no i-bec topsoil sample; it also has fewer than 2 pours). Before the harmonisation gr-zazari had 24 such tests: Agrolab analysed mostly 20–50 cm. These tests still get the texture-independent values in the import file | Topsoil texture for those samples, or a second provision in `texture_provision_array` |
| `BEST failed: PSD fractions sum to 0.0` | The texture record exists but all its fractions are 0, probably not analysed. The import stores the zeros as real values | nl-boermarke-zeijen 2025: 4 tests (`10`, `16`, `28`, `29@0-20`). In `AI4SH_observation_agrolab.xlsx` 12 rows have an all-zero texture (nl 7, gb-wls-plynlimon 4, ch-lens 1) | Empty cells or a missing-value code in the source, then re-import |
| `fewer than 2 pours` | The first pour did not infiltrate within the time limit (3600 s) | gr-zazari `25`, `38`, `59@0-20` | Nothing to fit (very low infiltration). A test with exactly 2 pours gets `too few pours for BEST (2 < 5; fewer than 3 pours for the steady line)` instead: gr-zazari `52`, nl `13@0-20`. The files of the 2026-12-28 run still have the older text `… nRMSE nan on the last 3 …` |
| `too few pours for BEST (n < 5; nRMSE …)` | A short test whose steady fit is too poor | se-loennstorp `9-sand@0-20` (3 pours, nRMSE 0.143); hr-neretva `8-r@0-20` (4 pours, 0.085 on the last 3); nl `18`, `30@0-20` (0.063, 0.294) | [Short tests][calc_best_short] (`short_steady_points`), with caution |
| `intercept b <= 0: S and Ks can not be estimated` | A constant rate from the first pour, no transient phase | gr-zazari `1@0-20` (pours 67–72 s), `46@0-20` (4 pours in 24 s) | Not resolvable with BEST-steady |

nRMSE can be fine while the test fails. nRMSE only measures how linear the tail of the curve is; Δθ and texture are separate inputs.
{: .notice--info}

## Cell 3: store the results in the database

```python
%%script false --no-raise-error
process_file = 'project_soil_hydraulics/process/insert/insert_swc_results_se+fi+hr+nl+gr.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:

    Run_process(structured_process_D, scheme_params_D)
```

The workflow is cell 1 (calculate) → 2 (plot) → 3 (store) → 4 (check what was stored):

1. Re-run cells 1 and 2 as often as needed. Nothing is written to the database.
2. When you are satisfied, remove the `%%script false` line of cell 3 (or comment it out) and run the cell.
3. Run cell 4 to see what is stored.

Cell 3 is off by default; cells 1, 2 and 4 are active. So *Run all* calculates, plots and searches, but does not write to the database.

The import files record the code version (`algorithm_version`, the git hash). If they were written with uncommitted changes in `src/`, the hash ends in `-modified`: commit the code, re-run cell 1, then run cell 3, so the provenance points to a committed state.
{: .notice--info}

The job `ai4sh/project_soil_hydraulics/process/insert/insert_swc_results_se+fi+hr+nl+gr.json` has, per site, three [`insert_tabular_data`][insert_replace] blocks: the observation-log file (`manage_observation_log`), then the BEST file, then the euptfv2 file (`manage_observation`). All have `replace_calculated: true`:

```json
{
  "process": "insert_tabular_data",
  "execute": true,
  "overwrite": true,
  "parameters": {
    "process": "manage_observation",
    "tabular_data_path": "project_soil_hydraulics/data/swc_se-loennstorp_2024_best_observation.xlsx",
    "dst_path": "project_soil_hydraulics/process/insert/staging",
    "replace_calculated": true
  }
}
```

- `replace_calculated` replaces the measurements of these calculated logs, so a re-run can be stored again. The old values stay in the audit log.
- The BEST insert writes to the same log `{sampling log}@best-steady xspatula` as cell 3.2.10 of `insert_ai4sh_data.ipynb` ([Calculate BEST][calc_best_insert]). For the sites run here, cell 3 replaces the values, adds the sd, and its provenance row replaces the one of `calculate_best_infiltration`. 3.2.10 also has `replace_calculated`, so **the last run wins**: run 3.2.10 after cell 3 and the values without sd are back.

**Prerequisites**: `setup_db` (the table `observation_log_algorithm`), `setup_processes` (the new parameters of `manage_observation_log`, `insert_tabular_data` and `soil_water_capacity`) and the utility inserts (block 1 of `insert_ai4sh_data.ipynb`), rows added 2026-12-27 in `ai4sh/import_data/utility/observation/excel/`:

| File | Record |
|---|---|
| `apparatus.xlsx` | `pedotransfer function` (alias `ptf`) |
| `analysis_method.xlsx` | `euptfv2` (url [doi:10.5194/gmd-14-151-2021](https://doi.org/10.5194/gmd-14-151-2021)) |
| `provision.xlsx` | `euptfv2 xspatula` (provider `xspatula`, apparatus `pedotransfer function`, method tier `auxiliary`) |
| `indicator.xlsx` | `wilting point` (quantity `soil water content`) |
| `provision_indicator.xlsx` | `euptfv2 xspatula` × saturated water content, field capacity, wilting point, plant available water (vol·vol⁻¹) and saturated hydraulic conductivity (m·day⁻¹), analysis method `euptfv2`; `wilting point` for `best-steady xspatula` and `best-slope xspatula` |

The stored BEST values are those of the last insert, from this job or from the BEST calculation job. Since 2026-12-28 the two jobs have the same BEST settings per site (`short_steady_points: 3`; `theta_s: porosity` for fi-jokioinen), so the central values agree; only this job adds the sd. Both processes also take the texture the same way (`texture_provision_array` + `harmonise`; gr-zazari Agrolab and i-bec), so 3.2.10 and cell 3 store the same BEST fits. Both write `{sampling log}@best-steady xspatula` and the last run wins. If you change the settings in one job, change them in the other, or the cross-check of cell 1 shows deviations. The settings used are in the provenance row.
{: .notice--info}

## Cell 4: search the stored results

```python
#%%script false --no-raise-error
process_file = 'project_soil_hydraulics/process/search/search_dataset_provision_best+euptfv2-xspatula.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:

    Run_process(structured_process_D, scheme_params_D)
```

[`search_observation_values`][search_values] (root `search_data`, read-only) lists the values stored by cell 3. The job `ai4sh/project_soil_hydraulics/process/search/search_dataset_provision_best+euptfv2-xspatula.json` has one process for the whole dataset, with both provisions:

```json
        "dataset": "ai4sh",
        "provision_array": [
          "best-steady xspatula",
          "euptfv2 xspatula"
        ],
        "output_root_fp": "./project_soil_hydraulics/data",
        "output_name": "default"
```

- **Printed:** per observation log its provenance, e.g. `(calculated: xspatula a0a6ca2ba)`, and per indicator unit, n, `n_missing_code`, mean, min, max (without missing-value codes), `n_sd`, `n_uncertain` and `n_samples`. Each row has the columns of [Search observation values][search_values], including `missing_code`.
- **Saved:** `data/observation/values/ai4sh/values__best-steady-xspatula+euptfv2-xspatula.json|.xlsx` (sheets **values** and **summary**).
- **Narrowing:** give `campaign`, `sampling_log` or `observation_log`, and filter with `indicator_array` / `sample_array`.
- The run of 2026-12-29 18:40 found 1 373 values in the 10 logs, equal to the rows of the import files, see [the result][search_values_result].

The `standard_deviation` of saturated hydraulic conductivity is the sd of log10(Ks), not in m/day.
{: .notice--warning}

Section 5 of the notebook correlates the stored results with texture and bulk density and with euptfv2, see [Correlations][swc_corr].

## References

- Szabó B, Weynants M, Weber TKD (2021). Updated European hydraulic pedotransfer functions with communicated uncertainties in the predicted variables (euptfv2). *Geoscientific Model Development* 14: 151–175. [doi:10.5194/gmd-14-151-2021](https://doi.org/10.5194/gmd-14-151-2021); R package euptf2: [github.com/tkdweber/euptf2](https://github.com/tkdweber/euptf2)
- Lassabatère L, Angulo-Jaramillo R, Soria Ugalde JM, Cuenca R, Braud I, Haverkamp R (2006). Beerkan estimation of soil transfer parameters through infiltration experiments – BEST. *Soil Science Society of America Journal* 70: 521–532.
- Bagarello V, Di Prima S, Iovino M (2014). Comparing alternative algorithms to analyze the Beerkan infiltration experiment. *Soil Science Society of America Journal* 78: 724–736.
- van Genuchten MTh (1980). A closed-form equation for predicting the hydraulic conductivity of unsaturated soils. *Soil Science Society of America Journal* 44: 892–898.

[calc_best]: {{ site.baseurl }}/observation/calculate_best_infiltration/
[calc_best_params]: {{ site.baseurl }}/observation/calculate_best_infiltration/#parameters
[calc_best_short]: {{ site.baseurl }}/observation/calculate_best_infiltration/#short-tests-and-the-uncertain-flag
[calc_best_output]: {{ site.baseurl }}/observation/calculate_best_infiltration/#output
[setup_r]: {{ site.baseurl }}/project_soil_hydraulics/setup_r_euptf2/
[plot]: {{ site.baseurl }}/project_soil_hydraulics/plot_soil_hydraulics/
[calc_best_insert]: {{ site.baseurl }}/observation/calculate_best_infiltration/
[insert_replace]: {{ site.baseurl }}/setup_process/insert/#replacing-calculated-results-replace_calculated
[db_calculated]: {{ site.baseurl }}/setup_db/observation/#measured-and-calculated-observations
[search_values]: {{ site.baseurl }}/project_db_crud/search_observation_values/
[search_values_result]: {{ site.baseurl }}/project_db_crud/search_observation_values/#result-the-calculated-soil-water-capacity
[swc_corr]: {{ site.baseurl }}/project_soil_hydraulics/swc_correlations/
[harmonise]: {{ site.baseurl }}/observation/harmonisation/
[setup_process]: {{ site.baseurl }}/setup_process/
