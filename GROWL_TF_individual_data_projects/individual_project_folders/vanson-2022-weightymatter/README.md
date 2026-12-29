# vanson-2022-weightymatter: van Son et al. (2022), "The redshift evolution of the BBH merger rate: a weighty matter"

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `vanson-2022-weightymatter` |
| **Nickname** | TBD |
| **Student(s) assigned** | Tanmoy Bhowmik |
| **Checklist issue** | [#38](https://github.com/growl-lab/growl-catalog/issues/38) |
| **Discord channel** for this dataset |`individual-tanmoy-bhowmik-weighty-matter` channel   |
| **Dataset authors** (who made and published the simulation) |van Son, L. A. C., de Mink, S. E., Callister, T., Justham, S., Renzo, M., Wagg, T., Broekgaarden, F. S., Kummer, F., Pakmor, R., & Mandel, I.  |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 5544170](https://zenodo.org/records/5544170), DOI [10.5281/zenodo.5544170](https://doi.org/10.5281/zenodo.5544170), v1 (published 2021-10-01), CC BY 4.0. `COMPAS_Output_wRates.tar.gz` (8.1 GB, md5 `d121f3842b24905c8f32420d5794df86`); the archive contains a file named `COMPAS_Output_wWeights.h5` |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | van Son et al. (2022), ApJ 931, 17, [doi:10.3847/1538-4357/ac64a3](https://doi.org/10.3847/1538-4357/ac64a3), [arXiv:2110.01634](https://arxiv.org/abs/2110.01634) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) | Team COMPAS: Riley et al. (2022), ApJS 258, 34, [doi:10.3847/1538-4365/ac416c](https://doi.org/10.3847/1538-4365/ac416c), [arXiv PDF](https://arxiv.org/pdf/2109.10352). Sampling: STROOPWAFEL, Broekgaarden et al. (2019), [https://doi.org/10.1093/mnras/stz2558](https://doi.org/10.1093/mnras/stz2558), [arXiv PDF](https://arxiv.org/pdf/1905.00910) |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | COMPAS v02.19.04 (from the file's `Details` group and the paper) |
| **Publicly available code** (authors' GitHub, post-processing scripts) |  <https://github.com/LiekeVanSon/RedshiftEvolution_BBHMergers_WeightyMatter>. Simulation code: <https://github.com/TeamCOMPAS/COMPAS>. Sampler: <https://github.com/lokiysh/stroopwafel> |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | Only four group present: `DoubleCompactObjects`, `Details`, `SystemParameters`, plus the rate groups (9Rates_mu00.025_muz-0.05_alpha-1.77_sigma01.125_sigmaz0.05_zBinned, Rates_mu00.035_muz-0.23_alpha0.0_sigma00.39_sigmaz0.0). |
| **Submodels** (how many; which is the fiducial model; details in [`submodels.md`](submodels.md)) | One binary-physics model (the fiducial). The file has rates for two metallicity-dependent star formation histories, S(Z,z), in three groups. The physics variations in the paper's Appendix F are from ([Zenodo 5651073](https://zenodo.org/record/5651073)) and are not part of this dataset: 20 models (one fiducial and 19 variations)|
| **Notes** (what is verified, what still needs checking) | NOT the tutorial file (that is Zenodo 7612755, [`vanson-2023-sfrd`](../vanson-2023-sfrd/)): a different simulation, see below. One fiducial model, 10⁷ binaries, STROOPWAFEL. **To check:** paper settings against `Details`; our rates against the paper |

Start with the [task force README](../../README.md): tasks, rules, how to submit, and [using LLMs](../../README.md#using-llms).
 
## How to cite this dataset
 
If you use this dataset, give credit to the people who made it:
 
- **The data:** L. A. C. van Son, S. E. de Mink, T. Callister, S. Justham, M. Renzo, T. Wagg, F. S. Broekgaarden, F. Kummer, R. Pakmor, & I. Mandel. (2021). Dataset from: The redshift evolution of the binary black hole merger rate: a weighty matter. https://doi.org/10.5281/zenodo.5544170
- **The paper(s):** [van Son et al. 2022, ApJ 931, 17](https://scixplorer.org/abs/2022ApJ...931...17V/abstract)
- **The methods paper(s):** [Broekgaarden et al. 2019, MNRAS 490, 5228](https://scixplorer.org/abs/2019MNRAS.490.5228B/abstract) (STROOPWAFEL)
- **The simulation code:** [COMPAS: Team COMPAS 2022, ApJS 258, 34](https://scixplorer.org/abs/2022ApJS..258...34R/abstract)
 
BibTeX:
 
```
@dataset{vanson_2021_weightymatter_data,
  author    = {van Son, L. A. C. and de Mink, S. E. and Callister, T. and Justham, S. and Renzo, M. and Wagg, T. and Broekgaarden, F. S. and Kummer, F. and Pakmor, R. and Mandel, I.},
  title     = {Dataset from: The redshift evolution of the binary black hole merger rate: a weighty matter},
  year      = {2021},
  publisher = {Zenodo},
  version   = {v1},
  doi       = {10.5281/zenodo.5544170},
  url       = {https://doi.org/10.5281/zenodo.5544170}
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
 
@ARTICLE{broekgaarden_2019_stroopwafel,
       author = {{Broekgaarden}, Floor S. and others},
        title = "{STROOPWAFEL: simulating rare outcomes from astrophysical populations, with application to gravitational-wave sources}",
      journal = {\mnras},
         year = 2019,
       volume = {490},
       number = {4},
        pages = {5228-5248},
          doi = {10.1093/mnras/stz2558},
archivePrefix = {arXiv},
       eprint = {1905.00910},
       adsurl = {https://scixplorer.org/abs/2019MNRAS.490.5228B}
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
| `download_instructions.md` | Exactly how to download the data | 2 |
| `run_details.csv` | The simulation's parameter settings (`option,value`) | 2 |
| `submodels.md` | The submodels, the fiducial model, and their GROWL names | 3 |
| `paper_summary.md` | Summary of the paper, and the figures we can reproduce with the data | 4 |
| `data_headers.csv` | Every group and column in the data file (generated by `growl-check-columns`) | 5 |
| `column_mapping.md` | How the columns map onto the GROWL standard columns (generated, then completed) | 5 |
| `standardization_report.md` | What was converted to the GROWL standard format, and the checks (generated by `growl-standardize`) | 6 |
| `metadata_verification.md` | Check of the metadata table: initial conditions, and the entries marked for verification | 7 |
| `formation_efficiency.md` | The formation efficiencies, with the sampling setup and a comparison with the paper | 8 |
| `merger_rates.md` | The merger rate densities, with the star formation history and a comparison with the paper | 9 |
 
---
 
## What we already know: Mike Steele's Task 0 (November 2026)
 
Mike Steele compared this dataset (A) with the tutorial file (B, Zenodo 7612755), which Zenodo
describes as a "stripped-down version of van Son et al. 2022". **They are two separate
simulations**, so B now has its own folder, [`vanson-2023-sfrd`](../vanson-2023-sfrd/).
Full details are in [Mike's Task 0 notebook](https://github.com/steele-stats/growl-task0/blob/main/step1_vanSon22weightyMatter_Mike_Steele.ipynb).
 
What Task 0 found about **this** dataset:
 
- **COMPAS v02.19.04**, read from the `Details` group (346 run-setting columns). That group is the
  best source for Task E: it records how the simulation was actually run.
- **10,000,000 binaries**; primary ZAMS mass starts at **10 M☉** (B starts at 5 M☉).
- **4,342,215 double compact objects** (B: 2,523,122).
- Groups: `Details`, `SystemParameters`, `DoubleCompactObjects` and **three** `Rates_…` groups (B has
  `BSE_RLOF` instead of `Details`, and only one `Rates_…` group).
- The DCO table has 19 columns, including `SemiMajorAxis@DCO`, `Eccentricity@DCO` and
  `Recycled_NS(1/2)`, which B lacks.
- The archive md5 matches the Zenodo page.
- ⚠️ **`SEED` is just a row counter** (0 … 9,999,999), so SEEDs cannot be used to match binaries
  between files.
- Not checked yet: whether the pre-computed rates agree with the paper.
 
Many of the tier-2 physics settings Mike collected for B come from **this** paper (Sec. 2.1–2.2),
so his list in [`vanson-2023-sfrd/README.md`](../vanson-2023-sfrd/README.md#task-e-metadata-found-so-far)
is a useful starting point. ⚠️ Check every value against the paper **and** the `Details` group:
the two simulations differ, so values cannot simply be copied.
 