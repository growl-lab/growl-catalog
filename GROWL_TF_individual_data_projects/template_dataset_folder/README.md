<!--
TEMPLATE for the dataset README (deliverable of Task 1). Copy to
individual_project_folders/<dataset-name>/README.md, replace every <...>, and leave a cell empty
(or write "none" / "not found") when there is nothing to fill in. Remove this comment.
-->

# &lt;dataset-name&gt;: &lt;first author&gt; et al. (&lt;year&gt;), "&lt;short paper title&gt;"

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | |
| **Nickname** | |
| **Student(s) assigned** | |
| **Discord channel** for this dataset | |
| **Dataset authors** (who made and published the simulation) | |
| **Data** (Zenodo record or other website; DOI; version downloaded) | |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) | |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | |
| **Publicly available code** (authors' GitHub, post-processing scripts) | |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | |
| **Submodels** (how many; which is the fiducial model; details in [`submodels.md`](submodels.md)) | |
| **Notes** (what is verified, what still needs checking) | |

## How to cite this dataset

If you use this dataset, give credit to the people who made it:

- **The data:**
  <!-- the "Cite as" text from the Zenodo record (or the website's citation), with the DOI -->
- **The paper(s):**
  <!-- the full reference(s), with DOI and arXiv number -->
- **The simulation code:**
  <!-- the methods paper of the code -->

BibTeX:

```bibtex
<!-- Zenodo record: "Export" → BibTeX. Papers: NASA ADS → "Export citation" → BibTeX. -->
```

## Files in this folder

| File | What it is | From task |
|---|---|---|
| [`README.md`](README.md) | This page: the critical details of the dataset | 1 |
| [`log_history.md`](log_history.md) | The critical updates for this project, oldest first | all |
| [`download_instructions.md`](download_instructions.md) | Exactly how to download the data | 2 |
| [`submodels.md`](submodels.md) | The submodels, the fiducial model, and their GROWL names | 3 |

## Getting started

1. **Read the [task force README](../../README.md)** first: the three rules, and how to submit
   your work with a pull request.
2. **Your tasks** are in [`tasks/`](../../tasks/), one file per
   task. Templates for the files you deliver are in
   [`template_dataset_folder/`](../../template_dataset_folder/).
3. **Record critical updates in [`log_history.md`](log_history.md)**: results, deliverables you
   uploaded, decisions, open questions. Informal discussion stays on Discord.
4. **Never upload data** (`.h5`, `.zip`, `.tar.gz`, large tables). The data stays on your own
   machine; only notes and small text files go in this folder.
5. **Ask questions** on Discord (your dataset channel or the shared "individual projects" channel)
   and bring results to the hands-on sessions, even small or half-finished ones.
