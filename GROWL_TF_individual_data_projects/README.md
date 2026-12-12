# GROWL Task Force: individual data projects

Each GROWL Task Force member works on **one published population-synthesis dataset**. Every
dataset has **one folder** here. If several people work on the same dataset, they share that
folder and split the deliverables between them. You share your work by opening a
**pull request (PR)**; a GROWL mentor reviews it and merges it into the repository.

## Stay in touch: hands-on sessions and Discord

**Please use the hands-on sessions!** They are the best place to:

- **check in on the results you found**, even small or half-finished ones;
- **show examples**: a plot, a strange column in the data file, a table you filled in;
- **discuss the science** of your paper and your dataset with the rest of the task force.

Don't wait until a step is "done" to show it. Intermediate results are exactly what we want to see,
and nobody has looked at most of these datasets this way before, so what you find is new.

**Post on Discord** (your dataset channel, or the shared "individual projects" channel):

- **any questions**, about the data, the paper, the physics, git, anything. If you're stuck for
  more than a short while, ask. Someone else probably has the same question.
- **cool updates**: plots, surprises, things that match (or don't match) the paper. Everyone
  would love to see them.

**Which dataset is whose?** See [DATASETS.md](DATASETS.md): every dataset, who works on it, and
what we know about its files so far.

GitHub is for submitting your work; Discord and the hands-on sessions are for talking about it.
Please don't use GitHub issues for questions.

```
GROWL_TF_individual_data_projects/
├── README.md                          <- this file
├── DATASETS.md                        <- who works on which dataset, and the checks so far
├── tasks/                             <- the tasks, one file each (read only, don't edit)
│   ├── task_1_dataset_details.md
│   ├── task_2_download_data.md
│   ├── task_3_submodels.md
│   ├── task_4_paper_summary.md
│   ├── task_5_data_file.md
│   ├── task_6_standardize.md
│   ├── task_7_metadata.md
│   ├── task_8_formation_efficiency.md
│   ├── task_9_cosmic_integration.md
│   └── archive/                       <- the old step 1 notebook, for reference
├── template_dataset_folder/           <- templates for every file you deliver
└── individual_project_folders/
    └── <dataset>/                     <- one folder per DATASET, e.g. broekgaarden-2022-dcorates
        ├── README.md                  <- the critical details of the dataset (Task 1)
        ├── log_history.md             <- critical updates, oldest first (all tasks)
        ├── download_instructions.md   <- how to download the data (Task 2)
        ├── run_details.csv            <- the simulation's parameter settings (Task 2)
        ├── submodels.md               <- submodels and the fiducial model (Task 3)
        ├── paper_summary.md           <- paper summary and reproducible figures (Task 4)
        ├── data_headers.csv           <- columns in the data file (Task 5, generated)
        ├── column_mapping.md          <- mapping onto the standard columns (Task 5)
        ├── standardization_report.md  <- conversion to the standard format (Task 6, generated)
        ├── metadata_verification.md   <- check of the metadata table (Task 7)
        ├── formation_efficiency.md    <- formation efficiencies (Task 8)
        ├── merger_rates.md            <- merger rates (Task 9)
        └── figures/                   <- optional: small PNGs you refer to
```

## Dataset names

The folder name is the **dataset name** used everywhere in GROWL (folders on the data server,
this repository, the catalog). It is all lowercase:

```
<first author>-<4-digit year>-<short tag>        e.g. vanson-2022-nopeaks, riley-2021-che
```

Only letters, digits and hyphens. A mentor chooses the dataset name when the dataset is assigned,
creates its folder, and opens a **checklist issue** for it on GitHub (one per dataset), in which
you tick off the tasks as you complete them. The submodel names are proposed by you and confirmed
by a mentor in Task 3.

## Working together on one dataset

- Each deliverable has **one owner**: the checklist issue for your dataset says who does what.
  Only edit files you own, so you don't overwrite each other's work (or get merge conflicts).
- Everyone writes in the shared `log_history.md`, in one list, oldest first. Start each entry
  with the date and your name, e.g. `### 2026-11-20 (Joseph): uploaded run_details.csv`.

### How to add an entry to `log_history.md`

Add it at the **bottom** of the list, in this format:

```markdown
### YYYY-MM-DD (Your Name): one-line summary

- what you did, found, decided or changed
- links to the files you added, e.g. [run_details.csv](run_details.csv)
- next steps or open questions, if any
```

Don't edit or delete earlier entries; if something turns out to be wrong, add a new entry that
corrects it.

---

## The three rules

1. **Only change files inside your dataset's folder.** If you think something outside it should
   change (a task, a template, this README), ask on Discord.
2. **Never upload data.** No `.h5` / `.hdf5` files, no `.zip` / `.tar.gz` archives, no large
   tables. The data stays on your own machine (later: the GROWL server). An automatic check rejects
   data files and any file larger than 10 MB.
3. **Every change goes through a pull request.** Nobody pushes directly to `main`. That is not
   because we don't trust you: it gives a mentor a chance to see your work and comment on it.

---

## Using LLMs

You are encouraged to use LLMs (ChatGPT, Claude, ...) in your project: to brainstorm, to explain a
passage in a paper that you find hard, or to help you write code. This is allowed and often useful.

Please be critical of what they give you, though. LLMs can sound confident while being wrong: they
invent results and references, mix up similar papers by the same authors, quote numbers that are
not in the paper, and write code that runs but does the wrong thing. You are responsible for
everything you upload. You should be able to explain and defend every entry, value and result,
and say where it comes from: a section, table or figure in the paper, the code documentation, or
the data itself. If you cannot, leave it out, or mark it as not verified and ask on Discord.

---

## What goes in your folder

Every file has a template in [`template_dataset_folder/`](template_dataset_folder/): copy it into
your folder and fill it in. Use exactly these file names.

| File | What it is | Task |
|---|---|---|
| `README.md` | The critical details of the dataset: where the data and paper are, which code and version made it, how to cite it. | 1 |
| `log_history.md` | The critical updates for the project, oldest first: what you did, found, decided; open questions. Informal discussion stays on Discord. | all |
| `download_instructions.md` | The exact recipe to download the data: direct links, the commands you typed, notes. Someone else must be able to follow it literally. | 2 |
| `run_details.csv` | The simulation's parameter settings (COMPAS `Run_Details`, first row), one `option,value` line per setting. | 2 |
| `submodels.md` | All submodels, the fiducial model, and their GROWL names. | 3 |
| `paper_summary.md` | A summary of the paper, the DCO types it studies, and the figures we can reproduce with the data. | 4 |
| `data_headers.csv`, `column_mapping.md` | Every group and column in the data file, and how they map onto the GROWL standard columns. Generated by `growl-check-columns`; the mapping is then completed by you. | 5 |
| `standardization_report.md` | What was converted to the GROWL standard format, and the checks. Generated by `growl-standardize`; the standardized data files themselves stay with the data, not in the repository. | 6 |
| `metadata_verification.md` | The check of the metadata table for this dataset: initial conditions, and the entries marked for verification. | 7 |
| `formation_efficiency.md`, `formation_efficiency_<submodel>.csv` | The formation efficiencies per metallicity bin, with the sampling setup and a comparison with the paper. | 8 |
| `merger_rates.md`, `merger_rates_<submodel>.csv` | The merger rate densities (Gpc⁻³ yr⁻¹) as a function of redshift, with a comparison with the paper. | 9 |
| `figures/*.png` | Small plots you refer to. | optional |

More tasks and deliverables will be added; each task file in [`tasks/`](tasks/) lists what to
deliver.

### The metadata table

The model assumptions of every dataset are collected in one table for all of GROWL, made by Julia:
[`meta_data/pop_synth_ledger_2.html`](../meta_data/pop_synth_ledger_2.html) (an interactive HTML
page; download it and open it in your browser). In Task 7 you check the entries for your dataset
and write down your findings in `metadata_verification.md`.

**Notebooks:** if you upload a notebook, make sure it isn't huge (a few MB at most). If it has
many large plots, clear those outputs (*Edit → Clear Outputs of All Cells* in Jupyter) and save the
plots you want to keep as PNGs in `figures/`.

---

## How to submit your work

You have write access to this repository, so you can make a **branch**, push it, and open a pull
request. Choose whichever route you're comfortable with.

### Route A: in the browser (no git needed)

1. Go to your folder on GitHub:
   `https://github.com/growl-lab/growl-catalog/tree/main/GROWL_TF_individual_data_projects/individual_project_folders/<dataset>/`
2. **To upload files:** click **Add file → Upload files**, drag your files in.
   **To edit your README:** open `README.md`, click the pencil icon.
3. At the bottom, choose **"Create a new branch for this commit and start a pull request"**. Give
   the branch a name like `Joseph/step1-download`, then click **Propose changes**.
4. On the next page, write a short description and click **Create pull request**.

### Route B: on the command line

One-time setup:

```bash
git clone https://github.com/growl-lab/growl-catalog.git
cd growl-catalog
```

Each time you want to submit something:

```bash
git switch main
git pull                                      # get everyone else's latest work
git switch -c <YourName>/<what>               # e.g. Joseph/step1-download
# ... work in your folder ...
git add GROWL_TF_individual_data_projects/individual_project_folders/<dataset>
git status                                    # check: only your folder, no data files
git commit -m "<dataset>: <what you did>"
git push -u origin <YourName>/<what>
```

Then open the link that `git push` prints (or go to the repository page and click **Compare & pull
request**), write a short description, and click **Create pull request**.

### After you open the pull request

- The automatic checks run (you'll see a green ✓ or a red ✗). If one fails, the details tell you
  why; usually it is a file that is too large or a data file.
- A GROWL mentor reviews it. They may approve it straight away or leave comments.
- To respond to comments, **keep working on the same branch** and push again (or, in the browser,
  edit the file on that branch). The pull request updates automatically.
- Once approved, a mentor merges it. Then start your next piece of work from a fresh `main`
  (`git switch main && git pull`).

**Small and often beats big and rare.** Open a pull request after each task or two; don't wait
until the whole step is done. We'd love to see intermediate results.

---

## Need help?

- Git or GitHub problems: ask on Discord, and paste the error message.
- Stuck on a task, or found something odd in the data: write it in your `README.md` and ask on
  Discord. "This isn't in the file" or "the paper doesn't say" is a useful result.
