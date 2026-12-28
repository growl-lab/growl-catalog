# vanson-2022-nopeaks: log history

The critical updates for this project, in one list, **oldest entry first**: assignments,
deliverables uploaded, results, decisions, next steps and open questions. Everyone (students and
mentors) writes in the same list. Informal discussion stays on Discord.

## Log

### 2026-09 (Floor): first task force dataset assigned to Maryam *(exact date to check)*

- First task force dataset: van Son et al. (2022), "No peaks without valleys", ApJ 940, 184
  ([arXiv:2209.13609](https://arxiv.org/abs/2209.13609)).
- Maryam started with the ζ_eff = 4.5 submodel from [Zenodo 7080725](https://zenodo.org/records/7080725),
  with a starter notebook (`starter_beta0_5_zetaHG4_5_RMS_Delayed.ipynb`).
- ⚠️ Both Zenodo records cite arXiv:2209.03385, which is a different paper (a typo).

### 2026-10-04 (Maryam): started reading the paper

- Cloned the original GROWL repository and began reading van Son et al. (2022), "No peaks without
  valleys", ApJ 940, 184 ([arXiv:2209.13609](https://arxiv.org/abs/2209.13609)).

### 2026-10-10 (Maryam): paper read, part 1 downloaded

- Completed a first reading of the paper and downloaded all 13 datasets for part 1 from
  [Zenodo 7080725](https://zenodo.org/records/7080725).

### 2026-10-19 (Maryam): step 1 part 1 done; limitations of the public data

- Completed tasks A–G in the `step1_Maryam_Ahsan_part1` notebook, working with the ζ_eff = 4.5
  submodel. Identified several discrepancies and limitations in the publicly available data:
  - The paper describes a mass range of approximately 10–150 M☉, whereas the dataset contains
    objects with masses extending down to approximately 5 M☉.
  - Several important parameters are unavailable in the Zenodo files, including initial orbital
    separation, eccentricity, coalescence time, and delay time.
  - The Zenodo files do not contain the complete simulated population, including systems that did
    not form binaries. Consequently, although merger rates are provided, the available data is
    insufficient to independently reconstruct the merger rates through cosmic integration.

### 2026-10-29 (Maryam): contacted the first author

- Contacted Lieke van Son, the paper's first author, to clarify the discrepancies and ask about
  access to the missing simulation data.

### 2026-10-30 (Floor): part 2 added

- Maryam also took the second record, [Zenodo 7080164](https://zenodo.org/records/7080164), which
  includes the fiducial model (previously given to Harry). Starter notebook:
  `starter_part2_zetaHG6_0_fiducial.ipynb`.

### 2026-11-04 (Maryam): started downloading part 2

- Began downloading dataset part 2 from [Zenodo 7080164](https://zenodo.org/records/7080164).

### 2026-11-11 (Maryam): author offered the full data

- Received a response from Lieke van Son, who kindly offered to share the additional simulation
  data. We are exploring suitable ways to transfer the files.

### 2026-11-16 (Floor): moved to growl-catalog

- Moved the project to growl-catalog and merged the two folders (`vanSon22noPeaks_1__Maryam_Ahsan`,
  `vanSon22noPeaks_2__Maryam_Ahsan`) into this one. The two step 1 notebooks are now
  `step1_Maryam_Ahsan_part1.ipynb` (Zenodo 7080725) and `step1_Maryam_Ahsan_part2.ipynb`
  (Zenodo 7080164).

### 2026-11-16 (Maryam): step 1 part 2 done

- Completed the `step1_Maryam_Ahsan_part2` notebook.

### 2026-11-17 (Maryam): documentation updated; outstanding items

- Cloned the new `growl-catalog` repository and updated the project documentation: `README.md`
  with notes so far, and [`download_instructions.md`](download_instructions.md).
- Outstanding items / next steps:
  - Arrange the transfer of the additional simulation data from Lieke van Son.
  - Revisit the missing parameters and merger-rate calculations once the complete data become
    available.
  - Explore the paper's [LowMBH_and_StableChannel repository](https://github.com/LiekeVanSon/LowMBH_and_StableChannel)
    to reproduce paper figures.
  - Transfer the completed step 1 work into the updated notebooks in `growl-catalog`,
    incorporating any changes to the instructions.

### 2026-11-24 (Floor): data transfer to Floor's cluster

- Floor is transferring all the original data files to Floor's cluster, so that Maryam will have
  access to them there.

### 2026-11-24 (Floor): next steps coming

- Floor is working on the next steps and will add them here within the next two days.

### 2026-12-07 (Maryam): completed task_1

- Filled in the README.md table and citation detail section
- Removed the line about citation typo on Zenodo archive from the Data row of Data at Glance table.
- Cited both, [doi:10.3847/1538-4357/ac64a3] and [10.3847/1538-4357/acbf51](https://iopscience.iop.org/article/10.3847/1538-4357/acbf51), as methods paper.
- Added ❌ in the `run_details.csv` row of last table, as no such file exists for this dataset.
- Added custom BibTeX citation keys for cited papers and datasets.
- Nickname for data to be confirmed.
- Deliverables for other tasks need to be linked and mentioned as they are completed.

### 2026-12-07 (Maryam): completed task_2 using the new template

- Updated [download_instructions.md](./download_instructions.md) according to the new template.
- Added direct download links, MD5 checksums, and archive and extracted file sizes for all available submodels.
- No run details were available; therefore, `download_instructions.md` was the only task-specific deliverable.

### 2026-12-07 (Maryam): completed task_3 using the new template

- Created [submodels.md](./submodels.md) according to the new template, documenting all 26 submodels, including their archive names, proposed GROWL names, short labels, physical variations, and corresponding fiducial values.
- Documented the missing ζ<sub>eff</sub> = 3.5 submodel, which was described in the paper but was not available for download on Zenodo.
- Documented open questions and discrepancies identified during the analysis.
- Updated the "Submodels" row in [README.md](./README.md) and linked it to `submodels.md`.

### 2026-12-07 (Maryam): filled task_4 deliverable, pending approval

- Filled in [paper_summary.md](./paper_summary.md).
- Shared reproducible figures table in the Discord channel for verification by the co-leads.

### 2026-12-07 (Maryam): opened PR for submitting task_1 - task_3 deliverables

- Pushed the latest changes, including the updated `log_history.md`, and opened a pull request.
- Awaiting co-lead confirmation of the reproducible-figures table in [paper_summary.md](./paper_summary.md) before pushing Task 4.

### 2026-12-09 (Maryam): created task_5 deliverables, pending approval

- created [column_mapping.md](./column_mapping.md) and [data_headers.csv](./data_headers.csv)
- shared the files in discord channel with observations for verification from co-lead(s)

### 2026-12-28 (Maryam): opened PR for submitting task_4 deliverables

- Pushed [paper_summary.md](./paper_summary.md) changes, including the updated `log_history.md`, and opened a pull request.
