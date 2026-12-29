# grichener-2026-dnsbimodality: Grichener et al. (2026), "On bimodality in the eccentricity distribution of Galactic double neutron stars"

Please read [Before you start](#before-you-start) first: the data contain only the double compact
objects and the supernovae, as CSV files, at one metallicity.

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `grichener-2026-dnsbimodality` |
| **Nickname** | TBD |
| **Student(s) assigned** | Lucas Chen |
| **Checklist issue** | [#60](https://github.com/growl-lab/growl-catalog/issues/60) |
| **Discord channel** for this dataset | `#ind-grichener-2026-dnsbimodality` |
| **Dataset authors** (who made and published the simulation) | Aldana Grichener, Paul Disberg, Ryosuke Hirai, Ilya Mandel (Zenodo record and published paper) |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo V2: 24169339](https://zenodo.org/records/24169339), [doi:10.5281/zenodo.24169339](https://doi.org/10.5281/zenodo.24169339) (2026, CC-BY 4.0). V2 downloaded: `EccentricityBimodality.zip` (1.6 GB; about 5.9 GB unzipped). V1 additionally includes `DNS_properties_updated.txt` (the observed DNSs of Table 1 in the paper). Published simulation archive MD5 checksums match between V1 and V2 (indicating identical simulation archives). |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | Grichener, Disberg, Hirai & Mandel (2026), _On Bimodality in the Eccentricity Distribution of Galactic Double Neutron Stars_, ApJ, 1013, 24 ([arXiv:2608.00174](https://arxiv.org/pdf/2608.00174), revised November 10, 2026; [doi:10.3847/1538-4357/aebf5e](https://doi.org/10.3847/1538-4357/aebf5e), published December 2, 2026; [published PDF](https://iopscience.iop.org/article/10.3847/1538-4357/aebf5e/pdf)). |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) | Team COMPAS: Riley et al. (2022), _Rapid Stellar and Binary Population Synthesis with COMPAS_, ApJS, 258, 34 ([arXiv:2109.10352](https://arxiv.org/pdf/2109.10352); [doi:10.3847/1538-4365/ac416c](https://doi.org/10.3847/1538-4365/ac416c)); Team COMPAS: Mandel et al. (2025), _Rapid Stellar and Binary Population Synthesis with COMPAS: Methods Paper II_, ApJS, 280, 43 ([arXiv:2506.02316](https://arxiv.org/pdf/2506.02316); [doi:10.3847/1538-4365/adf8d0](https://doi.org/10.3847/1538-4365/adf8d0)). |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | COMPAS v03.27.01 (from Zenodo description and the paper) |
| **Publicly available code** (authors' GitHub, post-processing scripts) | Check: we will have to find this / check how useful this is |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | No `Run_Details` file included. The Zenodo description provides the COMPAS command-line options for each model, with other parameters set to the v03.27.01 defaults (see caveat 3). Full run settings to be requested in consultation with Floor.|
| **Submodels** (how many; which is the fiducial model, if any; details in [`submodels.md`](submodels.md)) | 10: `MM_USSN_kick_0` (the main illustrative model, "M&M,0"; Section III.2 of the paper), `MM_normal`, `Fryer`, `Fryer_USSN_kick_0`, and `MM_USSN_kick_5`, `_10`, `_20`, `_30`, `_40`, `_50` |
| **Notes** (what is verified, what still needs checking) | Fixed-metallicity dataset (Z = 0.0142 only). Zip contents checked remotely on 2026-12-09 and directory structure verified locally on 2026-12-22 (see caveats 1 and 4). |

Start with the [task force README](../../README.md): tasks, rules, how to submit, and [using LLMs](../../README.md#using-llms).

## Before you start

Floor looked through this record before it was assigned (2026-12-09). Please read this section,
and ask on Discord if anything is unclear. This dataset is separate from
[`grichener-2023-coremergers`](../grichener-2023-coremergers/) (same first author, different
paper and runs).

### 1. Only DCOs and supernovae, no file of all simulated binaries

Each model folder in the zip contains only two CSV files (see the table below). One of the first
steps should actually be for us to reach out to Aldana to see if she can send over the full
datafiles. Please check in with Floor about this (after downloading the dataset and doing a first
check of what is in there).

| File | Size per model (unzipped) | Contents |
|---|---|---|
| `BSE_Double_Compact_Objects.csv` | 0.6–11 MB | 13 columns: `SEED`, masses and stellar types, separation and eccentricity at DCO formation, `Coalescence_Time`, `Time`, `Merges_Hubble_Time`, `Recycled_NS(1)`, `Recycled_NS(2)`, `Record_Type` |
| `BSE_Supernovae.csv` | about 580 MB | One row per supernova (42 columns) |

In `MM_USSN_kick_0` we counted 51,096 DCOs: 45,619 BBH, 5,045 BHNS and 432 BNS. There is **no
`BSE_System_Parameters`**, so the initial masses, separations and metallicities of the binaries
are not in the data, and the DCO file has no initial parameters either. For the formation
efficiency (Task 8), the number of simulated binaries (10⁶ per model) and the initial
distributions come from the COMPAS command on Zenodo (caveat 3).

### 2. CSV, not HDF5

COMPAS CSV files have 3 header lines (data types, units, column names) and padded columns. The
GROWL scripts expect HDF5 files, so **ask a co-lead on Discord before Task 5** how to handle this
(the same question as for `grichener-2023-coremergers`).

### 3. The settings are in the Zenodo description

All models were run with COMPAS v03.27.01 and

```
./COMPAS --number-of-systems 1000000 --initial-mass-max 100 --mass-ratio-min 0.1 --semi-major-axis-min 0.1 --logfile-type CSV --random-seed 1744598622
```

with all other options at their v03.27.01 defaults, plus model-specific options (copy them from
the Zenodo description into `submodels.md` in Task 3). All models use the same random seed, so
the same initial binaries. In Task 7, look up the v03.27.01 defaults that matter for GROWL (the
IMF, the minimum primary mass, the separation and eccentricity distributions, the metallicity) in
the COMPAS documentation for that version.

### 4. One metallicity

The paper uses solar metallicity, Z☉ = 0.0142, for all models. This is a **fixed-metallicity
dataset**: we do Tasks 1 to 8 (at Z = 0.0142), and it is not used for the cosmic merger rates
(Task 9). Check with Floor before you start Task 8.

## How to cite this dataset

If you use this dataset, give credit to the people who made it:

- **The data:** Grichener, A., Disberg, P., Hirai, R., & Mandel, I. (2026). COMPAS Population
  Synthesis Data for "On Bimodality in the Eccentricity Distribution of Galactic Double Neutron
  Stars". Zenodo. [doi:10.5281/zenodo.24169339](https://doi.org/10.5281/zenodo.24169339)
- **The paper(s):** Grichener, A., Disberg, P., Hirai, R., & Mandel, I. (2026), ApJ, 1013, 24
  ([arXiv:2608.00174](https://arxiv.org/abs/2608.00174); [doi:10.3847/1538-4357/aebf5e](https://doi.org/10.3847/1538-4357/aebf5e)).
- **The simulation code:**
    - Team COMPAS: Riley et al. (2022), ApJS, 258, 34 ([arXiv:2109.10352](https://arxiv.org/abs/2109.10352); [doi:10.3847/1538-4365/ac416c](https://doi.org/10.3847/1538-4365/ac416c)).
    - Team COMPAS: Mandel et al. (2025), ApJS, 280, 43 ([arXiv:2506.02316](https://arxiv.org/abs/2506.02316); [doi:10.3847/1538-4365/adf8d0](https://doi.org/10.3847/1538-4365/adf8d0)).

BibTeX:

```bibtex
@dataset{grichener_2026_24169339,
  author       = {Grichener, Aldana and
                  Disberg, Paul and
                  Hirai, Ryosuke and
                  Mandel, Ilya},
  title        = {COMPAS Population Synthesis Data for "On
                   Bimodality in the Eccentricity Distribution of
                   Galactic Double Neutron Stars"
                  },
  month        = nov,
  year         = 2026,
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24169339},
  url          = {https://doi.org/10.5281/zenodo.24169339},
}

@ARTICLE{2026ApJ..1013...24G,
       author = {{Grichener}, Aldana and {Disberg}, Paul and {Hirai}, Ryosuke and {Mandel}, Ilya},
        title = "{On Bimodality in the Eccentricity Distribution of Galactic Double Neutron Stars}",
      journal = {\apj},
     keywords = {Neutron stars, Gravitational waves, Core-collapse supernovae, Pulsars, Solar and Stellar Astrophysics, Astrophysics of Galaxies, High Energy Astrophysical Phenomena},
         year = 2026,
        month = dec,
       volume = {1013},
       number = {1},
          eid = {24},
        pages = {24},
          doi = {10.3847/1538-4357/aebf5e},
archivePrefix = {arXiv},
       eprint = {2608.00174},
 primaryClass = {astro-ph.SR},
       adsurl = {https://scixplorer.org/abs/2026ApJ..1013...24G},
      adsnote = {Provided by the SAO/NASA Astrophysics Data System}
}

@ARTICLE{2022ApJS..258...34R,
       author = {{Team Compas} and {Riley}, Jeff and {Agrawal}, Poojan and {Barrett}, Jim W. and {Boyett}, Kristan N.~K. and {Broekgaarden}, Floor S. and {Chattopadhyay}, Debatri and {Gaebel}, Sebastian M. and {Gittins}, Fabian and {Hirai}, Ryosuke and et al.},
        title = "{Rapid Stellar and Binary Population Synthesis with COMPAS}",
      journal = {\apjs},
     keywords = {Stellar populations, Binary stars, Neutron stars, Black holes, Astrophysics - Instrumentation and Methods for Astrophysics, Astrophysics - High Energy Astrophysical Phenomena, Astrophysics - Solar and Stellar Astrophysics},
         year = 2022,
        month = feb,
       volume = {258},
       number = {2},
          eid = {34},
        pages = {34},
          doi = {10.3847/1538-4365/ac416c},
archivePrefix = {arXiv},
       eprint = {2109.10352},
 primaryClass = {astro-ph.IM},
       adsurl = {https://scixplorer.org/abs/2022ApJS..258...34R},
      adsnote = {Provided by the SAO/NASA Astrophysics Data System}
}

@ARTICLE{2025ApJS..280...43T,
       author = {{Team Compas} and {Mandel}, Ilya and {Riley}, Jeff and {Boesky}, Adam and {Br{\v{c}}ek}, Adam and {Hirai}, Ryosuke and {Kapil}, Veome and {Lau}, Mike Y.~M. and {Merritt}, Jd and {Rodr{\'\i}guez-Segovia}, Nicol{\'a}s and et al.},
        title = "{Rapid Stellar and Binary Population Synthesis with COMPAS: Methods Paper II}",
      journal = {\apjs},
     keywords = {Binary stars, Stellar populations, Stellar evolution, Stellar evolutionary models, Stellar remnants, Solar and Stellar Astrophysics, High Energy Astrophysical Phenomena, Instrumentation and Methods for Astrophysics},
         year = 2025,
        month = sep,
       volume = {280},
       number = {1},
          eid = {43},
        pages = {43},
          doi = {10.3847/1538-4365/adf8d0},
archivePrefix = {arXiv},
       eprint = {2506.02316},
 primaryClass = {astro-ph.SR},
       adsurl = {https://scixplorer.org/abs/2025ApJS..280...43T},
      adsnote = {Provided by the SAO/NASA Astrophysics Data System}
}
```
