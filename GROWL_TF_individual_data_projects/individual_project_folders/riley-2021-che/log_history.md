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
