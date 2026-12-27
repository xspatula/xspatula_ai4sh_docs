---
title: "Search Campaign Provisions"
layout: single
sidebar:
  nav: "project_db_crud"
  nav2: "projects"
  nav2_title: "Projects"
excerpt: "List the provisions (and optionally the indicators) that hold data in each campaign, next to what campaign.xlsx lists, with a paste-ready provision string for campaign.xlsx. summarise_indicators at campaign level, depth 0, one stacked process per campaign."
permalink: /project_db_crud/search_campaign_provisions/
author_profile: false
date: 2026-12-27 08:00:00 +0100
last_modified_at: 2026-12-27 08:00:00 +0100
---

This notebook cell answers: which provisions have data in a campaign, and does `campaign.xlsx` list them? There is no separate process. The cell runs [`summarise_indicators`][summarise_indicators] at campaign level with `depth: 0`, once per campaign.

The real use is fixing the provisions column (`provision_id__provision_name_array`) of `campaign.xlsx`. The `provision_id__provision_name_array` line of the print is the string to paste.

## Job file

`ai4sh/project_db_crud_examples/process/search/search_campaign_provisions+indicators_ai4sh.json` stacks one process per AI4SH campaign (12). The first one:

```json
{
  "process": [
    {
      "process": "summarise_indicators",
      "execute": true,
      "overwrite": true,
      "parameters": {
        "dataset": "",
        "campaign": "ai4sh-ch-lens",
        "sampling_log": "",
        "observation_log": "",
        "depth": 0,
        "report_by": "provision",
        "list_samples": false,
        "output_format": "both",
        "output_root_fp": "./project_db_crud_examples/data",
        "output_name": "campaign_provisions"
      }
    },
    ...
  ]
}
```

- **`execute`** per process includes (`true`) or excludes (`false`) a campaign. This is general framework behaviour: a process with `execute: false` is skipped before its parameters are assembled.
- **`report_by`**: `provision` lists the provisions only; `both` adds the indicator summary (indicator @ provision, samples, observations).
- **Output**: each campaign writes its own `data/summary/{campaign tag}/campaign_provisions.json|.xlsx`. The same `output_name` does not overwrite, because the folder differs per campaign.

## Notebook cell

`db_search_examples.ipynb`, section *Search provisions and indicators for a campaign*:

```python
#%%script false --no-raise-error
process_file = 'project_db_crud_examples/process/search/search_campaign_provisions+indicators_ai4sh.json'

structured_process_D, scheme_params_D = Initiate_process(notebook_path, scheme_file, process_file)

if structured_process_D is not None:

    Run_process(structured_process_D, scheme_params_D)
```

## Reading the print

Each campaign prints:

1. **"provisions listed for the campaign"**: what `campaign.xlsx` says now (`listed_in_campaign_xlsx` in the json). The alias, the form used in the xlsx, is in parentheses.
2. **One line per provision** that has an observation log or is listed: number of observation logs and samples with data. 0 samples means the log exists but holds no data.
   - `⚠️ not listed`: data, but not in `campaign.xlsx`;
   - `⚠️ listed, no data`: in `campaign.xlsx`, but no data;
   - `top layer only`: a depth limited provision.
3. **`paste into campaign.xlsx provision_id__provision_name_array`**: comma separated without spaces. It holds the aliases of the provisions with data, plus the listed provisions that have an observation log without data (data perhaps not imported yet). Only a listed provision without any observation log is dropped.

On the AI4SH database of 2026-12-26 the spectrometers (bruker invenio s ftir, foss micral, proxiscout alias neospectra) had data in nearly every campaign, but were missing from `campaign.xlsx`. They show up in the provision lines with `⚠️ not listed`, not in the "listed" line.

A listed provision that is kept only because its observation log exists (e.g. Beerkan tests not yet re-imported) shows `⚠️ listed, no data`. Import the data, or remove the provision, rather than leaving it listed for good.
{: .notice--info}

## All campaigns in one file

For one table over all campaigns, run the dataset cell of [Summarise available indicators][summarise_indicators] (`depth: 1`). Its xlsx sheet `provisions` has one row per provision and campaign, with `alias`, `listed` and `n_samples_with_data`. Filter on:

- `listed = no` and `n_samples_with_data > 0`: applied, but missing from `campaign.xlsx`;
- `listed = yes` and `n_samples_with_data = 0`: listed, but no data.

For a report with issues per campaign, a corrected `depth_limited_provision_array` as well, and the option to correct the database directly, use [Check campaign provisions][check_campaign_provision].

[summarise_indicators]: {{ site.baseurl }}/project_db_crud/summarise_indicators/
[check_campaign_provision]: {{ site.baseurl }}/project_db_crud/check_campaign_provision/
