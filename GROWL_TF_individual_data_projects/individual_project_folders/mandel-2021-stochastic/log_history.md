# mandel-2021-stochastic: log history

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


### 2026-12-09 (Floor): dataset added

- Added Mandel et al. (2021), "Binary population synthesis with probabilistic remnant mass and
  kick prescriptions", MNRAS 500, 1380 ([arXiv:2007.03890](https://arxiv.org/abs/2007.03890)).
  Data: [Zenodo 5154162](https://zenodo.org/records/5154162), COMPAS v02.15.11, CC-BY 4.0. The
  same paper is also on GWLandscape (publication 9); Zenodo is the main source.
- Checked before assigning: the Zenodo link works; the dataset was not yet in the catalog;
  `COMPAS_Output_Zsolar.h5` contains `SystemParameters` (1,000,008 rows), `DoubleCompactObjects`,
  `CommonEnvelopes`, `RLOF` and `Supernovae`, and no `Run_Details`.
- **Caveats** (details in the [README](README.md#before-you-start)):
  1. Two metallicities (Z☉ = 0.014 and 0.1 Z☉): fixed-metallicity dataset, no Task 9.
  2. Check whether the GWLandscape files are the same as the Zenodo files.
  3. `SystemParameters` has 8 rows more than the 10⁶ binaries in the paper; find out why.

### 2026-12-10 (Floor): dataset assigned to Naagaa Prachet Kadaba Pradeep

- Assigned this dataset to Naagaa Prachet Kadaba Pradeep.
- Next step: read the [caveats in the README](README.md#before-you-start) and start with Task 1.
