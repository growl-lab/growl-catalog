# vanson-2020-pisngap: log history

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

- Added van Son et al. (2020), "Polluting the pair-instability mass gap for binary black holes
  through super-Eddington accretion in isolated binaries", ApJ 897, 100
  ([arXiv:2004.05187](https://arxiv.org/abs/2004.05187)). Data:
  [Zenodo 3871801](https://zenodo.org/records/3871801), legacy COMPAS, CC-BY 4.0.
- Checked before assigning: the Zenodo link works; the dataset was not yet in the catalog; the
  archive matches the Zenodo checksum and unpacks into 4 models, each with `systems` (about 10⁶
  binaries, with STROOPWAFEL `weight`), `doubleCompactObjects` and `commonEnvelopes`.
- **Caveats** (details in the [README](README.md#before-you-start)):
  1. STROOPWAFEL weights: use them for all rates and distributions.
  2. Primary masses 20–150 M☉: BBHs are well sampled, BNSs and BHNSs are not.
  3. One metallicity (Z = 0.001): fixed-metallicity dataset, no Task 9.
  4. COMPAS version not stated; settings in `pythonSubmit.py`.

### 2026-12-10 (Floor): dataset assigned to Gurchit Singh

- Assigned this dataset to Gurchit Singh.
- Next step: start with Task 1, and read the [caveats in the README](README.md#before-you-start)
  first.
