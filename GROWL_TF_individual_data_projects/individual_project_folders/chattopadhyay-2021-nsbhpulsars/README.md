# chattopadhyay-2021-nsbhpulsars: Chattopadhyay et al. (2021), "Modelling neutron star–black hole binaries: future pulsar surveys and gravitational wave detectors"

Please read [Before you start](#before-you-start) first: the archives are large and contain a very
large pulsar file that GROWL does not need.

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `chattopadhyay-2021-nsbhpulsars` |
| **Nickname** | TBD |
| **Student(s) assigned** | |
| **Checklist issue** | |
| **Discord channel** for this dataset | |
| **Dataset authors** (who made and published the simulation) | Debatri Chattopadhyay, Simon Stevenson, Jarrod Hurley, Matthew Bailes, Floor Broekgaarden (Zenodo record) |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 4659385](https://zenodo.org/records/4659385), [doi:10.5281/zenodo.4659385](https://doi.org/10.5281/zenodo.4659385) (2021, CC-BY 4.0): 10 `.tar.gz` archives, one per model, 3.8–6.5 GB each (about 46 GB in total) |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | Chattopadhyay et al. (2021), MNRAS, [arXiv:2011.13503](https://arxiv.org/abs/2011.13503) (add the published reference in Task 1) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) | |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | Legacy COMPAS with pulsar evolution (version not stated; check) |
| **Publicly available code** (authors' GitHub, post-processing scripts) | |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | None found; the settings are in the paper (Section 2 and Table 2) |
| **Submodels** (how many; which is the fiducial model, if any; details in [`submodels.md`](submodels.md)) | 10 archives: Fiducial, BHK_F, BHK_Z, CE_Z, CE_R, ZM_001, ZM_02, FDT_500, FDM_20, BMF_FL (see caveat 3) |
| **Notes** (what is verified, what still needs checking) | Fixed-metallicity dataset: Z = 0.0142, with one model each at 0.001 and 0.02 |

## Before you start

Floor looked through this record before it was assigned (2026-12-09). Please read this section,
and ask on Discord if anything is unclear.

### 1. What is in each archive

According to the Zenodo `README`, each archive contains one folder per model with:

| File | Needed for GROWL? |
|---|---|
| `allSystems.dat` (initial properties of every simulated binary) | **Yes** |
| `allDoubleCompactObjects.dat` | **Yes** |
| `allSupernovae.txt` | Useful, check with a co-lead |
| `allPulsarEvolution.txt` | **No**; in the Fiducial archive this file alone is about 19 GB unpacked |
| `allRuntimes.txt` | No |

You still need to download a whole archive, but you can unpack only the files you need, for
example:

```bash
tar xzf Fiducial.tar.gz Fiducial/allSystems.dat Fiducial/allDoubleCompactObjects.dat
```

Please check your free disk space (`df -h .`) first, and start with the Fiducial archive. If your
disk is too small, ask Floor on Discord for an external hard drive. The files are legacy COMPAS
text files, and the GROWL scripts expect HDF5 files, so **ask a co-lead on Discord before Task 5**
how to handle this.

### 2. Metallicities

From the paper (Table 2): all models are at Z = 0.0142, except ZM-001 (Z = 0.001) and ZM-02
(Z = 0.02). So there are 3 metallicities, but only the Fiducial physics is run at all three. This
is a **fixed-metallicity dataset**: we do Tasks 1 to 8, and it is not used for the cosmic merger
rates (Task 9). Check with Floor before you start Task 8.

### 3. The models on Zenodo and in the paper differ slightly

The paper (Table 2) has 11 models: Fiducial, BHK-Z, BHK-F, CE-P, CE-Z, ZM-001, ZM-02, FDT-500,
FDM-20, BMF-FL and RM-R. On Zenodo:

- CE-P has no archive: according to the Zenodo `README` it is the Fiducial model with the
  `OptimisticCE` flag applied;
- there is an archive `CE_R` that is not in the paper's list, and RM-R (the "rapid" remnant mass
  model) has no archive. Please check in Task 3 whether `CE_R` is RM-R;
- the Zenodo `README` mentions an "Upload_2" with a `Fiducial_massive` model (more binaries),
  which is not in this record. Floor will check whether it exists.

We might want to reach out to the authors to check in on the missing data. Please check in with
Floor before you contact them.

### 4. Initial conditions

From the paper (Section 2): 10⁷ binaries per model, primary masses 4–100 M☉ (Kroupa IMF),
separations flat in log between 0.1 and 1000 AU, circular orbits. Check these values in Task 7.

## How to cite this dataset

If you use this dataset, give credit to the people who made it:

- **The data:** Chattopadhyay, D., Stevenson, S., Hurley, J., Bailes, M., & Broekgaarden, F.
  (2021). Dataset from: Modelling Neutron Star-Black Hole Binaries: Future Pulsar Surveys and
  Gravitational Wave Detectors. Zenodo.
  [doi:10.5281/zenodo.4659385](https://doi.org/10.5281/zenodo.4659385)
- **The paper(s):** Chattopadhyay, D., Stevenson, S., Hurley, J. R., Bailes, M., & Broekgaarden,
  F. (2021), MNRAS, [arXiv:2011.13503](https://arxiv.org/abs/2011.13503)
- **The simulation code:**
  <!-- the methods paper of the code -->

BibTeX:

```bibtex
<!-- Zenodo record: "Export" → BibTeX. Papers: NASA ADS → "Export citation" → BibTeX. -->
```

## How to work on this dataset

Read the [task force README](../../README.md) first. Your tasks are in [`tasks/`](../../tasks/),
and the templates for every file you deliver are in
[`template_dataset_folder/`](../../template_dataset_folder/). Record critical updates in
[`log_history.md`](log_history.md), and never upload data files.
