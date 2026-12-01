# riley-2021-che: log history

Critical updates, oldest first. Add new entries at the bottom with date, name, work completed, evidence, and open questions. Do not edit earlier entries to conceal corrections. Informal discussion belongs on Discord.

## Log

### 2026-12-01 (Hamza Ghani, with AI assistance): Task 2 documentation prepared

- Read the new task instructions and dataset issue #36. Checked the dataset and shared Discord channels.
- Added [download_instructions.md](download_instructions.md) with both direct Zenodo download links, checksums, storage requirements, extraction commands, and explicit inspection status.
- Reopened the existing main HDF5: four groups, no Run_Details or Details group, no root attributes. Saved archive inventory contains only the HDF5 file. No settings CSV was invented.
- Recounted WR_Multiplier: 0, 0.2, 0.6, 1, each with 3,000,000 rows.
- Version discrepancy between Floor's assignment log (v02.11.01a) and channel topic (v02.11.04) remains open. SampledZ remains uninspected.
- Tasks 1 and 3–9 are not marked complete. Mentor checks for submodel naming, figure selection, column mapping and special formation-efficiency treatment are still required.

### 2026-12-01 (Hamza Ghani, with AI assistance): submodels and tool availability investigated

- Prepared [submodels.md](submodels.md) from Sections 3.1.3 and 4 and Table 1. Four wind settings are verified; f_WR = 1 is the paper's explicit default. Names remain proposals until a mentor confirms them.
- Correction to the version question above: the paper's Acknowledgements explicitly distinguish simulation build v02.11.01a from public release v02.11.04, into which its functionality was integrated. No run version was extracted from the HDF5.
- The main branch of growl-tools contains placeholder modules and no column-checker command. Inspected the development implementation in growl-lab/growl-tools PR #1 and installed that local revision into an isolated Python 3.12 environment for provisional inspection. Development-generated output is not considered mentor-approved mapping or standardization.

### 2026-12-01 (Hamza Ghani, with AI assistance): first complete column scan and summary draft

- Ran the development growl-check-columns on the full main file, without --quick. Generated [data_headers.csv](data_headers.csv) and [column_mapping.md](column_mapping.md): 30 recognized columns, 108 possible matches, 23 unmatched columns, and 3 sanity warnings. Suggested matches have not been approved automatically.
- Found unsafe suggestions such as MT_Case_1 mapping to compact-object mass and Core_Mass_1 mapping to total stellar mass. These must remain unchecked; fuzzy matching is not evidence of equivalent physics.
- Added [paper_summary.md](paper_summary.md), adapting Hamza's own earlier wording with his approved corrections. Figure list remains a draft pending caption and co-lead checks.
- Posted Hamza's authorized message in the private dataset Discord channel on 2026-12-01 at 10:47 AM PT: invitation accepted, proposed submodel names, tool-development status, sampling normalization questions, and SampledZ scope. Awaiting response.

### 2026-12-01 (Hamza Ghani, with AI assistance): legacy mapping review and draft PR

- Opened [draft PR #42](https://github.com/growl-lab/growl-catalog/pull/42), linked to checklist #36, containing small deliverable files only. It is explicitly unfinished; no task checklist was marked complete.
- Further mapping review against public COMPAS v02.11.04 source commit 327aeb06e83b6f8e56eb7f28c2adbed3a4934bec and actual HDF5 unit attributes yielded 96 parsed investigator-confirmed mappings. These are not co-lead-approved mappings.
- Filled descriptions for every initially unmatched column. Preserved and rejected unsafe fuzzy suggestions, including pre/post-CE confusion, nuclear vs dynamical timescales, hydrogen-rich vs hydrogen-poor flags, and speed magnitude vs velocity component.
- Directly counted all 143,917 primary masses below 5 Msun: every one has Equilibrated_At_Birth=True. Updated the provisional metadata audit with that evidence.
- No naming, column-mapping, figure-list or normalization confirmation has arrived in the dataset Discord channel at this checkpoint. No standardization or formation-efficiency calculation has been claimed complete.

### 2026-12-01 (Hamza Ghani, with AI assistance): error-code compatibility found

- Historical COMPAS v02.11.04 defines ERROR::NONE as 46, consistent with the constant raw Error=46 in all 12 million system rows. The draft GROWL error definition expects zero for no error. Added an explicit conversion gate in column_mapping.md; automatic alias recognition alone is insufficient.
- Parsed the mapping and checked that all 96 investigator-confirmed targets exist in the draft standard. Verified the raw inventory contains exactly 161 unique group/column pairs and that MT_Case columns are never approved as masses.
- Figure captions 2, 4, 6–10 were checked against arXiv v2. Figure 9 uses arbitrary counts in log-delay bins, with metallicities equally weighted, not detection weighting.

- The registered Zenodo BibTeX was retrieved successfully via DOI content negotiation and checked against the README citation. The direct ADS export returned a robot-verification page, so no ADS export is claimed.
