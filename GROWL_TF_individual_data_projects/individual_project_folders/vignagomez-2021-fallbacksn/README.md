# vignagomez-2021-fallbacksn: Vigna-Gómez et al. (2021), "Fallback supernova assembly of heavy binary neutron stars and light black hole–neutron star pairs"

Please read [Before you start](#before-you-start) first: the COMPAS data in this record are not
described in the paper, and the files are large.

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `vignagomez-2021-fallbacksn` |
| **Nickname** | TBD |
| **Student(s) assigned** | Saanika Kulkarni |
| **Checklist issue** | [#65](https://github.com/growl-lab/growl-catalog/issues/65) |
| **Discord channel** for this dataset | `#ind-vignagomez-2021-fallbacksn-saanika` |
| **Dataset authors** (who made and published the simulation) | Alejandro Vigna-Gómez, David R. Aguilera-Dena, Reinhold Willcox (Zenodo record) |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 4682798](https://zenodo.org/records/4682798), [doi:10.5281/zenodo.4682798](https://doi.org/10.5281/zenodo.4682798) (2021, CC-BY 4.0). Five HDF5 files, one per metallicity, 13.6–14.0 GB each (about 69 GB in total) |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | Vigna-Gómez et al. (2021), ApJL 920, L17, [doi:10.3847/2041-8213/ac2903](https://doi.org/10.3847/2041-8213/ac2903), [arXiv:2106.12381](https://arxiv.org/abs/2106.12381). The paper does **not** describe the COMPAS runs (see caveat 1) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) | |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | COMPAS v02.19.01 (from `Run_Details_COMPAS` on Zenodo) |
| **Publicly available code** (authors' GitHub, post-processing scripts) | [aldobatta/fallback-supernova](https://github.com/aldobatta/fallback-supernova), [avigna/heavy-BinaryNeutronStars](https://github.com/avigna/heavy-BinaryNeutronStars) (listed on Zenodo; not yet checked) |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | In each HDF5 file (group `Run_Details`, 25 rows, one per batch) and as a separate text file `Run_Details_COMPAS` (one batch of the Z = 0.0001 run) |
| **Submodels** (how many; which is the fiducial model, if any; details in [`submodels.md`](submodels.md)) | One model at 5 metallicities: Z = 0.0001, 0.001, 0.01, 0.0142 and 0.02 |
| **Notes** (what is verified, what still needs checking) | Fixed-metallicity dataset. Groups checked remotely in the Z = 0.0001 file (2026-12-09), see caveat 3 |

## Before you start

Floor looked through this record before it was assigned (2026-12-09). It is a good dataset for
GROWL, with complete COMPAS output, but it has a few special cases. Please read this section, and
ask on Discord if anything is unclear.

### 1. The paper does not describe the COMPAS data

The paper is mainly about a supernova simulation of one binary (with MESA and GADGET). Alejandro
Vigna-Gómez confirmed to Floor (December 2026) that the COMPAS population in this record is not
presented in the paper itself, but that we can use it for the GROWL catalog. This means:

- we will **not be able to reproduce results from the paper** with these data, so in Task 4 there
  will be few or no figures to compare with (write that down, it is a useful result);
- the simulation settings have to come from the COMPAS version and the `Run_Details` (Tasks 2
  and 7), not from the paper. Record in `metadata_verification.md` that the source is
  `Run_Details`.

### 2. The initial conditions come from a grid file

`Run_Details` contains `grid = '/home/rwillcox/.../grid_0.csv'`. The initial masses, separations
(and possibly other values) were therefore read from a grid file, and the sampling settings in
`Run_Details` (for example `initial-mass-function`, `initial-mass-min = 8`, all marked
`DEFAULT_USED`) were probably **not** used. The grid file is not on Zenodo. In Task 7, please
determine the initial distributions from `BSE_System_Parameters` (for example histograms of
`Mass@ZAMS(1)`, the mass ratio and `SemiMajorAxis@ZAMS`), and ask on Discord before you use them
for the formation efficiency (Task 8).

### 3. It is big: plan your disk space

Each HDF5 file is 13.6–14.0 GB (about 69 GB for all five). What we checked in the Z = 0.0001 file:

| Group | Rows | Columns |
|---|---|---|
| `BSE_System_Parameters` | 10,000,000 | 149 |
| `BSE_Double_Compact_Objects` | 246,635 | 12 |
| `BSE_Common_Envelopes` | 4,908,022 | 73 |
| `BSE_Supernovae` | 5,691,123 | 32 |
| `Run_Details` | 25 (batches of 400,000 binaries) | 346 |

The DCO group is slim (12 columns: masses, stellar types, separation and eccentricity at DCO
formation, coalescence time, `Merges_Hubble_Time`, `SEED`, `Time`). Initial parameters have to be
matched from `BSE_System_Parameters` via `SEED`.

Start with one metallicity file and check your free disk space (`df -h .`) first. If your disk is
too small for all five, ask Floor on Discord for an external hard drive.

`MESA.zip` and `GADGET.zip` on the same record are the stellar and supernova models of the
paper; they are not needed for GROWL.

### 4. Only 5 fixed metallicities

Each file is a separate run of 10⁷ binaries at one fixed Z. With fewer than 6 metallicities, this
is a **fixed-metallicity dataset**: we do Tasks 1 to 8 (formation efficiencies and DCO properties
at the 5 metallicities), and it is not used for the cosmic merger rates (Task 9). Check with Floor
before you start Task 8.

## How to cite this dataset

If you use this dataset, give credit to the people who made it:

- **The data:** Vigna-Gómez, A., Aguilera-Dena, D. R., & Willcox, R. (2021). Dataset from:
  Fallback Supernova Assembly of Heavy Binary Neutron Stars and Light Black Hole-Neutron Star
  Pairs and the Common Stellar Ancestry of GW190425 and GW200115. Zenodo.
  [doi:10.5281/zenodo.4682798](https://doi.org/10.5281/zenodo.4682798)
- **The paper(s):** Vigna-Gómez, A., Schrøder, S. L., Ramirez-Ruiz, E., Aguilera-Dena, D. R.,
  Batta, A., Langer, N., & Willcox, R. (2021), ApJL 920, L17,
  [doi:10.3847/2041-8213/ac2903](https://doi.org/10.3847/2041-8213/ac2903),
  [arXiv:2106.12381](https://arxiv.org/abs/2106.12381)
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
