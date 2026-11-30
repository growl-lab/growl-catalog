# vanson-2025-notjustwinds: van Son et al. (2025), "Not just winds"

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `vanson-2025-notjustwinds` |
| **Nickname** | TBD |
| **Student(s) assigned** | Prathmesh Shaswat |
| **Discord channel** for this dataset |  |
| **Dataset authors** (who made and published the simulation) |  |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 14508864](https://zenodo.org/records/14508864) (`simulations.tar.gz`, 7.5 GB); the paper cites an older version, 13999532 |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | van Son et al. (2025), ApJ 979, 209, [doi:10.3847/1538-4357/ada14a](https://doi.org/10.3847/1538-4357/ada14a), [arXiv:2411.02484](https://arxiv.org/abs/2411.02484) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) |  |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | COMPAS v03.01.02 |
| **Publicly available code** (authors' GitHub, post-processing scripts) | <https://github.com/LiekeVanSon/ZdependentFormEff> |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | Probably yes (v03.01.02); check |
| **Submodels** (how many; which is the fiducial model; details in [`submodels.md`](submodels.md)) |  |
| **Notes** (what is verified, what still needs checking) | 12 metallicities (5 × 10⁶ binaries with the same seeds at every metallicity), fiducial + 9 variations; unclear whether the archive holds all models. |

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
