# vanson-2023-sfrd: van Son et al. (2023) stripped-down simulation (the onboarding tutorial 2/3 file)

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `vanson-2023-sfrd` |
| **Nickname** | TBD |
| **Student(s) assigned** | Edward Vu (since 2026-11-16); Mike Steele until November 2026 (hand-off below) |
| **Checklist issue** | [#40](https://github.com/growl-lab/growl-catalog/issues/40) |
| **Discord channel** for this dataset |  |
| **Dataset authors** (who made and published the simulation) |  |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 7612755](https://zenodo.org/records/7612755) (`COMPAS_Output_wWeights.tar.gz`, 3.0 GB), one HDF5 file. Also the file used in onboarding Tutorials 2 and 3 |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | van Son et al. (2023), ApJ 948, 105, [doi:10.3847/1538-4357/acbf51](https://doi.org/10.3847/1538-4357/acbf51), [arXiv:2209.03385](https://arxiv.org/abs/2209.03385); simulation from van Son+22 (Fig. 1) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) |  |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | COMPAS v02.26.03 (Zenodo record title 'SFRD fit v02.26.03 of COMPAS'); cannot be verified from the file (no Run_Details) |
| **Publicly available code** (authors' GitHub, post-processing scripts) | <https://github.com/LiekeVanSon/SFRD_fit> |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | No (verified on the tutorial copy: groups `BSE_Double_Compact_Objects`, `BSE_RLOF`, `BSE_System_Parameters`, one Rates group) |
| **Submodels** (how many; which is the fiducial model; details in [`submodels.md`](submodels.md)) |  |
| **Notes** (what is verified, what still needs checking) | 1e7 binaries, STROOPWAFEL weights. Mike's Task 0: a **different** simulation from Zenodo 5544170 ([`vanson-2022-weightymatter`](../vanson-2022-weightymatter/)), see below. |

Start with the [task force README](../../README.md): tasks, rules, how to submit, and [using LLMs](../../README.md#using-llms).

## How to cite this dataset

If you use this dataset, give credit to the people who made it:

- **The data:**
- **The paper(s):**
- **The simulation code:**

BibTeX:

```bibtex
```# vanson-2023-sfrd: van Son et al. (2023) stripped-down simulation (the onboarding tutorial 2/3 file)

## Dataset at a glance

| | |
|---|---|
| **Dataset name** (= folder name, `<first author>-<yyyy>-<tag>`) | `vanson-2023-sfrd` |
| **Nickname** | TBD |
| **Student(s) assigned** | Edward Vu (since 2026-11-16); Mike Steele until November 2026 (hand-off below) |
| **Checklist issue** | [#40](https://github.com/growl-lab/growl-catalog/issues/40) |
| **Discord channel** for this dataset | (Need to add channel) |
| **Dataset authors** (who made and published the simulation) | van Son, Lieke |
| **Data** (Zenodo record or other website; DOI; version downloaded) | [Zenodo 7612755](https://zenodo.org/records/7612755) (`COMPAS_Output_wWeights.tar.gz`, 3.0 GB), one HDF5 file. Also the file used in onboarding Tutorials 2 and 3 |
| **Paper(s) describing the data** (list all if there is more than one): arXiv PDF link and published version (DOI link) | van Son et al. (2023), ApJ 948, 105, [doi:10.3847/1538-4357/acbf51](https://doi.org/10.3847/1538-4357/acbf51), [arXiv:2209.03385](https://arxiv.org/abs/2209.03385); simulation from van Son+22 (Fig. 1) |
| **Methods paper of the simulation code**: arXiv PDF link and published version (DOI link) | N/A |
| **Simulation code and version** (e.g. COMPAS v02.26.03, or legacy COMPAS) | COMPAS v02.26.03 (Zenodo record title 'SFRD fit v02.26.03 of COMPAS'); cannot be verified from the file (no Run_Details) |
| **Publicly available code** (authors' GitHub, post-processing scripts) | <https://github.com/LiekeVanSon/SFRD_fit> |
| **Parameter settings file** (e.g. `Run_Details`; COMPAS writes it into the HDF5 file from v02.19.00 on) | No (verified on the tutorial copy: groups `BSE_Double_Compact_Objects`, `BSE_RLOF`, `BSE_System_Parameters`, one Rates group) |
| **Submodels** (how many; which is the fiducial model; details in [`submodels.md`](submodels.md)) | N/A |
| **Notes** (what is verified, what still needs checking) | 1e7 binaries, STROOPWAFEL weights. Mike's Task 0: a **different** simulation from Zenodo 5544170 ([`vanson-2022-weightymatter`](../vanson-2022-weightymatter/)), see below. |

Start with the [task force README](../../README.md): tasks, rules, how to submit, and [using LLMs](../../README.md#using-llms).

## How to cite this dataset

If you use this dataset, give credit to the people who made it:

- **The data:** Lieke van Son. (2023). SFRD fit. https://doi.org/10.5281/zenodo.7612755
- **The paper(s):** van Son et al. (2023), ApJ 948, 105
- **The simulation code:** N/A

BibTeX:

```bibtex
@article{vanson-2023-sfrd,
    author    = {van Son, L. A. C. and
                 de Mink, S. E. and
                 Chru{\'s}li{\'n}ska, M. and
                 Conroy, C. and
                 Pakmor, R. and
                 Hernquist, L.},
    title     = {The Locations of Features in the Mass Distribution of Merging Binary Black Holes Are Robust against Uncertainties in the Metallicity-dependent Cosmic Star Formation History},
    year      = {2023},
    volume    = {948},
    number    = {2},
    pages     = {105},
    publisher = {IOP},
    doi       = {10.3847/1538-4357/acbf51}
}

@misc{vanson-2023-sfrd-data,
    author    = {van Son, L. A. C.},
    title     = {SFRD fit},
    year      = {2023},
    version   = {v02.26.03},
    publisher = {Zenodo},
    doi       = {10.5281/zenodo.7612755},
    url       = {https://doi.org/10.5281/zenodo.7612755}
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

## Hand-off from Mike Steele (November 2026)

In Mike's notes, "2022a" means van Son et al. (2022), *The redshift evolution of the binary black
hole merger rate: a weighty matter*, ApJ 931, 17 (the paper behind Zenodo 5544170).

Mike's notebooks (on his own GitHub, not in this repository):
- Task 0 (A vs B comparison): [growl-task0](https://github.com/steele-stats/growl-task0/blob/main/step1_vanSon22weightyMatter_Mike_Steele.ipynb)
- Last snapshot, including Task E: [growl_last_update_mike](https://github.com/steele-stats/growl_last_update_mike)

Mike's filled-in work is in the links above. The task letters below (A–G) refer to the old step 1
notebook, now in [`tasks/archive/`](../../tasks/archive/).

### Task 0 result: this is NOT the same simulation as Zenodo 5544170

Zenodo 7612755 describes its file as a "stripped-down version of van Son et al. 2022". Mike
compared the two files (A = Zenodo 5544170, B = this dataset) and found they are **two separate
simulations**, not one simulation released twice:

| | A: Zenodo 5544170 | B: Zenodo 7612755 (this dataset) |
|---|---|---|
| COMPAS version | v02.19.04 (from its `Details` group) | v02.26.03 (Zenodo record + 2023 paper only) |
| Binaries simulated | 10,000,000 | 10,000,000 |
| Primary ZAMS mass range in the data | starts at 10 M☉ | starts at **5** M☉ (min `Mass@ZAMS(1)` = 5.0000008) |
| Double compact objects | 4,342,215 | 2,523,122 |
| Groups | `Details` (346 run-setting columns), `SystemParameters`, `DoubleCompactObjects`, 3 `Rates_…` groups | `BSE_System_Parameters`, `BSE_Double_Compact_Objects`, `BSE_RLOF` (31.9 M rows), 1 `Rates_…` group |
| DCO table columns | 19 (adds `SemiMajorAxis@DCO`, `Eccentricity@DCO`, `Recycled_NS(1/2)`) | 15 |
| Archive md5 matches Zenodo | ✅ | ✅ |

- Primary ZAMS masses at the same row index disagree for **> 99.99%** of rows; coalescence times
  and weights don't match either.
- ⚠️ **`SEED` is just a row counter** (0 … 9,999,999) in both files, so matching SEEDs carry no
  information. Only 1,208,104 DCO SEEDs appear in both.
- The pre-computed rates were **not** compared (the `Rates_…` groups use different star formation
  history parameters).

### Provenance checks (Task A, partly)

- **Paper:** correct as listed above. The paper's Software & Data section points to Zenodo
  7612755, and the file's `Rates_…` group name matches the paper's Table 1 best-fit S(Z,z)
  parameters.
- **Data link:** correct; md5 of the downloaded archive matches the Zenodo page.
- **Run_Details:** none. The file has only `BSE_System_Parameters`, `BSE_Double_Compact_Objects`,
  `BSE_RLOF` and one `Rates_…` group.
- **Authors' code:** correct (SFRD_fit, see table above).

### Task E: metadata found so far

Mike verified these against the papers. ⚠️ **Whoever takes over: spot-check each value in the
paper before copying it into `metadata.csv`.** The sources are listed, so this should be quick.

**Tier 1**

| Property | Value | Source | Status |
|---|---|---|---|
| Code and version | COMPAS v02.26.03 (Riley et al. 2022) | 2023 Sec. IV + footnote 5 (links Zenodo 7612755); Zenodo metadata agrees; not verifiable from the file | ✅ |
| Number of binaries | 10,000,000 (rows in `BSE_System_Parameters`). Not stated in the 2023 paper; 2022a Sec. II says 10⁷ (+10⁶ convergence set), but for the v02.19.04 run | the file; 2022a Sec. II | 🤔 |
| Primary ZAMS mass range | 2022a Sec. 2.2 says 10–150 M☉, but this file reaches 5.00 M☉, so the rerun probably used ≈5–150 M☉ | 2022a Sec. 2.2, contradicted by the data | 🤔 open question |
| Initial mass function | Kroupa (2001). The 0.01–200 M☉ limits in 2023 Sec. I are the IMF normalisation for the analytic model, not the COMPAS sampling range | 2023 Sec. I; 2022a Sec. 2.2 | ✅ |
| Mass ratio distribution | *not filled in yet* | | |
| Metallicities | *not filled in yet* (Task 0: the data spans Z = 0.0001–0.03) | | |
| Sampling method | *not filled in yet* | | |

**Tier 2**

| Property | Value | Source |
|---|---|---|
| Separations | Öpik's law (flat in log a), 0.01–1000 AU; systems already in RLOF at ZAMS discarded | 2022a §2.2 |
| Eccentricity | circular at birth | 2022a §2.2 |
| Binary fraction | ❓ not stated in either paper | |
| Winds | hot stars: Vink / Kudritzki; cool/AGB: Vassiliadis & Wood; Belczynski et al.; LBV winds | 2022a §2.1 |
| Mass transfer efficiency + angular momentum loss | highly non-conservative (up to ~10× the thermal rate), accretion Eddington-limited; angular momentum lost from the vicinity of the accretor | 2022a §2.1 |
| Mass transfer stability | ζ_ad = 2 for MS donors, 6.5 for Hertzsprung-gap donors (Ge et al. 2015); Soberman et al. 1997 for post-He stars | 2022a §2.1 |
| Common envelope | α_CE = 1, Nanjing λ (Xu & Li 2010), pessimistic (HG donors do not survive CE) | 2022a §2.1 |
| Remnant masses | Fryer et al. 2012 delayed; PPISN/PISN per Farmer et al. 2019 | 2022a §2.1 |
| Kicks | Maxwellian (Hobbs et al. 2005), scaled by fallback; full fallback (no kick) for M_CO > 11 M☉ | 2022a §2.1 |
| Maximum evolution time | ❓ not stated in either paper | |
| Cosmology + star formation history | flat ΛCDM, Planck (Ω_M = 0.31, Ω_Λ = 0.69, H₀ = 67.7); analytic S(Z,z) = Madau & Dickinson SFRD × skewed log-normal, best fit from 2023 Table 1: μ₀ = 0.025, μ_z = −0.049, α = −1.778, ω₀ = 1.122, ω_z = 0.049, a = 0.02, b = 1.48, c = 4.44, d = 5.90 | 2023 §I + Table 1 ✅ |

### Open questions for the next person

- 2022a Sec. 2.2 says M1 is sampled from 10–150 M☉, but this file reaches 5.00 M☉. Was the rerun
  5–150 M☉?
- Binary fraction and maximum evolution time are not stated in either paper.
- Mike's Task 0 conclusion mentions a "flat IMF", while his Task E row says Kroupa (2001). Check
  which is right (the "flat" may refer to the metallicity sampling).
- Minor: the `Rates_…` group name carries rounded S(Z,z) parameters (μ_z −0.05, σ₀ 1.125,
  c 4.45) instead of the exact Table 1 digits; the same rounding issue as the paper's footnote 7.
