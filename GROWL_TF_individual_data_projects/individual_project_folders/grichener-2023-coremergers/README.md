# grichener-2023-coremergers: Grichener (2023), "Mergers of neutron stars and black holes with cores of giant stars"

> ⚠️ **Read [Before you start: what you are getting into](#before-you-start-what-you-are-getting-into)
> first.** This dataset is very large and has a few special cases that you need to know about
> before you download anything.

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `grichener-2023-coremergers` |
| **Nickname** | TBD |
| **Student(s) assigned** | Alexandre Franco |
| **Checklist issue** | [#62](https://github.com/growl-lab/growl-catalog/issues/62) |
| **Discord channel** for this dataset | `#ind-grichener-2023-coremergers` |
| **Dataset authors** (who made and published the simulation) | Aldana Grichener |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 11237180](https://zenodo.org/records/11237180), [doi:10.5281/zenodo.11237180](https://doi.org/10.5281/zenodo.11237180) (2024, CC-BY 4.0). Full data only in `alpha_1.zip` (17.75 GB, about 115 GB unzipped) |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | Grichener (2023), MNRAS 523, 221, [doi:10.1093/mnras/stad1449](https://doi.org/10.1093/mnras/stad1449), [arXiv:2302.06663](https://arxiv.org/abs/2302.06663) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) | |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | COMPAS v02.31.06 (from the Zenodo README and `Run_Details`) |
| **Publicly available code** (authors' GitHub, post-processing scripts) | |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | Separate file `Run_Details` on Zenodo, but it is a **template for re-running**, not the record of the original run (see caveat 3) |
| **Submodels** (how many; which is the fiducial model, if any; details in [`submodels.md`](submodels.md)) | Full data only for α_CE = 1, at 4 metallicities (0.01, 0.1, 1 and 2 Z☉, with Z☉ = 0.0142); 10⁷ binaries each. To decide in Task 3 |
| **Notes** (what is verified, what still needs checking) | Data are **CSV, not HDF5**. Primary masses 5–100 M☉ only. See the caveats below |

## Before you start: what you are getting into

Floor looked through this record before it was assigned (2026-12-03). It is a good dataset for
GROWL, but it is not a "standard" one. Please read this whole section, and ask on Discord if
anything is unclear.

### 0. First step: email the author (check in with Floor first, cc Floor)

**Prepare this at the very beginning, during Task 1**, because the answers can take a while and
they change what you will do later. Write a short, friendly email to the dataset author, Aldana
Grichener (her email address is in the Zenodo `README.txt`), and **cc Floor**. Introduce yourself
and the GROWL Task Force, say that we are adding her dataset to the GROWL catalog (with full
credit), and ask:

1. Can she share the full output for the **other α_CE values** (see caveat 2)?
2. Does she still have the **original `Run_Details`** of the 10⁷-binary runs (see caveat 3)?
3. Are the 4 metallicities the complete set used in the paper, and was anything else changed
   from the settings in the Zenodo README?

**Please check in with Floor before you send it**: post your draft in your Discord channel, and
send it only after Floor has looked at it. Record in the log when you sent it and what she
answered.

### 1. It is big, so plan your disk space (and ask for a hard drive if needed)

`alpha_1.zip` is **17.75 GB** to download and about **115 GB** once fully unzipped. Per
metallicity folder (`alpha_1/<Z>/Data/`):

| File | Size per metallicity | All 4 metallicities | Needed for GROWL? |
|---|---|---|---|
| `BSE_System_Parameters.csv` | 6.6 GB | ~26 GB | **Yes** (all simulated binaries, needed for Task 8) |
| `BSE_Double_Compact_Objects.csv` | 16–125 MB | ~0.3 GB | **Yes** |
| `BSE_Common_Envelopes.csv` | 5.5–6.1 GB | ~24 GB | Useful (for the "pessimistic" CE choice), check with a co-lead |
| `BSE_Supernovae.csv` | 3.7–5.4 GB | ~18 GB | Useful, check with a co-lead |
| `BSE_RLOF.csv` | 9.5–13.1 GB | ~47 GB | Probably not; **don't unzip it unless asked** |

You don't have to unzip everything. After downloading the zip, you can unzip only the files you
need, for example:

```bash
unzip alpha_1.zip 'alpha_1/*/Data/BSE_System_Parameters.csv' 'alpha_1/*/Data/BSE_Double_Compact_Objects.csv'
```

That needs about **45 GB** free in total (the zip plus the two files). Unzipping everything needs
about **135 GB**. We can probably convert it to HDF5 to save space (see caveat 4: ask a co-lead
before you convert anything).

> 💾 **Not enough space on your laptop? Don't struggle with it: ask Floor on Discord for an
> external hard drive.** That is a completely normal request for this dataset.

(Tip, not yet tested: Zenodo supports partial downloads, so tools such as
[`remotezip`](https://pypi.org/project/remotezip/) may be able to fetch single files from the zip
without downloading all 17.75 GB. If you try it, write down in the log whether it worked.)

### 2. Only one common-envelope efficiency (α_CE = 1) has actual data

The paper varies α_CE from 0.1 to 10, but Zenodo contains the full output **only for α_CE = 1**.
`more_alphas.zip` (3 MB) contains only lists of seeds (`Seeds_Specific_Sub_Populations`), which
would only be useful if someone re-ran COMPAS. **GROWL does not re-run simulations, so ignore the
other α values for this project.** The author writes in the Zenodo README that the full data for
the other α values are available on request; Floor decides whether to ask for them.

### 3. `Run_Details` is a template, not the record of the original run

The `Run_Details` file on Zenodo was edited to help people re-run subpopulations. For example, it
contains `common-envelope-alpha = Chosen_Value`, a placeholder `grid` path,
`detailed-output = TRUE`, and comments after `!`. So in Task 2:

- still make `run_details.csv`, but add a note at the top of `download_instructions.md` and in the
  log that it is a template;
- check the key settings against Section 2 of the paper (and the example command in the Zenodo
  `README.txt`), and record any differences.

### 4. The data are CSV files, not HDF5

The GROWL scripts (`growl-check-columns` in Task 5, `growl-standardize` in Task 6) expect HDF5
files. COMPAS CSV files also have extra header lines (data types and units above the column
names). **Before Task 5, ask a co-lead on Discord** how to handle this (convert to HDF5 first, or
whether growl-tools needs an update). Don't write your own converter without checking first.

### 5. Only 4 fixed metallicities

Each metallicity is a separate run of 10⁷ binaries at one fixed Z (0.01, 0.1, 1 and 2 Z☉), not a
continuous or log-flat sampling. This makes it a **fixed-metallicity dataset**: it is **not**
used for the cosmic merger rates, so Task 9 is not done for it. If Task 8 works, it is done at these
four metallicities only (Part I, formation efficiencies; Part II, the properties of the double
compact objects at fixed metallicity).

**Whether Task 8 works for this dataset is still open** (CSV files, 5–100 M☉ primaries, see
[issue #55](https://github.com/growl-lab/growl-catalog/issues/55)). Floor will decide. That is fine:
Tasks 1–7 are a complete and valuable contribution on their own. Task 8 already says to check with
Floor before you start; for this dataset that is **essential**.

### 6. Primary masses only up to 100 M☉

The initial conditions (from the paper and the Zenodo README) are: Kroupa IMF with primary masses
**5–100 M☉** (most COMPAS datasets go to 150 M☉), flat mass ratio q = 0.1–1, separations flat in
log between 0.1 and 1000 AU, and circular orbits. This changes the star-forming mass per simulated
binary (Task 8) and cuts off the high-mass end of the BBH mass distribution (Task 9). Check these
values against the paper in Task 7, and keep them in mind when you compare with other datasets.

### 7. The paper is about core mergers, not mainly about DCOs

The main science of the paper is neutron stars and black holes **merging with the core of a giant
star** during a common envelope. Double compact objects (BBH, BHNS, BNS) are a side product. So the
paper may not give the DCO numbers you would like to compare with in Tasks 8 and 9; write that
down when it happens, it is a useful result.

## How to cite this dataset

If you use this dataset, give credit to the people who made it:

- **The data:**
  <!-- the "Cite as" text from the Zenodo record (or the website's citation), with the DOI -->
- **The paper(s):**
  <!-- the full reference(s), with DOI and arXiv number -->
- **The simulation code:**
  <!-- the methods paper of the code -->

BibTeX:

```bibtex
<!-- Zenodo record: "Export" → BibTeX. Papers: NASA ADS → "Export citation" → BibTeX. -->
```

## Files in this folder

| File | What it is | From task |
|---|---|---|
| [`README.md`](README.md) | This page: the critical details of the dataset | 1 |
| [`log_history.md`](log_history.md) | The critical updates for this project, oldest first | all |
| `download_instructions.md` | Exactly how to download the data | 2 |
| `run_details.csv` | The simulation's parameter settings (`option,value`); here from a template, see caveat 3 | 2 |
| `submodels.md` | The submodels, the fiducial model, and their GROWL names | 3 |
| `paper_summary.md` | Summary of the paper, and the figures we can reproduce with the data | 4 |
| `data_headers.csv` | Every group and column in the data file (generated by `growl-check-columns`) | 5 |
| `column_mapping.md` | How the columns map onto the GROWL standard columns (generated, then completed) | 5 |
| `standardization_report.md` | What was converted to the GROWL standard format, and the checks (generated by `growl-standardize`) | 6 |
| `metadata_verification.md` | Check of the metadata table: initial conditions, and the entries marked for verification | 7 |
| `formation_efficiency.md` | The formation efficiencies, with the sampling setup and a comparison with the paper | 8 |
| `merger_rates.md` | The merger rate densities, with the star formation history and a comparison with the paper | 9 |

## Getting started

1. **Read the [task force README](../../README.md)** first: the three rules, and how to submit
   your work with a pull request.
2. **Read the caveats above** ([Before you start](#before-you-start-what-you-are-getting-into)),
   **prepare the email to the author** as described in step 0 (check in with Floor before you
   send it), and check your free disk space (`df -h .`) before you download anything.
3. **Your tasks** are in [`tasks/`](../../tasks/). Each task
   says which file to deliver; templates for those files are in
   [`template_dataset_folder/`](../../template_dataset_folder/).
4. **Record critical updates in [`log_history.md`](log_history.md)**: results, deliverables you
   uploaded, decisions, open questions. Informal discussion stays on Discord.
5. **Never upload data** (`.h5`, `.zip`, `.csv` data files, large tables). The data stays on your
   own machine (or the external hard drive); only notes and small text files go in this folder.
6. **Ask questions** on Discord (your dataset channel or the shared "individual projects" channel)
   and bring results to the hands-on sessions, even small or half-finished ones.
