# vanson-2022-weightymatter: log history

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

### 2026-10-27 (Floor): dataset given to Mike Steele, with Task 0

- Gave this dataset to Mike Steele, with a Task 0: check whether this Zenodo release (5544170)
  and the tutorial file (Zenodo 7612755) are the same simulation.

### 2026-11-05 (Floor): different simulations; dataset assigned to Tanmoy Bhowmik

- Mike's Task 0 showed they are different simulations. Assigned this dataset (Zenodo 5544170) to
  **Tanmoy Bhowmik**; Mike continued with Zenodo 7612755 ([`vanson-2023-sfrd`](../vanson-2023-sfrd/)).

### 2026-11-16 (Floor): moved to growl-catalog

- Moved the project to growl-catalog; folder renamed from `vanSon22weightyMatter_2__Tanmoy_Bhowmik`.

### 2026-11-24 (Floor): checklist checked; next steps

- ✅ Tanmoy checked the entries of our COMPAS catalog checklist.
- **Next steps:**
  1. Check whether the file has a `Run_Details` group. Here it is probably the group called
     `Details` (see Mike's Task 0 in the [README](README.md)). If so, export its first row to a CSV
     in this folder, one line per setting (`option,value`), like Sofia's
     [`run_details.csv`](../boesky-2024-bbhrate/run_details.csv).
  2. List all the parameter headers (groups and columns) in the data file in a text file, and
     upload that too.
