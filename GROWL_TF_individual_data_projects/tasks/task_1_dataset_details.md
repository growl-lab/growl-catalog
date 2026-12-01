# Task 1: The critical details of your dataset

The goal of this task is to collect the basic information about your dataset: where the data and
paper(s) are, who made the data, which code (and code version) was used, and how to cite it. You
write this down in the `README.md` of your dataset folder, so that anyone in GROWL can see these
details at a glance.

**Deliverables** (in `individual_project_folders/<dataset-name>/`)

- `README.md`, filled in using the [template](../template_dataset_folder/README.md)
- a first entry in `log_history.md` ([template](../template_dataset_folder/log_history.md))

If anything is unclear, please ask in your Discord channel.

If you use an LLM for this task, please read [Using LLMs](../README.md#using-llms) first.

## 1.1 Set up

Your dataset has a checklist issue on GitHub, opened by a mentor when the dataset was assigned
(titled "[TF] <dataset-name>"). Please tick off each task there when it is done.

1. Check that your dataset has a folder in [`individual_project_folders/`](../individual_project_folders/).
   If it does not, ask a mentor to create it (the mentor confirms the dataset name). Copy
   `README.md` and `log_history.md` from the [template folder](../template_dataset_folder/) if they
   are not there yet.
2. Add your name to the row "Student(s) assigned" in the README.
3. Check that your dataset has its own Discord channel (ask a mentor if not), and add the channel
   name to the README. Also make sure you are in the shared Discord channel for everyone who has
   reached the individual data projects.

## 1.2 Fill in the table

Fill in every row of the table "Dataset at a glance". If something does not exist (for example,
there is no paper or no public code), write "none". If you could not find it, write "not found".
Both are useful to know.

Some pointers on where to find the information:

- **Dataset authors**: the authors listed on the Zenodo record (or other website), and the authors
  of the paper. These are not always the same people.
- **Data**: usually linked in the paper's Data Availability section or in a footnote, or on
  [Zenodo](https://zenodo.org/) or [GWLandscape](https://gwlandscape.org.au/). Write down the DOI
  (not only the link) and the version you use; many Zenodo records have one DOI for all versions
  and one per version.
- **Paper(s)**: the Zenodo record usually names the paper. Check that the title matches, not only
  the arXiv number (we have found several typos in data records). If more than one paper uses
  these data, list all of them.
- **Methods paper**: the paper that describes the simulation code itself (for COMPAS: Team COMPAS
  2022, ApJS 258, 34).
- **Code and version**: the paper's methods section, the Zenodo record, and the parameter settings
  file (see below). If these disagree, write down all of them.
- **Public code**: the paper (Software or Data Availability section), the Zenodo record, or the
  authors' GitHub pages.
- **Parameter settings file**: a file (or HDF5 group) that records how the simulation was run. For
  COMPAS this is `Run_Details`, which COMPAS writes into the HDF5 file from v02.19.00 on (older
  versions and legacy COMPAS do not). Check whether the data page lists such a file; you confirm
  this in the data itself as the first step after downloading (Task 2).
- **Submodels**: for now only how many there are and which one is the fiducial model (if the
  paper defines one). The details are Task 3.

## 1.3 Link the papers

For the paper(s) that describe the data, and for the methods paper of the code, add two links to
the table:

- the arXiv PDF, e.g. `https://arxiv.org/pdf/2209.13609`;
- the published version as a DOI link (`https://doi.org/...`), if the paper is published.

Please do not upload the PDFs themselves: the repository is public, and most papers cannot be
redistributed. If you want a copy for yourself, keep it next to the data on your own machine.

## 1.4 How to cite

Fill in the section "How to cite this dataset" in the README:

- **The data**: copy the "Cite as" text from the Zenodo record, and the BibTeX from
  "Export → BibTeX".
- **The paper(s) and the methods paper**: on [NASA ADS](https://ui.adsabs.harvard.edu/), use
  "Export citation → BibTeX".

## 1.5 Log and submit

Add an entry to `log_history.md` with what you filled in and anything that was unclear. Then open
a pull request (see [How to submit your work](../README.md#how-to-submit-your-work)).
