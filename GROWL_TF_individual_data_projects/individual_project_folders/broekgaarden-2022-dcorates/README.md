# broekgaarden-2022-dcorates: Broekgaarden et al. (2022), DCO rates and properties (BBH / BHNS / BNS)

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `broekgaarden-2022-dcorates` |
| **Nickname** | BR22 |
| **Student(s) assigned** | Joseph, Jayjanth, Hsin-Yu Ho |
| **Discord channel** for this dataset |  |
| **Dataset authors** (who made and published the simulation) |  |
| **Data** (Zenodo record or other website; DOI; version downloaded) | BBH: [Zenodo 5651073](https://zenodo.org/records/5651073); BHNS: [Zenodo 5178777](https://zenodo.org/records/5178777); BNS: [Zenodo 5189849](https://zenodo.org/records/5189849). There are also Zenodo files from Paper I, but the second data release is probably the same plus additional models (needs to be checked) |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | Broekgaarden et al. (2022), MNRAS 516, 5737 ([ADS](https://ui.adsabs.harvard.edu/abs/2022MNRAS.516.5737B/abstract), [arXiv:2112.05763](https://arxiv.org/abs/2112.05763)). There is also a second paper (Paper I) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) |  |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | legacy COMPAS (pre-v02) |
| **Publicly available code** (authors' GitHub, post-processing scripts) | <https://github.com/FloorBroekgaarden/Double-Compact-Object-Mergers> |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | No (no Run_Details came with the downloaded data; legacy COMPAS) |
| **Submodels** (how many; which is the fiducial model; details in [`submodels.md`](submodels.md)) |  |
| **Notes** (what is verified, what still needs checking) | 20 models (A–T) in each record; settings table PDF in the GitHub repo (`otherFiles/`). |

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
