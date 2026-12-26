# vanson-2020-pisngap: van Son et al. (2020), "Polluting the pair-instability mass gap for binary black holes through super-Eddington accretion in isolated binaries"

Please read [Before you start](#before-you-start) first.

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `vanson-2020-pisngap` |
| **Nickname** | pisngap |
| **Student(s) assigned** | Gurchit Singh |
| **Checklist issue** | [#59](https://github.com/growl-lab/growl-catalog/issues/59) |
| **Discord channel** for this dataset | `#ind-vanson-2020-pisngap-gurchit` |
| **Dataset authors** (who made and published the simulation) | Lieke A. C. van Son, Selma E. de Mink, Floor S. Broekgaarden, Mathieu Renzo, Stephen Justham, Eva Laplace, Javier Morán-Fraile, David D. Hendriks, Rob Farmer (Zenodo record) |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 3871801](https://zenodo.org/records/3871801), [doi:10.5281/zenodo.3871801](https://doi.org/10.5281/zenodo.3871801) (2020, CC-BY 4.0): `COMPASdata_VanSonETALL2020.tar` (0.80 GB; about 2.3 GB unpacked) and `README_COMPASdata_vanSonEtall2020.txt` |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | van Son et al. (2020), ApJ 897, 100, [arXiv:2004.05187](https://arxiv.org/abs/2004.05187) ; DOI is 10.3847/1538-4357/ab9809 and the DOI link is https://doi.org/10.48550/arXiv.2004.05187  |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) | arXiv: van Son et al. (2020), ApJ 897, 100, [arXiv:2004.05187], https://arxiv.org/abs/2004.05187 (PDF link: https://arxiv.org/pdf/2004.05187) ; DOI is 10.3847/1538-4357/ab9809 and the DOI link is https://doi.org/10.48550/arXiv.2004.05187  |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | Legacy COMPAS. The paper (§3, p. 4) names COMPAS. Neither the paper nor the released files specify a version number or commit, so an exact match cannot be verified. |
| **Publicly available code** (authors' GitHub, post-processing scripts) | The authors link to [COMPAS](https://github.com/TeamCOMPAS/COMPAS) and provide a `pythonSubmit.py` script for each model. The archive contains no post-processing scripts. | 
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | Each model folder contains a `pythonSubmit.py` script with the simulation settings. None of the four HDF5 files contains `Run_Details` or `Details`, and the archive has no separate run-details file. [Settings check](#parameter-settings-check-task-24) |
| **Submodels** (how many; which is the fiducial model, if any; details in [`submodels.md`](submodels.md)) | 4 models. Model 0 is fiducial. Model 1 allows super-Eddington accretion during stable mass transfer, model 2 allows black hole accretion during common envelope (CE) evolution, and model 3 combines both changes (paper §3.3, p. 5). |
| **Notes** (what is verified, what still needs checking) | Fixed-metallicity dataset (Z = 0.001 only). All four files opened on 2026-12-09, see caveat 1 |

Start with the [task force README](../../README.md): tasks, rules, how to submit, and [using LLMs](../../README.md#using-llms).

## Before you start

Floor looked through this record before it was assigned (2026-12-09). It is a smaller dataset and
complete enough for GROWL. Please read this section, and ask on Discord if anything is unclear.

### 1. What is in the files

The archive has one folder per model, each with a `pythonSubmit.py` and one HDF5 file (about
0.56 GB). What we checked (2026-12-09):

| Model (folder, file) | `systems` rows | `doubleCompactObjects` rows | BBH | BHNS + NSBH | BNS |
|---|---|---|---|---|---|
| `0Fiducial/COMPASOutput_0Fiducial.h5` | 1,000,002 | 596,939 | 576,332 | 20,577 | 30 |
| `1SuperEdd/COMPASOutput_1StableAccretion.h5` | 1,000,003 | 617,785 | 588,854 | 28,900 | 31 |
| `2CEaccretion/COMPASOutput_2CEaccretion.h5` | 1,000,006 | 599,964 | 584,643 | 15,289 | 32 |
| `3CombinedModel/COMPASOutput_3Combined.h5` | 1,000,000 | 608,698 | 588,100 | 20,563 | 35 |

These are counts of rows, not of real systems: the data are sampled with STROOPWAFEL (adaptive
importance sampling, targeting merging BBHs), so every binary has a `weight` in `systems`, and
the weights must be used for all rates and distributions. The groups use the old COMPAS names
(`systems`, `doubleCompactObjects`, `commonEnvelopes`), the columns are described in the Zenodo
`README`, and `commonEnvelopes` has only 2 columns (`randomSeed`, `immediateRLOFAfterCEE`).
Each folder also contains a macOS `.DS_Store` file, which you can ignore.

### 2. Only BBHs are well sampled, and primary masses start at 20 M☉

The paper is about BBHs. The initial conditions (paper, Section 3.1, and `pythonSubmit.py`) are:
Kroupa IMF with primary masses **20–150 M☉**, a flat mass ratio (with M2 ≥ 0.1 M☉), separations
flat in log between 0.01 and 1000 AU, and Z = 0.001. Because primaries below 20 M☉ were not
simulated, most BNSs and many BHNSs are missing. In Task 8, please compute the formation
efficiency for BBHs, and ask Floor whether to report BHNS and BNS at all. Check the star-forming
mass per simulated binary carefully: the lower mass limit of 20 M☉ changes it a lot compared with
the usual 5 M☉. Check (step 1) whether the initial mass limits (and other initial limits) from the data
are in agreement with the paper (see also the `pythonSubmit.py` file).

### 3. One metallicity

All four models are at Z = 0.001. This is a **fixed-metallicity dataset**: we do Tasks 1 to 8
(at Z = 0.001), and it is not used for the cosmic merger rates (Task 9). Check with Floor before
you start Task 8.

## Parameter settings check (Task 2.4)

[View the executed checks for all four models and the archive](running.ipynb).

All four HDF5 files contain only the groups `systems`, `doubleCompactObjects` and
`commonEnvelopes`. There is no run record to export, so [run_details.csv](run_details.csv)
contains only the `option,value` header.

The authors' data README identifies `pythonSubmit.py` as the source for initial conditions.
The four scripts differ only in the two settings below (lines 110 and 87, respectively).
These changes agree with the model descriptions in §3.3 of the paper.

| Archive folder | `eddington_accretion_factor` | `common_envelope_mass_accretion_prescriptionBH` |
|---|---|---|
| `0Fiducial` | `1` | `ZERO` |
| `1SuperEdd` | `1E100` | `ZERO` |
| `2CEaccretion` | `1` | `CHEVALIER+1993` |
| `3CombinedModel` | `1E100` | `CHEVALIER+1993` |

Open question for Floor — should we include the four original scripts with the submission?

## How to cite this dataset

If you use this dataset, give credit to the people who made it:

- **The data:** van Son, L. A. C., de Mink, S. E., Broekgaarden, F. S., et al. (2020). Polluting
  the pair-instability mass gap for binary black holes through super-Eddington accretion in
  isolated binaries. Zenodo. [doi:10.5281/zenodo.3871801](https://doi.org/10.5281/zenodo.3871801)
- **The paper(s):** van Son, L. A. C., de Mink, S. E., Broekgaarden, F. S., Renzo, M., Justham,
  S., Laplace, E., Morán-Fraile, J., Hendriks, D. D., & Farmer, R. (2020), ApJ 897, 100,
  [arXiv:2004.05187](https://arxiv.org/abs/2004.05187)
- **The simulation code:** NA
  <!-- the methods paper of the code -->

The Zenodo `README` also asks to cite Stevenson et al. (2017), Vigna-Gómez et al. (2018),
Broekgaarden et al. (2019) and Farmer et al. (2019).

BibTeX:

```bibtex
<!-- Zenodo record: "Export" → BibTeX. Papers: NASA ADS → "Export citation" → BibTeX. -->
```
