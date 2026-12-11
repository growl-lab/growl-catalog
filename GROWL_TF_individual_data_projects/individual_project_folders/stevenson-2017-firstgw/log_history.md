# stevenson-2017-firstgw: log history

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


### 2026-12-09 (Floor): dataset added, with caveats

- Added Stevenson et al. (2017), "Formation of the first three gravitational-wave observations
  through isolated binary evolution", Nature Communications 8, 14906
  ([arXiv:1704.01352](https://arxiv.org/abs/1704.01352)). Data:
  [Zenodo 3358319](https://zenodo.org/records/3358319), legacy COMPAS, CC-BY 4.0.
- Checked before assigning: the Zenodo link works; the dataset was not yet in the catalog;
  `Z0_005_allMergers.dat` opens (40,669 merging DCOs, Z = 0.005, 55 columns).
- **Caveats** (details in the [README](README.md#before-you-start)):
  1. Only merging DCOs, no file of all simulated binaries, and the number of simulated binaries
     is not in the paper. The paper gives the BBH yield per 10⁹ M☉ (about 2 × 10⁴ at Z = 0.002,
     3 × 10⁴ at Z = 0.001), which can be used to check the normalization.
  2. Legacy text files, not HDF5: ask a co-lead before Task 5.
  3. Three metallicities (0.001, 0.002, 0.005; the paper mentions only the first two):
     fixed-metallicity dataset, no Task 9.
- Open question: the number of simulated binaries (Floor may ask the authors).
