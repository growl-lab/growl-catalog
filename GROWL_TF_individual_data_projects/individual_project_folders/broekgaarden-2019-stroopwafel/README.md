# broekgaarden-2019-stroopwafel: Broekgaarden et al. (2019), "STROOPWAFEL: simulating rare outcomes from astrophysical populations, with application to gravitational-wave sources"

Please read [Before you start](#before-you-start) first: this dataset is a set of sampling
experiments at one metallicity, in legacy text files.

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `broekgaarden-2019-stroopwafel` |
| **Nickname** | TBD |
| **Student(s) assigned** | |
| **Checklist issue** | |
| **Discord channel** for this dataset | |
| **Dataset authors** (who made and published the simulation) | Floor S. Broekgaarden (Zenodo record) |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 3627403](https://zenodo.org/records/3627403), [doi:10.5281/zenodo.3627403](https://doi.org/10.5281/zenodo.3627403) (version 5, 2019, CC-BY 4.0): `STROOPWAFEL_data_BroekgaardenEtAll.tar.gz` (0.63 GB; about 2.0 GB unpacked) and `README_STROOPWAFEL.txt` |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | Broekgaarden et al. (2019), MNRAS 490, 5228, [arXiv:1905.00910](https://arxiv.org/abs/1905.00910) (add the DOI in Task 1) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) | |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | Legacy COMPAS (version not stated) |
| **Publicly available code** (authors' GitHub, post-processing scripts) | A demo notebook `STROOPWAFEL-DEMO_PublicData.ipynb` (reads the data and remakes figures of the paper) is mentioned on Zenodo; find the GitHub link in Task 1 |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | None (legacy output); the settings are in the paper (Appendix C) |
| **Submodels** (how many; which is the fiducial model, if any; details in [`submodels.md`](submodels.md)) | 7 simulations of the same physics model: `Traditional` (plain Monte Carlo) and 6 STROOPWAFEL runs (`ALL`, `BHBH`, `BHNS`, `NSNS`, `BHBH_50Msun`, `NSNS_50Myr`); see caveat 2 |
| **Notes** (what is verified, what still needs checking) | Fixed-metallicity dataset (Z = 0.001 only). Archive listed and `Traditional` opened on 2026-12-09 |

## Before you start

Floor looked through this record before it was assigned (2026-12-09). It is a small dataset, with
the initial parameters of every binary and the weights. Please read this section, and ask on
Discord if anything is unclear.

### 1. What is in the archive

| Folder | Files | Binaries |
|---|---|---|
| `Traditional/` | `allSystems.dat`, `allDoubleCompactObjects.dat` (no weights: plain Monte Carlo) | 10⁶ (checked), 27,074 DCOs |
| `<target>/exploration/` and `<target>/refinement/`, for each of the 6 STROOPWAFEL runs | `allSystems.dat`, `allDoubleCompactObjects.dat`, `allSystemsWeights.txt`, `allDoubleCompactObjectsWeights.txt` | about 10⁶ per run in total (for `BHBH`: 270,026 + 729,982) |

The `.dat` files are tab-separated text with 3 header lines (units, data types, column names);
the columns are described in `README_systems.txt` and `README_DCOs.txt` inside the archive. The
weights are in separate text files, in the same order as the rows of the `.dat` files. The GROWL
scripts expect HDF5 files, so **ask a co-lead on Discord before Task 5** how to handle this.

### 2. The 7 simulations are one physics model, sampled 7 ways

All 7 simulations use the same physics and the same initial distributions; they differ only in the
sampling (see Table 2 of the paper). Each STROOPWAFEL run concentrates its samples on one target
population (for example BBHs, or BNSs that merge within 50 Myr). With the weights, every run
gives an unbiased estimate of the same population, but outside its target a run has few samples.
In Task 3, please describe the 7 runs in `submodels.md`, and ask Floor which runs we treat as GROWL
submodels (for example `Traditional` and `ALL`, or one combined estimate per DCO type).

### 3. One metallicity

All simulations are at Z = 0.001 (checked in `Traditional/allSystems.dat`). This is a
**fixed-metallicity dataset**: we do Tasks 1 to 8 (at Z = 0.001), and it is not used for the
cosmic merger rates (Task 9). Check with Floor before you start Task 8.

### 4. Initial conditions

From the paper (Appendix C) and the data: Kroupa IMF with primary masses 5–150 M☉, a flat mass
ratio, and separations flat in log (in `Traditional`, 0.013–1000 AU, so the lower limit is
probably 0.01 AU). Check all initial conditions in Task 7.

## How to cite this dataset

If you use this dataset, give credit to the people who made it:

- **The data:** Broekgaarden, F. S. (2019). Data STROOPWAFEL: Simulating rare outcomes from
  astrophysical populations, with application to gravitational-wave sources. Zenodo.
  [doi:10.5281/zenodo.3627403](https://doi.org/10.5281/zenodo.3627403)
- **The paper(s):** Broekgaarden, F. S., Justham, S., de Mink, S. E., Gair, J., Mandel, I.,
  Stevenson, S., Barrett, J. W., Vigna-Gómez, A., & Neijssel, C. J. (2019), MNRAS 490, 5228,
  [arXiv:1905.00910](https://arxiv.org/abs/1905.00910)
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
