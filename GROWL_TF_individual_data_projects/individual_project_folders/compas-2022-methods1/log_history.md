# compas-2022-methods1: log history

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

### 2026-10-30 (Floor): dataset assigned to Nicholas Rodriguez

- Assigned the data behind Fig. 16 of the COMPAS methods paper (Team COMPAS 2022, ApJS 258, 34),
  [Zenodo 5655483](https://zenodo.org/records/5655483) (COMPAS v02.21.00, 10 million binaries,
  STROOPWAFEL sampling, one 10.2 GB `.tar.gz`).
- Main extra task (Task H): reproduce Fig. 16. Paired with Ethan
  ([`compas-2022-repz`](../compas-2022-repz/)) to compare COMPAS v02.21.00 with v02.27.05.

### 2026-11-16 (Floor): moved to growl-catalog

- Moved the project to growl-catalog; folder renamed from `COMPAS22methodsI_1__Nicholas_Rodriguez`.

### 2026-11-24 (Floor): check-in; next step Run_Details

- **Next step:** upload `Run_Details` to this folder, only the first row, as a CSV with one line
  per setting (`option,value`), like Sofia's
  [`run_details.csv`](../boesky-2024-bbhrate/run_details.csv).
  Its `COMPAS-Version` line also confirms which code version made the data (expected: v02.21.00).

### 2026-11-24 (Nicholas Rodriguez): uploaded Run_Details and WIP notebook

- Uploaded a copy of my work-in-progress step 1 notebook and the Run_Details CSV
  ([`run_details.csv`](run_details.csv)).

### 2026-11-30 (Floor): deliverables renamed to the standard file names

- Renamed `run_details_compas_2022_methods1.csv` → `run_details.csv` (header rewritten to `option,value`), so that every dataset folder uses the same file names. The contents are unchanged.
