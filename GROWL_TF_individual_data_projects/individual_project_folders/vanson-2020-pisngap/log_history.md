# vanson-2020-pisngap: log history

The critical updates for this project, in one list, **oldest entry first**: assignments,
deliverables uploaded, results, decisions, next steps and open questions. Everyone (students and
mentors) writes in the same list. Informal discussion stays on Discord.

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

### 2026-12-22 (Floor): Task 1 completed
- In "Dataset at a glance": In "Simulation code and version," I put "Legacy COMPAS"
- In "Dataset at a glance": I added the "Methods paper of the simulation"
- In "Dataset at a glance": In "Paper(s) describing the data," I added the DOI link
- In, "How to cite this dataset," I put "NA" next to "The simulation code: " 
- In, "How to cite this dataset," I added a nickname. 
- I don't know what `pythonSubmit.py` is. It is written in the entry below this in the last line. 


### 2026-12-26 — Task 2 Completed
- Completed download_instructions.md 
- Checked all four HDF5 files and the archive in [running.ipynb](running.ipynb). No file contains a `Run_Details` or `Details` group.
- Recorded the per-model `pythonSubmit.py` settings in the [README](README.md#parameter-settings-check-task-24) since they include the parameter settings for the 4 hdf5 files I have. 
- There is no update to `run_details.csv`.

### 2027-01-02 — Task 2 review follow-up

- Updated steps 3 and 4 of [download_instructions.md](download_instructions.md) after [Floor’s review of PR #90](https://github.com/growl-lab/growl-catalog/pull/90#pullrequestreview-6562348614). Removed the template text, used the archive filename in the commands and added the MD5 checksum calculated from the downloaded archive.
- Removed the question about submitting the four `pythonSubmit.py` files from the [README](README.md#parameter-settings-check-task-24). 
