---
name: "GROWL TF dataset checklist"
about: "Progress checklist for one dataset of the GROWL Task Force individual data projects. A mentor opens one per dataset when it is assigned."
title: "[TF] <dataset-name>"
labels: ["task force"]
---

**Dataset:** `<dataset-name>`
**Folder:** [`GROWL_TF_individual_data_projects/individual_project_folders/<dataset-name>/`](https://github.com/growl-lab/growl-catalog/tree/main/GROWL_TF_individual_data_projects/individual_project_folders/)
**Student(s):** <@github-name-1>, <@github-name-2>
**Discord channel:** `#<channel>`
**Tasks:** [`GROWL_TF_individual_data_projects/tasks/`](https://github.com/growl-lab/growl-catalog/tree/main/GROWL_TF_individual_data_projects/tasks), one file per task; templates for every deliverable are in [`template_dataset_folder/`](https://github.com/growl-lab/growl-catalog/tree/main/GROWL_TF_individual_data_projects/template_dataset_folder).

Please tick a box when it is done (ticking does not need a pull request). If several people work
on this dataset, add the GitHub name of whoever does an item after it, e.g. `(@name)`. Questions
go to Discord, not to this issue.

### Task 1: The critical details of the dataset ([instructions](https://github.com/growl-lab/growl-catalog/blob/main/GROWL_TF_individual_data_projects/tasks/task_1_dataset_details.md))
- [ ] Name(s) added to `README.md`; dataset Discord channel and shared channel checked
- [ ] Table "Dataset at a glance" in `README.md` filled in (paper and methods paper as arXiv and DOI links)
- [ ] Section "How to cite this dataset" filled in
- [ ] First entry in `log_history.md`

### Task 2: Download the data ([instructions](https://github.com/growl-lab/growl-catalog/blob/main/GROWL_TF_individual_data_projects/tasks/task_2_download_data.md))
- [ ] `download_instructions.md`, with a direct download link for every file
- [ ] Checked for a parameter settings file; `run_details.csv` uploaded (or noted that there is none)
- [ ] Code version in the settings file compared with the paper

### Task 3: Submodels and the fiducial model ([instructions](https://github.com/growl-lab/growl-catalog/blob/main/GROWL_TF_individual_data_projects/tasks/task_3_submodels.md))
- [ ] `submodels.md`: all submodels listed, fiducial model identified (or noted that the paper does not define one), names decoded
- [ ] GROWL submodel names **confirmed by a mentor** (before renaming any folders)
- [ ] Row "Submodels" in `README.md` updated

### Task 4: Paper summary ([instructions](https://github.com/growl-lab/growl-catalog/blob/main/GROWL_TF_individual_data_projects/tasks/task_4_paper_summary.md))
- [ ] `paper_summary.md`: goal and findings, DCO types
- [ ] Figures that can be reproduced with the data listed, and **checked with a co-lead** on Discord

### Task 5: The data file and its columns ([instructions](https://github.com/growl-lab/growl-catalog/blob/main/GROWL_TF_individual_data_projects/tasks/task_5_data_file.md))
- [ ] `growl-check-columns` run on all submodel files; `data_headers.csv` uploaded
- [ ] `column_mapping.md` completed (possible matches, columns not in the standard list, questions about the file)
- [ ] Mapping checked with a co-lead on Discord

### Task 6: Convert to the standard format ([instructions](https://github.com/growl-lab/growl-catalog/blob/main/GROWL_TF_individual_data_projects/tasks/task_6_standardize.md))
- [ ] `growl_standard.h5` made for every submodel (kept with the data, not uploaded)
- [ ] `standardization_report.md` uploaded; all checks "ok"
- [ ] A few values compared with the original file

### Task 7: Check the metadata ([instructions](https://github.com/growl-lab/growl-catalog/blob/main/GROWL_TF_individual_data_projects/tasks/task_7_metadata.md))
- [ ] Dataset found in the metadata table (or issue opened for Julia)
- [ ] `metadata_verification.md`: initial conditions checked against the paper and the data
- [ ] Entries marked "verify by student" checked, and posted on Discord

### Task 8: Formation efficiencies ([instructions](https://github.com/growl-lab/growl-catalog/blob/main/GROWL_TF_individual_data_projects/tasks/task_8_formation_efficiency.md))
- [ ] **Checked with Floor** whether the dataset needs special treatment
- [ ] Sampling setup recorded (mass ranges, mass ratio, binary fraction, IMF, metallicity sampling), from Task 7
- [ ] Star-forming mass per simulated binary (M_rep) computed
- [ ] Number of simulated binaries per metallicity bin: expected from the sampling distribution (for weighted data), compared with the actual count
- [ ] Formation efficiency per metallicity bin, per DCO type (BBH, BHNS, BNS), and a plot of the formation efficiency versus metallicity
- [ ] Compared with the paper, where the paper gives formation efficiencies

### Task 9: Cosmic integration and merger rates ([instructions](https://github.com/growl-lab/growl-catalog/blob/main/GROWL_TF_individual_data_projects/tasks/task_9_cosmic_integration.md))
- [ ] Cosmic integration done (with SSPC), with the star formation history used in the paper where possible
- [ ] Merger rate density today (z = 0, and at z = 0.2), in Gpc⁻³ yr⁻¹
- [ ] Plot of the merger rate density as a function of redshift, in Gpc⁻³ yr⁻¹
- [ ] Plot of the BBH primary mass (m1) distribution, in Gpc⁻³ yr⁻¹ M☉⁻¹
- [ ] Compared with the paper, and with the pre-computed rates if the data contain them

### For every task
- [ ] Entry in `log_history.md`
- [ ] Pull request opened, reviewed and merged
