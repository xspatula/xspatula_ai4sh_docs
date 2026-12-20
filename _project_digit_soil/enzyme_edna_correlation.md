---
title: "Enzymes vs eDNA: Correlations"
layout: single
sidebar:
  nav: "project_digit_soil"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "Block 2 of enzyme_edna_correlation.ipynb correlates the enzyme activity rates with eDNA diversity, eDNA functions and eDNA taxa with the new process correlate_features: Spearman and Pearson (clr), Benjamini-Hochberg FDR, a heatmap or the top significant taxa per enzyme."
permalink: /project_digit_soil/enzyme_edna_correlation/
author_profile: false
date: 2026-12-18 07:00:00 +0100
last_modified_at: 2026-12-18 10:00:00 +0100
---

Block 2 of `ai4sh/project_digit_soil/enzyme_edna_correlation.ipynb` correlates the five enzyme activity rates with the eDNA data selected in [block 1][select]. It uses a new process, `correlate_features` (root `plot`, stratum 1).

**Definition**: `setup/zzz/ai4sh/setup_processes/json/plot/correlate_features_v10_sql.json`<br>
**Code** (in `xspatula_ai4sh`): `src/ai4sh/correlate_features.py` (`Correlate_features_mixin`, a mixin of `Process_plot`)

## Cells and jobs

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

**Wide file** (the diversity and function jobs). `feature_array` picks the columns by name or glob pattern, e.g. `fungi alpha *`. `exclude_feature_array` (names or glob patterns) leaves columns out, e.g. features already covered by another run. Rows are averaged per `sample_id`. A wide file can be an indicator selection or the values file of [search_covariates][search_covariates] (`role: covariate_values`), as in [Part 2 step 2c][covariate_correlation].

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
| `{output_name}.json` | Parameters and summary (taxa counts, the pseudocount used). The feature source: `feature_root_fp`, `feature_dataframe`, `feature_role` (`edna_asv`, `covariate_values`, `indicator`, …) and, for taxa, `method_pipeline`. `holdout` holds the split: `rule`, `n_target_samples`, `n_test` and `test_sample_ids`. `selected` lists the top features per enzyme (feature, label, r, q, n). The json is the input to Part 2 ([select_correlated][select_correlated] and the holdout of [search_covariates][search_covariates]) |

## Parameters

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `target_root_fp` | text | (required) | Folder (relative to the project root) of the target selection |
| `target_dataframe` | text | `raw` | Target Parquet: `raw` (the selected file in the folder), `previous` or a file name; rows averaged per `sample_id` |
| `target_array` | array | empty | Target columns (names or glob patterns); empty = all numeric non-key columns |
| `feature_root_fp` | text | (required) | Folder of the feature selection: an indicator selection, a `select_edna_asv` output or a `search_covariates` values file |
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

## Results

The results will be published later.

## Method caveats

- **Correlation is not causation.** A taxon that correlates with an enzyme may produce it, may share a driver with it (pH, organic matter, moisture), or may be a chance finding.
- **Sites and instruments are not separated in Part 1.** The confounding of serial nr with site, discussed under [Instrument bias][instrument_bias], applies here too: a correlation over all samples can be a difference between sites. An optional stratifier is planned for Part 2.
- **ASV-level results are noisier** than results at genus or a higher rank, because ASVs are sparse: most are absent from most samples. Summing to genus pools related ASVs and gives more stable abundances.
- **Enzymes with few paired samples** give the least reliable correlations, see [Pairwise n](#pairwise-n).

## Next step

[Part 2 overview][part2]: selection of the eDNA features and covariates, and the sample sets for modelling.

The Part 2 step 2a reads `method_pipeline` from the taxa json. A taxa json written before this key existed must be rerun once.

[select]: {{ site.baseurl }}/project_digit_soil/enzyme_edna_select/
[instrument_bias]: {{ site.baseurl }}/project_digit_soil/instrument_bias/
[part2]: {{ site.baseurl }}/project_digit_soil/enzyme_modeling/
[search_covariates]: {{ site.baseurl }}/project_digit_soil/search_covariates/
[select_correlated]: {{ site.baseurl }}/project_digit_soil/enzyme_select_correlated/
[covariate_correlation]: {{ site.baseurl }}/project_digit_soil/enzyme_covariate_correlation/
