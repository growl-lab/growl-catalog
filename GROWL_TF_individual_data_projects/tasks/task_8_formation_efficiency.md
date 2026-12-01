# Task 8: Calculate the formation efficiencies

The formation efficiency is the number of (merging) double compact objects that form per solar
mass of star formation. It is the quantity that connects a population synthesis simulation to the
real Universe, where we observe how much mass turns into stars, and it is the input for the
merger rates in Task 9. The goal of this task is to compute the formation efficiencies of BBH,
BHNS and BNS mergers for your dataset, as a function of metallicity, and to compare them with the
paper where possible. The method is the one from onboarding Tutorial 3, Part 1.

**Deliverables** (in `individual_project_folders/<dataset-name>/`)

- `formation_efficiency.md`, filled in using the [template](../template_dataset_folder/formation_efficiency.md)
- `formation_efficiency_<submodel>.csv`: the formation efficiency per metallicity bin, generated
  by the code below
- `figures/formation_efficiency_<submodel>.png`: the formation efficiency versus metallicity
- an entry in `log_history.md`

If anything is unclear, please ask in your Discord channel.

If you use an LLM for this task, please read [Using LLMs](../README.md#using-llms) first.

> **Please check with Floor before you start.** Not every dataset fits the standard calculation
> below (for example datasets with an unusual sampling of the initial conditions or the
> metallicities, a missing group of all simulated binaries, or other special cases), and for some
> of these cases the code still needs to be extended. Before you compute anything, please post in
> your Discord channel a short description of how your dataset was sampled (from Task 7), and
> check with Floor whether it needs special treatment.

## 8.1 What you need

- The standardized file `growl_standard.h5` of each submodel (Task 6).
- The sampling setup of the simulation, checked in Task 7: the primary mass range, the minimum
  secondary mass (and mass ratio), the binary fraction, the initial mass function, and how the
  metallicities were sampled (continuously, flat in log Z, or a fixed set of values).
- Which double compact objects the paper counts: only those that merge within a Hubble time? Are
  systems that survived a common envelope with a Hertzsprung-gap donor removed ("pessimistic"
  common envelope)? Are systems with Roche-lobe overflow straight after a common envelope
  removed? Follow the paper, and write down your choice.

## 8.2 How it is calculated

In short (see Tutorial 3, Part 1, for the full explanation):

1. A simulation only evolves the binaries inside a range of initial conditions (for example
   primaries of 5 to 150 Msun). Every simulated binary therefore stands for a larger amount of star
   formation, `M_rep`, which also includes the lighter stars and the single stars that formed with
   it. `M_rep` follows from the initial mass function and the binary fraction.
2. The binaries are divided into metallicity bins. The star formation in bin j is
   `N_j * M_rep`, where `N_j` is the number of simulated binaries in that bin.
3. The formation efficiency of bin j is the (weighted) number of merging double compact objects in
   that bin, divided by `N_j * M_rep`.

For `N_j` we use the following convention. If your data are weighted (importance sampling, for
example STROOPWAFEL), `N_j` is the number of binaries *expected* in each bin from the way the
metallicities were sampled; the weights already correct for where the sampler placed its binaries.
If your data are not weighted, `N_j` is the actual number of binaries in each bin. The code
computes both and reports their largest relative difference: please note it.

## 8.3 Run the calculation

For each submodel (start with the fiducial model, if there is one):

```python
from growl_tools.formation_efficiency import (SamplingSetup, compute_formation_efficiencies,
                                              mass_per_binary, plot_formation_efficiency)

# the sampling setup of the simulation (Task 7); change the numbers to those of your paper
setup = SamplingSetup(m1_min=5, m1_max=150, m2_min=0.1, f_bin=0.7,
                      source="<paper>, section ...")

fe = compute_formation_efficiencies(
    "<PATH>/<dataset-name>/<submodel>/growl_standard.h5", setup,
    metallicity_sampling="log_uniform",   # or "grid" for a fixed set of metallicities
    merging_only=True, pessimistic_ce=False, remove_immediate_rlof=False)   # follow the paper

print("M_rep [Msun]:", fe["m_rep"], "(check:", mass_per_binary(setup, "sampling"), ")")
print("N_j used:", fe["n_used_is"], "| largest difference actual vs expected:",
      fe["max_relative_difference_actual_expected"])
print("mean formation efficiency [per Msun]:", fe["mean"])

folder = "<your copy of growl-catalog>/GROWL_TF_individual_data_projects/individual_project_folders/<dataset-name>"
fe["table"].to_csv(f"{folder}/formation_efficiency_<submodel>.csv", index=False)
plot_formation_efficiency(fe, f"{folder}/figures/formation_efficiency_<submodel>.png")
```

If your file has no group of all simulated binaries, add `n_simulated=...` (the total number of
simulated binaries) and `z_min=..., z_max=...` (the sampled metallicity range), both from the
paper.

As a check: for the onboarding tutorial file (van Son et al. 2023) this gives `M_rep` = 101.7 Msun
and about one merging BBH per 68,000 Msun of star formation.

## 8.4 Compare and write down

Fill in `formation_efficiency.md`: the sampling setup and where each value comes from, `M_rep`,
which `N_j` you used and the difference between the two, your selection of double compact
objects, the mean formation efficiencies, and a comparison with the paper (if the paper gives
formation efficiencies, or numbers of systems per solar mass). Differences with the paper are
useful results: please describe them, and discuss them on Discord.

## 8.5 Log and submit

Add an entry to `log_history.md` and open a pull request with `formation_efficiency.md`, the
`.csv` files and the figures.
