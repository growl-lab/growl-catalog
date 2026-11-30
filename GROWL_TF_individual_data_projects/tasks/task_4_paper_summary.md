# Task 4: Read the paper and summarise it

In Task 1 you found the paper; in this task you read it. The goal is a short summary, in your own
words, of what the paper is about, which types of double compact objects it studies, and which of
its figures we can reproduce with the population synthesis data.

**Deliverables** (in `individual_project_folders/<dataset-name>/`)

- `paper_summary.md`, filled in using the [template](../template_dataset_folder/paper_summary.md)
- an entry in `log_history.md`

If anything is unclear, please ask in your Discord channel. If your dataset has no paper, you can
skip this task; please note this in `log_history.md`.

## Using an LLM

You may use an LLM (ChatGPT, Claude, ...) to help you brainstorm, or to explain a passage you find
hard. That is allowed and often useful.

However, everything you write in `paper_summary.md` must be in your own words and checked by you
against the paper. Language models can invent results, mix up similar papers by the same authors,
and quote numbers that are not in the paper. For a catalog that other people rely on, that is worse
than no entry at all. So for every statement, note the section, figure or table it comes from; if
you cannot find it in the paper, leave it out. These papers assume a lot of background knowledge,
so it is completely normal to have questions: please ask on Discord rather than write something you
have not verified.

## 4.1 Goal and findings

Read the abstract and the conclusions (usually the last section, e.g. "Summary and conclusions").
Together these usually contain what you need; the introduction explains why the question matters.
Answer the following in 3 to 6 sentences in total:

- What question does the paper ask?
- What did they find? (the main results)
- Why does it matter / what does it change?
- Which section or figure did I get each of these from?

## 4.2 Which double compact object (DCO) types does the paper investigate?

Indicate which of the following the paper studies, and add a note on what this means for the data:

- BBH: binary black holes (black hole + black hole)
- BHNS: black hole + neutron star
- BNS: binary neutron stars (neutron star + neutron star)
- all three
- something else (e.g. white dwarfs, triples)

Note that what the paper studies and what the data file contains are not always the same. For
example, a paper may only discuss BBH and BHNS while the data file also contains BNS, or the authors
may have removed all other systems before publishing the data. Please note any difference you are
aware of.

## 4.3 Which figures can we reproduce with the data?

This part is difficult, and the distinction is subtle, so we expect it to need several rounds of
feedback. Please share your list in your Discord channel and check it with the co-leads before you
consider it done, and ask whenever you are not sure whether a figure belongs in the list.

We only want the figures that can be made directly from the population synthesis data, i.e. figures
that show the content of the simulation. In practice, the quantity on the y-axis (for a histogram)
or in the colour scale is one of:

- the **number of systems in the simulation** (counts, or weighted counts);
- the **formation efficiency** (number of systems per unit star-forming mass, in M☉⁻¹);
- the **intrinsic merger rate** (preferably in Gpc⁻³ yr⁻¹, possibly per unit mass).

Do not include results that are based on something else, such as analytical derivations,
observational data on their own, schematics or examples of a single binary.

For every figure in your list, note what is on each axis, which of the three quantities above it
shows, which DCO type it refers to, and which submodels appear in it. Include appendix figures if
they qualify, and mention any table in the paper that is useful for understanding the data (for
example a table of all physics settings and submodels).

## 4.4 Log and submit

Add an entry to `log_history.md` and open a pull request. For section 4.3, also note in the log
which co-lead checked your list and when.
