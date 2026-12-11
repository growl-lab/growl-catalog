# mandel-2021-stochastic: Mandel et al. (2021), "Binary population synthesis with probabilistic remnant mass and kick prescriptions"

Please read [Before you start](#before-you-start) first.

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `mandel-2021-stochastic` |
| **Nickname** | TBD |
| **Student(s) assigned** | Naagaa Prachet Kadaba Pradeep |
| **Checklist issue** | [#63](https://github.com/growl-lab/growl-catalog/issues/63) |
| **Discord channel** for this dataset | `#ind-mandel-2021-stochastic` |
| **Dataset authors** (who made and published the simulation) | Ilya Mandel, Bernhard Müller, Jeff Riley, Selma E. de Mink, Alejandro Vigna-Gómez, Debatri Chattopadhyay (Zenodo record) |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 5154162](https://zenodo.org/records/5154162), [doi:10.5281/zenodo.5154162](https://doi.org/10.5281/zenodo.5154162) (2021, CC-BY 4.0): `COMPAS_Output_Zsolar.h5` and `COMPAS_Output_Z0.1solar.h5` (1.5 GB each). The same paper is also on [GWLandscape (publication 9)](https://gwlandscape.org.au/publication/Q29tcGFzUHVibGljYXRpb25Ob2RlOjk=/) |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | Mandel et al. (2021), MNRAS 500, 1380, [arXiv:2007.03890](https://arxiv.org/abs/2007.03890) ([ADS](https://ui.adsabs.harvard.edu/abs/2021MNRAS.500.1380M)) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) | |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | COMPAS v02.15.11 (from the paper's acknowledgements) |
| **Publicly available code** (authors' GitHub, post-processing scripts) | |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | Not in the file (checked 2026-12-09; v02.15.11 is older than v02.19.00); the settings are in the paper |
| **Submodels** (how many; which is the fiducial model, if any; details in [`submodels.md`](submodels.md)) | One model at 2 metallicities: Z☉ = 0.014 and 0.1 Z☉ |
| **Notes** (what is verified, what still needs checking) | Fixed-metallicity dataset. Groups checked remotely in the Z☉ file (2026-12-09), see caveat 2 |

## Before you start

Floor looked through this record before it was assigned (2026-12-09). It is a small, clean
dataset. Please read this section, and ask on Discord if anything is unclear.

### 1. Zenodo and GWLandscape

The paper's data are on Zenodo and on GWLandscape. We use the Zenodo record as the main source.
In Task 2, please check whether the GWLandscape files are the same (file names, sizes, number of
binaries), and record what you find in the log.

### 2. What is in the file

Groups in `COMPAS_Output_Zsolar.h5` (checked remotely on 2026-12-09; the group names are from
before COMPAS v02.19, without the `BSE_` prefix):

| Group | Rows | Columns |
|---|---|---|
| `SystemParameters` | 1,000,008 | 32 |
| `DoubleCompactObjects` | 41,972 | 14 |
| `CommonEnvelopes` | 509,770 | 73 |
| `RLOF` | 3,959,588 | 32 |
| `Supernovae` | 489,175 | 31 |

The paper says 1 million binaries per metallicity, but `SystemParameters` has 1,000,008 rows.
Please find out why in Task 5 (for example duplicated seeds, or a few extra binaries).

### 3. Two metallicities

The paper uses Z☉ = 0.014 (Asplund et al. 2009) and 0.1 Z☉. This is a **fixed-metallicity
dataset**: we do Tasks 1 to 8 (at the two metallicities), and it is not used for the cosmic merger
rates (Task 9). Check with Floor before you start Task 8.

### 4. Initial conditions

From the paper (Section 1): 10⁶ binaries per metallicity, primary masses between 5 and 150 M☉
(Kroupa IMF), a flat mass ratio, circular orbits with separations flat in log between 0.01 and
1000 au, representing about 9 × 10⁷ M☉ of total star formation at each metallicity. Check these
values in Task 7.

## How to cite this dataset

If you use this dataset, give credit to the people who made it:

- **The data:** Mandel, I., Müller, B., Riley, J., de Mink, S. E., Vigna-Gómez, A., &
  Chattopadhyay, D. (2021). Dataset from: Binary population synthesis with probabilistic remnant
  mass and kick prescriptions. Zenodo.
  [doi:10.5281/zenodo.5154162](https://doi.org/10.5281/zenodo.5154162)
- **The paper(s):** Mandel, I., Müller, B., Riley, J., de Mink, S. E., Vigna-Gómez, A., &
  Chattopadhyay, D. (2021), MNRAS 500, 1380, [arXiv:2007.03890](https://arxiv.org/abs/2007.03890)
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
