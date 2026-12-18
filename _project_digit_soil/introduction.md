---
title: "Project Digit Soil"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Digit Soil and the SEAR method for soil enzymatic activity, the five enzymes analysed, the comparison of the enzymatic activity readers (BOB) by instrument serial nr to look for instrument bias, and the relation between enzymatic activity and eDNA."
permalink: /project_digit_soil/
author_profile: false
date: 2026-12-09 08:00:00 +0100
last_modified_at: 2026-12-18 08:00:00 +0100
---

## Digit Soil and the SEAR method

Soil enzymes drive the breakdown of organic matter and the release of nutrients (nitrogen, phosphorus, carbon) that plants and microbes can use. Measuring enzymatic activity therefore tells you how biologically "active" a soil is. Traditionally, such assays are expensive and done in a laboratory.

[Digit Soil](https://www.digit-soil.com), a Swiss start-up (Schlieren, Zürich) and partner in AI4SH, has developed a rapid, laboratory-independent method: the **Soil Enzymatic Activity Reader (SEAR)**. The version of the instrument used within AI4SH is called BOB. A small reaction plate is pressed onto a fresh soil sample, the plate is placed in the reader, and after about 40 minutes the reader reports the activity of five enzyme groups. The system is simple enough to be used in the field, by farmers, advisers or citizen scientists.

The five enzymes (or enzyme groups) analysed:

| Abbreviation | Enzyme | What it does in the soil |
|---|---|---|
| GLA | β-glucosaminidase (chitinase) | breaks down chitin (fungal cell walls, insect shells) → nitrogen and carbon |
| GLS | β-glucosidase | breaks down cellulose fragments (sugars) → carbon |
| PHO | phosphatase (phosphomonoesterase) | releases phosphate from organic compounds → phosphorus |
| XYL | β-xylosidase | breaks down hemicellulose (xylans) → carbon |
| LEU | leucine aminopeptidase | breaks down proteins and peptides → nitrogen |

Activity is reported as the rate at which the enzymes convert a substrate, in pmol min<sup>-1</sup>. In the AI4SH database the indicators are named `gla activity rate`, `gls activity rate`, `pho activity rate`, `xyl activity rate` and `leu activity rate`. Values below the detection limit are recorded as `<DL` (see [Insert Digit Soil data][insert_digitsoil]).

{% capture notice-1 %}
#### Method details

Extracellular enzymatic activity of the 5 enzyme groups is measured with the SEAR (Digit Soil, Zürich, Switzerland). The measurement is based on the reaction of soil enzymes with enzyme-specific fluorogenic substrates. When an enzyme cleaves its substrate, a fluorescent product is released: 4-methylumbelliferone (MUF) or 7-amino-4-methylcoumarin (AMC). The reader excites the plate with UV light and a digital camera records the fluorescence. The increase in fluorescence over time (a 40 minute period) gives the rate of enzymatic activity for the given time period and soil sample surface. Each membrane (reaction plate) contains MUF and AMC standards that calibrate the measurement.

Each reaction plate has 5 x 5 = 25 wells: 15 for the enzymes (three technical replicates for each of the five enzymes) and 10 for blanks (null) and the MUF/AMC reference standards. The reported activity is the mean of the three replicates (n = 3).

| Substrate abbreviation | Substrate (full chemical name) | Reaction product | Target enzyme group | Equivalent natural substrate |
|---|---|---|---|---|
| MU-NAG | 4-Methylumbelliferyl N-acetyl-β-D-glucosaminide (CAS 37067-30-4) | MUF | β-glucosaminidase (GLA) | hydrolysis of chitin |
| MU-GLU | 4-Methylumbelliferyl β-D-glucopyranoside (CAS 18997-57-4) | MUF | β-glucosidase (GLS) | β-D-glucosides and oligosaccharides |
| MU-PHO | 4-Methylumbelliferyl phosphate (CAS 3368-04-5) | MUF | phosphatases (phosphomonoesterases) (PHO) | compounds with phosphate monoester |
| MU-XYL | 4-Methylumbelliferyl β-D-xylopyranoside (CAS 6734-33-4) | MUF | β-xylosidase (XYL) | hydrolysis of hemicellulose (β-D-xylans and xylobiose) |
| AM-LEU | L-Leucine-7-amido-4-methylcoumarin hydrochloride | AMC | leucine aminopeptidase (LEU) | hydrolysis of leucine at the N-terminus of polypeptides and proteins |

**Sample handling.** The enzymes are measured in fresh soil: analysed in the field, or stored cold (4°C) and transported for at most a few days. For gr-zazari 2025, for example, the samples were stored at 4°C, sieved to 4 mm and measured at 23-24°C.

**Reference.** Fetzer, J., Meller, S., Iven, H., Baur, D., García Rivera, P., Meller, A. & Luster, J. (2025). Novel, laboratory-independent device to measure extracellular enzymatic activity in soils. *Frontiers in Environmental Science*, 13, 1663635. [doi:10.3389/fenvs.2025.1663635](https://doi.org/10.3389/fenvs.2025.1663635)

An earlier description of the method and the AI4SH data format: [Enzymatic activity](https://ai4sh.github.io/in-situ_data_docs/docs/in-situ_methods/digitsoil/) in the AI4SH in-situ data docs.
{% endcapture %}

<div class="notice">{{ notice-1 | markdownify }}</div>

## Instrument bias

Project Digit Soil compares the Digit Soil enzymatic activity readers (BOB) by instrument serial nr, to look for instrument bias. Eleven readers, `bob-01` … `bob-11`, were used across the AI4SH pilot sites. Each reading carries the serial nr of the instrument that made it, so the activity rates of the five enzymes can be plotted per instrument. Each step is run twice, on all values and on only the "good" values (above the detection limit and not uncertain), to see how much the screening changes the picture.

**Caution: instrument is largely confounded with site.** Most sites used one or two readers (e.g. hr-neretva only `bob-04`, es-arkaute and nl-boermarke-zeijen only `bob-02`). A difference between instruments over all sites is therefore mostly a difference between sites and soils. Compare instruments within one observation log (site) that used several readers.
{: .notice--warning}

Observations per site and instrument (the selection described below, 300 observations):

| Observation log (site) | bob-01 | bob-02 | bob-03 | bob-04 | bob-05 | bob-06 | bob-07 | bob-08 | bob-09 | bob-11 |
|---|---|---|---|---|---|---|---|---|---|---|
| fi-jokioinen 2024 | 19 | | 19 | | 8 | 5 | 19 | | 7 | 17 |
| gr-zazari 2025 | 6 | 4 | 5 | 5 | | | 5 | 5 | | 2 |
| se-loennstorp 2024 | 5 | | 10 | 15 | | | 6 | | | 6 |
| dk-foulum 2024 | 3 | | 4 | | | | 2 | | | 2 |
| gr-ktima-gerovassiliou 2023 | | 44 | 14 | | | | | | | |
| es-arkaute 2024 | | 12 | | | | | | | | |
| gb-eng-woodoaks 2025 | | 10 | | | | | | | | |
| gb-wls-plynlimon 2025 | | 9 | | | | | | | | |
| hr-neretva 2024 | | | | 12 | | | | | | |
| nl-boermarke-zeijen 2025 | | 20 | | | | | | | | |

The sites suited for comparing instruments are fi-jokioinen (6 readers), gr-zazari (7), se-loennstorp (5) and dk-foulum (4); gr-ktima-gerovassiliou has two. `bob-10` is registered but not used.

### Data flow

```
AI4SH_SEAR_tg_bob-id.xlsx          one row per sample, with the serial nr of the reader
  → AI4SH database                 cell 3.2.6 of insert_ai4sh_data.ipynb
  → select_observations            one row per observation, serial nr and below_dl/uncertain flags
  → bob_enzymes.parquet (+ .json)       all values
  → bob_enzymes_good.parquet (+ .json)  exclude_below_dl + exclude_uncertain
  → plot_group_scatter             coloured and marked by serial nr, one figure per selection
```

### Prerequisites

The Digit Soil data is loaded as described on [Insert Digit Soil data][insert_digitsoil], with the instrument serial nrs, the detection limits (so that `<DL` recordings are stored and flagged `below_dl`) and `absolute` (negative recordings stored as absolute values, flagged `uncertain`).

### Project folder and notebook

```
xspatula_ai4sh/ai4sh/project_digit_soil/
    instrument_bias.ipynb
    process/select/select_bob_observations.json
    process/plot/plot_bob_serial_indicator_scatter.json
    process/plot/plot_bob_serial_strip.json
    process/plot/plot_bob_serial_loennstorp.json
    data/observation/digit-soil-bob/ai4sh/          bob_enzymes(_good).parquet, .json, plot/
```

The notebook `instrument_bias.ipynb` has an init cell, the cell `scheme_file = '../scheme_ai4sh.json'`, and four run cells. Each job file holds two process blocks, so each cell gives two outputs, one for all values and one for the good values:

| Cell | Process | Job file | Block 1 (all) | Block 2 (good) | Page |
|---|---|---|---|---|---|
| Select observations | `select_observations` | `process/select/select_bob_observations.json` | `bob_enzymes` | `bob_enzymes_good` | [Select observations][select_observations] |
| Indicator vs indicator, all sites | `plot_group_scatter` (`indicator_scatter`) | `process/plot/plot_bob_serial_indicator_scatter.json` | plot of `bob_enzymes` | plot of `bob_enzymes_good` | [Group scatter plot][plot_group_scatter] |
| Values per serial nr (strip), all sites | `plot_group_scatter` (`strip`) | `process/plot/plot_bob_serial_strip.json` | same | same | same |
| Indicator vs indicator, one site | `plot_group_scatter` (`indicator_scatter`, se-loennstorp) | `process/plot/plot_bob_serial_loennstorp.json` | same | same | same |

Each run cell starts with the line `#%%script false --no-raise-error`. As delivered, the line is commented out (`#`) and the cell runs. Remove the `#` to skip a cell, e.g. the selection once the Parquet file exists. For another site, edit `observation_log_array` in both blocks of `plot_bob_serial_loennstorp.json` (or a copy of it).

### Two sets per cell: all and good

A job file's `"process"` list can hold several process blocks, run in order. The project uses this to compare a full and a screened dataset without doubling the notebook: block 1 works on all values, block 2 on the good values only. The select job file:

```json
{
  "process": [
    {
      "process": "select_observations",
      "overwrite": true,
      "parameters": {
        "dataset": "ai4sh",
        "min_profile": 0,
        "max_profile": 100,
        "provision": "digit soil sear bob",
        "indicator_array": ["leu activity rate", "gla activity rate", "gls activity rate",
                            "pho activity rate", "xyl activity rate"],
        "output_root_fp": "./project_digit_soil/data",
        "output_name": "bob_enzymes"
      }
    },
    {
      "process": "select_observations",
      "overwrite": true,
      "parameters": {
        "dataset": "ai4sh",
        "min_profile": 0,
        "max_profile": 100,
        "provision": "digit soil sear bob",
        "indicator_array": ["leu activity rate", "gla activity rate", "gls activity rate",
                            "pho activity rate", "xyl activity rate"],
        "output_root_fp": "./project_digit_soil/data",
        "output_name": "bob_enzymes_good",
        "exclude_below_dl": true,
        "exclude_uncertain": true
      }
    }
  ]
}
```

(The empty `campaign`, `sampling_log` and `observation_log_array` of the delivered file are left out here.)

Rules for such a job file:

- **Each block is complete.** Parameters are not inherited from the block before; repeat them all.
- **Different `output_name`s.** Both selections are saved in the same folder (`project_digit_soil/data/observation/digit-soil-bob/ai4sh/`). The exclude flags do not change the file name, so with the same name the second would overwrite the first.
- **"All" first.** The blocks run in order; put the full selection first.
- **Name the selection in the plot blocks**: `"dataframe": "bob_enzymes"` and `"dataframe": "bob_enzymes_good"` (a file name in `project_root_fp`, `.parquet` optional). Do not use `raw`, as there are two selections in the folder, nor `previous`: after the select cell, `previous` is the last block's output, `bob_enzymes_good`, for both plots.
- **No overwritten plots.** The plot file name contains the selection name: `group_<plot_type>_serial_nr_bob_enzymes[__<logs>].png` and `group_<plot_type>_serial_nr_bob_enzymes_good[__<logs>].png`.
- `save` and `show` are set per block, as needed; as delivered, the all-sites scatter is not saved.

Expected counts: all = 300 observations, 1498 values; good = 292 observations, 887 values. In the good set there are no flagged values, so the hollow and dashed markers and the dashed mean line of [plot_group_scatter][plot_group_scatter] have nothing to draw.

For leu, most values are gone in the good set (300 → 41):

[![Strip plot, all values]({{ "/assets/media/project_digit_soil/bob_strip_serial_all.png" | relative_url }})]({{ "/assets/media/project_digit_soil/bob_strip_serial_all.png" | relative_url }})

[![Strip plot, good values]({{ "/assets/media/project_digit_soil/bob_strip_serial_all_good.png" | relative_url }})]({{ "/assets/media/project_digit_soil/bob_strip_serial_all_good.png" | relative_url }})

### Generic processes

Both processes are generic: `select_observations` works for any provision with numeric indicators, and `plot_group_scatter` also compares observation logs, sampling logs, campaigns or datasets.

## Enzymatic activity vs eDNA

Is enzymatic activity related to the soil's microbial community as seen in eDNA? Project Digit Soil looks at three levels, for prokaryotes and fungi:

- **eDNA diversity**: alpha diversity indexes (richness, evenness, Shannon, Simpson and others);
- **eDNA functions**: predicted functional groups (e.g. nitrogen fixation, saprotrophs, mycorrhizal fungi);
- **individual taxa**: ASVs, or taxa summed to genus or another rank.

The work is in two parts:

1. **Correlations** (notebook `enzyme_edna_correlation.ipynb`) of the five enzyme activity rates with the three levels, with false discovery rate control. The significant taxa per enzyme are saved as candidate features. Pages: [Enzymes vs eDNA: select data][enzyme_edna_select] (block 1) and [Enzymes vs eDNA: correlations][enzyme_edna_correlation] (block 2).
2. **Modelling** of the enzyme rates from the selected eDNA features plus covariates, in the notebook `enzyme_modeling.ipynb`. Steps 2a–2d select the eDNA features and the other covariates and find the sample set that has all of them, keeping the Part 1 test samples: see [Part 2 overview][enzyme_modeling]. The modelling itself is pending.

The results will be published later.

[insert_digitsoil]: {{ site.baseurl }}/observation/insert_digitsoil/
[select_observations]: {{ site.baseurl }}/project_digit_soil/select_observations/
[plot_group_scatter]: {{ site.baseurl }}/project_digit_soil/plot_group_scatter/
[enzyme_edna_select]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_select/
[enzyme_edna_correlation]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_correlation/
[enzyme_modeling]: {{ site.baseurl }}/project_digit_soil/enzyme_modeling/
