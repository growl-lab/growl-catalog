# grichener-2026-dnsbimodality: Grichener et al. (2026), "On bimodality in the eccentricity distribution of Galactic double neutron stars"

Please read [Before you start](#before-you-start) first: the data contain only the double compact
objects and the supernovae, as CSV files, at one metallicity.

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `grichener-2026-dnsbimodality` |
| **Nickname** | TBD |
| **Student(s) assigned** | Lucas Chen |
| **Checklist issue** | [#60](https://github.com/growl-lab/growl-catalog/issues/60) |
| **Discord channel** for this dataset | `#ind-grichener-2026-dnsbimodality` |
| **Dataset authors** (who made and published the simulation) | Aldana Grichener, Paul Disberg, Ryosuke Hirai, Ilya Mandel (Zenodo record) |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 21651784](https://zenodo.org/records/21651784), [doi:10.5281/zenodo.21651784](https://doi.org/10.5281/zenodo.21651784) (2026, CC-BY 4.0): `EccentricityBimodality.zip` (1.6 GB; about 5.9 GB unzipped) and `DNS_properties_updated.txt` (the observed DNSs of Table 1 in the paper) |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | Grichener, Disberg, Hirai & Mandel (2026), [arXiv:2608.00174](https://arxiv.org/abs/2608.00174) (add the published reference in Task 1, if there is one) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) | |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | COMPAS v03.27.01 (Zenodo description and the paper) |
| **Publicly available code** (authors' GitHub, post-processing scripts) | Check: we will have to find this / check how useful this is |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | No `Run_Details` file; we might be able to ask the author to send over the Run Details, check in with Floor when you reach this point. The Zenodo description gives the full COMPAS command for every model (see caveat 3) |
| **Submodels** (how many; which is the fiducial model, if any; details in [`submodels.md`](submodels.md)) | 10: `MM_USSN_kick_0` (the main model, "M&M,0"), `MM_normal`, `Fryer`, `Fryer_USSN_kick_0`, and `MM_USSN_kick_5`, `_10`, `_20`, `_30`, `_40`, `_50` |
| **Notes** (what is verified, what still needs checking) | Fixed-metallicity dataset (Z = 0.0142 only). Zip contents checked remotely on 2026-12-09, see caveat 1 |

## Before you start

Floor looked through this record before it was assigned (2026-12-09). Please read this section,
and ask on Discord if anything is unclear. This dataset is separate from
[`grichener-2023-coremergers`](../grichener-2023-coremergers/) (same first author, different
paper and runs).

### 1. Only DCOs and supernovae, no file of all simulated binaries

Each model folder in the zip contains only two CSV files (see the table below). One of the first
steps should actually be for us to reach out to Aldana to see if she can send over the full
datafiles. Please check in with Floor about this (after downloading the dataset and doing a first
check of what is in there).

| File | Size per model (unzipped) | Contents |
|---|---|---|
| `BSE_Double_Compact_Objects.csv` | 0.6–11 MB | 13 columns: `SEED`, masses and stellar types, separation and eccentricity at DCO formation, `Coalescence_Time`, `Time`, `Merges_Hubble_Time`, `Recycled_NS(1)`, `Recycled_NS(2)`, `Record_Type` |
| `BSE_Supernovae.csv` | about 580 MB | One row per supernova (42 columns) |

In `MM_USSN_kick_0` we counted 51,096 DCOs: 45,619 BBH, 5,045 BHNS and 432 BNS. There is **no
`BSE_System_Parameters`**, so the initial masses, separations and metallicities of the binaries
are not in the data, and the DCO file has no initial parameters either. For the formation
efficiency (Task 8), the number of simulated binaries (10⁶ per model) and the initial
distributions come from the COMPAS command on Zenodo (caveat 3).

### 2. CSV, not HDF5

COMPAS CSV files have 3 header lines (data types, units, column names) and padded columns. The
GROWL scripts expect HDF5 files, so **ask a co-lead on Discord before Task 5** how to handle this
(the same question as for `grichener-2023-coremergers`).

### 3. The settings are in the Zenodo description

All models were run with COMPAS v03.27.01 and

```
./COMPAS --number-of-systems 1000000 --initial-mass-max 100 --mass-ratio-min 0.1 --semi-major-axis-min 0.1 --logfile-type CSV --random-seed 1744598622
```

with all other options at their v03.27.01 defaults, plus model-specific options (copy them from
the Zenodo description into `submodels.md` in Task 3). All models use the same random seed, so
the same initial binaries. In Task 7, look up the v03.27.01 defaults that matter for GROWL (the
IMF, the minimum primary mass, the separation and eccentricity distributions, the metallicity) in
the COMPAS documentation for that version.

### 4. One metallicity

The paper uses solar metallicity, Z☉ = 0.0142, for all models. This is a **fixed-metallicity
dataset**: we do Tasks 1 to 8 (at Z = 0.0142), and it is not used for the cosmic merger rates
(Task 9). Check with Floor before you start Task 8.

## How to cite this dataset

If you use this dataset, give credit to the people who made it:

- **The data:** Grichener, A., Disberg, P., Hirai, R., & Mandel, I. (2026). COMPAS Population
  Synthesis Data for "On Bimodality in the Eccentricity Distribution of Galactic Double Neutron
  Stars". Zenodo. [doi:10.5281/zenodo.21651784](https://doi.org/10.5281/zenodo.21651784)
- **The paper(s):** Grichener, A., Disberg, P., Hirai, R., & Mandel, I. (2026),
  [arXiv:2608.00174](https://arxiv.org/abs/2608.00174)
- **The simulation code:**
  <!-- the methods paper of the code -->

BibTeX:

```bibtex
<!-- Zenodo record: "Export" → BibTeX. Papers: NASA ADS → "Export citation" → BibTeX. -->
```

## How to work on this dataset

Read the [task force README](../../README.md) first. Your tasks are in [`tasks/`](../../tasks/),
and the templates for every file you deliver are in
[`template_dataset_folder/`](../../template_dataset_folder/). Record critical updates in
[`log_history.md`](log_history.md), and never upload data files.
