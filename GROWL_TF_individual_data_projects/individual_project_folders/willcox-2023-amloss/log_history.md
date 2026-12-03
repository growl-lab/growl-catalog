# willcox-2023-amloss: log history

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

### before 2026-10-30 (Floor): Harry started on the No-peaks dataset *(date to check)*

- Harry started on the second Zenodo record of van Son et al. (2022) "No peaks without valleys".

### 2026-10-30 (Floor): Harry reassigned to Willcox et al. (2023)

- Reassigned Harry to Willcox et al. (2023), ApJ 958, 138, [Zenodo 8386385](https://zenodo.org/records/8386385)
  (19 HDF5 files of ~0.8 GB, COMPAS v02.38.07, Z = 0.0142 only). The No-peaks record moved to
  Maryam ([`vanson-2022-nopeaks`](../vanson-2022-nopeaks/)).
- Note: the paper's analysis stops at the first supernova, but the files do contain double compact
  objects.

### 2026-11-16 (Floor): moved to growl-catalog

- Moved the project to growl-catalog; folder renamed from `Willcox23AMloss_1__Harry`.

### 2026-11-24 (Floor): check-in; next step Run_Details

- **Next step:** upload `Run_Details` to this folder. It should exist in these files: we found a
  `Run_Details` group with 25 rows (one per batch) in `zetaDefault_betaComp_fgamma0.00`. Upload only
  the first row, as a CSV with one line per setting (`option,value`), like Sofia's
  [`run_details.csv`](../boesky-2024-bbhrate/run_details.csv).
- Start with that one file; the 19 files are different models, so their settings will differ.

### 2026-12-02 (Harry): check-in

- **Download:** Downloaded the `zetaDefault_betaComp_fgamma0.00_COMPAS_Output.h5`.
- **Update:** Updated the `log_history.md`, `download_instructions.md` and uploaded the `run_details_wc23.csv`(run_details_wc23.csv) file.
- **Next Step:** Figuring out how to work with the data set and started reading the paper. 
