---
title: "Plot Soil Hydraulics"
layout: single
sidebar:
  nav: "project_soil_hydraulics"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "plot_soil_hydraulics (root plot) draws the soil_water_capacity output: sample legend, USDA texture triangle, infiltration curves, Ksat histogram, Ksat and FC/WP from BEST against euptfv2, retention curves with Monte Carlo bands, and plant available water."
permalink: /project_soil_hydraulics/plot_soil_hydraulics/
author_profile: false
date: 2026-12-17 08:00:00 +0100
last_modified_at: 2026-12-29 19:00:00 +0100
---

The process `plot_soil_hydraulics` (root `plot`, stratum 1) draws the output of [soil_water_capacity][swc]. Every sample has its own colour, the same in all figures.

**Definition**: `setup/zzz/ai4sh/setup_processes/json/plot/plot_soil_hydraulics_v10_sql.json`<br>
**Code** (in `xspatula_ai4sh`): `src/ai4sh/plot_soil_hydraulics.py`

## Cell 2: plot

```python
#%%script false --no-raise-error
process_file = 'project_soil_hydraulics/process/plot/plot_soil_hydraulics_se+fi+hr+nl+gr.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:
    Run_process(structured_process_D, scheme_params_D)
```

The job file `ai4sh/project_soil_hydraulics/process/plot/plot_soil_hydraulics_se+fi+hr+nl+gr.json` stacks one process per site, one for each `soil_water_capacity` output: `swc_se-loennstorp_2024`, `swc_fi-jokioinen_2024`, `swc_hr-neretva_2024`, `swc_nl-boermarke-zeijen_2025` and `swc_gr-zazari_2025`. Only `dataframe` differs between the blocks. All five run; `"execute": false` in a block skips that site. The Lönnstorp block:

```json
{
  "process": [
    {
      "process": "plot_soil_hydraulics",
      "parameters": {
        "project_root_fp": "./project_soil_hydraulics/data",
        "dataframe": "swc_se-loennstorp_2024",
        "plot_type": "",
        "colormap": "jet",
        "sample_legend": "first",
        "mark_uncertain": true,
        "ptf_curves": false,
        "ksat_bin_width": 2,
        "show": true,
        "save": true
      }
    },
    ...
  ]
}
```

## Parameters

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `project_root_fp` | text | `./project_soil_hydraulics/data` | Folder (relative to the project root) of the `soil_water_capacity` output |
| `dataframe` | text | empty | The `output_name` of the `soil_water_capacity` run to plot (required in practice) |
| `plot_type` | array | empty (= all) | `legend`, `texture_triangle`, `infiltration`, `ksat_histogram`, `ksat_ptf`, `retention`, `fc_wp_ptf`, `paw` |
| `colormap` | text | `jet` | Matplotlib colormap for the sample colours (e.g. `jet`, `viridis`, `tab20`); an unknown name falls back to `jet` |
| `sample_legend` | text | `first` | Sample legend beside the plots: `first` (only the first plot), `all` or `none`. `plot_type` `legend` draws it on its own |
| `mark_uncertain` | boolean | true | Draw short (uncertain) Beerkan tests hollow |
| `ptf_curves` | boolean | false | `retention`: also draw the euptfv2 retention curves (dotted) |
| `ksat_bin_width` | float | 2 | `ksat_histogram`: bin width (m/day) |
| `show` | boolean | true | Show the plots |
| `save` | boolean | true | Save the plots as PNG in `{project_root_fp}/plot/`, named `{dataframe}_{plot_type}.png` |

`ksat_ptf` and `fc_wp_ptf` need the euptfv2 columns; without them they are skipped with a warning.

Here "uncertain" is the status of a short Beerkan test (`status` `uncertain` in the `soil_water_capacity` output). `mark_uncertain` of [plot_group_scatter][plot_group_scatter] is a different parameter: it marks measurements flagged `uncertain` in the database. The two meet only where [Calculate BEST][calc_best] writes the results of a short test as `?<value>`, which the database stores flagged `uncertain`.

## Figures

se-loennstorp 2024, default settings, run of 2026-12-29 (Lönnstorp has Agrolab texture only, so the harmonisation of 2026-12-29 does not change it). The job writes the same 8 PNGs for each of the five sites; only Lönnstorp is shown. The figures use these abbreviations, written out in each caption: θ water content, h suction (pressure head), FC field capacity, WP wilting point, PAW plant available water (AWC, available water capacity, in euptfv2), Ksat saturated hydraulic conductivity, PTF pedotransfer function, BEST Beerkan Estimation of Soil Transfer parameters.

### Figure 1: legend {#legend}

[![Sample legend]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_legend.png" | relative_url }}){: width="160"}]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_legend.png" | relative_url }})

Sample colours used in all figures, from the colormap set in the process file (default jet). Samples are named `<sample point>@<depth range in cm>`. An asterisk (*) and a hollow marker mark a short Beerkan test (3–4 pours); its BEST (Beerkan Estimation of Soil Transfer parameters) results are uncertain. A dagger (†) and a cross (×) mark a test without a BEST fit (here 9-sand, 3 pours, too irregular); it appears only in the texture triangle and the infiltration plot.

### Figure 2: texture_triangle {#texture_triangle}

[![USDA texture triangle]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_texture_triangle.png" | relative_url }})]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_texture_triangle.png" | relative_url }})

USDA texture triangle with sand (0.05–2 mm) on the x axis and clay (< 0.002 mm) on the y axis, both in % by mass; silt is the remainder. Class abbreviations: S sand, LS loamy sand, SL sandy loam, L loam, SiL silt loam, Si silt, SCL sandy clay loam, cL clay loam, SiCL silty clay loam, SC sandy clay, SiC silty clay, C clay. The Agrolab ISO texture (sand > 0.06 mm) is converted to the USDA limit of 0.05 mm. Hollow circles are short tests, the cross (×) is the test without a BEST fit (9-sand). Most se-loennstorp samples are sandy loams, several on the border to sandy clay loam. 5-organic, in the clay loam field, is the organic-rich outlier.

### Figure 3: infiltration {#infiltration}

[![Cumulative infiltration]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_infiltration.png" | relative_url }})]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_infiltration.png" | relative_url }})

Cumulative infiltration I (cm) against time (s) for each Beerkan test. Each point is one pour of a fixed water volume (60 ml) into the 8 cm ring. The line is Philip's two-term fit I = a√t + b·t, where a relates to sorptivity (capillary suction) and b to gravity-driven flow. A dashed line with hollow points is a short test with an uncertain BEST fit. Crosses with a dotted line (9-sand, the slowest test) mark a test without a BEST fit; the two-term fit is drawn for comparison only.

### Figure 4: ksat_histogram {#ksat_histogram}

[![Ksat histogram]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_ksat_histogram.png" | relative_url }})]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_ksat_histogram.png" | relative_url }})

Frequency of the saturated hydraulic conductivity Ksat (m/day) from BEST, in bins of 2 m/day (`ksat_bin_width`). Each test is one coloured block of its bin. The black outline is the total frequency. Hatched blocks are short tests. The single value above 10 m/day is 80-d, a short test.

### Figure 5: ksat_ptf {#ksat_ptf}

[![Ksat BEST vs euptfv2]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_ksat_ptf.png" | relative_url }})]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_ksat_ptf.png" | relative_url }})

Saturated hydraulic conductivity Ksat measured in the field (BEST, y axis) against Ksat predicted by the European pedotransfer function (PTF) euptfv2 (x axis), in m/day. Bars show the 5–95 % range: on y from the Monte Carlo of the BEST inputs, on x from the euptfv2 random forest quantiles. The dashed line is 1:1. The field values are higher than the PTF predictions, and the PTF range is very wide (up to 9.1 m/day). euptfv2 is trained on laboratory measurements of small cores, which miss most macropores and soil structure; the field ring test includes them.

### Figure 6: retention {#retention}

[![Retention curves]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_retention.png" | relative_url }})]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_retention.png" | relative_url }})

Soil water retention curves: log₁₀ of the suction \|h\| (m) against the volumetric water content θ (m³ m⁻³), one per test from BEST. The shaded band is the 5–95 % Monte Carlo range. The blue line is field capacity (FC, h = 330 cm, log₁₀ 3.3 m ≈ 0.52) and the red line is wilting point (WP, h = 15 000 cm, log₁₀ 150 m ≈ 2.18). The water held between the two lines is the plant available water (PAW). Dashed curves are short tests. The curve far to the right is 5-organic. The water content axis extends beyond 0.6 m³ m⁻³ when a 95 % band needs it (here to 0.7). With `ptf_curves: true` the euptfv2 curves are added, dotted.

### Figure 7: fc_wp_ptf {#fc_wp_ptf}

[![FC and WP, BEST vs euptfv2]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_fc_wp_ptf.png" | relative_url }})]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_fc_wp_ptf.png" | relative_url }})

Water content θ (m³ m⁻³) at field capacity (FC, circles) and at wilting point (WP, squares). The y axis is from the infiltration test (BEST), the x axis is predicted by the pedotransfer function (PTF) euptfv2. Error bars show the 5–95 % ranges as in figure 5, and the dashed line is 1:1. The two points far above the line (FC and WP) are 5-organic. 16-a and 20-a lie on the line; for the other samples BEST gives a lower FC and WP than euptfv2.

### Figure 8: paw {#paw}

[![Plant available water]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_paw.png" | relative_url }})]({{ "/assets/media/project_soil_hydraulics/swc_se-loennstorp_2024_paw.png" | relative_url }})

Plant available water PAW = θ(FC) − θ(WP), the water content between field capacity and wilting point, in m³ m⁻³, per test. Solid bars are BEST with the Monte Carlo 5–95 % range; hatched bars are the euptfv2 available water capacity (AWC) with its 5–95 % range. The asterisk marks short tests. The BEST ranges are much narrower than the PTF ranges. 9-sand is missing: the test was too short for a BEST fit.

{% capture notice-1 %}
**Narrow is not the same as accurate.** The Monte Carlo covers only the input errors listed on [Soil water capacity]({{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#2-monte-carlo-uncertainty) (soil moisture, bulk density, texture, pour times). It does not include the error of the BEST model itself, nor the choice of the retention model (BEST and euptfv2 use different forms). The PTF range, in contrast, includes the scatter of the training data.
{% endcapture %}

<div class="notice--info">{{ notice-1 | markdownify }}</div>

[swc]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/
[swc_mc]: {{ site.baseurl }}/project_soil_hydraulics/soil_water_capacity/#2-monte-carlo-uncertainty
[plot_group_scatter]: {{ site.baseurl }}/project_digit_soil/plot_group_scatter/
[calc_best]: {{ site.baseurl }}/observation/calculate_best_infiltration/#short-tests-and-the-uncertain-flag
