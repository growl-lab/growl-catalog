# vanson-2022-weightymatter: van Son et al. (2022), "The redshift evolution of the BBH merger rate: a weighty matter"

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `vanson-2022-weightymatter` |
| **Nickname** | TBD |
| **Student(s) assigned** | Tanmoy Bhowmik |
| **Discord channel** for this dataset |  |
| **Dataset authors** (who made and published the simulation) |  |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 5544170](https://zenodo.org/records/5544170): `COMPAS_Output_wRates.tar.gz` (8.1 GB); the archive contains a file named `COMPAS_Output_wWeights.h5` |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | van Son et al. (2022), ApJ 931, 17, [doi:10.3847/1538-4357/ac64a3](https://doi.org/10.3847/1538-4357/ac64a3), [arXiv:2110.01634](https://arxiv.org/abs/2110.01634) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) |  |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | COMPAS v02.19.04 (from the file's `Details` group and the paper) |
| **Publicly available code** (authors' GitHub, post-processing scripts) | <https://github.com/LiekeVanSon/RedshiftEvolution_BBHMergers_WeightyMatter> |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | Zenodo lists groups `DoubleCompactObjects`, `Details`, `SystemParameters`. `Details` may be the run settings; check. Probably yes (Mike's Task 0: 346 run-setting columns) |
| **Submodels** (how many; which is the fiducial model; details in [`submodels.md`](submodels.md)) |  |
| **Notes** (what is verified, what still needs checking) | NOT the tutorial file (that is Zenodo 7612755, [`vanson-2023-sfrd`](../vanson-2023-sfrd/)): a different simulation, see below. One fiducial model (~8 GB), STROOPWAFEL, three `Rates_…` groups (Mike's Task 0). |

## How to cite this dataset

If you use this dataset, give credit to the people who made it:

- **The data:**
- **The paper(s):**
- **The simulation code:**

BibTeX:

```bibtex
```

## Files in this folder

| File | What it is | From task |
|---|---|---|
| [`README.md`](README.md) | This page: the critical details of the dataset | 1 |
| [`log_history.md`](log_history.md) | The critical updates for this project, oldest first | all |
| `download_instructions.md` | Exactly how to download the data | 2 |
| `run_details.csv` | The simulation's parameter settings (`option,value`) | 2 |
| `submodels.md` | The submodels, the fiducial model, and their GROWL names | 3 |

## Getting started

1. **Read the [task force README](../../README.md)** first: the three rules, and how to submit
   your work with a pull request.
2. **Your tasks** are in [`tasks/`](../../tasks/). Each task
   says which file to deliver; templates for those files are in
   [`template_dataset_folder/`](../../template_dataset_folder/).
3. **Record critical updates in [`log_history.md`](log_history.md)**: results, deliverables you
   uploaded, decisions, open questions. Informal discussion stays on Discord.
4. **Never upload data** (`.h5`, `.zip`, `.tar.gz`, large tables). The data stays on your own
   machine; only notes and small text files go in this folder.
5. **Ask questions** on Discord (your dataset channel or the shared "individual projects" channel)
   and bring results to the hands-on sessions, even small or half-finished ones.

---

## What we already know: Mike Steele's Task 0 (November 2026)

Mike Steele compared this dataset (A) with the tutorial file (B, Zenodo 7612755), which Zenodo
describes as a "stripped-down version of van Son et al. 2022". **They are two separate
simulations**, so B now has its own folder, [`vanson-2023-sfrd`](../vanson-2023-sfrd/).
Full details are in [Mike's Task 0 notebook](https://github.com/steele-stats/growl-task0/blob/main/step1_vanSon22weightyMatter_Mike_Steele.ipynb).

What Task 0 found about **this** dataset:

- **COMPAS v02.19.04**, read from the `Details` group (346 run-setting columns). That group is the
  best source for Task E: it records how the simulation was actually run.
- **10,000,000 binaries**; primary ZAMS mass starts at **10 M☉** (B starts at 5 M☉).
- **4,342,215 double compact objects** (B: 2,523,122).
- Groups: `Details`, `SystemParameters`, `DoubleCompactObjects` and **three** `Rates_…` groups (B has
  `BSE_RLOF` instead of `Details`, and only one `Rates_…` group).
- The DCO table has 19 columns, including `SemiMajorAxis@DCO`, `Eccentricity@DCO` and
  `Recycled_NS(1/2)`, which B lacks.
- The archive md5 matches the Zenodo page.
- ⚠️ **`SEED` is just a row counter** (0 … 9,999,999), so SEEDs cannot be used to match binaries
  between files.
- Not checked yet: whether the pre-computed rates agree with the paper.

Many of the tier-2 physics settings Mike collected for B come from **this** paper (Sec. 2.1–2.2),
so his list in [`vanson-2023-sfrd/README.md`](../vanson-2023-sfrd/README.md#task-e-metadata-found-so-far)
is a useful starting point. ⚠️ Check every value against the paper **and** the `Details` group:
the two simulations differ, so values cannot simply be copied.
