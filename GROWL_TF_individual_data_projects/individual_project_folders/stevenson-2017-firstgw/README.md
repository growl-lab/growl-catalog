# stevenson-2017-firstgw: Stevenson et al. (2017), "Formation of the first three gravitational-wave observations through isolated binary evolution"

Please read [Before you start](#before-you-start) first: this is the oldest COMPAS dataset in the
catalog, with only the merging double compact objects.

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `stevenson-2017-firstgw` |
| **Nickname** | TBD |
| **Student(s) assigned** | |
| **Checklist issue** | |
| **Discord channel** for this dataset | |
| **Dataset authors** (who made and published the simulation) | Simon Stevenson, Alejandro Vigna-Gómez (Zenodo record) |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 3358319](https://zenodo.org/records/3358319), [doi:10.5281/zenodo.3358319](https://doi.org/10.5281/zenodo.3358319) (2019, CC-BY 4.0). 14 small text files (up to 32 MB) and a `README` |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | Stevenson et al. (2017), Nature Communications 8, 14906, [doi:10.1038/ncomms14906](https://doi.org/10.1038/ncomms14906), [arXiv:1704.01352](https://arxiv.org/abs/1704.01352) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) | |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | Legacy COMPAS (the Zenodo `README` says "COMPAS (v0.1)") |
| **Publicly available code** (authors' GitHub, post-processing scripts) | |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | None (legacy output); the settings are in the Methods section of the paper |
| **Submodels** (how many; which is the fiducial model, if any; details in [`submodels.md`](submodels.md)) | Fiducial at Z = 0.001, 0.002 and 0.005; two variations (`alphalambda0_01`, `fLBV_10`) at Z = 0.001 and 0.002 |
| **Notes** (what is verified, what still needs checking) | Fixed-metallicity dataset. Only merging DCOs, no file of all simulated binaries, and the number of simulated binaries is not in the paper |

## Before you start

Floor looked through this record before it was assigned (2026-12-09). It is a small dataset and
easy to download, but it is very old and sparse. Please read this section, and ask on Discord if
anything is unclear.

### 1. What the files are

| Files | What they contain |
|---|---|
| `Z0_001_allMergers.dat`, `Z0_002_allMergers.dat`, `Z0_005_allMergers.dat` | Fiducial model: one line per merging DCO (BBH, BHNS and BNS), 55 columns |
| `Z0_00X_alphalambda0_01_allMergers.dat`, `Z0_00X_fLBV_10_allMergers.dat` | The two model variations, at Z = 0.001 and 0.002 |
| `Z0_00X_<event>_<seed>.dat` (6 files) | The time evolution of single example binaries, one for each GW event (GW150914, GW151226, LVT151012); **not needed for GROWL** |

The `allMergers` files have 2 header lines (units, then column names). Values we checked in
`Z0_005_allMergers.dat` (2026-12-09): 40,669 DCOs, all at Z = 0.005, with NSs and BHs.
`tc` (coalescence time) goes up to about 14.6 Gyr, so the files seem to contain only the DCOs that
merge within about a Hubble time; please check this. The GROWL scripts expect HDF5 files, so
**ask a co-lead on Discord before Task 5** how to handle the text files.

### 2. The number of simulated binaries is not known yet

There is no file of all simulated binaries (the Zenodo `README` describes `_initials.txt` files,
but they are not on Zenodo), and we could not find the number of simulated binaries in the paper.
The paper does give the yield: about 2 × 10⁴ BBHs that merge in a Hubble time per 10⁹ M☉ of star
formation at Z = 0.002, and about 3 × 10⁴ at Z = 0.001 (Kroupa IMF, flat mass ratio, all stars in
binaries). In Task 8 this can be used to check (or set) the normalization. Please look for the
number of simulated binaries in the paper and its Methods again, and ask on Discord; Floor may ask
the authors.

### 3. Three metallicities, one of them not in the paper

The paper discusses Z = 0.001 and 0.002 (5% and 10% solar, with Z☉ = 0.02). The record also
contains a fiducial run at Z = 0.005, which the paper does not mention. This is a
**fixed-metallicity dataset**: we do Tasks 1 to 8 (at the simulated metallicities), and it is not
used for the cosmic merger rates (Task 9). Check with Floor before you start Task 8.

### 4. Initial conditions

From the paper (Methods): Kroupa IMF for the primary up to m1 ≤ 100 M☉ (the lower limit still
needs to be found), a flat mass ratio between 0 and 1, and a flat-in-log separation between 0.1
and 1000 AU. Check all initial conditions in Task 7.

## How to cite this dataset

If you use this dataset, give credit to the people who made it:

- **The data:** Stevenson, S., & Vigna-Gómez, A. (2019). Simulations from: Formation of the first
  three gravitational-wave observations through isolated binary evolution. Zenodo.
  [doi:10.5281/zenodo.3358319](https://doi.org/10.5281/zenodo.3358319)
- **The paper(s):** Stevenson, S., Vigna-Gómez, A., Mandel, I., Barrett, J. W., Neijssel, C. J.,
  Perkins, D., & de Mink, S. E. (2017), Nature Communications 8, 14906,
  [doi:10.1038/ncomms14906](https://doi.org/10.1038/ncomms14906),
  [arXiv:1704.01352](https://arxiv.org/abs/1704.01352)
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
