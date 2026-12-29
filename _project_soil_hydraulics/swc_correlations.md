---
title: "Soil Water Capacity Correlations"
layout: single
sidebar:
  nav: "project_soil_hydraulics"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Notebook section 5: exploratory correlations of the stored BEST results with texture and bulk density at 0–20 and 20–50 cm of the same sampling point, of BEST with euptfv2, and of infiltration with the soil moisture of the test. Pooled and within-site r, Benjamini-Hochberg FDR, scatter plots per site."
permalink: /project_soil_hydraulics/swc_correlations/
author_profile: false
date: 2026-12-28 20:00:00 +0100
last_modified_at: 2026-12-29 19:45:00 +0100
---

Section 5 of `ai4sh/project_soil_hydraulics/soil_water_capacity.ipynb` asks two questions:

- How do the soil water capacity indicators relate to sand, silt, clay and bulk density at 0–20 and 20–50 cm?
- How well do BEST and euptfv2 agree?

It reads the results that [cell 3][swc_store] stored in the database and uses [correlate_features][corr_features] (root `plot`), the same process as in [Enzymes vs eDNA: correlations][edna_corr], plus the new `select_beerkan_tests` (root `select_data`).

The analysis is **exploratory**. It has small n (62–79 tests per target, 6–28 per site), no holdout, and uncertain values (short tests, extrapolated infiltration depths) are included. [Cell 5.7](#57-sensitivity-without-uncertain-values) repeats A and 5.6 without them. Report r together with n and q, not only the stars.
{: .notice--warning}

## Validity: what can be read from which correlation

### Circularity

The analysis is split into three blocks:

- **Block A: measured infiltration vs soil (the real question).** The final infiltration rate and the infiltration depths at 100 s and 1000 s come from the measured infiltration curve; a depth after the end of the test is extrapolated (see [Results](#results)). Sorptivity and Ks come mainly from the infiltration.
- **Block B: derived retention vs soil (a consistency check).**
  - BEST takes n and m of the retention curve from the **0–20 cm particle size distribution**.
  - θs is the final soil moisture of the test, and at fi-jokioinen the porosity 1 − BD/2.65.
  - So field capacity, wilting point and plant available water against 0–20 cm texture and bulk density are **largely correlated by construction**.
- **Block C: BEST vs euptfv2.** euptfv2 is computed from texture, bulk density, organic carbon and depth. It is never correlated with its own inputs, only compared with BEST.

The 20–50 cm values are not BEST inputs. They do, however, correlate with the 0–20 cm values of the same point.

### Pooled and within-site r

The five sites are very different, so a pooled r mostly measures differences **between sites**. With `group_by: sampling_log` each pair also gets a **within-site r**:

- the site means are removed;
- for Spearman, the values are ranked within each site first.

Read the within-site r as the soil effect.

A site enters the within-site r of a pair only with at least `min_group_n` (6) pairs. How many sites enter depends on the pair:
- the infiltration depths and θs: all 5 sites, with 79 tests against bulk density and test moisture, 77 against 0–20 cm texture and 74 against 20–50 cm texture;
- the final infiltration rate: 4 sites (62 tests);
- FC, WP, PAW, sorptivity and Ks: 4 sites (fi, gr, nl, se; 58 tests).

hr-neretva has too few tests with texture, so it is in the pooled r of the texture-based targets only. Before the harmonisation gr-zazari was left out as well, because it had 0–20 cm texture for only 4 tests.

**Why a permutation p.** The within-site p shuffles the feature within each site 4 999 times. This is two-sided: p = (1 + #\|r_perm\| ≥ \|r\|) / 5 000.
- A t approximation gave 8 % false positives for Spearman with small groups (groups of 8 and 15, α 0.05).
- The permutation p gave 4.5–5.8 % in simulations, and 5.2 % for Pearson-within.

q is Benjamini–Hochberg per target and method, as for the pooled r.

### Matching by sampling point

The 20–50 cm values belong to **other samples** of the same sampling point. `match_level: point` therefore matches on the sampling log plus the sample name before `@`: `1-sand@0-20` and `1-sand@20-50` are point `1-sand`. The feature columns get the depth, e.g. `clay (<0.002 mm)@0-20` and `clay (<0.002 mm)@20-50`.

## Notebook section 5

Each cell starts with `#%%script false --no-raise-error`. As delivered, the line is commented out and the cell runs. Section 5 reads from the database, so run [cell 3][swc_store] first.

| Cell | Process | Job files (`ai4sh/project_soil_hydraulics/process/…`) | What |
|---|---|---|---|
| 5.1 | `select_observations`, `select_indicator_only` | `select_swc_best_targets.json`, `select_swc_euptfv2.json`, `select_swc_soil_features.json` | BEST and euptfv2 by provision (0–20 cm, uncertain values kept); clay, silt and sand (Agrolab fine/coarse fractions, i-bec direct values) and bulk density at 0–50 cm (both depths), with `provision_array: ["ai4sh-agrolab", "ai4sh-ibec", "soil cylinder"]`, `provision_scope: sample` (one laboratory per sample) and `harmonise: default` |
| 5.2 A | `correlate_features` | `correlate_swc_infiltration_vs_soil.json` | Measured infiltration vs clay, silt, sand and bulk density at both depths |
| 5.3 B | `correlate_features` | `correlate_swc_retention_vs_soil.json` | θs, FC, WP and PAW vs the same; circular for 0–20 cm |
| 5.4 C | `correlate_features` | `correlate_swc_best_vs_euptfv2.json` | BEST vs euptfv2 (`match_level: sample`, `feature_prefix: euptfv2`) |
| 5.5 | `correlate_features` | `correlate_swc_infiltration_vs_soil_scatter.json`, `correlate_swc_best_vs_euptfv2_scatter.json` | Scatter plots of the main pairs. Same settings as 5.2 and 5.4, so the same r and q, with `report: none` (no matrix plot; the csv and json are written as `{output_name}`, ending in `_pairs`) |
| 5.6 | `select_beerkan_tests`, `correlate_features` | `select_swc_beerkan_tests.json`, `correlate_swc_infiltration_vs_beerkan.json` | Infiltration targets vs initial and final soil moisture, Δθ and bulk density of the test, with scatter plots |
| 5.7 | `select_observations`, `correlate_features` | `select_swc_best_targets_certain.json`, `correlate_swc_infiltration_vs_soil_certain.json`, `correlate_swc_infiltration_vs_beerkan_certain.json` | 5.1, 5.2 and 5.6 again, with `exclude_uncertain: true`; outputs end in `_certain`. One cell runs the three jobs |

Selections are saved under `data/observation/{provision tag}/ai4sh/` (`swc_best`, `swc_best_certain`, `swc_euptfv2`), `data/indicator/ai4sh/` (`swc_soil_0-50`) and `data/beerkan/ai4sh/` (`beerkan_tests`). Correlation results go to `data/correlation/`.

### Cell 5.2: the job of block A

```python
#%%script false --no-raise-error
process_file = 'project_soil_hydraulics/process/correlation/correlate_swc_infiltration_vs_soil.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:

    Run_process(structured_process_D, scheme_params_D)
```

```json
{
  "process": [
    {
      "process": "correlate_features",
      "parameters": {
        "target_root_fp": "./project_soil_hydraulics/data/observation/best-steady-xspatula/ai4sh",
        "target_dataframe": "swc_best",
        "target_array": [
          "infiltration depth 100s",
          "infiltration depth 1000s",
          "final infiltration rate",
          "sorptivity",
          "saturated hydraulic conductivity"
        ],
        "spearman": true,
        "pearson": true,
        "test_size": 0,
        "min_n": 10,
        "alpha": 0.05,
        "fdr": "bh",
        "feature_root_fp": "./project_soil_hydraulics/data/indicator/ai4sh",
        "feature_dataframe": "swc_soil_0-50",
        "feature_array": [
          "clay (<0.002 mm)",
          "silt",
          "sand",
          "bulk density"
        ],
        "exclude_feature_array": "",
        "match_level": "point",
        "depth_array": [
          "0-20",
          "20-50"
        ],
        "group_by": "sampling_log",
        "min_group_n": 6,
        "derived_features": "sand = fine sand (0.06-0.2 mm) + coarse sand (0.2 - 2.0 mm) | sand (0.06-2.0 mm); silt = fine silt (0.002-0.02 mm) + coarse silt (0.02-0.06 mm) | silt (0.002-0.06 mm)",
        "feature_prefix": "",
        "report": "matrix",
        "top_n": 0,
        "output_root_fp": "./project_soil_hydraulics/data/correlation",
        "show": true,
        "save": true,
        "plot_format": [
          "png",
          "pdf"
        ],
        "output_name": "swc_infiltration_vs_soil"
      }
    }
  ]
}
```

- `sand` and `silt` are `derived_features`, computed before the depth pivot. `|` separates alternatives: per row the first alternative with all its parts present is used. Here that is the sum of the Agrolab fractions, else the direct i-bec value.
- **gr-zazari 2025** has texture from two laboratories, Agrolab and i-bec, with different methods; the i-bec values are translated to the Agrolab methods, for now 1:1. See [Harmonisation of provisions][harmonise].
- The other jobs differ in `target_array`, the feature file, `match_level` (`sample` for 5.4 and 5.6), `feature_prefix` (5.4) and `scatter_array` (5.5, 5.6).
- The new parameters are described in [correlate_features: parameters][corr_params].

### select_beerkan_tests

The soil moisture of the test is a test condition, not an indicator, so `select_indicator_only` does not reach it. `select_beerkan_tests` (root `select_data`) reads the raw Beerkan tests.

- **Output:** one row per test, with the sample keys and these columns:
  - `initial soil moisture`, `final soil moisture` and `soil moisture change` (final − initial), all vol vol⁻¹;
  - `beerkan bulk density` (the initial value, else the final one), g cm⁻³;
  - `n pours` and `test seconds`;
  - `ring diameter` (cm) and `water volume` (ml).
- **Parameters:** `dataset` (required), `campaign`, `sampling_log`, `sample_array`, `min_profile` (0), `max_profile` (20), `output_root_fp` (`./data`), `output_name` (`default` = `beerkan_tests`).
- **Saved:** `{output_root_fp}/beerkan/{scope tag}/{output_name}.parquet`, plus a `.json` with units and counts.
- **Code:** `_Select_beerkan_tests` in `src/ai4sh/select.py`; the SQL is `_Retrieve_beerkan_tests_for_scope` in `src/postgres/pg_ai4sh.py`. Definition: `setup/zzz/ai4sh/setup_processes/json/select/select_beerkan_tests_v10_sql.json`. A database set up before 2026-12-28 must run [setup processes][setup_process] again.

The 2026-12-29 run selected 86 tests in 5 sites: gr-zazari 31, nl-boermarke-zeijen 28, se-loennstorp 13, hr-neretva 8, fi-jokioinen 6.

## Results

Thomas's rerun of 2026-12-29 18:40, on the rebuilt database, with the gr-zazari texture from Agrolab and i-bec. The values are from the csv files in `data/correlation/`. The notation is r Spearman (q), pooled / within sites, unless Pearson is named. Infiltration depths are in cm, rates in m day⁻¹.

**79 tests have BEST targets** (`swc_best`): gr-zazari 28, nl-boermarke-zeijen 24, se-loennstorp 13, hr-neretva 8, fi-jokioinen 6.
- FC, WP, PAW, Ks and sorptivity need texture: 62 tests (before the harmonisation: 43). The final infiltration rate has 67 (47).
- The increase is gr-zazari, which now has texture for 30 of its 31 tests (i-bec 26, Agrolab 4).
- Tests without texture keep porosity, θs and the infiltration depths (hr-neretva `1-r`, `10-r`).
- 7 of the 86 Beerkan tests have no values at all, e.g. tests with fewer than 2 pours.
{: .notice--info}

**Infiltration depths after the end of the test are extrapolated.**
- `infiltration depth 100s` and `1000s` come from the two-term fit I = a√t + b·t.
- With `depth_beyond_test: uncertain` (the BEST default since 2026-12-29), a depth at a time after the end of the test is stored as uncertain (`?value`), with a flag giving the test length.
- In the rerun this applies to **53 of the 79 depths at 1000 s and 6 at 100 s**.
- Blocks A and 5.6 include them. [5.7](#57-sensitivity-without-uncertain-values) leaves them out (`exclude_uncertain: true`), together with the uncertain values of the short tests.
{: .notice--warning}

### A: measured infiltration vs soil

| Pair | n | Spearman pooled (q) | Spearman within (q) | Pearson pooled (q) |
|---|---|---|---|---|
| infiltration depth 100 s vs clay@0-20 | 77 | +0.30 (0.06) | +0.07 (0.79) | **+0.36 (0.011)** |
| infiltration depth 100 s vs sand@0-20 | 77 | −0.24 (0.12) | +0.05 (0.79) | **−0.31 (0.014)** |
| infiltration depth 100 s vs silt@0-20 | 77 | +0.13 (0.28) | −0.20 (0.35) | +0.19 (0.12) |
| infiltration depth 100 s vs clay@20-50 | 74 | +0.22 (0.12) | −0.01 (0.96) | **+0.34 (0.011)** |
| infiltration depth 100 s vs bulk density@20-50 | 79 | −0.18 (0.15) | −0.29 (0.22) | −0.20 (0.12) |
| infiltration depth 1000 s vs clay@0-20 | 77 | +0.17 (0.50) | +0.08 (0.62) | **+0.32 (0.036)** |
| infiltration depth 1000 s vs sand@0-20 | 77 | −0.10 (0.50) | +0.10 (0.62) | **−0.27 (0.046)** |
| final infiltration rate vs clay@0-20 | 67 | +0.24 (0.20) | +0.17 (0.52) | **+0.33 (0.033)** |
| final infiltration rate vs sand@0-20 | 67 | −0.20 (0.20) | +0.06 (0.76) | **−0.30 (0.033)** |
| Ks vs bulk density@0-20 | 62 | −0.21 (0.40) | −0.23 (0.28) | **−0.39 (0.016)** |

- **No Spearman pair and no within-site pair passes FDR**, as before. Spearman is the primary method and decides `significant` in the csv.
- **With the gr-zazari 0–20 cm texture**, n of the 0–20 cm pairs rose from 53 to 77 for the depths, and to 67 for the rate and 62 for S and Ks.
- **More pooled Pearson stars:** 12 pairs pass, against 3 before:
  - the 100 s depth vs clay and sand at both depths;
  - the 1000 s depth and the final rate vs clay@0-20, sand@0-20 and clay@20-50;
  - Ks and sorptivity vs bulk density@0-20.
- **Pooled**, infiltration rises with clay and falls with sand.
- **Within sites**, silt is negative for all five targets (−0.20 to −0.35), and sand@0-20 is about 0 (+0.05 to +0.13). The flip to the physically expected sign of sand, seen with 3 sites, is gone. No within-site pair passes.
- **The clay stars are carried by fast, extrapolated tests.**
  - Without hr-neretva 5-r alone, Pearson of clay@0-20 drops from +0.36 to +0.22 (100 s), +0.32 to +0.15 (1000 s) and +0.33 to +0.16 (final rate). Spearman hardly moves (+0.30 → +0.28).
  - Without all uncertain values (5.7), the texture stars of the 100 s depth disappear.
  - **Texture has no robust effect on infiltration in this data.**

**hr-neretva 5-r is kept.**
- Its 5 pours infiltrated in 15 s. Thomas has confirmed that the pour times are correct, so they point to very fast infiltration, e.g. through macropores or cracks.
- Its depths at 100 s (25 cm) and 1000 s (253 cm) are extrapolated far beyond the 15 s test (×7 and ×67 in time), and they are stored as uncertain. Their magnitude is therefore not reliable.
- Its final infiltration rate (220 m day⁻¹) is stored uncertain too, since 2026-12-29: its pours take 2.8 s on average, below `min_pour_seconds` (5 s), so the hand-timing error is 15–30 % of the rate.
- Read 5-r as "very fast infiltration, magnitude uncertain". 5.7 leaves it out.
- **A second fast test, gr-zazari 46** (4 pours in 24 s, 19 cm at 100 s, 194 cm at 1000 s, both uncertain; final rate 187 m day⁻¹) now has i-bec texture (clay 27 %) and enters all pairs.

[![Matrix A]({{ "/assets/media/project_soil_hydraulics/swc_infiltration_vs_soil.png" | relative_url }})]({{ "/assets/media/project_soil_hydraulics/swc_infiltration_vs_soil.png" | relative_url }})

**Figure 1.** Block A: Spearman, Pearson, Spearman-within and Pearson-within r of the infiltration targets (rows, with n) against clay, silt, sand and bulk density at 0–20 and 20–50 cm of the same point (columns). Bold with * = q < 0.05 (Benjamini–Hochberg per target and method).

[![Scatter A]({{ "/assets/media/project_soil_hydraulics/swc_infiltration_vs_soil_pairs_scatter.png" | relative_url }})]({{ "/assets/media/project_soil_hydraulics/swc_infiltration_vs_soil_pairs_scatter.png" | relative_url }})

**Figure 2.** Block A, the main pairs. Each point is one Beerkan test, coloured by site. The dashed lines are least-squares lines per site (sites with ≥ 3 points); the black line is the least-squares line over all points. The title gives n, then r (q) for Spearman (sp), Pearson (pe), sp-within and pe-within. The green point top left (sand) and top right (clay) is hr-neretva 5-r. The orange point at 19 cm (100 s), 194 cm (1000 s) and 187 m day⁻¹ (final rate) is gr-zazari 46.

### B: derived retention vs soil (circular)

**The retention curve is computed from the texture and the bulk density.**
- BEST takes the shape parameters n and m of the van Genuchten–Burdine retention curve from the **0–20 cm particle size distribution** and the **porosity** 1 − BD/2.65 (Haverkamp et al.; `best_infiltration.Retention_shape`).
- θs is the final soil moisture of the test, or the porosity at fi-jokioinen.
- Field capacity, wilting point and plant available water are θ(h) of that curve at 330 cm and 15 000 cm.

So **their correlation with 0–20 cm texture and bulk density is largely by construction**. The figure shows the model, not a soil relation. Block B is a **consistency check**: it confirms that BEST behaves as its equations say.

| Target vs | n | Spearman pooled (q) | Spearman within (q) |
|---|---|---|---|
| field capacity vs clay@0-20 | 62 | +0.89 (< 0.001) | +0.62 (0.002) |
| field capacity vs sand@0-20 | 62 | −0.80 (< 0.001) | −0.18 (0.25) |
| wilting point vs clay@0-20 | 62 | +0.92 (< 0.001) | +0.68 (0.002) |
| plant available water vs clay@0-20 | 62 | +0.61 (< 0.001) | +0.26 (0.23) |
| field capacity vs clay@20-50 | 60 | +0.84 (< 0.001) | +0.38 (0.018) |
| wilting point vs clay@20-50 | 60 | +0.86 (< 0.001) | +0.42 (0.012) |
| field capacity vs bulk density@0-20 | 62 | −0.08 (0.59) | −0.40 (0.018) |
| saturated water content vs bulk density@0-20 | 79 | −0.27 (0.12) | −0.21 (0.25) |

- **The 20–50 cm columns are less circular**, because they are not BEST inputs. But they correlate with 0–20 cm at the same point, so they partly inherit the construction.
  - With 4 sites, clay@20-50 now also passes within sites (FC +0.38, WP +0.42), and so does sand@20-50 (FC −0.40, WP −0.39; q ≤ 0.018).
  - With 3 sites these were ≈ 0 within; the change comes with the 21 gr-zazari tests.
  - Pearson-within is higher (FC +0.66, WP +0.72, q 0.001).
- **Bulk density** enters the curve through the porosity. Within sites, a denser soil gives a lower FC and WP (−0.40, −0.42; q ≤ 0.018), which is the model, not a soil relation.
- **The within-site r** removes the site differences. A within-site r that stays high (WP vs clay@0-20) still reflects the model: points with more clay get a steeper curve.
- **PAW** no longer passes within sites (+0.26, q 0.23; with 3 sites +0.52).
- **θs** (n 79, the final moisture, not computed from texture) has no Spearman pair that passes FDR. That fits a field measurement rather than a model output. Pearson-within passes narrowly against bulk density@0-20 (−0.31, q 0.038) and clay@20-50 (+0.28, q 0.035).
- In the within-site columns 4 sites enter for FC, WP and PAW (fi, gr, nl, se, each with ≥ 6 tests), and 5 for θs.

[![Matrix B]({{ "/assets/media/project_soil_hydraulics/swc_retention_vs_soil.png" | relative_url }})]({{ "/assets/media/project_soil_hydraulics/swc_retention_vs_soil.png" | relative_url }})

**Figure 3.** Block B: Spearman, Pearson, Spearman-within and Pearson-within r of θs, FC, WP and PAW (rows, with n) against clay, silt, sand and bulk density at 0–20 and 20–50 cm of the same point (columns). Bold with * = q < 0.05. The 0–20 cm texture and the bulk density columns are circular: BEST computes the retention curve from them.

[![Scatter B]({{ "/assets/media/project_soil_hydraulics/swc_retention_vs_soil_scatter.png" | relative_url }})]({{ "/assets/media/project_soil_hydraulics/swc_retention_vs_soil_scatter.png" | relative_url }})

**Figure 4.** Block B: field capacity against clay@0-20 (n 62; Spearman +0.89 pooled, +0.62 within, q 0.002). All site lines are positive. Titles as in figure 2.

The job `correlate_swc_retention_vs_soil.json` draws this pair with `scatter_array: ["field capacity vs clay (<0.002 mm)@0-20"]`. Any other pair can be drawn by adding `"target vs feature"` entries to `scatter_array`, with the feature named as in the csv including the depth (e.g. `"wilting point vs sand@20-50"`), and rerunning the cell.

### C: BEST vs euptfv2

| BEST vs euptfv2 | n | Spearman pooled (q) | Spearman within (q) | Pearson within (q) |
|---|---|---|---|---|
| field capacity | 62 | +0.84 (< 0.001) | +0.59 (< 0.001) | +0.74 (< 0.001) |
| wilting point | 62 | +0.88 (< 0.001) | +0.71 (< 0.001) | +0.81 (< 0.001) |
| plant available water | 62 | +0.36 (0.007) | +0.26 (0.11) | +0.22 (0.18) |
| saturated hydraulic conductivity | 62 | −0.03 (0.80) | −0.16 (0.34) | −0.13 (0.26) |
| saturated water content | 77 | +0.20 (0.19) | +0.15 (0.42) | +0.24 (0.06) |
| BEST θs vs euptfv2 Ks | 77 | −0.24 (0.19) | −0.32 (0.11) | **−0.35 (0.008)** |

- **FC and WP agree**, both pooled and within sites, more clearly than with 3 sites. **PAW agrees less.** Both methods use the 0–20 cm texture, so a high pooled r is expected. The within-site r shows whether they also rank the points of a site alike.
- **Ks does not agree at all.** This is the open Ksat question of the project: the field ring test also captures macropores and structure, while euptfv2 is trained on laboratory cores (see [the introduction][intro_ksat]). gr-zazari has BEST Ks up to 23 m day⁻¹ at euptfv2 Ks below 0.2.
- **θs:**
  - BEST θs is the field-measured final moisture, not saturation, so the agreement is weak (+0.20 pooled, +0.15 within).
  - In figure 5, nl-boermarke-zeijen is the site with a negative slope.
  - BEST θs against euptfv2 Ks is negative. This is expected: coarse soils have a low porosity and a high Ks.

[![Scatter C]({{ "/assets/media/project_soil_hydraulics/swc_best_vs_euptfv2_pairs_scatter.png" | relative_url }})]({{ "/assets/media/project_soil_hydraulics/swc_best_vs_euptfv2_pairs_scatter.png" | relative_url }})

**Figure 5.** Block C: BEST (y) against euptfv2 (x) for the same 0–20 cm samples, coloured by site, with per-site and overall least-squares lines; titles as in figure 2. θs and FC, WP, PAW in m³ m⁻³; Ks in m day⁻¹.

### 5.6: soil moisture of the test vs infiltration

| Pair | n | Spearman pooled (q) | Spearman within (q) | Pearson within (q) |
|---|---|---|---|---|
| sorptivity vs Δθ | 62 | +0.55 (< 0.001) | +0.30 (0.10) | +0.21 (0.08) |
| Ks vs Δθ | 62 | +0.44 (0.002) | +0.28 (0.13) | +0.18 (0.15) |
| sorptivity vs final soil moisture | 62 | +0.48 (< 0.001) | +0.39 (0.027) | +0.46 (0.002) |
| Ks vs final soil moisture | 62 | +0.41 (0.002) | +0.41 (0.019) | +0.45 (0.002) |
| infiltration depth 100 s vs Δθ | 79 | +0.27 (0.03) | +0.13 (0.36) | −0.10 (0.26) |
| infiltration depth 100 s vs initial soil moisture | 79 | +0.00 (0.99) | +0.24 (0.13) | **+0.35 (0.002)** |
| infiltration depth 1000 s vs initial soil moisture | 79 | +0.04 (0.71) | +0.27 (0.10) | **+0.31 (0.01)** |
| infiltration depth 100 s vs final soil moisture | 79 | +0.37 (0.003) | +0.31 (0.08) | +0.27 (0.02) |
| final infiltration rate vs final soil moisture | 67 | +0.41 (0.002) | +0.28 (0.21) | +0.04 (0.77) |

- **Initial soil moisture has no clear relation to the infiltration depths.**
  - Pooled r ≈ 0. Within sites it is positive, the opposite of the expectation that a drier soil takes up more water. Pearson-within passes FDR.
  - Figure 6 shows why. The fastest tests, hr-neretva 5-r and gr-zazari 46, 58, 36 and 12 (all with depths stored uncertain), started wet (θ0 0.28–0.40).
  - Without the uncertain values (5.7) the positive Pearson-within disappears (+0.14, q 0.21) and Spearman is −0.16 (n 73): the expected sign, but not significant.
  - The positive sign is an artefact of a few extrapolated depths, not an effect of soil moisture.
  - The depth rows do not depend on texture and are the same as before the harmonisation.
- **Δθ vs sorptivity and Ks is partly circular**, because BEST computes both from Δθ. With 4 sites it passes pooled only; within sites it no longer passes (with 3 sites: S +0.66, Ks +0.49).
- **Final soil moisture follows the infiltrated water.** It is an effect of the test, not a cause. With gr-zazari added it also passes within sites for S and Ks.
- `n pours` is left out of the features, because a faster test has more pours in the same time.

[![Scatter 5.6]({{ "/assets/media/project_soil_hydraulics/swc_infiltration_vs_beerkan_scatter.png" | relative_url }})]({{ "/assets/media/project_soil_hydraulics/swc_infiltration_vs_beerkan_scatter.png" | relative_url }})

**Figure 6.** Infiltration depth 100 s and 1000 s and final infiltration rate against the initial soil moisture (θ0, m³ m⁻³), and infiltration depth 100 s against the change of soil moisture Δθ, coloured by site; titles as in figure 2. The green point at 25 cm (100 s) is hr-neretva 5-r, the orange point at 19 cm is gr-zazari 46.

### 5.7 Sensitivity: without uncertain values

`select_swc_best_targets_certain.json` is the 5.1 BEST selection with `exclude_uncertain: true`, saved as `swc_best_certain`. Only the uncertain values are blanked; the other values of the test are kept. The jobs of A and 5.6 then run on it (`*_certain`).

Left out are the infiltration depths extrapolated beyond the end of the test and the BEST values of the short tests:

| Target | n all | n certain |
|---|---|---|
| infiltration depth 100 s | 79 | 73 |
| infiltration depth 1000 s | 79 | 26 |
| final infiltration rate | 67 | 34 |
| sorptivity, saturated hydraulic conductivity | 62 | 32 |

- The 100 s depth loses the 6 fast tests, among them hr-neretva 5-r and gr-zazari 46.
- The 1000 s depth keeps only the 26 tests that lasted ≥ 1000 s; 2 sites enter its within-site r (17 tests).
- The rate, S and Ks lose about half their tests, the uncertain ones: 33 final rates (gr-zazari 13, nl-boermarke-zeijen 12, fi 4, se 3, hr 1) and 30 values of S and Ks (gr 12, nl 11, fi 4, se 3).

| Pair (depth 100 s vs) | Pearson pooled (q), all → certain | Pearson-within (q), all → certain | Spearman, all → certain |
|---|---|---|---|
| clay@0-20 | **+0.36 (0.011)** → +0.23 (0.27) | +0.24 (0.19) → +0.22 (0.18) | +0.30 → +0.24 |
| clay@20-50 | **+0.34 (0.011)** → +0.10 (0.39) | +0.30 (0.12) → +0.04 (0.72) | +0.22 → +0.12 |
| sand@0-20 | **−0.31 (0.014)** → −0.19 (0.27) | −0.14 (0.28) → −0.18 (0.18) | −0.24 → −0.15 |
| initial soil moisture | +0.21 (0.13) → −0.06 (0.60) | **+0.35 (0.002)** → +0.14 (0.21) | +0.00 → −0.16 |
| final soil moisture | +0.25 (0.11) → **+0.35 (0.011)** | **+0.27 (0.018)** → **+0.35 (0.008)** | +0.37 → +0.33 |
| soil moisture change | +0.01 (0.95) → **+0.31 (0.015)** | −0.10 (0.26) → +0.19 (0.12) | +0.27 → +0.35 |
| beerkan bulk density | −0.11 (0.44) → −0.19 (0.15) | −0.14 (0.26) → **−0.31 (0.041)** | −0.13 → −0.09 |

- **Texture:** the pooled Pearson stars of A disappear. Spearman changes little, which is the robust reading: no significant texture effect on the 100 s depth.
- **Initial soil moisture:** the positive within-site r of 5.6 disappears; Spearman becomes weakly negative (−0.16, q 0.23). The "wetter soil infiltrates more" of 5.6 was an artefact of the extrapolated tests.
- **Final soil moisture and Δθ** stay positive and pass FDR. They are effects, not causes: more infiltrated water gives a wetter soil.
- **Bulk density of the test:** Pearson-within −0.31 (q 0.041), Spearman-within −0.22. A denser soil infiltrates less; a weak hint from one Pearson value, not a result.
- **1000 s depth:** too few complete tests (26) for a robust analysis; no pair passes.
- **Final infiltration rate** (n 34): it falls with the bulk density of the test (Spearman −0.43, q 0.024) and rises with the final soil moisture (+0.49, q 0.014), both pooled. Against bulk density@0-20 Spearman is −0.42 (q 0.054). Within sites (3 sites, 28 tests) no Spearman pair passes. A lead in the physically expected direction.
- **Ks vs 0–20 cm texture:** within sites, Ks falls with silt (Spearman −0.64, q 0.005) and rises with sand (+0.58, q 0.022). This now rests on 3 sites and 26 tests (before the harmonisation: 2 sites, 17 tests, −0.74 and +0.72). Still a lead to follow up, not a result: pooled, the pairs do not pass.

[![Scatter A certain]({{ "/assets/media/project_soil_hydraulics/swc_infiltration_vs_soil_certain_scatter.png" | relative_url }})]({{ "/assets/media/project_soil_hydraulics/swc_infiltration_vs_soil_certain_scatter.png" | relative_url }})

**Figure 7.** Block A without uncertain values: the pairs of the first two panels of figure 2, and the 1000 s depth against clay@20-50. hr-neretva 5-r and gr-zazari 46 are gone; the 1000 s panel has 25 tests, 2 sites in the within-site r.

[![Scatter 5.6 certain]({{ "/assets/media/project_soil_hydraulics/swc_infiltration_vs_beerkan_certain_scatter.png" | relative_url }})]({{ "/assets/media/project_soil_hydraulics/swc_infiltration_vs_beerkan_certain_scatter.png" | relative_url }})

**Figure 8.** 5.6 without uncertain values: the pairs of figure 6. hr-neretva 5-r is left out of all panels, its final rate too (fast pours, see block A). In the final rate panel (n 34), Pearson-within +0.46 (q 0.03) is not matched by Spearman-within (+0.32, q 0.16).

[swc_store]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#cell-3-store-the-results-in-the-database
[corr_features]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_correlation/
[corr_params]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_correlation/#parameters
[edna_corr]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_correlation/
[setup_process]: {{ site.baseurl }}/setup_process/
[harmonise]: {{ site.baseurl }}/observation/harmonisation/
[intro_ksat]: {{ site.baseurl }}/project_soil_hydraulics/#brief-discussion-on-results-and-interpretation-lönnstorp
