# compas-2022-methods1: Team COMPAS methods paper I (Figure 16 data)

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `compas-2022-methods1` |
| **Nickname** | TBD |
| **Student(s) assigned** | Nicholas Rodriguez |
| **Discord channel** for this dataset |  |
| **Dataset authors** (who made and published the simulation) |  |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 5655483](https://zenodo.org/records/5655483) (`COMPAS_Output_wWeights.tar.gz`, 10.2 GB) |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | Team COMPAS (2022), ApJS 258, 34, [doi:10.3847/1538-4365/ac416c](https://doi.org/10.3847/1538-4365/ac416c), [arXiv:2109.10352](https://arxiv.org/abs/2109.10352) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) |  |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | COMPAS v02.21.00 (git tag v02.21.00, commit c61a6db). NOT the same as [Zenodo 5847518](https://zenodo.org/records/5847518), which is v02.27.00 |
| **Publicly available code** (authors' GitHub, post-processing scripts) | <https://github.com/TeamCOMPAS/COMPAS/tree/dev/misc/examples/methods_paper_plots/fig_16_Chirpmass_distribution> |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | Yes: exported by Nicholas to [`run_details.csv`](run_details.csv) |
| **Submodels** (how many; which is the fiducial model; details in [`submodels.md`](submodels.md)) |  |
| **Notes** (what is verified, what still needs checking) | No submodels. 1e7 binaries, STROOPWAFEL weights, log-uniform Z in [1e-4, 0.03]. Paired with Ethan ([`compas-2022-repz`](../compas-2022-repz/)) to compare v02.21.00 with v02.27.05. |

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
