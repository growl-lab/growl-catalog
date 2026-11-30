# gwlandscape-default: GWLandscape Default Model v02.39.01

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `gwlandscape-default` |
| **Nickname** | TBD |
| **Student(s) assigned** | Tanush |
| **Discord channel** for this dataset |  |
| **Dataset authors** (who made and published the simulation) |  |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [GWLandscape publication 27](https://gwlandscape.org.au/publication/Q29tcGFzUHVibGljYXRpb25Ob2RlOjI3/) (take the log-uniform file) |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | No paper (as far as we know) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) |  |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | COMPAS v02.39.01 (no git tag; commit aa3f463) |
| **Publicly available code** (authors' GitHub, post-processing scripts) | No (no author pipeline; COMPAS defaults at commit aa3f463) |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | Yes: exported by Tanush to [`run_details.csv`](run_details.csv) |
| **Submodels** (how many; which is the fiducial model; details in [`submodels.md`](submodels.md)) |  |
| **Notes** (what is verified, what still needs checking) | 1 submodel. Settings must come from Run_Details + the v02.39.01 defaults. |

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
| [`run_details.csv`](run_details.csv) | The simulation's parameter settings (`option,value`) | 2 |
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
