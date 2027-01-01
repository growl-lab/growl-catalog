# grichener-2026-dnsbimodality: metadata verification

| | |
|---|---|
| **Column in the metadata table** (paper) | Grichener et al. (2026), arXiv:2608.00174v1, COMPAS v03.27.01 |
| **Version of the metadata table checked** (file and date) | `meta_data/pop_synth_ledger_2.html`, commit `39d456e` (2026-11-25) |
| **Checked by, and when** | Lucas Chen, 2026-12-31 |
| **Posted on Discord** (date) | 2026-12-31 |

## Initial conditions

The `data_headers.csv` and `column_mapping.md` generated in
Task 5 were inspected across all ten submodels. None contains
the standard ZAMS mass, semi-major axis, eccentricity or
metallicity columns. `BSE_System_Parameters` and `Run_Details`
are absent from the publicly available data.

The initial sampling ranges and distributions therefore cannot
be verified directly from the simulation files. The agreement
column below refers to agreement between the metadata ledger
and the paper.

| Parameter | Value in the metadata table | Value in the paper (with section / table) | Data: min / max (file, column) | Agrees? (yes / no / unclear) | Proposed correction |
|---|---|---|---|---|---|
| Primary mass range | 5–100 M<sub>&#9737;</sub> | 5–100 M<sub>&#9737;</sub> (Section 3.2) | Unavailable (`mass1_zams` absent) | Yes | None |
| Initial mass function | Kroupa (2001) | Kroupa (2001) (Section 3.2) | Cannot verify from available data | Yes | None |
| Secondary mass / mass ratio range | q = 0.1–1 | q = 0.1–1 (Section 3.2) | Unavailable (`mass1_zams`, `mass2_zams` absent) | Yes | None |
| Mass ratio distribution | Flat | Flat (Section 3.2) | Cannot verify from available data | Yes | None |
| Minimum secondary mass | Not specified separately | Not explicitly stated. The primary mass and mass ratio ranges imply a nominal lower bound of 0.5 M<sub>&#9737;</sub> (Section 3.2). | Unavailable (`mass2_zams` absent) | Unclear | Verify the COMPAS v03.27.01 default for `--minimum-sampled-secondary-mass`. Current COMPAS documentation lists 0.1 M<sub>&#9737;</sub>. |
| Semi-major axis (or period) range | 0.1–1000 AU | 0.1–1000 AU (Section 3.2) | Unavailable (`semi_major_axis_zams` absent) | Yes | None |
| Semi-major axis (or period) distribution | Flat in log(a) | Flat in log(a) (Section 3.2) | Cannot verify from available data | Yes | None |
| Eccentricity | 0 (circular) | Initially circular binaries (Section 3.2) | Unavailable (`eccentricity_zams` absent) | Yes | None |
| Metallicities | Fixed solar metallicity, Z = 0.0142 | Fixed Z = 0.0142 for the published models (Section 3.2) | Unavailable (`metallicity_zams` absent) | Yes | None |

## Entries marked "verify by student"

Awaiting the list of entries from Julia.

| Parameter | Value in the metadata table | What the paper / `run_details.csv` says (with section / table) | Proposed solution |
|---|---|---|---|
| | | | |

### Additional discrepancies identified

| Parameter | Value in the metadata table | What the paper / data says (with section / table) | Proposed solution |
|---|---|---|---|
| Paper version | arXiv:2608.00174v1 | Revised manuscript and published article (ApJ, 1013, 24). | Update the paper reference to the published version. |
| Sample size | 10^6 binaries × 4 models | 10^6 binaries per published submodel (Section 3.2; Zenodo configuration). Ten submodels are published on Zenodo. | Update the number of published submodels to ten. |
| Sensitivity of the result | Four models: M&M,0; M&M; Fryer; Fryer,0 | Six additional M&M USSN kick variations at 5, 10, 20, 30, 40 and 50 km/s (Appendix A; Figure A2). | Include all ten published submodels. |
| Ultra-stripped SN kick treatment | Describes only the four principal models | Six additional simulations vary the USSN kick dispersion parameter between 5 and 50 km/s (Appendix A; Figure A2; Zenodo command-line configuration). | Include the additional six kick variations. |
| Systems covered | DNS (NSNS) only | The paper studies DNSs, but the published DCO files also contain BBH and BHNS systems (see `paper_summary.md`; verified in Tasks 1 and 5). | Distinguish the population studied from the populations present in the published data. |
| Headline quantitative result | Model reproduces the apparent eccentricity bimodality | The model produces an intermediate-eccentricity deficit broadly consistent with observations, but the current observed sample does not provide statistically significant evidence for bimodality (Appendix B). | Explicitly include the statistical limitation. |
| Formation channel split | Population split between four SN/kick models | Ten published submodels vary supernova and kick prescriptions; no explicit formation-channel decomposition is provided (Appendix A; Zenodo). | Update the submodel count and distinguish model variations from formation channels. |

## Notes

- **Minimum secondary mass:** The current COMPAS documentation
  lists a default of 0.1 M<sub>&#9737;</sub> for
  `--minimum-sampled-secondary-mass`. However, the primary mass
  and mass ratio ranges specified in the paper imply a nominal
  sampled lower bound of 0.5 M<sub>&#9737;</sub>. The default for COMPAS
  v03.27.01 and the actual minimum sampled mass remain to be
  independently verified.
- **Metallicity:** Section 3.2 also describes a sensitivity
  test using a lognormal metallicity distribution over
  Z = 0.001–0.03. This additional simulation is not included
  among the ten published submodels.
- **Binary fraction:** Not explicitly specified in the paper.
  The appropriate binary fraction for formation-efficiency
  normalization needs to be established before Task 8.
- **COMPAS defaults:** Unspecified simulation settings follow
  the COMPAS v03.27.01 defaults, according to the Zenodo
  description. The exact historical defaults remain to be
  independently verified.

## Sources

- [Grichener et al. (2026), ApJ, 1013, 24](https://doi.org/10.3847/1538-4357/aebf5e)
- [Revised arXiv manuscript](https://arxiv.org/abs/2608.00174)
- [Zenodo V2 dataset and COMPAS configuration](https://zenodo.org/records/24169339)
- [COMPAS program options and default values](https://compas.readthedocs.io/en/latest/pages/User%20guide/Program%20options/program-options-list-defaults.html)
- Local inspection of `data_headers.csv` and `column_mapping.md`
  from Task 5.
