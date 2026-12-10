# broekgaarden-2019-stroopwafel: log history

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

- Added Broekgaarden et al. (2019), "STROOPWAFEL: Simulating rare outcomes from astrophysical
  populations, with application to gravitational-wave sources", MNRAS 490, 5228
  ([arXiv:1905.00910](https://arxiv.org/abs/1905.00910)). Data:
  [Zenodo 3627403](https://zenodo.org/records/3627403), legacy COMPAS, CC-BY 4.0.
- Checked before assigning: the Zenodo link works; the dataset was not yet in the catalog; the
  archive contains `Traditional` (10⁶ binaries, no weights) and 6 STROOPWAFEL runs (exploration
  and refinement phases, with weight files), all at Z = 0.001.
- **Caveats** (details in the [README](README.md#before-you-start)):
  1. Legacy text files with separate weight files, not HDF5: ask a co-lead before Task 5.
  2. The 7 simulations are one physics model sampled in 7 ways; Floor decides which runs become
     GROWL submodels.
  3. One metallicity (Z = 0.001): fixed-metallicity dataset, no Task 9.
