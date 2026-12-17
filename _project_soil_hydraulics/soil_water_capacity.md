---
title: "Soil Water Capacity"
layout: single
sidebar:
  nav: "project_soil_hydraulics"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "soil_water_capacity (root calculate_data) re-runs BEST on the raw Beerkan tests, adds a Monte Carlo of the field inputs for 5–95 % ranges of the retention curve, field capacity, wilting point and plant available water, and compares them to the euptfv2 pedotransfer functions. Files only."
permalink: /project_soil_hydraulics/soil_water_capacity/
author_profile: false
date: 2026-12-17 08:00:00 +0100
last_modified_at: 2026-12-17 08:00:00 +0100
---

The process `soil_water_capacity` (root `calculate_data`, stratum 1) estimates the water retention curve, field capacity (FC), wilting point (WP) and plant available water (PAW) from the raw Beerkan tests, with uncertainty, and compares them to the European pedotransfer functions euptfv2. Nothing is written to the database; all output goes to files.

It is the second `calculate_data` process. Unlike [calculate_best_infiltration][calc_best], it writes no import files, only analysis output.

**Definition**: `setup/zzz/ai4sh/setup_processes/json/calculate/soil_water_capacity_v10_sql.json`<br>
**Code** (in `xspatula_ai4sh`): `src/ai4sh/calculate_soil_hydraulics.py` (process), `src/ai4sh/soil_hydraulics.py` (Monte Carlo, texture conversion), `src/ai4sh/euptf.py` and `src/ai4sh/r/euptf2_predict.R` (PTF)

The definition file only adds the process; the root `calculate_data` is created by `calculate_best_infiltration_v10_sql.json`, listed before it in `setup_processes.txt`.

## Steps

### 1. BEST central value

BEST (`best_infiltration.Run_best`) is re-run on every raw Beerkan test, with the same settings as `calculate_best_infiltration` (its parameters are repeated here). The result is compared to the stored BEST values of `best_provision` (default `best-steady xspatula`), and the largest relative deviation per property is printed. On the se-loennstorp 2024 run, the largest deviation was 0.002 % (hg); all others were below 0.001 %. The print shows three significant digits, e.g. `Max deviation from stored BEST values: theta_s 0 %, ks 6.91e-05 %, hg 0.00239 %, ...`.

The database holds FC and PAW but not WP. WP is added as WP = FC − PAW, which is θ at 15 000 cm.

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

euptfv2 uses USDA classes (sand > 0.05 mm). The database texture (Agrolab, ISO classes with sand > 0.06 mm) is converted by interpolating the cumulative particle size distribution linearly in log(D) between 0.02 and 0.06 mm (`Usda_texture`). With only three classes (clay, silt, sand), the interpolation is between 0.002 and 0.06 mm.

### 4. euptfv2

Inputs per sample:

| Predictor | Unit | Source |
|---|---|---|
| USSAND, USSILT, USCLAY | % | converted texture (step 3) |
| DEPTH_M | **cm**, despite the name (the package example data confirm it) | mean of the sample profile (0–20 cm → 10 cm), or `ptf_depth_cm` |
| BD | g cm⁻³ | initial bulk density of the Beerkan test |
| OC | weight % | `ptf_support_provision` (default: the texture provision) |
| PH_H2O | – | same |
| CEC | cmol kg⁻¹ | same |
| CACO3 | weight % | same |

The first four are required, the others optional (limit them with `ptf_predictor_array`). A support value in another unit than the one euptfv2 expects is skipped with a warning.

For each sample, euptfv2's own `suggested_PTF` table picks the recommended PTF for each target, based on the predictors that sample has. For se-loennstorp (Agrolab has no CaCO3):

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
%%script false --no-raise-error
process_file = 'project_soil_hydraulics/process/calculate/soil_water_capacity_loennstorp.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:
    Run_process(structured_process_D, scheme_params_D)
```

As delivered, the cell is skipped. Comment out the first line (`#%%script ...`) to run it.

Job file `ai4sh/project_soil_hydraulics/process/calculate/soil_water_capacity_loennstorp.json`:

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
        "texture_provision": "ai4sh-agrolab",
        "variant": "best-steady",
        "theta_s": "final",
        "psd_classes": "all",
        "particle_density": 2.65,
        "steady_points": 4,
        "min_pours": 5,
        "short_min_pours": 3,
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
        "ptf_support_provision": "",
        "ptf_depth_cm": 0,
        "r_library": "",
        "output_root_fp": "./project_soil_hydraulics/data",
        "output_name": "swc_se-loennstorp_2024"
      }
    }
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
| `texture_provision` | text | `ai4sh-agrolab` | Provision of the particle size data (five or three classes) |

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
| `short_min_pours` | integer | 3 | Tests with `short_min_pours` ≤ pours < `min_pours` get the BEST fit on all pours if nRMSE ≤ `short_max_nrmse`; flagged uncertain |
| `short_max_nrmse` | float | 0.06 | Highest nRMSE for a short test; 0 = short tests get no BEST fit |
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
| `ptf_support_provision` | text | empty | Provision of OC, pH, CEC, CaCO3; empty = `texture_provision` |
| `ptf_depth_cm` | float | 0 | Depth (cm) for euptfv2: 0 = mean of the sample profile; > 0 = this depth for all samples |
| `r_library` | text | empty | R library with euptf2, if not in the default; see [Setup: R and euptf2][setup_r] |

**Output**

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `output_root_fp` | text | `./project_soil_hydraulics/data` | Folder (relative to the project root) of the result files |
| `output_name` | text | `default` | Base name of the result files; `default` = `soil-water-capacity_{sampling log tag}` |

## Output

In `output_root_fp`:

| File | Content |
|---|---|
| `{output_name}.parquet`, `.xlsx` | One row per test (see below) |
| `{output_name}_curves.parquet` | Retention curves, long format: `label`, `source` (`best` or `euptfv2`), `h_m`, `theta`, and for BEST `theta_p05/_p50/_p95` |
| `{output_name}_infiltration.parquet` | Cumulative infiltration per test: `label`, `t_s`, `I_mm` |
| `{output_name}.json` | All settings, Monte Carlo σ, R and euptf2 versions, PTFs used, per-test inputs and flags |

Columns of the main file:

| Columns | Content |
|---|---|
| `label`, `sample`, `sample_id`, `subsample`, `replicate` | Test identity; `label` is the sample name (with subsample and replicate if a sample has several tests) |
| `USSAND`, `USSILT`, `USCLAY`, `bulk_density` | USDA texture (%) and initial bulk density |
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

## References

- Szabó B, Weynants M, Weber TKD (2021). Updated European hydraulic pedotransfer functions with communicated uncertainties in the predicted variables (euptfv2). *Geoscientific Model Development* 14: 151–175. [doi:10.5194/gmd-14-151-2021](https://doi.org/10.5194/gmd-14-151-2021); R package euptf2: [github.com/tkdweber/euptf2](https://github.com/tkdweber/euptf2)
- Lassabatère L, Angulo-Jaramillo R, Soria Ugalde JM, Cuenca R, Braud I, Haverkamp R (2006). Beerkan estimation of soil transfer parameters through infiltration experiments – BEST. *Soil Science Society of America Journal* 70: 521–532.
- Bagarello V, Di Prima S, Iovino M (2014). Comparing alternative algorithms to analyze the Beerkan infiltration experiment. *Soil Science Society of America Journal* 78: 724–736.
- van Genuchten MTh (1980). A closed-form equation for predicting the hydraulic conductivity of unsaturated soils. *Soil Science Society of America Journal* 44: 892–898.

[calc_best]: {{ site.baseurl }}/observation/calculate_best_infiltration/
[calc_best_params]: {{ site.baseurl }}/observation/calculate_best_infiltration/#parameters
[setup_r]: {{ site.baseurl }}/project_soil_hydraulics/setup_r_euptf2/
[plot]: {{ site.baseurl }}/project_soil_hydraulics/plot_soil_hydraulics/
