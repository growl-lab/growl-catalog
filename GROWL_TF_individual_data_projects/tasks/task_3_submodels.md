# Task 3: The submodels and the fiducial model

The goal of this task is a complete overview of the simulations in your dataset: which submodels
exist, which one is the fiducial model (if there is one), what each submodel changes, and the
names we will use for them in GROWL.

**Deliverables** (in `individual_project_folders/<dataset-name>/`)

- `submodels.md`, filled in using the [template](../template_dataset_folder/submodels.md)
- the row "Submodels" in your README updated
- an entry in `log_history.md`

Please post any questions in your Discord channel. Working out what the submodel names mean often
takes some guessing at first, so do ask early.

If you use an LLM for this task, please read [Using LLMs](../README.md#using-llms) first.

## 3.1 What we mean by a submodel

Most population synthesis papers run more than one simulation: often a fiducial (default) model
and a set of variations, in which one uncertain assumption is changed at a time (for example the
mass transfer efficiency, the common-envelope efficiency, or the supernova kicks). Not every
dataset has a fiducial model, though: some papers explore a grid of models without choosing a
default one. In GROWL we call each of these simulations a submodel. Papers use different words for
the same thing ("model variation", "run", "model A/B/C"). The data are organised as

```
<PATH>/<dataset-name>/<submodel>/<file>
```

### If your dataset has only one simulation

Some datasets contain only one simulation (no variations). We then treat it as a dataset with one
submodel, so that every dataset has the same folder structure and the scripts in the next tasks
work in the same way:

- keep the submodel folder: `<PATH>/<dataset-name>/<submodel>/<file>`;
- name the submodel after the archive (following the naming rules in 3.3) if that name means
  something, for example `Z_all`; otherwise call it `fiducial`;
- in `submodels.md`, write 1 for the number of submodels, mark this submodel as the fiducial
  model, and fill in a single row in the table. In the column "What is varied", write "(only
  simulation)".

The rest of this task (3.2) then only needs a short check that the paper indeed describes a single
simulation.

## 3.2 List the submodels and find the fiducial model

- List every submodel, including the ones you did not download. The paper sometimes describes more
  submodels than were published as data; please write down both numbers.
- Identify the fiducial model, if there is one. If the paper does not say this explicitly, look
  for the model that is used in most figures, or the one that matches the default values in the
  paper's parameter table. If the paper does not define a fiducial model, write "none (not
  defined in the paper)"; that is a valid answer. If you are not sure, write "unclear" and ask on
  Discord.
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
