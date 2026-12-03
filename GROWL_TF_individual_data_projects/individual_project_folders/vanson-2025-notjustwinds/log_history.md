# vanson-2025-notjustwinds: log history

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

### 2026-10-30 (Floor): dataset added

- Added van Son et al. (2025), "Not just winds", ApJ 979, 209,
  [Zenodo 14508864](https://zenodo.org/records/14508864) (the paper cites an older version,
  13999532). COMPAS v03.01.02, 12 metallicities, 5 × 10⁶ binaries with the same seeds at every
  metallicity, fiducial + 9 variations.
- Open question: `simulations.tar.gz` (7.5 GB) may contain only the fiducial model.

### 2026-11-16 (Floor): moved to growl-catalog

- Moved the project to growl-catalog; folder renamed from `vanSon25notJustWinds_1__Prathmesh_Shaswat`.

### 2026-11-23 (Floor): dataset assigned to Prathmesh Shaswat *(week of 2026-11-23)*

- Assigned to Prathmesh Shaswat.

### 2026-11-24 (Floor): check-in; next step Run_Details

- **Next step:** search the data for `Run_Details` (a group in the HDF5 file, or a separate file in
  the archive). If you find it, upload only the first row to this folder, as a CSV with one line
  per setting (`option,value`), like Sofia's
  [`run_details.csv`](../boesky-2024-bbhrate/run_details.csv).
- If it isn't there, write that down here; that is a useful result too.


2026-12-2 (Prathmesh): Filled in ReadMe, download_intructions.md
 - Cloned the github repo to my own local machine.
- Filled in all details in readme, the data has two versions V1 and V2, the latter being the latest one while the paper uses V1. THe file does not have a run_details file
- Copied download_instructions.md to my personal dataset folder.
- Filled in all the download_instructions.md file
- Filled in the submodels.md file
