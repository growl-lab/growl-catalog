# vanson-2022-weightymatter: download instructions

| | |
|---|---|
| **Source** (Zenodo record or website) | [Zenodo 5544170](https://zenodo.org/records/5544170) |
| **DOI and version downloaded** | [10.5281/zenodo.5544170](https://doi.org/10.5281/zenodo.5544170), version v1 downloaded |
| **Downloaded by, and when** | Tanmoy Bhowmik, logged on 2026-11-07 |
| **Total size** (archives / unpacked) | 8.1 GB /19.8 GB |

## Files

| File | Size | Direct download link | MD5 checksum (optional) |
|---|---|---|---|
| `COMPAS_Output_wRates.tar.gz` | 8.1 GB | <https://zenodo.org/records/5544170/files/COMPAS_Output_wRates.tar.gz?download=1> | `d121f3842b24905c8f32420d5794df86` |

## Step by step

Replace `<PATH>` with where you keep data on your machine.

1. Make the folder for the data:

   ```bash
   mkdir -p <PATH>/vanson-2022-weightymatter
   cd <PATH>/vanson-2022-weightymatter
   ```

2. Download. If the connection drops, run the same command again to resume.

   ```bash
   wget -c "https://zenodo.org/records/5544170/files/COMPAS_Output_wRates.tar.gz?download=1" -O COMPAS_Output_wRates.tar.gz
   ```


3. Unpack:

   ```bash
   tar -xvzf COMPAS_Output_wRates.tar.gz
   ```

4. *(Optional)* Check the checksum. It should be `d121f3842b24905c8f32420d5794df86`.

   ```bash
   md5sum COMPAS_Output_wRates.tar.gz    # Linux
   ```


5. Check the groups in the file:

   ```bash
   h5ls COMPAS_Output_wWeights.h5
   ```

   Expect `DoubleCompactObjects`, `Details`, `SystemParameters` and three `Rates_...` groups. The run settings are in `Details` (this file has no group called `Run_Details`).



## Notes

| What went wrong | How I solved it |
|---|---|
| The archive is called `..._wRates`, but the file inside is called `..._wWeights.h5`. | This is expected. Use `COMPAS_Output_wWeights.h5`. |
| The settings group is called `Details`, not `Run_Details`. | Use `f["Details"]` in the export script. |
