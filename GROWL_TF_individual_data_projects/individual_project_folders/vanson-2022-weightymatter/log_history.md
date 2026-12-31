# vanson-2022-weightymatter: log history

The critical updates for this project, in one list, **oldest entry first**: assignments,
deliverables uploaded, results, decisions, next steps and open questions. Everyone (students and
mentors) writes in the same list. Informal discussion stays on Discord.

## Log

### 2026-10-27 (Floor): dataset given to Mike Steele, with Task 0

- Gave this dataset to Mike Steele, with a Task 0: check whether this Zenodo release (5544170)
  and the tutorial file (Zenodo 7612755) are the same simulation.

### 2026-11-05 (Floor): different simulations; dataset assigned to Tanmoy Bhowmik

- Mike's Task 0 showed they are different simulations. Assigned this dataset (Zenodo 5544170) to
  **Tanmoy Bhowmik**; Mike continued with Zenodo 7612755 ([`vanson-2023-sfrd`](../vanson-2023-sfrd/)).

### 2026-11-16 (Floor): moved to growl-catalog

- Moved the project to growl-catalog; folder renamed from `vanSon22weightyMatter_2__Tanmoy_Bhowmik`.

### 2026-11-24 (Floor): checklist checked; next steps

- ✅ Tanmoy checked the entries of our COMPAS catalog checklist.
- **Next steps:**
  1. Check whether the file has a `Run_Details` group. Here it is probably the group called
     `Details` (see Mike's Task 0 in the [README](README.md)). If so, export its first row to a CSV
     in this folder, one line per setting (`option,value`), like Sofia's
     [`run_details.csv`](../boesky-2024-bbhrate/run_details.csv).
  2. List all the parameter headers (groups and columns) in the data file in a text file, and
     upload that too.

### 2026-12-01 (Tanmoy): data downloaded, run details uploaded

- Uploaded the `run_details.csv` file.

### 2026-12-28 (Tanmoy): Task 1, 2 and 3 completed

- Updated `README.md` (dataset details and how to cite) from the paper, Zenodo and the authors' code.
- Completed submodels.md and download_instructions.md.
- updated log_history.md
- Submodels: this dataset has one binary physics model (the fiducial model named as fiducial). The 20 models compared in the
  paper's Appendix F are from Broekgaarden et al. ([Zenodo 5651073](https://zenodo.org/record/5651073)) and are not part of this dataset.
