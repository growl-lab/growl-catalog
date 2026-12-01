# Task 2: Download the data and document how you did it

The goal of this task is a download recipe that someone else can follow exactly (for example in a
year, on a different machine), without having to open the paper or guess. The recipe is the main
deliverable, more than the download itself. Right after downloading, we also ask you to check
whether the data contain a parameter settings file (`Run_Details` for COMPAS).

**Deliverables** (in `individual_project_folders/<dataset-name>/`)

- `download_instructions.md`, filled in using the [template](../template_dataset_folder/download_instructions.md)
- `run_details.csv`, if the data contain a parameter settings file ([template](../template_dataset_folder/run_details.csv))
- an entry in `log_history.md`

If anything is unclear, please ask in your Discord channel.

If you use an LLM for this task, please read [Using LLMs](../README.md#using-llms) first.

## 2.1 Before you start

These files are often several GB. Check that you have enough free disk space (`df -h .` in a
terminal); unpacking roughly doubles the space needed until you delete the archive. You do not
have to download all submodels at once: start with one (the fiducial model, if you know which one
it is).

## 2.2 Download from the terminal

Large downloads in a browser can stop without warning, so we recommend the terminal. Use a direct
link that downloads the file itself, and add this link to your recipe. For Zenodo the direct link
has the form

```
https://zenodo.org/records/<record number>/files/<file name>?download=1
```

and you can download it with either of

```bash
wget -c "https://zenodo.org/records/<record>/files/<file>?download=1" -O <file>
curl -L -C - -o <file> "https://zenodo.org/records/<record>/files/<file>?download=1"
```

The `-c` (wget) and `-C -` (curl) options resume an interrupted download: if the connection drops,
run the same command again. On a Mac, `caffeinate -i wget -c ...` keeps the laptop awake during a
long download.

## 2.3 Unpack

```bash
tar -xvzf <file>.tar.gz
unzip <file>.zip
```

Put the data in `<PATH>/<dataset-name>/`, where `<PATH>` is the location where you keep data on
your own machine. Naming the submodel folders is part of Task 3.

Optionally, compare the MD5 checksum listed on Zenodo with `md5 <file>` (macOS) or `md5sum <file>`
(Linux). This is mainly useful if a file behaves strangely later on.

## 2.4 Check for a parameter settings file

As soon as you have the data, check whether they record how the simulation was run. This is the
most reliable source for the code version and the settings (more reliable than the paper).

- For COMPAS: look for a `Run_Details` group in the HDF5 file (in some older files it is called
  `Details`), or for a separate Run_Details text file. COMPAS writes it into the HDF5 file from
  v02.19.00 on; older versions and legacy COMPAS do not.
- For other codes: look for a parameter, configuration or `.ini` file in the archive or in the
  authors' repository.

You can list the groups in an HDF5 file with `h5ls <file>.h5`. If the file exists, save its first
row as `run_details.csv`, with one `option,value` line per setting. For example, in Python:

```python
import csv
import h5py

with h5py.File("<file>.h5", "r") as f:
    group = f["Run_Details"]
    with open("run_details.csv", "w", newline="") as out:
        writer = csv.writer(out)
        writer.writerow(["option", "value"])
        for name in group:
            value = group[name][0]
            if isinstance(value, bytes):
                value = value.decode().strip()
            writer.writerow([name, value])
```

Then update the row "Parameter settings file" in your README (Task 1), and check that the code
version in this file matches the version stated in the paper. If there is no such file, please
write that down; that is also a useful result.

## 2.5 Write the recipe, log and submit

Fill in `download_instructions.md` while you download: the direct link for every file, the
commands you used, and anything that did not work as expected (in the Notes section at the end).
Add an entry to `log_history.md` and open a pull request.
