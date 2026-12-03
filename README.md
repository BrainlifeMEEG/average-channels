<h1 align="center">Average PSD Across Channels</h1>

<p align="center">
  Averages the PSD of selected channels from a PSD table and plots the averaged spectrum with its standard deviation across channels.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.599"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.599-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Averages the PSD of selected channels from a PSD table and plots the averaged spectrum with its standard deviation across channels.**

Reads a per-channel power spectral density table (a TSV with a `channels` column and one column per frequency), keeps the rows of the channels named in `channel_list`, and takes their mean and population standard deviation (`ddof=0`) across channels at each frequency. Saves the mean spectrum as a one-row table whose channel is named `new_name`, and a PNG plot of the mean spectrum with a band of one standard deviation; `product.json` shows the plot. Use it to summarise a group of sensors in a single spectrum. It needs a PSD table of the `neuro/meeg/psd` datatype.

| | |
|---|---|
| **Inputs** | `neuro/meeg/psd` |
| **Outputs** | `neuro/meeg/psd` · `generic/image/png` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 8 CPUs · 0.17 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.599](https://doi.org/10.25663/brainlife.app.599) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `psd` | `neuro/meeg/psd` | yes | Per-channel PSD table (`psd.tsv`): a `channels` column followed by one column per frequency. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/psd` (tag `avg`) | Averaged PSD table (`psd.tsv`): one row, named by `new_name`, with one column per frequency. |
| `out_figs` | `generic/image/png` (tag `avg`) | Plot of the averaged PSD with a band of one standard deviation across the averaged channels (`avg_channels.png`). |

<details>
<summary><b>Parameters</b> (2)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `new_name` | string | `required` | Name given to the averaged channel: it is the `channels` value of the single row of the output table. |
| `channel_list` | string | `required` | Channels to average: their names separated by commas (spaces around a name are ignored), e.g. `MEG2042, MEG2043`. Surrounding square brackets are removed. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.599](https://doi.org/10.25663/brainlife.app.599).
2. Select the input `psd`: a `neuro/meeg/psd` dataset from your project.
3. Set `channel_list` (the channels to average) and `new_name` (the name of the averaged channel).
4. Press **Execute**.
5. The averaged PSD table (`psd.tsv`) and the plot (`avg_channels.png`) are saved to your project.

### Locally

You need Singularity/Apptainer, which pulls the image `brainlifemeeg/mne:1.12.1` named in `main`.

1. Clone the App with its `brainlife_utils` submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/average-channels.git
   cd average-channels
   ```

2. Create a `config.json` with the input path and the parameters:

   ```bash
   cat > config.json <<'EOF'
   {
       "psd": "/path/to/psd.tsv",
       "new_name": "average",
       "channel_list": "MEG2042, MEG2043, MEG1913, MEG1912"
   }
   EOF
   ```

3. Run the App:

   ```bash
   ./main
   ```

   The results are written to `out_dir/` and `out_figs/`, and `product.json` is written to the current directory.

## Configuration Parameters

The input path is the config key `psd` (a PSD table in TSV format). All three keys `psd`, `new_name` and `channel_list` are required: `load_config()` converts blank strings to `None`, and a missing or blank key stops the App with an error message in `product.json`. The `config.json` shipped with the App holds example values, not defaults.

| key | type | default | description |
|---|---|---|---|
| `new_name` | string | `required` | Name given to the averaged channel: it is the `channels` value of the single row of the output table. |
| `channel_list` | string | `required` | Channels to average: their names separated by commas (spaces around a name are ignored), e.g. `MEG2042, MEG2043`. Surrounding square brackets are removed. |

## Technical Details

- The averaging is an arithmetic mean of the PSD values as stored in the input table (no log or dB conversion), taken across the rows of the listed channels at each frequency. The standard deviation shown in the plot is taken across the same rows.
- The output table holds the mean spectrum only; the standard deviation appears in the plot.
- `main` writes `product.json` again after `main.py` has run, so that it holds the averaged-PSD plot.

## Limitations

- Names in `channel_list` that are absent from the input table are not averaged and are reported as a warning in `product.json`; if none of the names is in the table, the App stops with an error message in `product.json`.
- The input table must have a `channels` column and numeric frequency column headers.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Average PSD Across Channels. brainlife.io App. [doi:10.25663/brainlife.app.599](https://doi.org/10.25663/brainlife.app.599)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Guiomar Niso (https://github.com/guiomar)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
