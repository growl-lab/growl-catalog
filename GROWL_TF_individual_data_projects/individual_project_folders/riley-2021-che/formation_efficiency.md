# riley-2021-che: formation efficiencies

## Sampling setup

| Parameter | Value | Where it comes from (paper section, `run_details.csv`, data) |
|---|---|---|
| Primary mass range (`m1_min`, `m1_max`) [Msun] | 5–150 | Riley et al. (2021), Section 3.1.2, Eq. 1. The released file contains a small tail below 5 after birth equilibration; this does not change the sampled lower limit. |
| Minimum secondary mass (`m2_min`) [Msun] | 3 | Section 3.1.2; released `Mass@ZAMS_2` minimum is 3. |
| Minimum mass ratio (`q_min`) | No single fixed value: flat q with `m2 >= 3`; the smallest possible q is 3/150 = 0.02 | Section 3.1.2. Confirm how growl-tools represents this conditional cut before calculation. |
| Binary fraction (`f_bin`) | **Pending Floor** | The paper refers to the Neijssel et al. (2019) normalization but does not restate a value suitable for direct entry here. |
| Initial mass function | Kroupa high-mass power law, `p(m1) proportional to m1^-2.3` over the simulated 5–150 Msun range; full normalization limits **pending Floor** | Section 3.1.2, Eq. 1. |
| Metallicity sampling (log-uniform range, or the set of values) | Fixed grid of 30 log-spaced values, `log10(Z) = -4` to `-1.825` | Sections 3.1.2 and 4; verified in the file, `Z = 0.0001` to `0.01496236`. |
| Number of simulated binaries | 3,000,000 per fWR submodel; 12,000,000 combined | Section 4 and `SystemParameters/WR_Multiplier`: 100,000 binaries per each of 30 metallicities and four wind settings. |
| Weighted data? (importance sampling) | No weight column; use actual grid counts, subject to Floor's confirmation | Full HDF5 column scan and Section 4. |

Checked with Floor that the standard calculation applies to this dataset: **pending**. The sampling description and normalization questions are prepared for the Riley Discord channel but have not yet been answered. Do not calculate final efficiencies until Floor answers.

## Selection of double compact objects

The paper reports systems merging within 14 Gyr. The released `Merges_Hubble_Time` flag and the paper's Table 1 do not give identical BBH totals, so the final selection must be confirmed rather than forced to match. Section 3.1.4 uses a pessimistic Hertzsprung-gap common-envelope treatment for non-CHE binaries and states that immediate post-common-envelope RLOF indicates merger. The intended settings are therefore `merging_only=True`, `pessimistic_ce=True`, and `remove_immediate_rlof=True`, subject to Floor confirming that the development tool implements the same definitions. Results must be reported separately for BBH, BHNS and BNS because the released file contains all three types.

## Results

No final values have been calculated because the task explicitly requires Floor's approval first.

| Submodel | M_rep [Msun] | N_j used (expected / actual) | Largest difference actual vs expected | Mean formation efficiency BBH [Msun⁻¹] | BHNS | BNS |
|---|---|---|---|---|---|---|
| fWR = 0 | pending | actual: 100,000 per Z | 0 (30 fixed bins) | pending | pending | pending |
| fWR = 0.2 | pending | actual: 100,000 per Z | 0 (30 fixed bins) | pending | pending | pending |
| fWR = 0.6 | pending | actual: 100,000 per Z | 0 (30 fixed bins) | pending | pending | pending |
| fWR = 1 (fiducial) | pending | actual: 100,000 per Z | 0 (30 fixed bins) | pending | pending | pending |

Planned figures: `figures/formation_efficiency_<submodel>.png`. Planned tables: `formation_efficiency_<submodel>.csv`.

## Comparison with the paper

Figure 7 gives the formation efficiency of merging BBHs versus metallicity for all four wind settings, separating the full BBH population from the CHE channel. It is the direct comparison target after the normalization and selection are confirmed. The public file/paper count discrepancy must remain visible in that comparison.

## Notes

- This file records verified inputs and unresolved gates; it does not claim Task 8 is complete.
- No efficiency values, CSV files or scientific plots have been fabricated.
- Pre-normalization validation of the released `Merges_Hubble_Time` flag gives merging BBH/BHNS/BNS counts of 14,375/3,081/1,894 (fWR=0), 14,543/3,084/1,950 (0.2), 14,707/3,148/1,946 (0.6), and 14,400/3,184/2,049 (1.0). These are raw file counts, not formation efficiencies.
- With growl-tools' default Kroupa bounds (0.01, 0.08, 0.5, 200 Msun), the verified simulated mass cuts give candidate `M_rep = 119.0553 Msun` for `f_bin=1`, `153.0711 Msun` for `f_bin=0.7`, and `198.4255 Msun` for `f_bin=0.5`; analytic and numerical integration agree. These sensitivity values explain why the binary-fraction decision is material and are not final results.
