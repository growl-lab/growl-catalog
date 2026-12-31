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

### 2026-12-31 (Lucas): Task 5 column mapping and verification

- Converted the two COMPAS CSV files for each of the ten
  submodels into HDF5 using a local Python script, preserving
  the original column names, units and parsed values.
- Generated `data_headers.csv` and `column_mapping.md` using
  growl-tools v0.1.0 (standard columns 0.2-draft).
- Confirmed that all ten submodels contain the same 54 columns
  (13 DCO columns and 41 supernova columns), all recognized
  by the GROWL standard column list.
- Investigated the Boolean sanity-check warning and verified
  the consistency of unbound orbital parameters across all
  ten submodels.
- Initial binary parameters, metallicity columns and complete
  evolutionary histories remain unavailable.
- Pending mentor confirmation of the CSV-to-HDF5 conversion
  approach and treatment of missing metallicity in Task 6.
