# riley-2021-che: Riley et al. (2021), chemically homogeneous evolution

**Team:** Hamza

## Dataset at a glance

| Item | Details |
|---|---|
| Dataset name | riley-2021-che |
| Nickname | Riley 2021 CHE |
| Student(s) assigned | Hamza Ghani (@HammieG) |
| Discord channel | #individual-hamza-che-riley; shared #individual-projects-growl-taskforce checked on 2026-12-01 |
| Dataset authors | Jeff Riley, Ilya Mandel, Pablo Marchant, Ellen Butler, Kaila Nathaniel, Coenraad Neijssel, Spencer Shortt, Alejandro Vigna-Gómez (Zenodo creators and paper authors) |
| Data | [Zenodo record 5595426](https://zenodo.org/records/5595426); release v1, DOI [10.5281/zenodo.5595426](https://doi.org/10.5281/zenodo.5595426), published 2021-07-01. Version label checked directly on Zenodo on 2026-12-02. Main COMPAS_Output.zip downloaded; SampledZ not downloaded. |
| Paper describing data | Riley et al. (2021), *Chemically homogeneous evolution: a rapid population synthesis approach*, MNRAS 505, 663–676. [arXiv PDF](https://arxiv.org/pdf/2010.00002), [published DOI](https://doi.org/10.1093/mnras/stab1291). |
| Methods paper | Team COMPAS: Riley et al. (2022), *Rapid Stellar and Binary Population Synthesis with COMPAS*, ApJS 258, 34. [arXiv PDF](https://arxiv.org/pdf/2109.10352), [published DOI](https://doi.org/10.3847/1538-4365/ac416c). This later methods paper describes the code, not the exact earlier run. |
| Simulation code and version | COMPAS v02.11.01a, a special build; functionality integrated into public v02.11.04 (paper Acknowledgements). No embedded Run_Details version. |
| Public code | [TeamCOMPAS/COMPAS](https://github.com/TeamCOMPAS/COMPAS), linked in paper and Zenodo. Public [v02.11.04](https://github.com/TeamCOMPAS/COMPAS/tree/v02.11.04) provides historical implementation context, not proof of identical special-build settings. An author-provided paper-specific plotting pipeline has not been verified. |
| Parameter settings file | None in inspected main archive: contains only COMPAS_Output.h5. Four groups, no Run_Details or Details, no root attributes; no run_details.csv can be extracted. SampledZ uninspected. |
| Submodels | Four WR wind multipliers: 0, 0.2, 0.6, 1.0. Fiducial = 1.0 (Section 3.1.3). Names in [submodels.md](submodels.md) accepted by Floor on 2026-12-02 at 09:36 PT; SampledZ catalog scope remains pending. |
| Notes | Main file includes 12 million systems and BBH, BHNS and BNS outcomes, although paper focuses on BBHs. Metadata and column interpretations are being reviewed; Tasks 3–9 are not all complete. |

## How to cite this dataset

- Data: Riley, J., Mandel, I., Marchant, P., Butler, E., Nathaniel, K., Neijssel, C., Shortt, S., & Vigna-Gómez, A. (2021). *Chemically Homogeneous Evolution: A rapid population synthesis approach* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.5595426
- Paper: Riley, J. et al. (2021), MNRAS 505(1), 663–676, https://doi.org/10.1093/mnras/stab1291; arXiv:2010.00002.
- Code: Team COMPAS: Riley, J. et al. (2022), ApJS 258(2), 34, https://doi.org/10.3847/1538-4365/ac416c; arXiv:2109.10352.

```bibtex
@misc{Riley2021Data,
  author = {Riley, Jeff and Mandel, Ilya and Marchant, Pablo and Butler, Ellen and Nathaniel, Kaila and Neijssel, Coenraad and Shortt, Spencer and Vigna-Gomez, Alejandro},
  title = {Chemically Homogeneous Evolution: A rapid population synthesis approach},
  year = {2021}, publisher = {Zenodo}, doi = {10.5281/zenodo.5595426},
  url = {https://zenodo.org/record/5595426},
  copyright = {Creative Commons Attribution 4.0 International}
}
@article{Riley2021CHE,
  author = {Riley, Jeff and Mandel, Ilya and Marchant, Pablo and Butler, Ellen and Nathaniel, Kaila and Neijssel, Coenraad and Shortt, Spencer and Vigna-Gomez, Alejandro},
  title = {Chemically homogeneous evolution: a rapid population synthesis approach},
  journal = {Monthly Notices of the Royal Astronomical Society},
  year = {2021}, volume = {505}, number = {1}, pages = {663--676},
  doi = {10.1093/mnras/stab1291}, eprint = {2010.00002}, archivePrefix = {arXiv}
}
@article{TeamCOMPAS2022,
  author = {{Team Compas} and {Riley}, Jeff and {Agrawal}, Poojan and {Barrett}, Jim W. and {Boyett}, Kristan N. K. and {Broekgaarden}, Floor S. and {Chattopadhyay}, Debatri and {Gaebel}, Sebastian M. and {Gittins}, Fabian and {Hirai}, Ryosuke and others},
  title = {Rapid Stellar and Binary Population Synthesis with COMPAS},
  journal = {The Astrophysical Journal Supplement Series},
  year = {2022}, volume = {258}, number = {2}, pages = {34},
  doi = {10.3847/1538-4365/ac416c}, eprint = {2109.10352}, archivePrefix = {arXiv}
}
```

Citation provenance: the data citation was verified through registered DOI BibTeX content negotiation on 2026-12-01. On 2026-12-02, both paper citations were directly exported in BibTeX through the SAO/NASA ADS browser interface: [Riley 2021 export](https://ui.adsabs.harvard.edu/abs/2021MNRAS.505..663R/exportcitation) and [COMPAS 2022 export](https://ui.adsabs.harvard.edu/abs/2022ApJS..258...34R/exportcitation). Authors, titles, years, volumes, article/page numbers, DOIs and arXiv identifiers were checked. The compact entries above use readable journal names, shortened citation keys and standard BibTeX `others` for the methods export's trailing `et al.`; the collaboration credit and exported named authors are retained. The earlier ADS access problem is resolved. Zenodo's release page directly identifies version v1.

## Files in this folder

| File | Purpose |
|---|---|
| [log_history.md](log_history.md) | Critical updates and pending reviews |
| [download_instructions.md](download_instructions.md) | Task 2 download recipe and settings check |
| [submodels.md](submodels.md) | Task 3 wind grid and proposed names |
| [paper_summary.md](paper_summary.md) | Task 4 summary and provisional figure list |
| [data_headers.csv](data_headers.csv) | Full development-tool inventory of the main file |
| [column_mapping.md](column_mapping.md) | Task 5 mapping under review |
| [metadata_verification.md](metadata_verification.md) | Task 7 provisional comparison |
| [formation_efficiency.md](formation_efficiency.md) | Task 8 verified inputs and pending normalization gate |
| [merger_rates.md](merger_rates.md) | Task 9 planned integration and pending prerequisites |

## Project log (Floor)

*Assignments and changes to this project, kept by Floor. Students: please write in **Notes** below.*

- **2026-10-30**: Assigned to Hamza: Riley et al. (2021), MNRAS 505, 663,
  [Zenodo 5595426](https://zenodo.org/records/5595426) (built with a special COMPAS version,
  v02.11.01a). `COMPAS_Output` holds 30 metallicities × 4 values of f_WR in one file. Extra task
  (Task H): reproduce Table 1 and Fig. 4.
- **2026-11-16**: Moved the project to growl-catalog; folder renamed from `Riley21CHE_1__Hamza`.
- **2026-11-24**: Check-in with Hamza. **Next step:** list all the parameter headers (groups and
  columns) that exist in the data file, in a text or `.csv` file, and upload it to this folder.

## Notes

*New entries go below, with your name and the date, e.g. `### 2026-12-01 (Name)`.*

### 2026-12-01 (Hamza Ghani, with AI assistance)

Checked the new task checklist in issue #36 and prepared [download instructions](download_instructions.md). Subsequent critical updates are in [log_history.md](log_history.md). The main HDF5 was reopened: no `Run_Details` or `Details` group exists, so no settings CSV can be extracted from it. The assignment log's version `v02.11.01a` differs from the Discord topic's `v02.11.04`; this remains unverified. The Task 1 overview and citations remain to be completed.

Correction later on 2026-12-01: the paper's Acknowledgements explicitly resolve the version distinction as recorded in the table above. The dataset overview and citation transcriptions have now been added; direct export verification remains pending.
