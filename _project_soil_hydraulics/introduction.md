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
last_modified_at: 2026-12-17 08:00:00 +0100
---

## Purpose

How much water a soil can hold for plants is set by its water retention curve: the water content θ at each suction h. Two points on the curve matter most for crops:

- **Field capacity (FC)**, θ at h = 330 cm: the water left after free drainage;
- **Wilting point (WP)**, θ at h = 15 000 cm: below this, plants cannot extract the water;
- **Plant available water (PAW)** = FC − WP.

The retention curve is usually measured on cores in a laboratory, or estimated from texture with a pedotransfer function (PTF). The Beerkan infiltration test is a third route: a simple field test that, with the BEST (Beerkan Estimation of Soil Transfer) method, gives the retention curve and the saturated hydraulic conductivity (Ksat) of the soil in place.

Starting from the Beerkan tests and the BEST calculation already in the database (see [Calculate BEST soil hydraulic properties][calc_best]), the project:

1. plots the results;
2. applies the European pedotransfer function euptfv2 (Szabó et al. 2021) to the same samples;
3. estimates FC, WP and PAW with uncertainty (Monte Carlo of the field inputs) and compares them to the PTF.

Nothing is written to the database. All output goes to files in the project folder.

## Prerequisites

- The raw Beerkan tests and the BEST results are loaded (cells 3.2.8–3.2.10, see [Calculate BEST soil hydraulic properties][calc_best]), and the Agrolab texture (cell 3.2.1).
- The processes `soil_water_capacity` and `plot_soil_hydraulics` are registered (`setup/setup_processes.ipynb`, see [Setup processes][setup_processes]).
- R with the package euptf2 is installed, see [Setup: R and euptf2][setup_r].

## Project folder and notebook

```
xspatula_ai4sh/ai4sh/project_soil_hydraulics/
    soil_water_capacity.ipynb
    process/calculate/soil_water_capacity_loennstorp.json
    process/plot/plot_soil_hydraulics_loennstorp.json
    data/                     result files (gitignored)
    data/plot/                figures
```

The notebook `soil_water_capacity.ipynb` has an init cell, the cell `scheme_file = '../scheme_ai4sh.json'` and two run cells:

| Cell | Process | Job file | Page |
|---|---|---|---|
| 1 Calculate soil water capacity | `soil_water_capacity` (root `calculate_data`) | `process/calculate/soil_water_capacity_loennstorp.json` | [Soil water capacity][swc] |
| 2 Plot | `plot_soil_hydraulics` (root `plot`) | `process/plot/plot_soil_hydraulics_loennstorp.json` | [Plot soil hydraulics][plot] |

Each run cell starts with the line `%%script false --no-raise-error`. With the line active the cell is skipped; comment it out (`#%%script ...`) to run the cell. As delivered, cell 1 is skipped (the calculation takes a while because of the Monte Carlo) and cell 2 runs. Activate cell 1 for the first run.

## Data so far

se-loennstorp 2024 (Sweden): 13 Beerkan tests from August 2024, topsoil 0–20 cm, texture, organic carbon, pH and CEC from Agrolab. More sites will follow.

## Results in brief

From `data/swc_se-loennstorp_2024.parquet`:

- **Tests**: 9 ok, 3 short tests with an uncertain BEST fit (5-a, 79-d, 80-d; 3–4 pours), 1 without a BEST fit (9-sand).
- **Ksat**: BEST 0.37–11.2 m/day; euptfv2 0.05–0.73 m/day. The field values are well above the PTF predictions, as expected: euptfv2 is trained on laboratory measurements of small cores, while the field ring test also captures macropores and soil structure.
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
[swc]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/
[plot]: {{ site.baseurl }}/project_soil_hydraulics/plot_soil_hydraulics/
[plot_fc_wp]: {{ site.baseurl }}/project_soil_hydraulics/plot_soil_hydraulics/#fc_wp_ptf
[retention_models]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#retention-models
