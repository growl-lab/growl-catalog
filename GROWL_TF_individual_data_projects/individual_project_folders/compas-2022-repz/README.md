# compas-2022-repz: Team COMPAS: COMPAS v02.27.05 output at representative metallicities

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `compas-2022-repz` |
| **Nickname** | TBD |
| **Student(s) assigned** | Ethan |
| **Discord channel** for this dataset |  |
| **Dataset authors** (who made and published the simulation) |  |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 6346444](https://zenodo.org/records/6346444) (use `Z_all.zip`, log-uniform Z) |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | No results paper. Cite the methods paper (ApJS 258, 34): [doi:10.3847/1538-4365/ac416c](https://doi.org/10.3847/1538-4365/ac416c); JOSS: [doi:10.21105/joss.03838](https://doi.org/10.21105/joss.03838); settings in `COMPAS_settings_table.pdf` on Zenodo |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) |  |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | COMPAS v02.27.05 (no git tag; commit 6161c3e). The JOSS archive [Zenodo 5847518](https://zenodo.org/records/5847518) is v02.27.00; the methods paper describes v02.21.00 |
| **Publicly available code** (authors' GitHub, post-processing scripts) | No author pipeline (COMPAS repo only: <https://github.com/TeamCOMPAS/COMPAS>); there might be some post-processing pipeline in the code, but no traditional paper post-processing pipeline |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | Yes per Zenodo (group listed, plus a Run_Details text file of one Z = 0.02 batch). The text file's initial-condition options are overridden by a grid file |
| **Submodels** (how many; which is the fiducial model; details in [`submodels.md`](submodels.md)) |  |
| **Notes** (what is verified, what still needs checking) | No submodels (the nine fixed-metallicity zips are separate runs). 5e6 binaries, plain Monte Carlo. Paired with Nicholas ([`compas-2022-methods1`](../compas-2022-methods1/)) to compare v02.21.00 with v02.27.05. |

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
