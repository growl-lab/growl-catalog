# vanson-2022-nopeaks: van Son et al. (2022), "No peaks without valleys"

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `vanson-2022-nopeaks` |
| **Nickname** | TBD |
| **Student(s) assigned** | Maryam Ahsan (both parts) |
| **Checklist issue** | [#37](https://github.com/growl-lab/growl-catalog/issues/37) |
| **Discord channel** for this dataset | indvidual-maryam-vanson-2022-nopeaks |
| **Dataset authors** (who made and published the simulation) | L. van Son, S. de Mink, M. Renzo, S. Justham, E. Zapartas, K. Breivik, T. Callister, W. Farr, and C. Conroy |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 7080725](https://zenodo.org/records/7080725) (part 1, 13 submodels) and [Zenodo 7080164](https://zenodo.org/records/7080164) (part 2, 12 submodels incl. fiducial). |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | van Son et al. (2022), ApJ 940, 184, [doi:10.3847/1538-4357/ac9b0a](https://iopscience.iop.org/article/10.3847/1538-4357/ac9b0a), [arXiv:2209.13609](https://arxiv.org/abs/2209.13609) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) | van Son et al. (2022), ApJ 931, 17, [doi:10.3847/1538-4357/ac64a3](https://iopscience.iop.org/article/10.3847/1538-4357/ac64a3), [arXiv:2110.1634v2](https://arxiv.org/abs/2110.1634v2) (main methods, cited in paper) <br> van Son et al. (2023), ApJ 948, 105, [10.3847/1538-4357/acbf51](https://iopscience.iop.org/article/10.3847/1538-4357/acbf51), [arXiv:2209.03385](https://arxiv.org/abs/2209.03385) (for FastCosmicIntegration.py setting; cited on Zenodo) |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | COMPAS v02.26.03 (Zenodo version field; the text says 'v02.26') |
| **Publicly available code** (authors' GitHub, post-processing scripts) | <https://github.com/LiekeVanSon/LowMBH_and_StableChannel> |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | No (verified by reading part 1 and part 2 (fiducial) files). Only 3 groups: `BSE_Double_Compact_Objects`, `BSE_RLOF` and a Rates group (no Run_Details, no `BSE_System_Parameters`) |
| **Submodels** (how many; which is the fiducial model; details in [`submodels.md`](submodels.md)) | 25, `faccFIXEDbeta0_5zetaHG6_0RemMassFRYER2012SNDELAYED` is the fiducial model |
| **Notes** (what is verified, what still needs checking) | 25 submodels of 1e7 binaries each, STROOPWAFEL weights. Files are stripped down. |

## How to cite this dataset

If you use this dataset, give credit to the people who made it:

- **The data:**  L. van Son, S. de Mink, M. Renzo, S. Justham, E. Zapartas, K. Breivik, T. Callister, W. Farr, & C. Conroy. (2022). Dataset 1of 2: No peaks without valleys: The stable mass transfer channel for gravitational-wave sources in light of the neutron star-black hole mass gap. https://doi.org/10.5281/zenodo.7080725 ; L. van Son, S. de Mink, M. Renzo, S. Justham, E. Zapartas, K. Breivik, T. Callister, W. Farr, & C. Conroy. (2022). Dataset 2 of 2: No peaks without valleys: The stable mass transfer channel for gravitational-wave sources in light of the neutron star-black hole mass gap. https://doi.org/10.5281/zenodo.7080164
- **The paper(s):** [L. A. C. van Son et al. 2022, ApJ 931, 17](https://scixplorer.org/abs/2022ApJ...940..184V/abstract)
- **The methods paper(s):** [L. A. C. van Son et al. 2022, ApJ 940, 184](https://scixplorer.org/abs/2022ApJ...931...17V/abstract) and [L. A. C. van Son et al. 2023, ApJ 948, 105](https://scixplorer.org/abs/2023ApJ...948..105V/abstract)
- **The simulation code:** [COMPAS: Team COMPAS 2022, ApJS 258, 34](https://scixplorer.org/abs/2022ApJS..258...34R/abstract?fromADS=true&ads_compat=1)

BibTeX:

```
@dataset{vanson_2022_nopeaks_part1,
  author       = {L. van Son and
                  S. de Mink and
                  M. Renzo and
                  S. Justham and
                  E. Zapartas and
                  K. Breivik and
                  T. Callister and
                  W. Farr and
                  C. Conroy},
  title        = {Dataset 1 of 2: No peaks without valleys: The stable mass transfer channel for gravitational-wave sources in
                  light of the neutron star-black hole mass gap.},
  month        = sep,
  year         = 2022,
  publisher    = {Zenodo},
  version      = {v02.26.03},
  doi          = {10.5281/zenodo.7080725},
  url          = {https://doi.org/10.5281/zenodo.7080725},
}

@dataset{vanson_2022_nopeaks_part1,
  author       = {L. van Son and
                  S. de Mink and
                  M. Renzo and
                  S. Justham and
                  E. Zapartas and
                  K. Breivik and
                  T. Callister and
                  W. Farr and
                  C. Conroy},
  title        = {Dataset 2 of 2: No peaks without valleys: The stable mass transfer channel for gravitational-wave sources in
                  light of the neutron star-black hole mass gap.},
  month        = sep,
  year         = 2022,
  publisher    = {Zenodo},
  version      = {v02.26.03},
  doi          = {10.5281/zenodo.7080164},
  url          = {https://doi.org/10.5281/zenodo.7080164},
}

@ARTICLE{vanson_2022_nopeaks,
       author = {{van Son}, L.~A.~C. and {de Mink}, S.~E. and {Renzo}, M. and {Justham}, S. and {Zapartas}, E. and {Breivik}, K. and {Callister}, T. and {Farr}, W.~M. and {Conroy}, C.},
        title = "{No Peaks without Valleys: The Stable Mass Transfer Channel for Gravitational-wave Sources in Light of the Neutron Star-Black Hole Mass Gap}",
      journal = {\apj},
     keywords = {Stellar mass black holes, Supernova remnants, Gravitational wave sources, Gravitational waves, Interacting binary stars, Astrophysics - High Energy Astrophysical Phenomena},
         year = 2022,
        month = dec,
       volume = {940},
       number = {2},
          eid = {184},
        pages = {184},
          doi = {10.3847/1538-4357/ac9b0a},
archivePrefix = {arXiv},
       eprint = {2209.13609},
 primaryClass = {astro-ph.HE},
       adsurl = {https://scixplorer.org/abs/2022ApJ...940..184V},
      adsnote = {Provided by the SAO/NASA Astrophysics Data System}
}

@ARTICLE{vanson_2022_weightymatter,
       author = {{van Son}, L.~A.~C. and {de Mink}, S.~E. and {Callister}, T. and {Justham}, S. and {Renzo}, M. and {Wagg}, T. and {Broekgaarden}, F.~S. and {Kummer}, F. and {Pakmor}, R. and {Mandel}, I.},
        title = "{The Redshift Evolution of the Binary Black Hole Merger Rate: A Weighty Matter}",
      journal = {\apj},
     keywords = {Stellar mass black holes, Gravitational wave sources, Close binary stars, Stellar evolution, Astrophysical black holes, Astrophysics - High Energy Astrophysical Phenomena, Astrophysics - Astrophysics of Galaxies, General Relativity and Quantum Cosmology},
         year = 2022,
        month = may,
       volume = {931},
       number = {1},
          eid = {17},
        pages = {17},
          doi = {10.3847/1538-4357/ac64a3},
archivePrefix = {arXiv},
       eprint = {2110.01634},
 primaryClass = {astro-ph.HE},
       adsurl = {https://scixplorer.org/abs/2022ApJ...931...17V},
      adsnote = {Provided by the SAO/NASA Astrophysics Data System}
}

@ARTICLE{vanson_2023_fci,
       author = {{van Son}, L.~A.~C. and {de Mink}, S.~E. and {Chru{\'s}li{\'n}ska}, M. and {Conroy}, C. and {Pakmor}, R. and {Hernquist}, L.},
        title = "{The Locations of Features in the Mass Distribution of Merging Binary Black Holes Are Robust against Uncertainties in the Metallicity-dependent Cosmic Star Formation History}",
      journal = {\apj},
     keywords = {Star formation, Gravitational wave astronomy, Astrophysical black holes, Stellar mass black holes, Astrophysics - Astrophysics of Galaxies, Astrophysics - High Energy Astrophysical Phenomena, Astrophysics - Solar and Stellar Astrophysics},
         year = 2023,
        month = may,
       volume = {948},
       number = {2},
          eid = {105},
        pages = {105},
          doi = {10.3847/1538-4357/acbf51},
archivePrefix = {arXiv},
       eprint = {2209.03385},
 primaryClass = {astro-ph.GA},
       adsurl = {https://scixplorer.org/abs/2023ApJ...948..105V},
      adsnote = {Provided by the SAO/NASA Astrophysics Data System}
}

@ARTICLE{compas_methods,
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
```

## Files in this folder

| File | What it is | From task |
|---|---|---|
| [`README.md`](README.md) | This page: the critical details of the dataset | 1 |
| [`log_history.md`](log_history.md) | The critical updates for this project, oldest first | all |
| [`download_instructions.md`](download_instructions.md) | Exactly how to download the data | 2 |
| `run_details.csv` | ❌ The simulation's parameter settings (`option,value`) | 2 |
| [`submodels.md`] (submodels.md) | The submodels, the fiducial model, and their GROWL names | 3 |
| `paper_summary.md` | Summary of the paper, and the figures we can reproduce with the data | 4 |
| `data_headers.csv` | Every group and column in the data file (generated by `growl-check-columns`) | 5 |
| `column_mapping.md` | How the columns map onto the GROWL standard columns (generated, then completed) | 5 |
| `standardization_report.md` | What was converted to the GROWL standard format, and the checks (generated by `growl-standardize`) | 6 |
| `metadata_verification.md` | Check of the metadata table: initial conditions, and the entries marked for verification | 7 |
| `formation_efficiency.md` | The formation efficiencies, with the sampling setup and a comparison with the paper | 8 |
| `merger_rates.md` | The merger rate densities, with the star formation history and a comparison with the paper | 9 |

## Getting started

1. **Read the [task force README](../../README.md)** first: the three rules, and how to submit
   your work with a pull request.
2. **Your tasks** are in [`tasks/`](../../tasks/). Each task
   says which file to deliver; templates for those files are in
   [`template_dataset_folder/`](../../template_dataset_folder/).
3. **Record critical updates in [`log_history.md`](log_history.md)**: results, deliverables you
   uploaded, decisions, open questions. Informal discussion stays on Discord.
4. **Never upload data** (`.h5`, `.zip`, `.tar.gz`, large tables). The data stays on your own
   machine; only notes and small text files go in this folder.
5. **Ask questions** on Discord (your dataset channel or the shared "individual projects" channel)
   and bring results to the hands-on sessions, even small or half-finished ones.
