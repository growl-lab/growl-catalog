# willcox-2023-amloss: Willcox et al. (2023), Angular momentum loss in binary mass transfer

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `willcox-2023-amloss` |
| **Nickname** | WC23 |
| **Student(s) assigned** | Harry |
| **Discord channel** for this dataset |  |
| **Dataset authors** (who made and published the simulation) |  |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 8386385](https://zenodo.org/records/8386385) (19 `.h5` files, 14.9 GB total) |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | Willcox et al. (2023), ApJ 958, 138, [doi:10.3847/1538-4357/acffb1](https://doi.org/10.3847/1538-4357/acffb1), [arXiv:2308.06666](https://arxiv.org/abs/2308.06666) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) |  |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | COMPAS v02.38.07 (verified from Run_Details) |
| **Publicly available code** (authors' GitHub, post-processing scripts) | <https://github.com/reinhold-willcox/arXiv.2308.06666_scripts/tree/09b8ece5306d108b5890b74b7890b6e6455fe485> |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | Yes (verified in `zetaDefault_betaComp_fgamma0.00`: 25 rows, one per batch) |
| **Submodels** (how many; which is the fiducial model; details in [`submodels.md`](submodels.md)) |  |
| **Notes** (what is verified, what still needs checking) | Single metallicity Z = 0.0142 (fails the >2 metallicities rule). Files also contain a `BSE_Double_Compact_Objects` group not mentioned on Zenodo; the paper's analysis stops at the first supernova. |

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
