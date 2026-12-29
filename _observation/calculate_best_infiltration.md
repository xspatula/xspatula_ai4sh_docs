---
title: "Calculate BEST Soil Hydraulic Properties"
layout: single
sidebar:
  nav: "observation"
  nav2: "loading_data"
excerpt: "Cells 3.2.9 and 3.2.10 of insert_ai4sh_data.ipynb calculate BEST (Beerkan Estimation of Soil Transfer parameters) soil hydraulic properties from the raw Beerkan tests and the soil texture, and insert them under the provision best-steady xspatula."
permalink: /observation/calculate_best_infiltration/
author_profile: false
date: 2026-12-16 08:00:00 +0100
last_modified_at: 2026-12-29 19:30:00 +0100
---

Cells **3.2.9** and **3.2.10** of `./ai4sh/import_data/insert_ai4sh_data.ipynb` (see [Load all data][all_data]) derive soil hydraulic properties from the raw Beerkan infiltration tests with BEST (Beerkan Estimation of Soil Transfer parameters):

- **3.2.9 Calculate BEST soil hydraulic properties from the raw Beerkan data** reads the raw tests (cell 3.2.8, table `observation.infiltration_beerkan`) and the texture of the same samples (Agrolab, cell 3.2.1; at gr-zazari also i-bec, cell 3.2.3). It writes import-format Excel files, a JSON sidecar and a plot. Nothing is written to the database.
- **3.2.10 Load calculated BEST soil hydraulic properties** inserts the Excel files with `insert_tabular_data`.

The results are stored under their own provision, `best-steady xspatula`. They never overwrite the partner's ready-made results (fallback cell 3.2.11, [Insert BEST infiltration data][insert_best]), and the two can be compared.

In short: the infiltration curve gives how fast water enters the soil, and the texture gives the shape of the soil's pore size distribution. BEST combines the two into a water retention curve and a hydraulic conductivity curve, and from those the saturated hydraulic conductivity, field capacity, wilting point and plant available water.

## Prerequisites

- The raw Beerkan tests are loaded ([Insert Beerkan raw infiltration data][insert_beerkan], cell 3.2.8).
- The texture of the same samples is loaded (`ai4sh-agrolab`, [Insert Agrolab data][insert_agrolab], cell 3.2.1; for gr-zazari also `ai4sh-ibec`, cell 3.2.3).
- The utility records from [Load utility data] (block 1, cell 1.3), in `ai4sh/import_data/utility/observation/excel/`:

| File | Record |
|---|---|
| `provider.xlsx` | provider `xspatula` |
| `provision.xlsx` | provisions `best-steady xspatula` and `best-slope xspatula` (alias = name, tags `best-steady-xspatula` and `best-slope-xspatula`, apparatus `infiltration`, method tier `field`) |
| `analysis_method.xlsx` | analysis methods `best-steady` and `best-slope` |
| `indicator.xlsx` | `wilting point` (quantity `soil water content`), since 2026-12-27 |
| `provision_indicator.xlsx` | for each of the two provisions the 13 indicators and units of `best infiltration`, plus `wilting point` (vol·vol⁻¹), see [Indicators](#indicators) |

- The process `calculate_best_infiltration` is registered (root `calculate_data`, see [Root process calculate_data](#root-process-calculate_data)).

## Method

{% capture notice-1 %}
#### BEST in xspatula

Code: `src/ai4sh/best_infiltration.py` (pure numpy/scipy, no database).

1. **Cumulative infiltration** I(t) from the pour times, the water volume and the ring diameter.
2. **Particle size distribution** fit F(D) = [1 + (D<sub>g</sub>/D)<sup>N</sup>]<sup>−M</sup>, M = 1 − 2/N, on five texture classes (clay, fine silt, coarse silt, fine sand, coarse sand). Three classes (clay, silt, sand) are an option, and the fallback when the five are missing.
3. **Shape parameters** n and m (m = 1 − 2/n, Burdine) of the van Genuchten retention curve θ(h) = θ<sub>s</sub>[1 + (h/h<sub>g</sub>)<sup>n</sup>]<sup>−m</sup>, and η of the Brooks–Corey conductivity curve K(θ) = K<sub>s</sub>(θ/θ<sub>s</sub>)<sup>η</sup> (Lassabatère et al. 2006).
4. **BEST-steady** (Bagarello et al. 2014, default): a linear fit on the last 4 points gives the steady infiltration rate and the intercept, and from them the sorptivity S, the saturated hydraulic conductivity K<sub>s</sub> and the scale parameter h<sub>g</sub>. **BEST-slope** (Lassabatère et al. 2006) is an option (`variant`).
5. **Field capacity** θ(330 cm) and **plant available water** θ(330 cm) − θ(15 000 cm).
6. **Infiltration suction and depths** at 100 s and 1000 s: Philip's two-term fit I = a·√t + b·t (a, b ≥ 0) through the origin, on all points. The suction is a (m·day<sup>−½</sup>). b is the gravity term; it is only written to the sidecar.
7. **θ<sub>s</sub>** is the final soil moisture of the test by default. With `theta_s: porosity` it is 1 − initial bulk density / 2.65.

The porosity indicator is always 1 − initial bulk density / particle density (2.65 g·cm⁻³ by default). The initial bulk density is used because it describes the soil as tested (as the partner does); the final bulk density is higher after the test.

**References**

- Lassabatère, L., Angulo-Jaramillo, R., Soria Ugalde, J.M., Cuenca, R., Braud, I. & Haverkamp, R. (2006). Beerkan estimation of soil transfer parameters through infiltration experiments — BEST. *Soil Science Society of America Journal*, 70, 521–532.
- Bagarello, V., Di Prima, S. & Iovino, M. (2014). Comparing alternative algorithms to analyze the Beerkan infiltration experiment. *Soil Science Society of America Journal*, 78, 724–736.
- Haverkamp, R., Ross, P.J., Smettem, K.R.J. & Parlange, J.Y. (1994). Three-dimensional analysis of infiltration from the disc infiltrometer. *Water Resources Research*, 30, 2931–2935.
{% endcapture %}

<div class="notice">{{ notice-1 | markdownify }}</div>

## Validation

The calculation was checked against the partner's latest delivery for se-loennstorp 2024 (`AI4SH_Infiltration_all_results_261026_tg.xlsx`, 13 tests, 7 with BEST values), with the default settings:

| Indicators | Tests | Ratio xspatula / partner |
|---|---|---|
| final infiltration rate, sorptivity, saturated hydraulic conductivity, hg | 7 | median 1.000, within 0.2 % |
| field capacity, plant available water | 7 | median 1.000, within 2 % |
| porosity, n, m, infiltration suction, depths at 100 s and 1000 s | 13 | median 1.000, within 0.5 % |

So the partner used BEST-steady on the last 4 points, five texture classes, θ<sub>s</sub> = final soil moisture and an 8 cm ring.

The fallback file `AI4SH_Infiltration_tg_cleaned.xlsx` (cell 3.2.11) holds an older partner delivery, so its se-loennstorp values differ, e.g. `4-a@0-20` K<sub>s</sub> 8.01 against 4.61 m·day⁻¹.

## Short tests and the uncertain flag

- A test with fewer than `min_pours` (5) pours gets no BEST fit. It gets only porosity, θ<sub>s</sub>, n, m, the infiltration suction and the depths. This is the partner's rule.
- Option: a test with `short_min_pours` (3) to 4 pours gets BEST, if the linear fit of its steady line is good enough. The measure is nRMSE = RMSE of the linear fit / depth of one pour. It has no unit and does not depend on ring or water volume. The limit is `short_max_nrmse`, default 0.06; 0 switches the option off.
- The steady line of a short test is fitted on its last k pours, k = max(3, min(`short_steady_points`, pours)). The default `short_steady_points: 3` (since 2026-12-28) fits a 4-pour test on its last 3 pours, which leaves out its first, transient pour. Set 4 to fit the steady line on all pours of a short test, the behaviour before 2026-12-27.
- Short tests are always flagged uncertain. The flag says on how many pours the line was fitted and, compared with a fit on **all pours of the test**, whether the test fails there:
  - fitted on all pours (a 3-pour test, or `short_steady_points: 4`): `short test (3 < 5 pours), nRMSE 0.052 <= 0.06: BEST on all pours, uncertain`;
  - on the last 3, and passes on all 4 too: `short test (4 < 5 pours), steady state on the last 3 pours, nRMSE 0.008 <= 0.06: uncertain`;
  - on the last 3, but fails on all 4: `short test (4 < 5 pours), steady state on the last 3 pours, nRMSE 0.032 <= 0.06 (fails on the last 4: nRMSE 0.089): uncertain`.
- **Very fast pours** (since 2026-12-29). When the pours of the steady line take less than `min_pour_seconds` (5 s) on average, the test is flagged uncertain like a short test, and its rate-based values are stored as `?value`. The flag is `fast pours: the last 4 pours take 2.8 s on average (< 5 s), timing error large: uncertain`; the mean is in the diagnostics as `steady_mean_pour_seconds`. In the 5-site run this applies only to hr-neretva 5-r (final infiltration rate 220 m·day⁻¹).
- A short test that gets no BEST fit says why:
  - 3–4 pours, fit too poor: `too few pours for BEST (3 < 5; nRMSE 0.143 on the last 3, short limit 0.06)`;
  - fewer than max(`short_min_pours`, 3) pours, e.g. 2: `too few pours for BEST (2 < 5; fewer than 3 pours for the steady line)` (since 2026-12-28; before: `… nRMSE nan on the last 3 …`).
- The diagnostics hold `steady_nrmse` (on the k pours used), `short_steady_points` and, when fewer pours than the test has were used, `steady_nrmse_default` (on all pours).
- The seven BEST-dependent values of such a test are written as `?<value>` and stored flagged `uncertain`: final infiltration rate, sorptivity, saturated hydraulic conductivity, hg, field capacity, wilting point and plant available water.

se-loennstorp 2024:

| Tests | Pours | nRMSE | Result |
|---|---|---|---|
| 9 tests | 5–11 | 0.007–0.029 (last 4 points) | BEST |
| `5-a@0-20` | 3 | 0.052 | BEST on all pours, uncertain |
| `79-d@0-20`, `80-d@0-20` | 4 | 0.014, 0.011 | BEST on all pours, uncertain |
| `9-sand@0-20` | 3 | 0.143 (rate still halving per pour) | no BEST fit |

**Caution with the default 3.**

- A line through 3 points has one degree of freedom for its error, so a low nRMSE on 3 points says little about steady state.
- If the infiltration rate is still falling over the last pours, the slope, and so K<sub>s</sub>, is overestimated. Example, fi-jokioinen `24-r@0-20`: the per-pour rate falls 0.0126 → 0.0100 → 0.0088 mm/s over the last 3 pours; nRMSE is 0.032 on the last 3 and 0.089 on all 4.
- Short tests stay flagged uncertain, and the flag says when a test fails on all its pours. Check those, and set 4 for a site where the tail is clearly not steady.

| Case | Result |
|---|---|
| se-loennstorp, 3 (default) | `79-d`, `80-d` fitted on their last 3 pours (nRMSE 0.008, 0.006); `80-d` has the highest K<sub>s</sub> of the site, 10.8 m/day |
| se-loennstorp, 4 | `79-d`, `80-d` on all 4 pours (nRMSE 0.014, 0.011); highest K<sub>s</sub> of the site 11.2 m/day (10.8 with 3) |
| fi-jokioinen `24-r`, 3, `theta_s: final` | Passes nRMSE, then stops at θ<sub>s</sub> ≤ θ<sub>0</sub> |
| fi-jokioinen `24-r`, 3, `theta_s: porosity` (both jobs since 2026-12-28) | K<sub>s</sub> 0.31 m/day, uncertain; flagged "fails on the last 4" |

For the other reasons a test gets no or only a partial BEST result (no texture, Δθ = 0, a single pour, no transient phase), see [Why tests fail][swc_fail].

Two tests with 5 or 6 pours, `60-c@0-20` and `72-c@0-20`, have no BEST values (-9999) in the partner's delivery; the reason is not visible in the data. xspatula calculates them.

## Root process calculate_data

- A `calculate_data` process reads from the database and writes import-format Excel files plus a JSON sidecar. Nothing is written to the database. The results are inserted with an ordinary `insert_tabular_data` process.
- The observation-log file carries the provenance of the calculated log (since 2026-12-27): `algorithm_software` (xspatula), `algorithm_version` (git hash, `-modified` with uncommitted changes in `src/`) and `algorithm_settings` (process, sampling log, Beerkan log, texture provision and the BEST settings as JSON). See [Measured and calculated observations][db_calculated].
- Definition: `setup/zzz/ai4sh/setup_processes/json/calculate/calculate_best_infiltration_v10_sql.json`, listed in `setup_processes.txt` under `### CALCULATE ###`. The first block creates the root process, the second adds `calculate_best_infiltration` (stratum 1).
- Code: `src/ai4sh/calculate.py` (`Process_calculate`), dispatched in `src/ai4sh/process.py`.

## Cell 3.2.9: calculate

```python
#%%script false --no-raise-error
process_file = 'import_data/infiltration/process/calculate_best_steady_se+fi+hr+nl+gr.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:
    Run_process(structured_process_D, scheme_params_D)
```

Process file `ai4sh/import_data/infiltration/process/calculate_best_steady_se+fi+hr+nl+gr.json`. It stacks one process per site with Beerkan tests: se-loennstorp 2024, fi-jokioinen 2024, hr-neretva 2024, nl-boermarke-zeijen 2025 and gr-zazari 2025. The blocks differ in `sampling_log` and `output_name` (`best-steady_{site}_{year}`), and fi-jokioinen has `theta_s: porosity` (since 2026-12-28; its final soil moisture equals the initial one, see [Why tests fail][swc_fail]). All use `short_steady_points: 3`, `texture_combine: first` and `harmonise: default`. gr-zazari has `texture_provision_array: ["ai4sh-agrolab", "ai4sh-ibec"]`, the others Agrolab only. The settings per site, texture included, are the same as in the [Soil water capacity][swc_job] job. The Lönnstorp block:

```json
{
  "process": [
    {
      "process": "calculate_best_infiltration",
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
        "dst_observation_log": "default",
        "dst_provision": "best-steady xspatula",
        "contact_name": "Thomas Gumbricht",
        "contact_email": "thomas.gumbricht@natgeo.su.se",
        "output_root_fp": "./import_data/infiltration/excel/calculated",
        "output_name": "best-steady_se-loennstorp_2024",
        "plot": true
      }
    },
    ...
  ]
}
```

### Parameters

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `sampling_log` | text | required | Name or tag of the sampling log with the Beerkan tests |
| `beerkan_observation_log` | text | empty = all | Observation log of the raw Beerkan tests |
| `sample_array` | array | empty = all | Samples with a Beerkan test |
| `texture_provision_array` | array | empty | Texture provisions in priority order (name, alias or tag), e.g. `["ai4sh-agrolab", "ai4sh-ibec"]` (since 2026-12-29) |
| `texture_combine` | text | `first` | `first`: per sample the first provision with a complete texture (clay, silt and sand, directly or as fine + coarse); `mean`: the mean of all complete ones |
| `texture_provision` | text | `ai4sh-agrolab` | The older single form; read only when `texture_provision_array` is empty |
| `harmonise` | text | `none` | Put the texture of different provisions on one method and unit: `none`, `default`, `provision:<name>` or a harmonise JSON path, see [Harmonisation of provisions][harmonise] |
| `harmonise_species` | text | `soil` | Substance species of the method translations |
| `variant` | text | `best-steady` | `best-steady` (Bagarello et al. 2014) or `best-slope` (Lassabatère et al. 2006) |
| `theta_s` | text | `final` | θ<sub>s</sub> = `final` soil moisture of the test, or `porosity` (1 − initial bulk density / particle density) |
| `psd_classes` | text | `all` | `all` (five classes, three if missing) or `three` (clay, silt, sand) |
| `particle_density` | float | 2.65 | g·cm⁻³, for the porosity |
| `beta` | float | 0.6 | Integral shape parameter β |
| `gamma` | float | 0.75 | Proportionality constant γ for the lateral flow |
| `min_pours` | integer | 5 | Fewest pours for the BEST fit |
| `short_min_pours` | integer | 3 | Short tests with `short_min_pours` ≤ pours < `min_pours` get BEST on all pours if nRMSE ≤ `short_max_nrmse` |
| `short_steady_points` | integer | 3 | Short test: the steady line and its nRMSE on the last k pours, k = max(3, min(`short_steady_points`, pours)), see [Short tests](#short-tests-and-the-uncertain-flag) |
| `depth_beyond_test` | text | `uncertain` | Infiltration depth at a time after the end of the test (extrapolated from the two-term fit): `uncertain` = stored as `?value`, `extrapolate` = as is (the partner results, the behaviour before 2026-12-29), `none` = left out |
| `min_pour_seconds` | float | 5 | Pours of the steady line that take less than this on average (s): the rate-based values (final infiltration rate, sorptivity, Ks, hg, FC, WP, PAW) are stored uncertain, because a hand-timed pour of ~3 s has a ±0.5–1 s timing error (15–30 % of the rate). The values themselves are kept. 0 = off (since 2026-12-29) |
| `short_max_nrmse` | float | 0.06 | Highest nRMSE for a short test; 0 = short tests get no BEST fit |
| `steady_points` | integer | 4 | Steady state = the last `steady_points` points; 0 = automatic |
| `steady_min_points` | integer | 3 | Automatic steady state: fewest points of the tail |
| `steady_r2` | float | 0.98 | Automatic steady state: lowest r² of the linear fit; the longest tail that reaches it is used |
| `transient_min_points` | integer | 3 | best-slope: fewest early points for the sorptivity fit |
| `transient_tmax_check` | boolean | true | best-slope: keep only transient fits whose last point is within t<sub>max</sub> |
| `dst_observation_log` | text | `default` | Observation log of the results; `default` = `{sampling log name}@{dst_provision}` |
| `dst_provision` | text | `default` | Provision of the results; `default` (or empty) = `{variant} xspatula`. The calculation stops with an error if the provision is not registered |
| `contact_name`, `contact_email` | text | | Written to the observation log file |
| `output_root_fp` | text | `./import_data/infiltration/excel/calculated` | Directory of the result files, relative to the project root |
| `output_name` | text | `default` | Base name of the result files; `default` = `{variant}_{sampling log tag}` |
| `plot` | boolean | false | Also save the plot |

**BEST-slope** is registered as well (provision `best-slope xspatula`, analysis method `best-slope`), so a run with `variant: best-slope` and `dst_provision` `default` or `best-slope xspatula` can be inserted with 3.2.10 (with its own output files). BEST-slope is **not validated**: for se-loennstorp it gives K<sub>s</sub> ≈ 0.74 × the partner's values, which were calculated with BEST-steady.
{: .notice--info}

Before calculating, the process checks that the target provision is registered; if not, it stops with `register the provision (provision.xlsx, provision_indicator.xlsx) before calculating`, instead of failing later at the insert.

### Output

In `import_data/infiltration/excel/calculated/`. The folder is inside the gitignored `excel/`, so the files stay local.

| File | Content |
|---|---|
| `best-steady_se-loennstorp_2024.xlsx` | Observations for `manage_observation`: observation log, sample, subsample, replicate, `observed_at` and one `@<indicator>` column per indicator; uncertain values as `?<value>` |
| `best-steady_se-loennstorp_2024_observation_log.xlsx` | The observation log for `manage_observation_log`, with `name` `auto`, the provision `best-steady xspatula` and the provenance columns `algorithm_software`, `algorithm_version`, `algorithm_settings` (with the texture keys below) |
| `best-steady_se-loennstorp_2024.json` | Settings, inputs, diagnostics, flags and status (`ok`, `uncertain`, `partial`, `failed`) of every test, and the texture keys `texture_provision` (joined names), `texture_provision_array`, `texture_combine`, `texture_provision_per_sample`, `harmonise`, `harmonise_species` and `harmonisation`, as in soil_water_capacity |
| `best-steady_se-loennstorp_2024.png` | I(t) per test with the steady line and the two-term fit |

Each site gets its own set of four files. [soil_water_capacity][swc_best] writes the same json and png (`best_json`, `best_plot`), so the fit can be checked from the Soil Hydraulics project too. se-loennstorp 2024:

[![BEST fit per test, se-loennstorp 2024]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_best.png" | relative_url }})]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_best.png" | relative_url }})

## Cell 3.2.10: insert

```python
#%%script false --no-raise-error
process_file = 'import_data/infiltration/insert_process/insert_best_xspatula_observation_log+observation.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:
    Run_process(structured_process_D, scheme_params_D)
```

Process file `ai4sh/import_data/infiltration/insert_process/insert_best_xspatula_observation_log+observation.json`. Two blocks per site (se-loennstorp, fi-jokioinen, hr-neretva, nl-boermarke-zeijen, gr-zazari): the observation-log file, then the observation file. Lönnstorp:

```json
{
  "process": [
    {
      "process": "insert_tabular_data",
      "overwrite": true,
      "parameters": {
        "process": "manage_observation_log",
        "tabular_data_path": "import_data/infiltration/excel/calculated/best-steady_se-loennstorp_2024_observation_log.xlsx",
        "dst_path": "import_data/infiltration/insert_process/staging",
        "replace_calculated": true
      }
    },
    {
      "process": "insert_tabular_data",
      "overwrite": true,
      "parameters": {
        "process": "manage_observation",
        "tabular_data_path": "import_data/infiltration/excel/calculated/best-steady_se-loennstorp_2024.xlsx",
        "dst_path": "import_data/infiltration/insert_process/staging",
        "replace_calculated": true
      }
    },
    ...
  ]
}
```

A value written as `?<value>` is stored without the `?` and flagged `uncertain` (see [Load observation data][observation]).

- **Re-runs.** With `replace_calculated: true` a re-run of 3.2.9 replaces the stored values, see [Replacing calculated results][insert_replace]. The order matters: the observation-log file first, so the log has its provenance row before its measurements are replaced. A log stored before 2026-12-27 has no provenance row, and gets one from this first block.
- **Overlap with Soil Water Capacity.** For the sites run through [cell 3 of Soil water capacity][swc_store], that insert writes the same `best-steady xspatula` log, with the Monte Carlo standard deviations. **The last run wins**: run 3.2.10 after SWC cell 3 and the values without sd are back. Since 2026-12-28 the two jobs have the same settings per site, and since 2026-12-29 the same texture provisions (gr-zazari: Agrolab and i-bec), so the central values agree; keep them aligned. The rerun of 2026-12-29 19:25 gives gr-zazari the same result as SWC: texture i-bec 26, Agrolab 4; status ok 9, uncertain 12, partial 7, failed 3. The provenance row says which settings were used.

## Indicators

| Indicator | Unit | From |
|---|---|---|
| `porosity` | vol·vol⁻¹ | bulk density |
| `saturated water content` | vol·vol⁻¹ | θ<sub>s</sub> |
| `n shape parameter of retention curve`, `m shape parameter of retention curve` | unitless | texture |
| `final infiltration rate` | m·day⁻¹ | BEST fit |
| `sorptivity` | m·day⁻¹ᐟ² | BEST fit |
| `saturated hydraulic conductivity` | m·day⁻¹ | BEST fit |
| `hg water pressure head scale parameter` | m | BEST fit |
| `field capacity`, `wilting point`, `plant available water` | vol·vol⁻¹ | BEST fit: θ at 330 cm (FC) and 15 000 cm (WP); PAW = FC − WP. `wilting point` since 2026-12-27 |
| `infiltration suction` | m·day⁻¹ᐟ² | two-term fit: the sorptivity-type term a of I = a·√t + b·t (not a pressure head) |
| `infiltration depth 100s`, `infiltration depth 1000s` | cm | two-term fit, evaluated at 100 s and 1000 s. A time after the end of the test is an extrapolation: with `depth_beyond_test: uncertain` (default since 2026-12-29) the value is stored uncertain, with the flag `infiltration depth at 1000 s beyond the end of the test (411 s): extrapolated, uncertain` |

All share the analysis method of the variant, `best-steady` (or `best-slope`). The values marked "BEST fit" are missing for tests without a BEST fit, and flagged uncertain for short tests. A test without texture (since 2026-12-29) still gets porosity, θs, infiltration suction and the infiltration depths, with status `partial`.

## Checking

[search_sample_observations][search_sample_observations] on `4-a@0-20` (se-loennstorp 2024) lists both `best infiltration` and `best-steady xspatula`. `5-a@0-20` shows the six BEST values with `uncertain` true.

The BEST results are used further in [Project Soil Hydraulics][soil_hydraulics]: retention curves, field capacity, wilting point and plant available water with Monte Carlo uncertainty, compared to the euptfv2 pedotransfer functions.

[observation]: {{ site.baseurl }}/observation/
[insert_best]: {{ site.baseurl }}/observation/insert_best_infiltration/
[insert_beerkan]: {{ site.baseurl }}/observation/insert_beerkan_infiltration/
[insert_agrolab]: {{ site.baseurl }}/observation/insert_agrolab/
[search_sample_observations]: {{ site.baseurl }}/project_db_crud/search_sample_observations/
[Load utility data]: {{ site.baseurl }}/utility/
[all_data]: {{ site.baseurl }}/all_data/
[soil_hydraulics]: {{ site.baseurl }}/project_soil_hydraulics/
[swc_fail]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#why-tests-fail
[swc_best]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#best-model-consistency-_bestjson-_bestpng
[db_calculated]: {{ site.baseurl }}/setup_db/observation/#measured-and-calculated-observations
[insert_replace]: {{ site.baseurl }}/setup_process/insert/#replacing-calculated-results-replace_calculated
[swc_store]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#cell-3-store-the-results-in-the-database
[swc_job]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#cell-1-calculate
[harmonise]: {{ site.baseurl }}/observation/harmonisation/
