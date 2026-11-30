# vanson-2022-nopeaks: van Son et al. (2022), "No peaks without valleys"

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `vanson-2022-nopeaks` |
| **Nickname** | TBD |
| **Student(s) assigned** | Maryam Ahsan (both parts) |
| **Discord channel** for this dataset |  |
| **Dataset authors** (who made and published the simulation) |  |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 7080725](https://zenodo.org/records/7080725) (part 1, 13 submodels) and [Zenodo 7080164](https://zenodo.org/records/7080164) (part 2, 12 submodels incl. fiducial). ⚠️ Both records cite arXiv:2209.03385, which is a different paper (a typo) |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | van Son et al. (2022), ApJ 940, 184, [doi:10.3847/1538-4357/ac9b0a](https://iopscience.iop.org/article/10.3847/1538-4357/ac9b0a), [arXiv:2209.13609](https://arxiv.org/abs/2209.13609) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) |  |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | COMPAS v02.26.03 (Zenodo version field; the text says 'v02.26') |
| **Publicly available code** (authors' GitHub, post-processing scripts) | <https://github.com/LiekeVanSon/LowMBH_and_StableChannel> |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | No (verified by reading part 1 and part 2 (fiducial) files). Only 3 groups: `BSE_Double_Compact_Objects`, `BSE_RLOF` and a Rates group (no Run_Details, no `BSE_System_Parameters`) |
| **Submodels** (how many; which is the fiducial model; details in [`submodels.md`](submodels.md)) |  |
| **Notes** (what is verified, what still needs checking) | 25 submodels of 1e7 binaries each, STROOPWAFEL weights. Files are stripped down. |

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
| [`download_instructions.md`](download_instructions.md) | Exactly how to download the data | 2 |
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
