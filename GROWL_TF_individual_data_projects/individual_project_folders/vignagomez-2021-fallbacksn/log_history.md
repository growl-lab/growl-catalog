# vignagomez-2021-fallbacksn: log history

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

- Added the COMPAS data of Vigna-Gómez et al. (2021), ApJL 920, L17
  ([arXiv:2106.12381](https://arxiv.org/abs/2106.12381)). Data:
  [Zenodo 4682798](https://zenodo.org/records/4682798), COMPAS v02.19.01, CC-BY 4.0.
- Checked before assigning: the Zenodo link works; the dataset was not yet in the catalog; the
  COMPAS version is v02.19.01 (`Run_Details_COMPAS`); the Z = 0.0001 file contains
  `BSE_System_Parameters` (10⁷ binaries), `BSE_Double_Compact_Objects`, `BSE_Common_Envelopes`,
  `BSE_Supernovae` and `Run_Details`.
- **Caveats** (details in the [README](README.md#before-you-start)):
  1. The paper does not describe the COMPAS data (confirmed by Alejandro Vigna-Gómez). We can use
     the data, but cannot reproduce results from the paper; settings come from `Run_Details`.
  2. Initial conditions were read from a grid file that is not on Zenodo; determine the initial
     distributions from the data.
  3. Large: 5 files of about 14 GB (69 GB in total). Ask Floor for an external hard drive if needed.
  4. 5 fixed metallicities (0.0001, 0.001, 0.01, 0.0142, 0.02): fixed-metallicity dataset, no
     Task 9.

### 2026-12-10 (Floor): dataset assigned to Saanika Kulkarni

- Assigned this dataset to Saanika Kulkarni.
- Next step: read the [caveats in the README](README.md#before-you-start) and start with Task 1.
  Check your free disk space before downloading (5 files of about 14 GB each).
