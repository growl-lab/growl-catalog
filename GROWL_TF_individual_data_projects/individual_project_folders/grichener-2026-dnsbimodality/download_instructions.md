
# Download instructions — Grichener et al. (2026) DNS Bimodality dataset

| | |
|---|---|
| **Source** | [Zenodo record 24169339](https://zenodo.org/records/24169339) |
| **DOI and version downloaded** | [10.5281/zenodo.24169339](https://doi.org/10.5281/zenodo.24169339) (V2) |
| **Downloaded by, and when** | Lucas Chen, December 22, 2026 |
| **Total size (archive / unpacked)** | Approximately 1.6 GB / 5.9 GB |

## Files

| File | Size | Direct download link | MD5 checksum |
|---|---|---|---|
| `EccentricityBimodality.zip` | 1.6 GB | [Download](https://zenodo.org/records/24169339/files/EccentricityBimodality.zip?download=1) | `27550df1042fbf4717284ade04607546` |

## Recipe

1. Create a local directory for the dataset:

   ```bash
   mkdir -p "<PATH>/grichener-2026-dnsbimodality"
   cd "<PATH>/grichener-2026-dnsbimodality"
   ```

2. Download the archive from the Zenodo record or run:

   ```bash
   curl -fL -C - -o EccentricityBimodality.zip "https://zenodo.org/records/24169339/files/EccentricityBimodality.zip?download=1"
   ```

3. Verify the MD5 checksum against the value in the Files table:

   ```bash
   md5 EccentricityBimodality.zip
   ```

   Use `md5sum` on Linux.

4. Inspect and unpack the archive:

   ```bash
   unzip -l EccentricityBimodality.zip
   unzip EccentricityBimodality.zip
   ```

5. Confirm that the extracted archive contains ten model folders,
   each containing `BSE_Double_Compact_Objects.csv` and
   `BSE_Supernovae.csv`, as listed in the Zenodo model description.

## Notes

| Item | Note |
|---|---|
| Storage | Allow at least 8 GB of free disk space. |
| Dataset version | V1 and V2 have identical published simulation archive MD5 checksums. V2 was used. |
| Observational data | [`DNS_properties_updated.txt`](https://zenodo.org/records/21651784/files/DNS_properties_updated.txt?download=1) is available in V1 only and contains supplementary observational DNS data. |
| File format | CSV rather than HDF5, with three header rows specifying data types, units, and column names. |
| Missing outputs | `BSE_System_Parameters`, `BSE_RLOF`, `BSE_Common_Envelopes`, and `Run_Details` are not included. See the [README](README.md#before-you-start) for dataset caveats. |
| Dataset verification | Confirmed locally on 2026-12-22 that all ten extracted model directories match those listed in the Zenodo description. Each contains `BSE_Double_Compact_Objects.csv` and `BSE_Supernovae.csv`, as expected. |
