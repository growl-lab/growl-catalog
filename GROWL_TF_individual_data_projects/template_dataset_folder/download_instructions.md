<!--
TEMPLATE for Task 2. Copy to individual_project_folders/<dataset-name>/download_instructions.md
and replace every <...>. Remove this comment.
-->

# &lt;dataset-name&gt;: download instructions

| | |
|---|---|
| **Source** (Zenodo record or website) | |
| **DOI and version downloaded** | |
| **Downloaded by, and when** | |
| **Total size** (archives / unpacked) | |

## Files

One row per file you downloaded. The direct link is the one that downloads the file from the
terminal (for Zenodo: `https://zenodo.org/records/<record>/files/<file name>?download=1`).

| File | Size | Direct download link | MD5 checksum (optional) |
|---|---|---|---|
| | | | |

## Step by step

Write every step so that someone else can follow it **literally**: the real commands with the
real file names.

1. Make the folder for the data (replace `<PATH>` with where you keep data on your machine):

   ```bash
   mkdir -p <PATH>/<dataset-name>
   cd <PATH>/<dataset-name>
   ```

2. Download:

   ```bash
   wget -c "<direct download link>" -O <file name>
   ```

3. Unpack:

   ```bash
   tar -xvzf <file name>
   ```

4. *(Optional)* Check the checksum against the one on the Zenodo page:

   ```bash
   md5 <file name>          # macOS (md5sum on Linux)
   ```

5. <!-- any other step: renaming folders, deleting the archive after unpacking, ... -->

## Notes

Difficulties, surprises and anything the next person should know (a download that stopped,
an archive that contained something different from what the website said, ...).

| What went wrong | How I solved it |
|---|---|
| | |
