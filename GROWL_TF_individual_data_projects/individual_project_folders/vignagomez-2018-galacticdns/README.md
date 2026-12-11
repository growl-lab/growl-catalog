# vignagomez-2018-galacticdns: Vigna-Gómez et al. (2018), "On the formation history of Galactic double neutron stars"

Please read [Before you start](#before-you-start) first: this is legacy COMPAS data with only the
double compact objects, at one metallicity.

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `vignagomez-2018-galacticdns` |
| **Nickname** | TBD |
| **Student(s) assigned** | |
| **Checklist issue** | |
| **Discord channel** for this dataset | |
| **Dataset authors** (who made and published the simulation) | Alejandro Vigna-Gómez (Zenodo record) |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 3358304](https://zenodo.org/records/3358304), [doi:10.5281/zenodo.3358304](https://doi.org/10.5281/zenodo.3358304) (2019, CC-BY 4.0). 19 text files `allDoubleCompactObjects_00.dat` to `_18.dat` (2–26 MB each) and a `README` |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | Vigna-Gómez et al. (2018), MNRAS 481, 4009, [doi:10.1093/mnras/sty2463](https://doi.org/10.1093/mnras/sty2463), [arXiv:1805.07974](https://arxiv.org/abs/1805.07974) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) | |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | Legacy COMPAS (no version number) |
| **Publicly available code** (authors' GitHub, post-processing scripts) | |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | None (legacy output); the settings are in the paper (Section 2 and Table 2) |
| **Submodels** (how many; which is the fiducial model, if any; details in [`submodels.md`](submodels.md)) | 19 files (variations 00–18; Fiducial = 01, COMPAS α = 00). Variation 19 of the paper is variation 01 with `optimisticCEFlag` (Zenodo `README`) |
| **Notes** (what is verified, what still needs checking) | Fixed-metallicity dataset (Z = 0.0142 only). Only DCOs, no file of all simulated binaries: N and the star-forming mass come from the paper |

## Before you start

Floor looked through this record before it was assigned (2026-12-09). Please read this section,
and ask on Discord if anything is unclear.

### 1. Only the double compact objects are in the data

Each file contains one line per double compact object (BNS, BHNS and BBH; the paper focuses on
BNS). There is **no file of all simulated binaries**, so the number of simulated binaries and the
star-forming mass for the formation efficiency (Task 8) have to come from the paper. The paper
gives them (Section 3 and its footnote 2): 10⁶ binaries per simulation, with a total mass of
20,250,000 M☉ of evolved binaries, which represents 78,587,000 M☉ of total star-forming mass
under the assumed initial mass distribution. Please check these numbers yourself in Task 7.

### 2. Legacy text files

The files are tab-separated text with **3 header lines** (units, data types, column names), and
73 columns described in the Zenodo `README`. Values we checked in `allDoubleCompactObjects_00.dat`
(2026-12-09): 4,365 DCOs, all at Z = 0.0142. The GROWL scripts expect HDF5 files, so **ask a
co-lead on Discord before Task 5** how to handle this.

### 3. One metallicity

All variations are at solar metallicity, Z = 0.0142. This is a **fixed-metallicity dataset**: we
do Tasks 1 to 8 (formation efficiencies and DCO properties at Z = 0.0142), and it is not used for
the cosmic merger rates (Task 9). Check with Floor before you start Task 8.

### 4. Initial conditions

From the paper (Section 2): Kroupa IMF for the primary with 5 ≤ m1/M☉ ≤ 100, a flat mass ratio
distribution with 0.1 < q ≤ 1, and a flat-in-log separation distribution. Check all initial
conditions against the paper in Task 7.

## How to cite this dataset

If you use this dataset, give credit to the people who made it:

- **The data:** Vigna-Gómez, A. (2019). Dataset from: On the formation history of Galactic double
  neutron stars. Zenodo. [doi:10.5281/zenodo.3358304](https://doi.org/10.5281/zenodo.3358304)
- **The paper(s):** Vigna-Gómez, A., Neijssel, C. J., Stevenson, S., et al. (2018), MNRAS 481,
  4009, [doi:10.1093/mnras/sty2463](https://doi.org/10.1093/mnras/sty2463),
  [arXiv:1805.07974](https://arxiv.org/abs/1805.07974)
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
