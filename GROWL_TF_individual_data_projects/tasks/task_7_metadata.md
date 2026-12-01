# Task 7: Check the metadata of your dataset

The GROWL metadata table (the "Pop Synth Ledger", made by Julia) lists the model assumptions of
each population synthesis paper: initial conditions, stellar winds, mass transfer, common envelope,
supernovae, and so on. Most of the entries were extracted from the papers with the help of an LLM.
The goal of this task is to check the most important entries for your dataset against the paper
and the data, and to resolve the entries that are marked for verification.

**Deliverables** (in `individual_project_folders/<dataset-name>/`)

- `metadata_verification.md`, filled in using the [template](../template_dataset_folder/metadata_verification.md)
- your findings posted in your Discord channel
- an entry in `log_history.md`

If anything is unclear, please ask in your Discord channel.

If you use an LLM for this task, please read [Using LLMs](../README.md#using-llms) first.

## 7.1 Find your dataset in the metadata table

The table is [`meta_data/pop_synth_ledger_2.html`](../../meta_data/pop_synth_ledger_2.html). It is
an interactive HTML page: download it and open it in your browser (GitHub only shows its source
code). It has one column per paper, so look for the paper that belongs to your dataset.

If your dataset is not in the table, open a GitHub issue with the title
"Missing table in metadata table: `<dataset-name>`", and mention Julia (`@julia-haynes`) in it. Julia
will add your dataset and fill in most of the entries. You can continue with the next task in the
meantime.

## 7.2 Check the initial conditions

The initial conditions determine which binaries were simulated, so errors here affect everything
that is computed from the data (for example the formation efficiency). For every initial parameter
that the table lists for your dataset, compare the value in the table with the paper and with the
data:

- the primary mass range (and the initial mass function);
- the secondary mass or mass ratio range (and its distribution), and the minimum secondary mass;
- the initial semi-major axis (or orbital period) range, and its distribution;
- the initial eccentricity;
- the metallicities (the range, and whether they are a fixed set of values or sampled from a
  distribution).

Check the minimum and maximum values in the data itself, and the settings in `run_details.csv`
(Task 2).

Note that this task uses the standardized column names from Task 6, not the names in your
original data file. For the initial conditions these are `mass1_zams`, `mass2_zams`,
`semi_major_axis_zams`, `eccentricity_zams` and `metallicity_zams`, in the group `systems` (see
the [standard columns](https://github.com/growl-lab/growl-tools/blob/main/docs/standard_columns.md)).
Your original file may call them differently (in COMPAS, for example, `Mass@ZAMS(1)` in
`BSE_System_Parameters`); `column_mapping.md` from Task 5 shows which name corresponds to which.

The minimum and maximum of every column are already listed in `data_headers.csv` (Task 5): look
for the rows where `standard_column` is one of the names above. Note that these values are in the
unit of your original file (the column `unit_in_file`), which is not always the standard unit.

You can also read the values in Python with growl-tools. This works both on your original file
and on the standardized file from Task 6, and gives the values under the standard names and in
the standard units (masses in Msun, semi-major axes in AU):

```python
from growl_tools.standard_format import read_standard

systems = read_standard("<file>.h5", "systems")
for column in ["mass1_zams", "mass2_zams", "semi_major_axis_zams", "eccentricity_zams",
               "metallicity_zams"]:
    if column in systems:
        print(f"{column:22s} min = {systems[column].min():.4g}   max = {systems[column].max():.4g}")
```

Note that the range found in the data can differ slightly from the range that was sampled. It
is often a bit narrower, and not every file contains all binaries (some files only contain the
double compact objects). It can also be a bit wider: COMPAS adjusts the masses of binaries whose
stars already overflow their Roche lobes at birth (the column `equilibrated_at_birth`), so a few
binaries can have a `mass1_zams` below the sampled minimum. If a value in the table disagrees with the paper or the data, write down what you think
the correct value is, and where it comes from.

## 7.3 Check the entries marked for verification

Some entries in the table are marked "verify by student": the LLM extraction was not certain about
them. Julia can provide the list of these entries for your dataset (ask her in your Discord channel
or in the GitHub issue). For each of them, look up the value in the paper (and, where possible, in
`run_details.csv`) and write down what you think the correct value is, with the section, table or
equation it comes from.

Then post these entries and your proposed solutions in your Discord channel, so that Julia and the
co-leads can update the table.

## 7.4 Log and submit

Add an entry to `log_history.md` and open a pull request with `metadata_verification.md`.
