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

Check the minimum and maximum values in the data itself, using the initial-condition columns (in
COMPAS: `Mass@ZAMS(1)`, `Mass@ZAMS(2)`, `SemiMajorAxis@ZAMS`, `Eccentricity@ZAMS`,
`Metallicity@ZAMS(1)` in `BSE_System_Parameters`) and the settings in `run_details.csv` (Task 2). The minimum and maximum values are also listed in
`data_headers.csv` (Task 5).
For example:

```python
import h5py

with h5py.File("<file>.h5", "r") as f:
    group = f["BSE_System_Parameters"]
    for column in ["Mass@ZAMS(1)", "Mass@ZAMS(2)", "SemiMajorAxis@ZAMS", "Metallicity@ZAMS(1)"]:
        if column in group:
            values = group[column][()]
            print(f"{column:25s} min = {values.min():.4g}   max = {values.max():.4g}")
```

Note that the range found in the data can be slightly narrower than the range that was sampled,
and that not every file contains all binaries (some files only contain the double compact
objects). If a value in the table disagrees with the paper or the data, write down what you think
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
