# chattopadhyay-2021-nsbhpulsars: log history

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

- Added Chattopadhyay et al. (2021), "Modelling Neutron Star-Black Hole Binaries: Future Pulsar
  Surveys and Gravitational Wave Detectors", MNRAS
  ([arXiv:2011.13503](https://arxiv.org/abs/2011.13503)). Data:
  [Zenodo 4659385](https://zenodo.org/records/4659385), legacy COMPAS, CC-BY 4.0.
- Checked before assigning: the Zenodo link works; the dataset was not yet in the catalog; the
  archives contain `allSystems.dat` and `allDoubleCompactObjects.dat` (Zenodo `README`; the
  Fiducial archive starts with a 19 GB `allPulsarEvolution.txt`).
- **Caveats** (details in the [README](README.md#before-you-start)):
  1. Large: 10 archives, about 46 GB in total; unpack only `allSystems.dat` and
     `allDoubleCompactObjects.dat`. Ask Floor for an external hard drive if needed.
  2. Legacy text files, not HDF5: ask a co-lead before Task 5.
  3. Z = 0.0142, with one model each at 0.001 and 0.02: fixed-metallicity dataset, no Task 9.
  4. The models on Zenodo and in the paper differ slightly (CE-P, CE_R vs RM-R, the missing
     "Upload_2").
