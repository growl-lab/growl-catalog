# riley-2021-che: log history

The critical updates for this project, in one list, **oldest entry first**: assignments,
deliverables uploaded, results, decisions, next steps and open questions. Everyone (students and
mentors) writes in the same list. Informal discussion stays on Discord.

## How to add an entry

Add it at the **bottom**, in this format:

```markdown
### YYYY-MM-DD (Your Name): one-line summary

- what you did, found, decided or changed
- links to the files you added, e.g. [run_details.csv](run_details.csv)
- next steps or open questions, if any
```

Don't edit or delete earlier entries; if something turns out to be wrong, add a new entry that
corrects it.

## Log

### 2026-10-30 (Floor): dataset assigned to Hamza

- Assigned to Hamza: Riley et al. (2021), MNRAS 505, 663,
  [Zenodo 5595426](https://zenodo.org/records/5595426) (built with a special COMPAS version,
  v02.11.01a). `COMPAS_Output` holds 30 metallicities × 4 values of f_WR in one file.
- Extra task (Task H): reproduce Table 1 and Fig. 4.

### 2026-11-16 (Floor): moved to growl-catalog

- Moved the project to growl-catalog; folder renamed from `Riley21CHE_1__Hamza`.

### 2026-11-24 (Floor): check-in; next step header list

- **Next step:** list all the parameter headers (groups and columns) that exist in the data file,
  in a text or `.csv` file, and upload it to this folder.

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

### 2026-12-01 (Hamza Ghani, with AI assistance): Task 6 smoke test

- Ran all tests in growl-tools development PR #1 at commit `486cdad113e1e4e27b4675e445f994d92712c7cc`: 30 passed and 3 were skipped because their optional reference data were unavailable.
- Built a temporary, local-only Riley test file containing 3,593 system rows and 1,000 rows from each event group. It preserves the real group names, columns, attributes and the system rows needed for event seeds.
- The provisional mapping produced a readable test `growl_standard.h5`; row-count and value spot checks passed for all 161 source columns. This is only a smoke test, not a completed Task 6 file or a scientific result.
- The test exposed two unresolved tool issues. First, raw legacy `systems/error = 46` was copied unchanged although the draft standard defines no error as 0. Second, the report listed several tier-1 columns as missing even though they are visibly present in the standardized file; the report currently uses the pre-mapping missing list.
- No full dataset was converted, no final submodel folders were created, and no formation efficiency was calculated. Mentor approval of the mapping, naming and error-code treatment remains required.

### 2026-12-01 (Hamza Ghani, with AI assistance): Tasks 8–9 inputs documented

- Added [formation_efficiency.md](formation_efficiency.md) with the paper-backed sampling setup: primary masses 5–150 Msun, secondary masses at least 3 Msun, flat conditional mass ratio, 30 fixed metallicities, and 3 million unweighted binaries per wind setting.
- Left the binary fraction, full IMF normalization limits, final DCO selection and every numerical result explicitly pending Floor's required approval. No values were inferred or fabricated.
- Added [merger_rates.md](merger_rates.md) with the paper's Neijssel et al. (2019) star-formation-history choice and Figure 10 comparison target. All merger-rate results remain pending Tasks 6 and 8.
- Verified the fixed-grid denominator directly: every wind setting has exactly 100,000 systems in each of 30 metallicity bins. Pre-normalization merging counts were recorded by DCO type for every wind setting; these are validation counts, not formation efficiencies.
- Rechecked Section 3.1.4 in the paper: the non-CHE population uses pessimistic HG common-envelope selection and treats immediate post-CE RLOF as merger. Updated the planned Task 8 selection accordingly, still subject to Floor confirming tool semantics.

### 2026-12-01 (Hamza Ghani, with AI assistance): template-alignment audit

- Reorganized [paper_summary.md](paper_summary.md) into the required question, DCO-type and reproducible-figure fields without replacing Hamza's approved summary wording.
- Reorganized [metadata_verification.md](metadata_verification.md) into the required metadata-table fields and separate initial-condition rows. Preserved every proposed correction and clearly left Julia's verification list pending.
- Added the required source, DOI/version, downloader/date and size fields to [download_instructions.md](download_instructions.md). No data or results were added merely to fill a template cell.

### 2026-12-02 (Hamza Ghani, with AI assistance): branch update and Tasks 1–3 audit

- Preserved all original Floor entries and all student entries while resolving the log conflict.
- Compared Tasks 1–3 with current instructions. Direct ADS citation exports remain pending; the main-file download recipe and absence of settings are documented.
- Floor accepted the four proposed names on Discord at 09:36 PT; SampledZ scope and the SEED joining explanation still require discussion.

### 2026-12-02 (Hamza Ghani, with AI assistance): citations checked and SampledZ classified

- Retrieved both paper BibTeX exports directly from SAO/NASA ADS in Chrome and checked authors, titles, publication details, DOIs and arXiv identifiers. Updated README citation provenance and the methods-paper author list.
- Corrected the earlier missing-version statement: Zenodo explicitly labels release 5595426 as v1.
- Checked Section 4.4.5: SampledZ uses continuous metallicity sampling at f_WR=1 for Figure 14 to avoid discrete-grid granularity. It is a second sampling product for the fiducial wind physics, not a fifth wind variation.
- Tasks 1–3 documentation is prepared for mentor review. SampledZ archive contents remain uninspected; a mentor must decide whether it needs a separate catalog entry or processing product. The fixed-grid and continuous-sampling data must not be combined without checking normalization.
