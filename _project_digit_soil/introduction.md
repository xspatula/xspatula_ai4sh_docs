---
title: "Project Digit Soil"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Digit Soil and the SEAR method for soil enzymatic activity, the five enzymes analysed, and the two studies of Project Digit Soil: instrument bias of the readers (BOB) and enzymatic activity vs eDNA."
permalink: /project_digit_soil/
author_profile: false
date: 2026-12-09 08:00:00 +0100
last_modified_at: 2026-12-21 07:00:00 +0100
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

The first study compares the Digit Soil enzymatic activity readers (BOB) by instrument serial nr, to look for instrument bias, in the notebook `instrument_bias.ipynb`. As in the notebook, the selection comes first: [Select observations][select_observations] (cell 1), then [Instrument bias][instrument_bias], the study and its notebook, and [Group scatter plot][plot_group_scatter], the plot process (cells 2–4).

## Enzymatic activity vs eDNA

Is enzymatic activity related to the soil's microbial community as seen in eDNA? Project Digit Soil looks at three levels, for prokaryotes and fungi:

- **eDNA diversity**: alpha diversity indexes (richness, evenness, Shannon, Simpson and others);
- **eDNA functions**: predicted functional groups (e.g. nitrogen fixation, saprotrophs, mycorrhizal fungi);
- **individual taxa**: ASVs, or taxa summed to genus or another rank.

The enzyme rates are the `bob_enzymes_good` selection of the [instrument bias][instrument_bias] study (values above the detection limit and not uncertain). The work is in two parts:

1. **Correlations** (notebook `enzyme_edna_correlation.ipynb`) of the five enzyme activity rates with the three levels, with false discovery rate control. The significant taxa per enzyme are saved as candidate features. Pages: [Enzymes vs eDNA: select data][enzyme_edna_select] (block 1) and [Enzymes vs eDNA: correlations][enzyme_edna_correlation] (block 2).
2. **Modelling** of the enzyme rates from the selected eDNA features plus covariates, in the notebook `enzyme_modeling.ipynb`. Steps 3 (select features) and 4 (compile the sample set) select the eDNA features and the other covariates and find the sample set that has all of them, keeping the Part 1 test samples; section 6 fits one regression per enzyme: see [Part 2 overview][enzyme_modeling].

The Part 1 results are on [Enzymes vs eDNA: correlations][enzyme_edna_correlation_results]. The Part 2 results will be published later.

Use **Next** at the bottom of each page to follow the pages in reading order.

[insert_digitsoil]: {{ site.baseurl }}/observation/insert_digitsoil/
[instrument_bias]: {{ site.baseurl }}/project_digit_soil/instrument_bias/
[select_observations]: {{ site.baseurl }}/project_digit_soil/select_observations/
[plot_group_scatter]: {{ site.baseurl }}/project_digit_soil/plot_group_scatter/
[enzyme_edna_select]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_select/
[enzyme_edna_correlation]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_correlation/
[enzyme_modeling]: {{ site.baseurl }}/project_digit_soil/enzyme_modeling/
[enzyme_edna_correlation_results]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_correlation/#results
