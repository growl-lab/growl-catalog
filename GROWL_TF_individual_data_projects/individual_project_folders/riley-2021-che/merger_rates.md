# riley-2021-che: merger rates

## Star formation history

| | |
|---|---|
| **Model** (`"vanson2023"`, `"neijssel2019"`, or the parameters used) | Proposed: `"neijssel2019"`; confirm its parameters against Riley et al. (2021), Section 3.2, before running |
| **Is this the model used in the paper?** | Yes. Section 3.2 adopts the preferred metallicity-specific star-formation history of Neijssel et al. (2019). |
| **Cosmology** | Pending verification against the paper and SSPC preset; do not assume a default silently |

## Merger rate densities

No rates have been calculated. Task 9 depends on the approved Task 8 normalization and valid standardized files.

| Submodel | BBH today (z = 0.01) | BBH at z = 0.2 | BHNS today | BHNS at z = 0.2 | BNS today | BNS at z = 0.2 |
|---|---|---|---|---|---|---|
| fWR = 0 | pending | pending | pending | pending | pending | pending |
| fWR = 0.2 | pending | pending | pending | pending | pending | pending |
| fWR = 0.6 | pending | pending | pending | pending | pending | pending |
| fWR = 1 (fiducial) | pending | pending | pending | pending | pending | pending |

Planned figures: `figures/merger_rate_vs_redshift_<submodel>.png` and `figures/m1_distribution_z0.2_<submodel>.png`. Planned tables: `merger_rates_<submodel>.csv`.

## Comparison

- **With the paper:** Figure 10 is the primary comparison for intrinsic merger-rate density versus redshift. The paper also discusses local and detection-weighted rates, but detection-selected figures are not substitutes for this task's intrinsic rates.
- **With pre-computed rates in the data:** The inspected main HDF5 contains no `Rates_*` group. There is therefore no embedded rate table to compare directly; comparison is with the paper's figures and reported values.

## Notes

- This file records the intended method and missing prerequisites; it does not claim Task 9 is complete.
- No rate values, CSV files or scientific plots have been fabricated.
