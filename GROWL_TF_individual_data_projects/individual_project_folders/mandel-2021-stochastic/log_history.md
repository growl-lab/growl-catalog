# mandel-2021-stochastic: log history

The critical updates for this project, in one list, **oldest entry first**: assignments,
deliverables uploaded, results, decisions, next steps and open questions. Everyone (students and
mentors) writes in the same list. Informal discussion stays on Discord.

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

### 2026-12-22 (Prachet): Task 1 Completed

- Filled the missing Methods Paper and Simulation Code in "Dataset at a Glance" 
- There is a related paper by the author cited in the primary paper that looks like a methods paper (not confirmed)
- There is no publicly available GitHub or code by the author

<br> </br>
------- **REVIEW BELOW IN FUTURE PULL REQUEST** --------

### 2026-12-25 (Prachet): Task 2 Completed

- Finished download_instructions.md with a completed download "recipe"
- There is no parameter settings file, and I have deleted the run_details.csv from my files