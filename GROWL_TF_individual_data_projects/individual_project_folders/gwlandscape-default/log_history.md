# gwlandscape-default: log history

The critical updates for this project, in one list, **oldest entry first**: assignments,
deliverables uploaded, results, decisions, next steps and open questions. Everyone (students and
mentors) writes in the same list. Informal discussion stays on Discord.

## Log

### 2026-10-27 (Floor): dataset assigned to Tanush

- Assigned [GWLandscape](https://gwlandscape.org.au/) publication 27, "Default Model" (COMPAS
  v02.39.01, one submodel; use the log-uniform file). It has no accompanying paper, so Task D is
  skipped; Task 0 is to download and verify the data.

### 2026-11-16 (Floor): moved to growl-catalog

- Moved the project to growl-catalog; folder renamed from `GWLandscapeDefault_1__Tanush`.

### 2026-11-18 (Tanush): uploaded download instructions

- Uploaded [`download_instructions.md`](download_instructions.md).

### 2026-11-19 (Tanush): uploaded notebook and metadata table

- Uploaded the filled notebook and the metadata table ([`metadata.csv`](metadata.csv)).

### 2026-11-24 (Floor): check-in; next step Run_Details

- **Next step:** upload `Run_Details` to this folder, only the first row, as a CSV with one line
  per setting (`option,value`), like Sofia's
  [`run_details.csv`](../boesky-2024-bbhrate/run_details.csv).

### 2026-11-30 (Floor): deliverables renamed to the standard file names

- Renamed `Run_Details_gwlandscape-default.csv` → `run_details.csv` (trailing spaces removed) and `metadata_table.csv` → `metadata.csv`, so that every dataset folder uses the same file names. The contents are unchanged.

### 2026-12-10 (Tanush): Tasks 1 and 2 completed

- completed the dataset at a glance table

### 2026-12-10 (Tanush): Task 3 completed

- uploaded submodels.md
- [submodels.md](https://github.com/growl-lab/growl-catalog/blob/EccentricPhysicist-patch-1/GROWL_TF_individual_data_projects/individual_project_folders/gwlandscape-default/submodels.md)

### 2026-12-13 (Tanush): Task 5 deliverables added

- uploaded [column_mapping.md](https://github.com/growl-lab/growl-catalog/blob/task-5-deliverables-for-gwlandscape-default/GROWL_TF_individual_data_projects/individual_project_folders/gwlandscape-default/column_mapping.md) and [data_headrers.csv](https://github.com/growl-lab/growl-catalog/blob/task-5-deliverables-for-gwlandscape-default/GROWL_TF_individual_data_projects/individual_project_folders/gwlandscape-default/data_headers.csv)

### 2026-12-14 (Tanush): Task 6 deliverable added

- uploaded [standardiation_report.md](https://github.com/growl-lab/growl-catalog/blob/task-5-deliverables-for-gwlandscape-default/GROWL_TF_individual_data_projects/individual_project_folders/gwlandscape-default/standardization_report.md)

Columns added:

- `double_compact_objects/metallicity_zams`
- `double_compact_objects/delay_time`
- `double_compact_objects/n_common_envelopes`
- `double_compact_objects/optimistic_ce`
- `double_compact_objects/immediate_rlof_after_ce`
- `mass_transfer/mt_episode_number`

What i have checked myself:
- The 7 possible matches in the column mapping. I checked them from the [standard-log-files-default-specification](https://github.com/TeamCOMPAS/COMPAS/tree/aa3f463a19cac0fc9c750e805b856b0f93942abe/online-docs/pages/User%20guide/COMPAS%20output) files in the documentation for COMPAS on github at the commit aa3f463 (the commit that set the version string to 02.39.01).
- I couldn't verify whether BSE_Common_Envelopes/Tau_Sync is common_envelopes/tau_sync1 as there is no mention of tau_sync1 in the documentation.
- I found the units [here](https://github.com/TeamCOMPAS/COMPAS/blob/aa3f463a19cac0fc9c750e805b856b0f93942abe/src/constants.h).
- Will check why CE_alpha ranges from 0 to 1.
