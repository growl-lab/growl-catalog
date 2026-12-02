# riley-2021-che: download instructions

| | |
|---|---|
| **Source** | [Zenodo record 5595426](https://zenodo.org/records/5595426) |
| **DOI and version downloaded** | [10.5281/zenodo.5595426](https://doi.org/10.5281/zenodo.5595426); release v1, published 2021-07-01; label checked directly on Zenodo on 2026-12-02 |
| **Downloaded by, and when** | Hamza Ghani; existing main archive inspected and documented 2026-11-26 to 2026-12-01 |
| **Total size** | Main archive 2,970,906,755 bytes; extracted main HDF5 7,108,423,440 bytes. SampledZ archive 6,857,364,006 bytes, not downloaded. |

## Files

| File | Direct download | Size (bytes) | MD5 | Status |
|---|---|---:|---|---|
| COMPAS_Output.zip | https://zenodo.org/records/5595426/files/COMPAS_Output.zip?download=1 | 2970906755 | bf25e5083efbe36cd4048797db88531b | Downloaded; local HDF5 inspected |
| COMPAS_Output_SampledZ.zip | https://zenodo.org/records/5595426/files/COMPAS_Output_SampledZ.zip?download=1 | 6857364006 | c4fed358062b322cdefe12c99ca4263e | Not downloaded or inspected in this update |

The Zenodo description says the first file supports most of the paper; SampledZ supports Figure 14 (Section 4.4.5). It is a separate sampling product; it is not assumed to be a fifth wind model.

## Repeatable recipe

Choose a local data directory outside the Git repository. Check space first: the main archive plus its extracted HDF5 require about 10.1 GB in decimal units, before any derived products. Allow substantially more if downloading SampledZ too.

```bash
mkdir -p riley-2021-che
cd riley-2021-che
df -h .
curl -L -C - -o COMPAS_Output.zip 'https://zenodo.org/records/5595426/files/COMPAS_Output.zip?download=1'
md5 COMPAS_Output.zip
unzip -l COMPAS_Output.zip
unzip -n COMPAS_Output.zip
```

On Linux use `md5sum` instead of `md5`. Compare with the checksum in the table. Repeating the curl command resumes an interrupted download. `unzip -n` preserves an existing extracted file.

For the optional second product:

```bash
curl -L -C - -o COMPAS_Output_SampledZ.zip 'https://zenodo.org/records/5595426/files/COMPAS_Output_SampledZ.zip?download=1'
md5 COMPAS_Output_SampledZ.zip
unzip -l COMPAS_Output_SampledZ.zip
unzip -n COMPAS_Output_SampledZ.zip
```

These terminal commands are a reproducible recipe, not a claim that both archives were downloaded during this update. The existing main file is at `research_project_data/Riley21CHE/COMPAS_Output.h5` in the local workspace.

## Parameter settings check

With Python and h5py installed:

```python
import h5py
with h5py.File('COMPAS_Output.h5', 'r') as f:
    print(list(f.keys()))
    print(dict(f.attrs))
```

Rechecked on 2026-12-01: groups are `CommonEnvelopes`, `DoubleCompactObjects`, `Supernovae`, and `SystemParameters`. There is no `Run_Details` or `Details` group, and no root attributes. The saved archive listing contains only `COMPAS_Output.h5`, so there is no separate settings file in that archive. No `run_details.csv` is supplied because no such settings source exists in this inspected product.

The version cannot be compared against a settings file. The paper's Acknowledgements resolve the apparent difference: simulations used the special build `v02.11.01a`; its functionality was integrated into public `v02.11.04`. This is a statement from the paper, not a version inferred from HDF5 contents. SampledZ has not been checked for settings.

## Notes

- Main archive extracted file size: 7,108,423,440 bytes, from its saved archive listing.
- The earlier inspection recorded a matching main-archive MD5. This update reopened the HDF5 rather than repeating the multi-GB archive checksum.
- Four `SystemParameters/WR_Multiplier` values (0, 0.2, 0.6, 1) each have 3,000,000 rows. Floor accepted the proposed folder names on 2026-12-02; the original file has not been split or renamed.
- Keep all simulation archives and HDF5 files local. Only documentation goes into the PR.
