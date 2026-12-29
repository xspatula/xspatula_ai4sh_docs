---
title: "Project Soil Hydraulics"
layout: single
sidebar:
  nav: "project_soil_hydraulics"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Field capacity, wilting point and plant available water from the Beerkan infiltration tests (BEST) with Monte Carlo uncertainty, compared to the European pedotransfer functions euptfv2."
permalink: /project_soil_hydraulics/
author_profile: false
date: 2026-12-17 08:00:00 +0100
last_modified_at: 2026-12-29 19:00:00 +0100
---

## Purpose

How much water a soil can hold for plants is set by its water retention curve: the water content θ at each suction h. Two points on the curve matter most for crops:

- **Field capacity (FC)**, θ at h = 330 cm: the water left after free drainage;
- **Wilting point (WP)**, θ at h = 15 000 cm: below this, plants cannot extract the water;
- **Plant available water (PAW)** = FC − WP.

The retention curve is usually measured on cores in a laboratory, or estimated from texture with a pedotransfer function (PTF). The Beerkan infiltration test is a third route: a simple field test that, combined with the BEST (Beerkan Estimation of Soil Transfer) mathematical method, gives the retention curve and the saturated hydraulic conductivity (Ksat) of the soil in place.

Starting from the Beerkan tests import and the BEST calculation already in the database (see [Calculate BEST soil hydraulic properties][calc_best]), this collection:

1. plots the results;
2. applies the European pedotransfer function euptfv2 (Szabó et al. 2021) to the same samples;
3. estimates FC, WP and PAW with uncertainty (Monte Carlo of the field inputs) and compares them to the PTF;
4. stores the BEST and euptfv2 results and standard deviations in the database;
5. correlates the stored results with texture and bulk density at 0–20 and 20–50 cm, BEST with euptfv2, and infiltration with the soil moisture of the test (exploratory).

Steps 1–3 do not touch the database so you can iterate parameter settings freely to calibrate your euptfv2 calculations. Step 4 inserts the results of step 3 as **calculated** observation logs: it uses the same table as measured values, plus a provenance row (software, version, settings), see [Measured and calculated observations][db_calculated]. A re-run replaces them. Step 5 reads the stored results back from the database.

## Prerequisites

- The raw Beerkan tests and the BEST results are loaded (see [Calculate BEST soil hydraulic properties][calc_best]).
- Soil texture data loaded in the database. At gr-zazari 2025 the texture comes from two laboratories (Agrolab and i-bec), put on one method by [harmonisation][harmonise].
- R with the package euptf2 installed, see [Setup: R and euptf2][setup_r].

## Project folder and notebook

```
xspatula_ai4sh/ai4sh/project_soil_hydraulics/
    soil_water_capacity.ipynb
    process/calculate/soil_water_capacity_<site(s)>.json
    process/plot/plot_soil_hydraulics_<site(s)>.json
    process/insert/insert_swc_results_<site(s)>.json
    process/search/search_dataset_provision_best+euptfv2-xspatula.json
    process/select/select_swc_*.json
    process/correlation/correlate_swc_*.json
    data/                     result files (gitignored)
    data/plot/                figures
```

The notebook `soil_water_capacity.ipynb` has an init cell, the cell `scheme_file = '../scheme_ai4sh.json'`, four run cells and section 5 with seven correlation cells:

| Cell | Process | Job file | Page |
|---|---|---|---|
| 1 Calculate soil water capacity | `soil_water_capacity` (root `calculate_data`) | `soil_water_capacity_se+fi+hr+nl+gr.json` | [Soil water capacity][swc] |
| 2 Plot | `plot_soil_hydraulics` (root `plot`) | `plot_soil_hydraulics_se+fi+hr+nl+gr.json` | [Plot soil hydraulics][plot] |
| 3 Store the results in the database | `insert_tabular_data` (`replace_calculated`) | `insert_swc_results_se+fi+hr+nl+gr.json` | [Soil water capacity, cell 3][swc_store] |
| 4 Search the inserted soil water capacity | `search_observation_values` (root `search_data`) | `search_dataset_provision_best+euptfv2-xspatula.json` | [Soil water capacity, cell 4][swc_search], [Search observation values][search_values] |
| 5.1 Select the data | `select_observations`, `select_indicator_only` | `select_swc_best_targets.json`, `select_swc_euptfv2.json`, `select_swc_soil_features.json` | [Correlations][swc_corr] |
| 5.2–5.5 Correlations A, B, C and scatter plots | `correlate_features` (root `plot`) | `correlate_swc_*.json` | [Correlations][swc_corr] |
| 5.6 Soil moisture of the test | `select_beerkan_tests` (root `select_data`), `correlate_features` | `select_swc_beerkan_tests.json`, `correlate_swc_infiltration_vs_beerkan.json` | [Correlations][swc_corr] |
| 5.7 Sensitivity without uncertain values | `select_observations`, `correlate_features` | `select_swc_best_targets_certain.json`, `correlate_swc_infiltration_vs_soil_certain.json`, `correlate_swc_infiltration_vs_beerkan_certain.json` | [Correlations][swc_corr] |

Each run cell starts with the line `%%script false --no-raise-error`. With the line active the cell is skipped; comment it out (`#%%script ...`) to run the cell. As delivered, cells 1, 2 and 4 run and cell 3 (insert) is off, so *Run all* writes nothing to the database. Iterate with cells 1 and 2, then remove the line of cell 3 to insert the latest results from cell 1, then run cell 4 to check. Section 5 runs on what cell 3 stored.

## Brief discussion on results and interpretation (Lönnstorp)

From `data/swc_se-loennstorp_2024.parquet` (run of 2026-12-28, `short_steady_points: 3`):

- **Tests**: 9 ok, 3 short tests with an uncertain BEST fit (5-a on all 3 pours; 79-d, 80-d on their last 3 of 4 pours), 1 without a BEST fit (9-sand). See [Why tests fail][swc_fail].
- **Ksat**: BEST 0.37–10.8 m/day (11.2 with `short_steady_points: 4`); euptfv2 0.05–0.73 m/day. The field values are well above the PTF predictions, as expected: euptfv2 is trained on laboratory measurements of small cores, while the field ring test also captures macropores and soil structure.
- **FC**: BEST 0.15–0.45; euptfv2 0.26–0.37 m³ m⁻³.
- **WP**: BEST 0.08–0.32; euptfv2 0.11–0.24 m³ m⁻³.
- **PAW**: BEST 0.07–0.14; euptfv2 AWC 0.10–0.13 m³ m⁻³.
- **Uncertainty** (median width of the 5–95 % range): BEST FC 0.047 and PAW 0.012; euptfv2 AWC 0.14 m³ m⁻³. The euptfv2 Ksat range spans 0.00–9.1 m/day. The field method constrains the curve much more tightly than the PTF does.

Except for 16-a and 20-a (close to the 1:1 line) and the organic-rich 5-organic (above it), BEST gives a lower FC and WP than euptfv2 (see [figure 7][plot_fc_wp]). The two retention curves have different model forms (see [Retention models][retention_models]), so part of the difference is the model, not the soil.

## References

- Szabó B, Weynants M, Weber TKD (2021). Updated European hydraulic pedotransfer functions with communicated uncertainties in the predicted variables (euptfv2). *Geoscientific Model Development* 14: 151–175. [doi:10.5194/gmd-14-151-2021](https://doi.org/10.5194/gmd-14-151-2021)
- Lassabatère L, Angulo-Jaramillo R, Soria Ugalde JM, Cuenca R, Braud I, Haverkamp R (2006). Beerkan estimation of soil transfer parameters through infiltration experiments – BEST. *Soil Science Society of America Journal* 70: 521–532.
- Bagarello V, Di Prima S, Iovino M (2014). Comparing alternative algorithms to analyze the Beerkan infiltration experiment. *Soil Science Society of America Journal* 78: 724–736.

[calc_best]: {{ site.baseurl }}/observation/calculate_best_infiltration/
[setup_processes]: {{ site.baseurl }}/setup_process/
[setup_r]: {{ site.baseurl }}/project_soil_hydraulics/setup_r_euptf2/
[swc_job]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#cell-1-calculate
[swc_fail]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#why-tests-fail
[swc]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/
[plot]: {{ site.baseurl }}/project_soil_hydraulics/plot_soil_hydraulics/
[plot_fc_wp]: {{ site.baseurl }}/project_soil_hydraulics/plot_soil_hydraulics/#fc_wp_ptf
[retention_models]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#retention-models
[db_calculated]: {{ site.baseurl }}/setup_db/observation/#measured-and-calculated-observations
[swc_store]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#cell-3-store-the-results-in-the-database
[swc_search]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#cell-4-search-the-stored-results
[search_values]: {{ site.baseurl }}/project_db_crud/search_observation_values/
[swc_corr]: {{ site.baseurl }}/project_soil_hydraulics/swc_correlations/
[harmonise]: {{ site.baseurl }}/observation/harmonisation/
