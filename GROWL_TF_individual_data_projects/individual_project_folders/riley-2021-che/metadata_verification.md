# riley-2021-che: metadata verification

Checked by Hamza Ghani with AI assistance, 2026-12-01. Ledger: `meta_data/pop_synth_ledger_2.html`, catalog commit `0376dd815cf7d4f6ac37c145f58dba9591a5467c`, paper id `riley21`. This is a provisional comparison against the original file; Task 6 standardized-file verification is still pending. Findings have not yet been posted for Julia's review.

## Initial conditions

| Parameter | Ledger | Paper evidence | Observed original-file values | Assessment |
|---|---|---|---|---|
| Primary masses | Kroupa, exponent -2.3, 5–150 Msun | Section 3.1.2, Eq. 1; birth equilibration in 3.1.4 | Mass@ZAMS_1: 4.001714–149.9993 Msun | All 143,917 rows below 5 Msun have Equilibrated_At_Birth=True; none are unflagged. This supports equilibration as the explanation. Keep the original sampling lower limit at 5 Msun. |
| Secondary masses / q | Flat q; secondary >=3 Msun | Section 3.1.2 | Mass@ZAMS_2: 3–149.8996 Msun | Secondary cut agrees. q-distribution requires checking the pre-equilibration selection; extrema do not prove flatness. |
| Semi-major axis | Log-flat 0.01–1000 AU; independent of masses | Section 3.1.2, Eq. 2 | Separation@ZAMS: 0.01000001–999.9997 AU | Range agrees; distribution shape not established by extrema alone. |
| Eccentricity | 0 | Section 3.1.2 | Eccentricity@ZAMS: 0–0 | Agrees. |
| Metallicity | 30 fixed log-spaced values, log10 Z=-4 to -1.825 | Section 3.1.2; Section 4 | Metallicity@ZAMS_1: 0.0001–0.01496236 | Endpoints agree; earlier grid inspection found 30 values and 100,000 binaries per wind/grid cell. |
| Binary fraction | Not specified, normalization refers to Neijssel et al. 2019 | Section 3.1.2 | No Run_Details; cannot infer binary fraction from a binary-only file | Keep unspecified until normalization is checked with Floor. |
| Solar Z | 0.014 | Section 3.1.3 | A model convention, not the maximum grid Z | Agrees with the paper. |

Units are interpreted using the paper and development column definitions; no change to the original HDF5 was made. The generated data_headers.csv also records file units where present.

## Proposed ledger corrections

- The mass-ratio commentary says the secondary cut is why this column has no NSNS content. That is incorrect if interpreted as the dataset contents: the released main file contains 11,248 BNS, 19,383 BHNS, and 260,622 BBH rows (stellar types 13/14). The paper's focus is BBHs, but the file includes all three types.
- The CHE treatment entry says very close binaries avoid RLOF entirely. Sections 3.1.4 and 4.2 explicitly allow over-contact systems and mass equilibration at ZAMS; only sufficiently severe L2 overflow produces prompt merger. Proposed wording: CHE avoids the large post-main-sequence expansion; over-contact/RLOF at birth can still occur and survive after equilibration.
- The version entry correctly distinguishes simulation build v02.11.01a from public v02.11.04 (Acknowledgements).
- Several ledger page/section pointers appear to use a different layout than the saved arXiv v2 PDF; section identifiers and quoted physical statements should take precedence over PDF page numbers.

## Entries marked for verification

Julia's dataset-specific verification list has not been received. Do not interpret this as an empty list. Request her list and check every entry before completing Task 7.

## Pending checks

Check initial-condition distributions, repeat using confirmed standardized columns, and post the proposed corrections for review. The sub-5 Msun primary tail has now been explicitly correlated with Equilibrated_At_Birth as reported above. No shared ledger values have been edited.
