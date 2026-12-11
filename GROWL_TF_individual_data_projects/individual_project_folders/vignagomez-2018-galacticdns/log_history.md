# vignagomez-2018-galacticdns: log history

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

- Added Vigna-Gómez et al. (2018), "On the formation history of Galactic double neutron stars",
  MNRAS 481, 4009 ([arXiv:1805.07974](https://arxiv.org/abs/1805.07974)). Data:
  [Zenodo 3358304](https://zenodo.org/records/3358304), legacy COMPAS, CC-BY 4.0.
- Checked before assigning: the Zenodo link works; the dataset was not yet in the catalog;
  `allDoubleCompactObjects_00.dat` opens (4,365 DCOs, Z = 0.0142, 3 header lines).
- **Caveats** (details in the [README](README.md#before-you-start)):
  1. Only DCOs, no file of all simulated binaries. The paper gives N = 10⁶ binaries per
     simulation and 78,587,000 M☉ of total star-forming mass, so the formation efficiency is
     still possible.
  2. Legacy text files, not HDF5: ask a co-lead before Task 5.
  3. One metallicity (Z = 0.0142), 19 variations: fixed-metallicity dataset, no Task 9.
