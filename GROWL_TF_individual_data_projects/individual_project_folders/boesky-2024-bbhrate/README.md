# boesky-2024-bbhrate: Boesky, Broekgaarden & Berger (2024), BBH merger rate deviates from the cosmic SFR

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `boesky-2024-bbhrate` |
| **Nickname** | TBD |
| **Student(s) assigned** | Sofia (MIT) |
| **Discord channel** for this dataset |  |
| **Dataset authors** (who made and published the simulation) |  |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [GWLandscape publication 63](https://gwlandscape.org.au/publication/Q29tcGFzUHVibGljYXRpb25Ob2RlOjYz/); paper 1 points to <https://gwlandscape.org.au/compas/> for the data. Zenodo record: TBD |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | Two companion papers (Boesky, Broekgaarden & Berger 2024): (1) 'Investigating the Cosmological Rate of Compact Object Mergers from Isolated Massive Binary Stars', ApJ 976, 24, [doi:10.3847/1538-4357/ad7fe3](https://doi.org/10.3847/1538-4357/ad7fe3) ([arXiv:2405.01630](https://arxiv.org/abs/2405.01630)); (2) 'The Binary Black Hole Merger Rate Deviates from the Cosmic Star Formation Rate: A Tug of War between Metallicity and Delay Times', ApJ 976, 23, [doi:10.3847/1538-4357/ad7fe4](https://doi.org/10.3847/1538-4357/ad7fe4) ([arXiv:2405.01623](https://arxiv.org/abs/2405.01623)). Also an APS April Meeting 2024 abstract: [2024APS..APRS12003B](https://ui.adsabs.harvard.edu/abs/2024APS..APRS12003B/abstract) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) |  |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | COMPAS v02.31.04 (stated in both papers; matches Adam's COMPAS fork), but Run_Details records **v02.31.09** (Sofia) |
| **Publicly available code** (authors' GitHub, post-processing scripts) | Probably <https://github.com/Adam-Boesky/Exploring_Parameter_Space> (config files, run + analysis scripts); COMPAS fork: <https://github.com/Adam-Boesky/COMPAS_merger_z_evolution> (confirm with Adam) |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | Yes: exported by Sofia to [`run_details.csv`](run_details.csv) |
| **Submodels** (how many; which is the fiducial model; details in [`submodels.md`](submodels.md)) |  |
| **Notes** (what is verified, what still needs checking) | Sampled with STROOPWAFEL (both papers), so expect weights. 12 submodels with 20 million simulated binaries. The config files in the GitHub repo vary the CE α and the mass-transfer efficiency fa. |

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
