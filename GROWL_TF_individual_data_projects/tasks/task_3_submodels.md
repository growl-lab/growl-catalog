# Task 3: The submodels and the fiducial model

The goal of this task is a complete overview of the simulations in your dataset: which submodels
exist, which one is the fiducial model, what each of the other submodels changes, and the names
we will use for them in GROWL.

**Deliverables** (in `individual_project_folders/<dataset-name>/`)

- `submodels.md`, filled in using the [template](../template_dataset_folder/submodels.md)
- the row "Submodels" in your README updated
- an entry in `log_history.md`

Please post any questions in your Discord channel. Working out what the submodel names mean often
takes some guessing at first, so do ask early.

If you use an LLM for this task, please read [Using LLMs](../README.md#using-llms) first.

## 3.1 What we mean by a submodel

Most population synthesis papers run more than one simulation: a fiducial (default) model and a
set of variations, in which one uncertain assumption is changed at a time (for example the mass
transfer efficiency, the common-envelope efficiency, or the supernova kicks). In GROWL we call each
of these simulations a submodel. Papers use different words for the same thing ("model variation",
"run", "model A/B/C"). The data are organised as

```
<PATH>/<dataset-name>/<submodel>/<file>
```

Some datasets have only one submodel. In that case this task is short; just note this in
`submodels.md`.

## 3.2 List the submodels and find the fiducial model

- List every submodel, including the ones you did not download. The paper sometimes describes more
  submodels than were published as data; please write down both numbers.
- Identify the fiducial model. If the paper does not say this explicitly, look for the model that
  is used in most figures, or the one that matches the default values in the paper's parameter
  table. If it is not clear, write "unclear" and ask on Discord.
- Work out what the names mean. Authors usually encode the changed parameter in the file or folder
  name (e.g. `alpha0_1beta0_25`, `zetaHG4.5`, `unstableCaseBB`, `modelB`). Use the paper to work
  out what each part refers to. This is one of the most useful parts of this task, as it allows
  others to use the data without reading the full paper.

## 3.3 Naming

- The dataset name is the name of your folder: all lowercase, `<first author>-<yyyy>-<tag>`
  (e.g. `vanson-2022-nopeaks`).
- The GROWL submodel name should stay as close as possible to the name in the archive, usually the
  archive file name without `.tar.gz`. Only change what is necessary: replace `.` by `_`
  (`beta0.5zetaHG4.5` becomes `beta0_5zetaHG4_5`), and replace spaces and `/` by `_`. Please do not
  shorten or reorder the name, so that anyone can match a folder to the file they downloaded.
- The short label is used in plot legends and can be more readable (`fiducial`, `zeta = 4.5`,
  `model B`).
- These names will be used on the data server and in the catalog, so please propose them in your
  Discord channel first and wait for a mentor to confirm them before you rename any folders.

## 3.4 Log and submit

Fill in `submodels.md`, update the row "Submodels" in your README, add an entry to
`log_history.md`, and open a pull request.
