<!--
TEMPLATE for Task 2. Copy to individual_project_folders/<dataset-name>/download_instructions.md
and replace every <...>. Remove this comment.
-->

# vanson-2020-pisngap: download instructions

| | |
|---|---|
| **Source** (Zenodo record or website) | https://arxiv.org/abs/2004.05187 |
| **DOI and version downloaded** | doi:10.5281/zenodo.3871801 (2020, CC-BY 4.0) |
| **Downloaded by, and when** | 12/25/2026 |
| **Total size** (archives / unpacked) | (801.7 MB / 2.29 GB) |

## Files

One row per file you downloaded. The direct link is the one that downloads the file from the
terminal (for Zenodo: `https://zenodo.org/records/<record>/files/<file name>?download=1`).

| File | Size | Direct download link | MD5 checksum (optional) |
|---|---|---|---|
|COMPASdata_VanSonETALL2020.tar| 801.7 MB | https://zenodo.org/records/3871801/files/COMPASdata_VanSonETALL2020.tar?download=1 | |

## Step by step

Write every step so that someone else can follow it **literally**: the real commands with the
real file names.

1. Open the terminal. Here, you will do some commands. Make a new folder for the data (replace `<PATH>` with where you keep data on your machine):

   Command Template:
   ```bash
   mkdir -p <PATH>/<new-folder-name>
   cd <PATH>/<new-folder-name>
   ```
   Filled-in Command: 
   ```bash
   mkdir -p /Users/raunak/Documents/VS-Code-Folders/Gravitational-Wave-Paleontology-Lab/data-vanson-2020-pisngap
   cd /Users/raunak/Documents/VS-Code-Folders/Gravitational-Wave-Paleontology-Lab/data-vanson-2020-pisngap
   ```


2. Download. Replace `<file-name>` with whatever you want the file to be called (include the file extension). In this case, it would best make sense to replace it with `COMPASdata_VanSonETALL2020.tar`

   Command Template (need to add a file name):

   ```bash
   wget -c "https://zenodo.org/records/3871801/files/COMPASdata_VanSonETALL2020.tar?download=1" -O <file-name>
   ```
   Filled-in Command (can copy-paste into terminal):

   ```bash
   wget -c "https://zenodo.org/records/3871801/files/COMPASdata_VanSonETALL2020.tar?download=1" -O COMPASdata_VanSonETALL2020.tar
   ```

3. Unpack (replace `<file name>` with the name you chose)

   Template:
   ```bash
   tar -xvzf <file name>
   ```
   Filled-in Command:
   ```bash
   tar -xvzf COMPASdata_VanSonETALL2020.tar
   ```

4. *(Optional)* Check the checksum against the one on the Zenodo page:

   ```bash
   md5 <file name>          # macOS (md5sum on Linux)
   ```



## Notes

Difficulties, surprises and anything the next person should know (a download that stopped,
an archive that contained something different from what the website said, ...).

| What went wrong | How I solved it |
|---|---|
| | |
