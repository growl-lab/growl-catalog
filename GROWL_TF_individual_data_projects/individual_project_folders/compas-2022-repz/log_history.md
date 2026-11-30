# compas-2022-repz: log history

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

### 2026-10-30 (Floor): dataset assigned to Ethan

- Assigned Team COMPAS [Zenodo 6346444](https://zenodo.org/records/6346444) (COMPAS v02.27.05).
  Ethan uses `Z_all.zip` (log-uniform metallicity); the nine fixed-metallicity zips are separate
  runs, not submodels. There is no results paper, so cite the COMPAS methods paper (ApJS 258, 34).
- Paired with Nicholas ([`compas-2022-methods1`](../compas-2022-methods1/)) to compare COMPAS
  v02.21.00 with v02.27.05.

### 2026-11-16 (Floor): moved to growl-catalog

- Moved the project to growl-catalog; folder renamed from `COMPAS22repZ_1__Ethan`.

### 2026-11-24 (Floor): check-in; next step Run_Details

- **Next step:** upload `Run_Details` to this folder, only the first row, as a CSV with one line
  per setting (`option,value`), like Sofia's
  [`run_details.csv`](../boesky-2024-bbhrate/run_details.csv).
- Take it from the `Run_Details` group inside the `Z_all` HDF5 file. The separate Run_Details text
  file on Zenodo belongs to one Z = 0.02 batch, and its initial-condition settings are overridden
  by a grid file.
