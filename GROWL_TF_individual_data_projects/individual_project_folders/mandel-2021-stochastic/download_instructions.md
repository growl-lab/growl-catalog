<!--
TEMPLATE for Task 2. Copy to individual_project_folders/<dataset-name>/download_instructions.md
and replace every <...>. Remove this comment.
-->

# &lt;mandel-2021-stochastic&gt;: download instructions

| | |
|---|---|
| **Source** (Zenodo record or website) | [Zenodo 5154162](https://zenodo.org/records/5154162) |
| **DOI and version downloaded** | v1 2021; [doi:10.5281/zenodo.5154162](https://doi.org/10.5281/zenodo.5154161) |
| **Downloaded by, and when** | Naagaa Prachet Kadaba Pradeep, 12-22-2026 |
| **Total size** (archives / unpacked) | 1.5 GB / 1.49 GB (Z) ; 1.5 GB / 1.48 GB (Z01)|

## Files

One row per file you downloaded. The direct link is the one that downloads the file from the
terminal (for Zenodo: `https://zenodo.org/records/<record>/files/<file name>?download=1`).

| File | Size | Direct download link | MD5 checksum (optional) |
|---|---|---|---|
| COMPAS_Output_Z01.solar.h5 | | https://zenodo.org/records/5154162/files/COMPAS_Output_Z0.1solar.h5?download=1 | |
| COMPAS_Output_Zsolar.h5 | | https://zenodo.org/records/5154162/files/COMPAS_Output_Zsolar.h5?download=1 | |

## Step by step

Write every step so that someone else can follow it **literally**: the real commands with the
real file names.

1. Make the folder for the data (replace `<PATH>` with where you keep data on your machine):

   ```bash
   mkdir -p <PATH>/COMPAS_Output_Z01_solar
   cd <PATH>/COMPAS_Output_Z01_solar
   ```

2. Download:

   ```bash
   curl -L -C - -o COMPAS_Output_Z01_solar "https://zenodo.org/records/5154162/files/COMPAS_Output_Z0.1solar.h5?download=1" 
   ```

3. Unpack if necessary (my dataset did not need unpacking):

   ```bash
   tar -xvzf COMPAS_Output_Z01_solar
   ```

4. *(Optional)* Check the checksum against the one on the Zenodo page:

   ```bash
   md5 COMPAS_Output_Z01_solar         # macOS (md5sum on Linux)
   ```

5. Repeat for second dataset, which I named "COMPAS_Output_Z_solar"

6. My data file was kept in a folder in the desired location. I let it remain within that folder (no unpacking necessary)<!-- any other step: renaming folders, deleting the archive after unpacking, ... -->

## Notes

Difficulties, surprises and anything the next person should know (a download that stopped,
an archive that contained something different from what the website said, ...).

| What went wrong | How I solved it |
|---|---|
| wget command to download did not work on my computer | I realized it was not installed, but the curl command worked, it is an alternative |
| the unpacking command did not work for me | I realized that I did not need to unpack as the dataset was not in a compressed format |
