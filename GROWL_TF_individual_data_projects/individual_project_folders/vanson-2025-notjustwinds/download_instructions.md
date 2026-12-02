<!--
TEMPLATE for Task 2. Copy to individual_project_folders/<dataset-name>/download_instructions.md
and replace every <...>. Remove this comment.
-->

# &lt;dataset-name&gt;: download instructions

| | |
|---|---|
| **Source** (Zenodo record or website) | Zenodo 14508864|
| **DOI and version downloaded** | 10.5281/zenodo.14508864 , Version V2 downloaded|
| **Downloaded by, and when** | downloaded on 2026/11/11|
| **Total size** (archives / unpacked) | 7.5GB /36.1GB|

## Files

One row per file you downloaded. The direct link is the one that downloads the file from the
terminal (for Zenodo: `https://zenodo.org/records/<record>/files/<file name>?download=1`).

| File | Size | Direct download link | MD5 checksum (optional) |
|---|---|---|---|
| simulations.tar.gz| 7.5GB| https://zenodo.org/records/14508864/files/simulations.tar.gz?download=1| 860a355e949d3ecce2c114fcad63711d|

## Step by step

Write every step so that someone else can follow it **literally**: the real commands with the
real file names.

1. Make the folder for the data (replace `<PATH>` with where you keep data on your machine):

   ```bash
   mkdir -p <PATH>/<vanson-2025-notjustwinds>
   cd <PATH>/<vanson-2025-notjustwinds>
   ```

2. Download:

   ```bash
   wget -c "<https://zenodo.org/records/14508864/files/simulations.tar.gz?download=1>" -O <simulations.tar.gz>
   ```

3. Unpack:

   ```bash
   tar -xvzf <simulations.tar.gz>
   ```

4. *(Optional)* Check the checksum against the one on the Zenodo page:

   ```bash
   md5 <simulations.tar.gz>          # macOS (md5sum on Linux)
   ```

5. <!-- any other step: renaming folders, deleting the archive after unpacking, ... -->

## Notes

Difficulties, surprises and anything the next person should know (a download that stopped,
an archive that contained something different from what the website said, ...).

| What went wrong | How I solved it |
|---|---|
| Download failed| While downloading manually from the zenodo link the downloaded faileda ta particular step, I just resumed it again  to fix it .|
