# grichener-2026-dnsbimodality: log history

The critical updates for this project, in one list, **oldest entry first**: assignments,
deliverables uploaded, results, decisions, next steps and open questions. Everyone (students and
mentors) writes in the same list. Informal discussion stays on Discord.

## Log


### 2026-12-09 (Floor): dataset added, with caveats

- Added Grichener, Disberg, Hirai & Mandel (2026), "On Bimodality in the Eccentricity
  Distribution of Galactic Double Neutron Stars"
  ([arXiv:2608.00174](https://arxiv.org/abs/2608.00174)). Data:
  [Zenodo 21651784](https://zenodo.org/records/21651784), COMPAS v03.27.01, CC-BY 4.0.
- Checked before assigning: the Zenodo link works; the dataset was not yet in the catalog; the
  zip has 10 model folders, each with `BSE_Double_Compact_Objects.csv` and `BSE_Supernovae.csv`
  (`MM_USSN_kick_0`: 51,096 DCOs).
- **Caveats** (details in the [README](README.md#before-you-start)):
  1. No `BSE_System_Parameters` and no initial parameters in the DCO file: N = 10⁶ per model and
     the initial distributions come from the COMPAS command on Zenodo.
  2. CSV, not HDF5: ask a co-lead before Task 5.
  3. One metallicity (Z = 0.0142): fixed-metallicity dataset, no Task 9.

### 2026-12-10 (Floor): dataset assigned to Lucas Chen

- Assigned this dataset to Lucas Chen.
- Next step: read the [caveats in the README](README.md#before-you-start) and start with Task 1.
  After downloading the data and a first check of what is in it, check in with Floor about asking
  Aldana Grichener for the full data files.


### 2026-12-23 (Lucas): Task 3 — submodel documentation

- Documented all ten submodels and their physical variations in
  [submodels.md](submodels.md), using Section 3.2, Appendix A, and
  the Zenodo description.
- Recorded model-specific COMPAS command-line options.
- Proposed `MM_USSN_kick_0` (M&M,0) as the fiducial model and
  retention of the original directory names as GROWL submodel names.
- Fiducial designation, submodel names, and short labels pending
  mentor confirmation.

### 2026-12-31 (Lucas): Task 7 metadata verification

- Checked the initial-condition entries in the Pop Synth
  Ledger (commit `39d456e`, 2026-11-25) against the paper
  and Zenodo configuration.
- Confirmed agreement for the documented initial sampling
  parameters. Direct verification of initial parameter
  ranges is not possible because the ZAMS columns and
  `Run_Details` are absent from the available data.
- Identified additional discrepancies concerning the paper
  version, number of submodels, USSN kick variations, DCO
  populations and statistical significance of the apparent
  eccentricity bimodality.
- Documented findings and proposed corrections in
  `metadata_verification.md`.
- The minimum-secondary-mass setting for COMPAS v03.27.01,
  binary fraction and entries marked for student verification
  remain to be confirmed.
