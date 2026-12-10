# grichener-2023-coremergers: log history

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

### 2026-12-03 (Floor): dataset added, with caveats

- Added Grichener (2023), "Mergers of neutron stars and black holes with cores of giant stars: a
  population synthesis study", MNRAS 523, 221
  ([doi:10.1093/mnras/stad1449](https://doi.org/10.1093/mnras/stad1449),
  [arXiv:2302.06663](https://arxiv.org/abs/2302.06663)). Data:
  [Zenodo 11237180](https://zenodo.org/records/11237180), COMPAS v02.31.06, CC-BY 4.0.
- Checked the record before assigning it. **Caveats** (details in the
  [README](README.md#before-you-start-what-you-are-getting-into)):
  1. **Large:** `alpha_1.zip` is 17.75 GB, about 115 GB unzipped. Only System Parameters + DCOs
     (~26 GB) are needed to start. If your disk is too small, **ask Floor for an external hard
     drive**.
  2. **Only α_CE = 1 has full data.** The other α values are only seed lists (`more_alphas.zip`);
     ignore them.
  3. **`Run_Details` is a re-run template** (`common-envelope-alpha = Chosen_Value`, placeholder
     grid path), not the record of the original run; check the settings against the paper. We
     should email the author Aldana, to ask if she has the original Run_Details that belonged with
     this data at all; check in with Floor on this before sending the email.
  4. **CSV, not HDF5:** ask a co-lead before Task 5 how to handle this.
  5. **4 fixed metallicities** (0.01, 0.1, 1, 2 Z☉; Z☉ = 0.0142), 10⁷ binaries each: special case
     for Tasks 8 and 9. **Task 8 (and so Task 9) might not work, and we might not do them**;
     Floor decides. Tasks 1–7 are a complete contribution on their own.
  6. **Primary masses 5–100 M☉** (not 150).
  7. The paper is mainly about NS/BH–core mergers; DCOs are a side product.
- **First step for the student (during Task 1): email the author, Aldana Grichener, cc Floor**,
  about the other α values, the original `Run_Details`, and the metallicities. See
  [step 0 in the README](README.md#0-first-step-email-the-author-check-in-with-floor-first-cc-floor).

### 2026-12-10 (Floor): dataset assigned to Alexandre Franco

- Assigned this dataset to Alexandre Franco.
- Next step: read the [caveats in the README](README.md#before-you-start-what-you-are-getting-into)
  and start with Task 1, including step 0 (the email to Aldana Grichener; check in with Floor
  before sending it). Check your free disk space before downloading.
