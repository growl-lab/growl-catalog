# &lt;vanson-2023-sfrd&gt;: download instructions

| | |
|---|---|
| **Source** (Zenodo record or website) | https://zenodo.org/records/7612755 |
| **DOI and version downloaded** | [DOI: 10.5281/zenodo.7612755](https://doi.org/10.5281/zenodo.7612755) |
| **Downloaded by, and when** | Downloaded on 12/16/2026 by Edward |
| **Total size** (archives / unpacked) | Archived: 2.79 Gb on disk ; Unpacked: 5.24 Gb |

## Files

One row per file you downloaded. The direct link is the one that downloads the file from the
terminal (for Zenodo: `https://zenodo.org/records/<record>/files/<file name>?download=1`).

| File | Size | Direct download link | MD5 checksum (optional) |
|---|---|---|---|
| COMPAS_Output_wWeights.tar.gz | 3.0 Gb (on Zenodo)<br>2.79 (on disk) | https://zenodo.org/records/7612755/files/COMPAS_Output_wWeights.tar.gz?download=1 | Archived: 4c7094ac57425bdfb26d8bf7ab00340f<br> Unpacked .h5 file: fa4151e7244ccb2f3cca4d3ff5c2a93e |

## Step by step

Write every step so that someone else can follow it **literally**: the real commands with the
real file names.

**Specs I used for download** Windows 11 OS, Anaconda Prompt

1. Folder Creation (replace `<PATH>` with folder's location on your drive)

   ```bash
   mkdir -p <PATH>/vanson-2023-sfrd-data
   cd <PATH>/vanson-2023-sfrd-data
   ```

2. Download:

   ```bash
   curl -L -o COMPAS_Output_wWeights.tar.gz "https://zenodo.org/records/7612755/files/COMPAS_Output_wWeights.tar.gz?download=1" # WinOS

   wget -c "https://zenodo.org/records/7612755/files/COMPAS_Output_wWeights.tar.gz?download=1" -O COMPAS_Output_wWeights.tar.gz  # macOS and LinuxOS
   ```

   *(For windows: if download is interrupted for whatever reason, `-C -` can be inserted between the `-L` and `-o` arguments to resume from where the last download left off)*

3. Unpack:

   ```bash
   tar -xvzf COMPAS_Output_wWeights.tar.gz
   ```

4. *(Optional)* Check the checksum against the one on the Zenodo page:

   ```bash
   certutil -hashfile COMPAS_Output_wWeights.tar.gz MD5       # WinOS

   md5 COMPAS_Output_wWeights.tar.gz          # macOS (md5sum on Linux)
   ```

   *(Hashes for each file should match the checksum hash listed at the top, character for character)*

## Notes

There is no Parameter Settings file (no Run_Details), confirmed by Mike.
