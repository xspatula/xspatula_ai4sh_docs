---
title: "Enzymatic Activity: eDNA correlations"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Cell 2 of enzyme_edna_correlation.ipynb correlates the enzyme activity rates with eDNA diversity, eDNA functions and eDNA taxa with the new process correlate_features: Spearman and Pearson (clr), Benjamini-Hochberg FDR, a heatmap or the top significant taxa per enzyme."
permalink: /project_digit_soil/enzyme_edna_correlation/
author_profile: false
date: 2026-12-18 07:00:00 +0100
last_modified_at: 2026-12-29 19:00:00 +0100
---

# 2 Correlations

Cell **2 Correlations** of `ai4sh/project_digit_soil/enzyme_edna_correlation.ipynb` correlates the five enzyme activity rates with the eDNA data selected in [Select data][select]. It uses a new process, `correlate_features` (root `plot`, stratum 1).

**Definition**: `setup/zzz/ai4sh/setup_processes/json/plot/correlate_features_v10_sql.json`

## Cells 2.1–2.3

Six job files in `ai4sh/project_digit_soil/process/correlation/`:

| Cell | Features | Job file | Report | Output name |
|---|---|---|---|---|
| 2.1.1 | Prokaryote diversity (`prokaryotes alpha *`) | `correlate_enzyme_prokaryotes_diversity.json` | matrix | `enzyme_prokaryotes_diversity` |
| 2.1.2 | Fungal diversity (`fungi alpha *`) | `correlate_enzyme_fungi_diversity.json` | matrix | `enzyme_fungi_diversity` |
| 2.2.1 | Prokaryote functions (`prokaryotes functional prediction *`) | `correlate_enzyme_prokaryotes_function.json` | matrix | `enzyme_prokaryotes_function` |
| 2.2.2 | Fungal functions (`fungi functional prediction *`) | `correlate_enzyme_fungi_function.json` | matrix | `enzyme_fungi_function` |
| 2.3.1 | Prokaryote taxa (ai4sh-16s) | `correlate_enzyme_prokaryotes_asv.json` | top | `enzyme_prokaryotes_asv`, `enzyme_prokaryotes_genus` |
| 2.3.2 | Fungal taxa (ai4sh-its) | `correlate_enzyme_fungi_asv.json` | top | `enzyme_fungi_asv`, `enzyme_fungi_genus` |

Each taxa job has two blocks, one at ASV rank and one at genus rank. To try another rank, threshold or list length, change `taxon_rank`, `min_prevalence` or `top_n` in the job file.

The diversity job for prokaryotes:

```json
{
  "process": [
    {
      "process": "correlate_features",
      "parameters": {
        "target_root_fp": "./project_digit_soil/data/observation/digit-soil-bob/ai4sh",
        "target_dataframe": "bob_enzymes_good",
        "target_array": "",
        "spearman": true,
        "pearson": true,
        "test_size": 0.2,
        "min_n": 10,
        "alpha": 0.05,
        "fdr": "bh",
        "output_root_fp": "./project_digit_soil/data/correlation",
        "show": true,
        "save": true,
        "plot_format": ["png", "pdf"],
        "feature_root_fp": "./project_digit_soil/data/indicator/ai4sh",
        "feature_dataframe": "edna_indexes_0-100",
        "feature_array": ["prokaryotes alpha *"],
        "report": "matrix",
        "top_n": 0,
        "output_name": "enzyme_prokaryotes_diversity"
      }
    }
  ]
}
```

The first block of the prokaryote taxa job uses the same target, test and output parameters, with these feature and report parameters:

```json
        "feature_root_fp": "./project_digit_soil/data/edna_asv/ai4sh-16s/ai4sh",
        "feature_dataframe": "asv_prokaryotes_0-100",
        "taxon_rank": "asv",
        "abundance": "rel_abundance",
        "min_prevalence": 0.2,
        "clr_pseudocount": 0,
        "report": "top",
        "top_n": 10,
        "positive_correlations_first": true,
        "positive_only": true,
        "output_name": "enzyme_prokaryotes_asv"
```

## How it works

### Target

The target file is `target_root_fp` + `target_dataframe` (here `bob_enzymes_good`). `target_array` picks the columns; empty means all numeric columns that are not keys or flags, i.e. the five activity rates. Rows are averaged per `sample_id`, which averages the replicates.

### Features

The features come either from a wide file or from an `edna_asv` file. The process recognises an ASV file by `role: edna_asv` in its companion JSON, or by the columns `asv_key` and `lineage`.

**Wide file** (the diversity and function jobs). `feature_array` picks the columns by name or glob pattern, e.g. `fungi alpha *`. `exclude_feature_array` (names or glob patterns) leaves columns out, e.g. features already covered by another run. Rows are averaged per `sample_id`. A wide file can be an indicator selection or the values file of [identify_covariates][identify_covariates] (`role: covariate_values`), as in [Part 2 step 2c][covariate_correlation].

**eDNA ASV file** (the taxa jobs). The taxa are built from the long table:

1. The abundance (`abundance`: `rel_abundance`, or the rarefied `read_count`) is summed to `taxon_rank` (`asv`, `species`, `genus`, `family`, `order`, `class` or `phylum`), using the lineage.
2. An empty name at the rank becomes "unclassified", with the deepest named rank above it. A made-up example: `g: unclassified (f: examplaceae)`. Species are labelled with their genus. At ASV rank, the label is the ASV key followed by its deepest named rank.
3. The sums are averaged over the observations of a sample. A taxon missing from an observation counts as 0.
4. Only taxa present in at least `min_prevalence` (default 0.2) of the eDNA samples that also have a target value and are not in the holdout are tested.

A sample without eDNA is treated as missing, not as zero abundance.

### Pairwise n

Each enzyme–feature pair uses the samples that have both values, so n differs between enzymes. Pairs with fewer than `min_n` (default 10) samples are not tested.

A small n makes a correlation less reliable, even after the FDR correction. With few samples, a single unusual sample can create or hide a correlation. Also, the q-value controls the share of false discoveries among the significant pairs; it says nothing about how precisely r is estimated.

### Holdout

The `test_size` holdout (default 20 %) is left out before anything is correlated. It uses the same rule (`Holdout_test_mask`, a hash of the sample id) as `plot_correlation_matrix` and the regression processes. Features selected here for Part 2 have therefore never seen the test samples. `test_size: 0` uses all samples.

The test sample ids are written to the json (key `holdout`), so that later modelling can use exactly the same test samples. The rule selects among the samples passed in, so another sample set would give another split; reusing the stored ids avoids that.

### Methods

- **Spearman** is the primary method. For taxa it runs on the abundance.
- **Pearson** runs on the centred log-ratio (clr) for taxa, and on the values themselves for indicator features.
- If `spearman` is false, Pearson becomes the primary method.

**Why clr.** Relative abundances are compositional: they sum to 1 in every sample. If one taxon increases, the shares of all the others must fall, even if their absolute amounts did not change. This creates spurious negative correlations between taxa and distorts correlations with outside variables. The clr, log(x) minus the mean log over all taxa of the sample, removes the sum constraint.

The clr is computed over **all** taxa of the rank, not only those that pass `min_prevalence`. A zero has no logarithm, so a pseudocount is added first: `clr_pseudocount`, where 0 means half the smallest non-zero abundance.

### Significance

- p is two-sided, from the t distribution with n − 2 degrees of freedom, as in scipy's `spearmanr` and `pearsonr`.
- q is the Benjamini–Hochberg false discovery rate, computed separately per enzyme and per method, over the tested pairs (`fdr: bh`). With `fdr: none`, q equals p.
- A pair is significant when the q of the primary method (Spearman) is below `alpha` (default 0.05).

### Report types

**`report: matrix`** (the diversity and function jobs): a heatmap of enzymes (rows) × features (columns), with one panel per method. Each cell shows r. Cells where that method's q < `alpha` get a `*` and bold text. The row label gives n, e.g. "leu activity rate (n=…)". Pairs that were not tested are grey.

**`report: top`** (the taxa jobs): one horizontal bar chart per enzyme, with the `top_n` (default 10; 0 = all) selected taxa. The bar is the Spearman r: blue when positive, red when negative. A black dot marks the Pearson (clr) r of the same taxon.

**`report: auto`**: matrix for up to 40 features, top otherwise.

Schematic of one panel of the top report (made-up taxa and numbers, for illustration only):

```
xyl activity rate (n=40, 3 significant positives of 250 tested)
  g: examplobacter            ████████████  ●         r = +0.55
  g: unclassified (f: examp…) █████████   ●           r = +0.48
  g: fictivibrio              ███████  ●              r = +0.41
                         -1          0          +1
```

### Ranking

By default, the significant features are ranked by |r|, positive or negative.

- **`positive_correlations_first: true`** (default false) ranks them by signed r instead, from the highest positive down to the most negative. Negative ones then only enter the `top_n` when there are fewer than `top_n` significant positive ones.
- **`positive_only: true`** (default false) ranks and selects only positive significant correlations. The negative ones stay in the csv, marked significant but with no rank. They never enter the `top_n`, the bars or the json `selected`.

In short, `positive_correlations_first` orders the list and `positive_only` filters it. Both affect the rank, the bars, the csv `rank` column and the json `selected`; the matrix is not affected. The project's taxa jobs set both to true. The reason, in the user's words: for enzymes vs eDNA, a positive association is what can be defended in a model.

### Bar plot titles and printed summary

Each enzyme panel has a title in one of two forms:

- with `positive_only`: "(n=x, y significant positives of z tested)";
- otherwise: "(n=x, y significant [m positives] of z tested)".

n is a range (e.g. n=38-41) if it differs between pairs. The printed summary uses the same wording. Every tested enzyme gets a panel. A panel with nothing selected reads "no significant positive correlation" (with `positive_only`) or "no significant correlation".

A made-up example: "gla activity rate (n=35, 7 significant [5 positives] of 300 tested)" means that 300 taxa were tested against gla on 35 samples. Seven had a Spearman q < 0.05, and five of these were positive.

## Output

Written in `output_root_fp` (here `./project_digit_soil/data/correlation`) when `save` is true:

| File | Content |
|---|---|
| `{output_name}.png`, `.pdf`, `.svg` | The plot. `plot_format` takes one format or a list; default `png`. pdf and svg are vector graphics, for reports and papers. The project jobs save png and pdf |
| `{output_name}.csv` | Every tested pair: `target`, `feature`, `r_`, `p_`, `q_` and `n_` per method, `label`, `significant`, `rank` and, for taxa, `lineage` (cut at the rank) |
| `{output_name}.json` | Parameters and summary (taxa counts, the pseudocount used). The feature source: `feature_root_fp`, `feature_dataframe`, `feature_role` (`edna_asv`, `covariate_values`, `indicator`, …) and, for taxa, `method_pipeline`. `holdout` holds the split: `rule`, `n_target_samples`, `n_test` and `test_sample_ids`. `selected` lists the top features per enzyme (feature, label, r, q, n). The json is the input to Part 2 ([select_correlated][select_correlated] and the holdout of [identify_covariates][identify_covariates]) |

## Parameters

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `target_root_fp` | text | (required) | Folder (relative to the project root) of the target selection |
| `target_dataframe` | text | `raw` | Target Parquet: `raw` (the selected file in the folder), `previous` or a file name; rows averaged per `sample_id` |
| `target_array` | array | empty | Target columns (names or glob patterns); empty = all numeric non-key columns |
| `feature_root_fp` | text | (required) | Folder of the feature selection: an indicator selection, a `select_edna_asv` output or a `identify_covariates` values file |
| `feature_dataframe` | text | `raw` | Feature Parquet: `raw`, `previous` or a file name |
| `feature_array` | array | empty | Indicator features (names or glob patterns); empty = all numeric non-key columns; not used for taxa |
| `exclude_feature_array` | array | empty | Features (names or glob patterns) never correlated, e.g. covered by another run; not used for taxa |
| `taxon_rank` | text | `asv` | Taxa only: `asv`, `species`, `genus`, `family`, `order`, `class` or `phylum` |
| `abundance` | text | `rel_abundance` | Taxa only: `rel_abundance` or `read_count` (rarefied) |
| `min_prevalence` | float | 0.2 | Taxa only: tested when present in at least this fraction of the eDNA samples that also have a target value and are not in the holdout |
| `clr_pseudocount` | float | 0 | Taxa only: pseudocount of the clr used by Pearson; 0 = half the smallest non-zero abundance |
| `spearman` | boolean | true | Spearman rank correlation (on the abundance for taxa); primary method when true |
| `pearson` | boolean | true | Pearson correlation (on the clr for taxa) |
| `test_size` | float | 0.2 | Holdout fraction left out (same split as `plot_correlation_matrix` and regression); 0 = all samples |
| `min_n` | integer | 10 | Pairs with fewer samples with both values are not tested |
| `alpha` | float | 0.05 | Significant when q of the primary method < alpha |
| `fdr` | text | `bh` | `bh` = Benjamini–Hochberg per target and method; `none` = q is p |
| `top_n` | integer | 10 | Significant features per target in the top report and the json (0 = all significant) |
| `positive_correlations_first` | boolean | false | Rank by signed r (highest positive first) instead of by \|r\| |
| `positive_only` | boolean | false | Rank and select only positive significant correlations |
| `report` | text | `auto` | `matrix`, `top` or `auto` (matrix up to 40 features) |
| `colormap` | text | `Spectral` | Matplotlib colormap of the matrix (case-insensitive) |
| `output_root_fp` | text | `./data/correlation` | Output folder (relative to the project root) |
| `output_name` | text | `default` | File stem; `default` = `{target stem}__{feature stem}[_{taxon rank}]` |
| `show` | boolean | true | Show the plot |
| `save` | boolean | false | Save the csv, json and plot |
| `plot_format` | array | `png` | `png`, `pdf`, `svg` or several, e.g. `["png", "pdf"]` |
| `match_level` | text | `sample` | `sample`: targets and features of the same `sample_id`. `point`: of the same sampling point (sampling log + sample name before `@`); the feature columns are pivoted by depth, e.g. `clay (<0.002 mm)@0-20`, `…@20-50`; no holdout. Indicator features only |
| `depth_array` | array | `0-20, 20-50` | With `point`: the feature depths used (one depth is fine; empty = every depth). Only the target points are used; columns run from the topmost to the deepest depth (by upper, then lower limit) |
| `derived_features` | text | "" | Sums of feature columns, e.g. `sand = fine sand … + coarse sand …; silt = …` (NaN if a part is missing), added before the depth pivot. `|` separates alternatives, e.g. `sand = fine sand … + coarse sand … | sand (0.06-2.0 mm)`: per row the first alternative with all its parts present is used (laboratories that report fractions and laboratories that report sand directly; since 2026-12-29) |
| `group_by` | text | `none` | `sampling_log`: also the within-site r (`{method}-within`: site means removed, Spearman ranked within site, permutation p within sites) |
| `min_group_n` | integer | 6 | A site enters the within-site r of a pair only with this many pairs; all sites stay in the pooled r |
| `feature_prefix` | text | "" | Put before every feature name (a space is added unless it ends in `_ - @ : .`), e.g. `euptfv2` → `euptfv2 field capacity` |
| `scatter_array` | array | "" | `"target vs feature"` pairs drawn as scatter plots, coloured by site with `group_by`, a dashed line per site (≥ 3 points) and a black line over all; saved as `{output_name}_scatter` |

The last seven parameters were added 2026-12-28 for [Soil water capacity correlations][swc_corr]; their defaults keep the earlier behaviour. With `group_by: sampling_log` the csv also gets `r_`, `p_`, `q_`, `n_{method}-within` and `n_groups_{method}-within`, and the matrix one panel per method (spearman, pearson, spearman-within, pearson-within). The within-site p is a permutation p (4 999 shuffles within sites), not from the t distribution, see [Pooled and within-site r][swc_within].

A feature column named like a target is dropped only when target and feature come from the **same file**. From another file it is another measurement of the same indicator, e.g. BEST vs euptfv2 field capacity.

## Results

Results of the run of 2026-12-20, with the job files as delivered: target `bob_enzymes_good`, holdout 20 %, `min_n` 10, `alpha` 0.05 with Benjamini–Hochberg FDR, Spearman as the primary method. Click a figure to enlarge it.

### Samples

- **Target**: 292 samples with at least one good enzyme value. The holdout leaves out 58 of them (20 %), so the correlations use at most 234 samples.
- **eDNA**: the indexes cover 168 samples; the ASV files 165 samples (prokaryotes, 96 475 ASVs) and 157 samples (fungi, 11 271 ASVs). Among the training samples with an enzyme value, 107 have prokaryote and 102 fungal eDNA.
- **n per enzyme** (prokaryotes / fungi): leu 20 / 18, gla 96 / 91, gls 106 / 101, pho 101 / 96, xyl 74 / 69.

leu has by far the fewest pairs: most leu readings are below the detection limit (245 of 300) and are left out of `bob_enzymes_good`. Every leu result rests on about 20 samples; see [Pairwise n](#pairwise-n).

### Overview

Number of significant features per enzyme (Spearman q < 0.05). Diversity and function: all significant, with the positive ones in brackets. Taxa: significant positives only (`positive_only`).

| Group | Tested | leu | gla | gls | pho | xyl |
|---|---|---|---|---|---|---|
| Prokaryote diversity | 6 | 5 [1] | 0 | 2 [0] | 0 | 2 [0] |
| Fungal diversity | 6 | 6 [5] | 0 | 0 | 0 | 0 |
| Prokaryote functions | 3 | 0 | 1 [1] | 1 [1] | 0 | 0 |
| Fungal functions | 4 | 3 [2] | 1 [1] | 1 [1] | 2 [1] | 2 [1] |
| Prokaryote taxa, ASV | 674 of 67 441 | 0 | 0 | 1 | 39 | 3 |
| Prokaryote taxa, genus | 517 of 1 737 | 0 | 0 | 0 | 13 | 0 |
| Fungal taxa, ASV | 242 of 8 487 | 3 | 19 | 10 | 24 | 20 |
| Fungal taxa, genus | 208 of 1 050 | 1 | 10 | 6 | 15 | 4 |

For the taxa, "tested" is the number that passed `min_prevalence` (present in at least 20 % of the eDNA samples) out of all taxa at that rank.

### Main findings

- **Prokaryote richness is negatively related to enzyme activity.** Observed and chao1 richness correlate negatively with gls (r −0.25) and xyl (−0.32, −0.34), and, on 20 samples, with leu (about −0.5). With Pearson every prokaryote index is significant for gla, gls and xyl (|r| 0.29–0.42): lower richness and diversity, higher dominance, more activity.
- **Fungal diversity** is significant only for leu (n = 18): positive with richness, evenness, Shannon and Simpson (r 0.48–0.57), negative with dominance.
- **Predicted functions.** Prokaryote chemoheterotrophy correlates positively with gla (+0.31) and gls (+0.27). Ectomycorrhizal fungi correlate positively with four of the enzymes (gla +0.42, gls +0.38, xyl +0.36, pho +0.30); fungal saprotrophs negatively with pho (−0.23) and xyl (−0.29). For leu (n = 18): saprotrophs +0.61, arbuscular mycorrhizal fungi +0.55, plant pathogens −0.51.
- **Fungal taxa give many more significant positives than prokaryote taxa**, although fewer are tested. Prokaryote taxa are significant almost only for pho. A shorter list also means a lighter FDR correction.
- **The same fungal taxa recur across enzymes**, e.g. *Metapochonia* and *Cortinarius* for gla, gls and pho at both ASV and genus rank, and *Apiotrichum* for gla, gls, pho and xyl at ASV rank. This fits a shared driver of the enzymes (e.g. organic matter or soil type) as much as an enzyme-specific role.
- **The correlations are moderate**: r mostly 0.3–0.5 for the taxa. The highest values (up to +0.72) are for leu, with only 18–20 samples.
- **Pearson on the clr is often weaker** than Spearman on the abundance for the taxa (the dots in the bar plots). A gap between the two can come from the many zeros of a sparse taxon, which weigh differently in ranks and in the clr.

None of this separates sites: see [Method caveats](#method-caveats).

### Figures

#### 2.1 Diversity indexes

[![Prokaryote diversity vs enzymes]({{ "/assets/media/project_digit_soil/enzyme_prokaryotes_diversity.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_prokaryotes_diversity.png" | relative_url }})

**Prokaryote diversity.** Spearman (top) and Pearson (bottom) r of the five enzyme rates (rows, with n) against six alpha diversity indexes. `*` and bold: q < 0.05 for that method. Red is negative, blue-green positive.

[![Fungal diversity vs enzymes]({{ "/assets/media/project_digit_soil/enzyme_fungi_diversity.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_fungi_diversity.png" | relative_url }})

**Fungal diversity.** As above, for the fungal indexes. Only leu (n = 18) has significant correlations.

#### 2.2 Functional indexes

[![Prokaryote functions vs enzymes]({{ "/assets/media/project_digit_soil/enzyme_prokaryotes_function.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_prokaryotes_function.png" | relative_url }})

**Prokaryote predicted functions**: chemoheterotrophy, human pathogens all and nitrogen fixation.

[![Fungal functions vs enzymes]({{ "/assets/media/project_digit_soil/enzyme_fungi_function.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_fungi_function.png" | relative_url }})

**Fungal predicted functions**: ectomycorrhizal fungi, arbuscular mycorrhizal fungi, fungal saprotrophs and fungal plant pathogens.

#### 2.3 Taxa

One panel per enzyme with the top 10 significant positive taxa. The bar is the Spearman r, the black dot the Pearson r on the clr. The panel title gives n and the number of significant positives of the taxa tested. At ASV rank the label is the ASV key and its deepest named rank (k kingdom, p phylum, c class, o order, f family, g genus, s species).

[![Prokaryote ASVs vs enzymes]({{ "/assets/media/project_digit_soil/enzyme_prokaryotes_asv.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_prokaryotes_asv.png" | relative_url }})

**Prokaryote taxa, ASV rank** (ai4sh-16s). leu and gla have no significant positive ASV.

[![Prokaryote genera vs enzymes]({{ "/assets/media/project_digit_soil/enzyme_prokaryotes_genus.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_prokaryotes_genus.png" | relative_url }})

**Prokaryote taxa, genus rank.** Only pho has significant positive genera.

[![Fungal ASVs vs enzymes]({{ "/assets/media/project_digit_soil/enzyme_fungi_asv.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_fungi_asv.png" | relative_url }})

**Fungal taxa, ASV rank** (ai4sh-its).

[![Fungal genera vs enzymes]({{ "/assets/media/project_digit_soil/enzyme_fungi_genus.png" | relative_url }})]({{ "/assets/media/project_digit_soil/enzyme_fungi_genus.png" | relative_url }})

**Fungal taxa, genus rank.**

The full lists, with r, p, q and n per method for every tested pair, are in the csv files of the run (see [Output](#output)).

## Method caveats

- **Correlation is not causation.** A taxon that correlates with an enzyme may produce it, may share a driver with it (pH, organic matter, moisture), or may be a chance finding.
- **Sites and instruments are not separated in Part 1.** The confounding of serial nr with site, discussed under [Instrument bias][instrument_bias], applies here too: a correlation over all samples can be a difference between sites.
- **ASV-level results are noisier** than results at genus or a higher rank, because ASVs are sparse: most are absent from most samples. Summing to genus pools related ASVs and gives more stable abundances.
- **Enzymes with few paired samples** give the least reliable correlations, see [Pairwise n](#pairwise-n).

## Next step

[Part 2: modelling][part2], overview: selection of the eDNA features and covariates, and the sample sets for modelling.

The Part 2 step 3.1.1 reads `method_pipeline` from the taxa json. A taxa json written before this key existed must be rerun once.

[select]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_select/
[instrument_bias]: {{ site.baseurl }}/project_digit_soil/instrument_bias/
[part2]: {{ site.baseurl }}/project_digit_soil/enzyme_modeling/
[identify_covariates]: {{ site.baseurl }}/project_digit_soil/identify_covariates/
[select_correlated]: {{ site.baseurl }}/project_digit_soil/enzyme_select_correlated/
[covariate_correlation]: {{ site.baseurl }}/project_digit_soil/enzyme_covariate_correlation/
[swc_corr]: {{ site.baseurl }}/project_soil_hydraulics/swc_correlations/
[swc_within]: {{ site.baseurl }}/project_soil_hydraulics/swc_correlations/#pooled-and-within-site-r
