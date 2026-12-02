# riley-2021-che: metadata verification

| | |
|---|---|
| **Column in the metadata table (paper)** | `riley21` |
| **Version of the metadata table checked** | `meta_data/pop_synth_ledger_2.html`, catalog commit `0376dd815cf7d4f6ac37c145f58dba9591a5467c`, checked 2026-12-01 |
| **Checked by, and when** | Hamza Ghani with AI assistance, 2026-12-01 |
| **Posted on Discord** | Pending Julia/co-lead review; questions prepared but not yet sent |

This comparison uses the original HDF5 because the full standardized files are not yet approved. The generated `data_headers.csv` records the original names, units and ranges.

## Initial conditions

| Parameter | Value in metadata table | Value in paper (section/table) | Data: min/max (file, column) | Agrees? | Proposed correction |
|---|---|---|---|---|---|
| Primary mass range | 5–150 Msun | 5–150 Msun, Section 3.1.2, Eq. 1 | 4.001714–149.9993 Msun, `SystemParameters/Mass@ZAMS_1` | yes, with explained tail | Keep sampled range 5–150. All 143,917 rows below 5 have `Equilibrated_At_Birth=True`; none are unflagged. |
| Initial mass function | Kroupa, exponent -2.3 | `p(m1) proportional to m1^-2.3`, Section 3.1.2, Eq. 1 | Distribution not proven by extrema; no `Run_Details` | yes from paper; data check limited | Keep; normalization bounds below the simulated range require Floor's confirmation for Task 8. |
| Secondary mass / mass-ratio range | Flat q; secondary at least 3 Msun | Flat q with `m2 >= 3 Msun`, Section 3.1.2 | 3–149.8996 Msun, `SystemParameters/Mass@ZAMS_2` | yes | No correction to the range. |
| Mass-ratio distribution | Flat | `p(q)=1`, Section 3.1.2 | Requires pre-equilibration distribution check | unclear from final data alone | Keep paper value; final post-equilibration masses cannot independently prove the sampled distribution. |
| Minimum secondary mass | 3 Msun | 3 Msun, Section 3.1.2 | 3 Msun | yes | None. |
| Semi-major-axis range | 0.01–1000 AU | 0.01–1000 AU, Section 3.1.2, Eq. 2 | 0.01000001–999.9997 AU, `SystemParameters/Separation@ZAMS` | yes | None. |
| Semi-major-axis distribution | Log-flat and independent of masses | `p(a) proportional to 1/a`, Section 3.1.2, Eq. 2 | Distribution not proven by extrema | yes from paper; data check limited | Keep paper value. |
| Eccentricity | 0 | Circular at birth, Section 3.1.2 | 0–0, `SystemParameters/Eccentricity@ZAMS` | yes | None. |
| Metallicities | 30 fixed log-spaced values, `log10 Z = -4` to `-1.825` | Sections 3.1.2 and 4 | 0.0001–0.01496236; 30 values; exactly 100,000 systems per Z per fWR | yes | None. |

Additional checked convention: the paper uses solar metallicity `Z_sun = 0.014` (Section 3.1.3). This is a model convention, not the maximum sampled metallicity.

## Entries marked "verify by student"

Julia's dataset-specific list has not been received. This is not evidence that the list is empty.

| Parameter | Value in metadata table | Paper/data evidence | Proposed solution |
|---|---|---|---|
| Julia's requested entries | Pending list | Pending | Ask Julia to identify every Riley entry marked for verification, then check each before Task 7 completion. |

## Additional proposed ledger corrections

- **DCO content:** A ledger note implying the secondary cut removes NSNS systems is incorrect if interpreted as file content. The released file contains 260,622 BBHs, 19,383 BHNS systems and 11,248 BNS systems. The paper focuses on BBHs, but the file includes all three types.
- **CHE and RLOF:** Wording that very close CHE binaries avoid RLOF entirely is too broad. Sections 3.1.4 and 4.2 allow over-contact/RLOF at birth and mass equilibration; only sufficiently severe L2 overflow produces prompt merger. Proposed wording: CHE avoids large post-main-sequence expansion, while over-contact/RLOF at birth can occur and survive after equilibration.
- **COMPAS version:** The paper's Acknowledgements distinguish the special simulation build v02.11.01a from public v02.11.04, into which its functionality was integrated. The HDF5 itself has no `Run_Details` version.
- **Section pointers:** Several ledger page numbers appear to follow a different paper layout. Prefer stable section identifiers and the physical statement over PDF page numbers.

## Notes

- Repeat the numerical range check through approved standardized columns after Task 6.
- Post the proposed corrections and Julia's requested entries in Discord before marking Task 7 complete.
- No shared metadata table has been edited.
