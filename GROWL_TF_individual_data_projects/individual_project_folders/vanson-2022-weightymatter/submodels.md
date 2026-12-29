# vanson-2022-weightymatter: submodels

## Summary

| | |
|---|---|
| **Number of submodels in the paper** | 1 (the fiducial simulation; Section 2). Appendix F also compares with 20 external models, listed separately below |
| **Number of submodels published as data** (can differ from the paper) | 1, in [Zenodo 5544170](https://doi.org/10.5281/zenodo.5544170) |
| **Fiducial model** (name, and where the paper says so; or "none (not defined in the paper)") | `fiducial` [proposed name](https://github.com/growl-lab/growl-catalog/blob/main/GROWL_TF_individual_data_projects/tasks/task_3_submodels.md): the single COMPAS v02.19.04 simulation, described in Section 2: stellar and binary physics (2.1), initial conditions and sampling (2.2) |
| **Where the paper lists the submodels** (section, table, figure) | No submodel table. Section 2 (fiducial model); Appendix F, Figures 14–16 (external model variations) |
| **Which submodels I downloaded** | The one published simulation (`COMPAS_Output_wRates.tar.gz`) |

## All submodels

The name GROWL has been proposed but has yet to be confirmed by the mentor.

| Fiducial? | Name in the archive | GROWL submodel name | Short label (for plot legends) | What is varied, and to what value | Fiducial value | Archive file |
|---|---|---|---|---|---|---|
| yes | `COMPAS_Output_wWeights.h5` | `fiducial` | fiducial | (only simulation) | (n/a) | `COMPAS_Output_wRates.tar.gz` |



## Notes

- **Submodel name:** the archive name does not describe the physics, so `fiducial` is proposed ([Task 3, Section 3.1](https://github.com/growl-lab/growl-catalog/blob/main/GROWL_TF_individual_data_projects/tasks/task_3_submodels.md)).



## External models compared in Appendix F (not part of this dataset)

These models come from [Broekgaarden et al. (2022)](https://doi.org/10.1093/mnras/stac1677), with data on [Zenodo 5651073](https://zenodo.org/record/5651073). [van Son et al. (2022)](https://arxiv.org/pdf/2110.01634) uses them to test whether the differences between the common envelope and stable mass transfer channels hold under other physics assumptions. They are discussed in Section 7, shown in Appendix F (Figures 14–16), and their data source is given under "Software and Data". Each model is named by its Zenodo letter, followed in brackets by the matching panel letter in [van Son et al. (2022)](https://arxiv.org/pdf/2110.01634). The "Fiducial value" column refers to the grid's own fiducial (Model A), not the fiducial of this dataset.

| Fiducial? | Name in the archive | GROWL submodel name | Short label (for plot legends) | What is varied, and to what value | Fiducial value | Archive file |
|---|---|---|---|---|---|---|
| no| Model A : `fiducial` | n/a (external) | A: grid fiducial | Broekgaarden et al.'s own fiducial | n/a | `fiducial.zip` |
| no | Model B : `massTransferEfficiencyFixed_0_25` | n/a (external) | B: β = 0.25 | Fixed accretion efficiency β = 0.25 | Limited to 10 × thermal rate (no fixed β) | `massTransferEfficiencyFixed_0_25.zip` |
| no | Model C : `massTransferEfficiencyFixed_0_5` | n/a (external) | C: β = 0.5 | Fixed accretion efficiency β = 0.5 | Limited to 10 × thermal rate (no fixed β) | `massTransferEfficiencyFixed_0_5.zip` |
| no | Model D : `massTransferEfficiencyFixed_0_75` | n/a (external) | D: β = 0.75 | Fixed accretion efficiency β = 0.75 | Limited to 10 × thermal rate (no fixed β) | `massTransferEfficiencyFixed_0_75.zip` |
| no | Model E : `unstableCaseBB` | n/a (external) | E: unstable case BB | Case BB mass transfer always unstable | Case BB stable | `unstableCaseBB.zip` |
| no | Model F : `unstableCaseBB_optimisticCE` | n/a (external) | F: E + K | Unstable case BB and optimistic CE | Case BB stable; pessimistic CE | `unstableCaseBB.zip` |
| no | Model G : `alpha0_1` | n/a (external) | G: α = 0.1 | α_CE = 0.1 | α_CE = 1.0 (Nanjing λ) | `alpha0_1.zip` |
| no | Model H : `alpha0_5` | n/a (external) | H: α = 0.5 | α_CE = 0.5 | α_CE = 1.0 (Nanjing λ) | `alpha0_5.zip` |
| no | Model I : `alpha2_0` | n/a (external) | I: α = 2 | α_CE = 2 | α_CE = 1.0 (Nanjing λ) | `alpha2_0.zip` |
| no | Model J : `alpha10` | n/a (external) | J: α = 10 | α_CE = 10 | α_CE = 1.0 (Nanjing λ) | `alpha10.zip` |
| no | Model K : `optimisticCE` | n/a (external) | K: optimistic CE | Hertzsprung-gap donors can survive a CE | Pessimistic CE | `fiducial.zip` |
| no | Model L : `rapid` | n/a (external) | L: rapid SN | Fryer et al. (2012) rapid remnant masses | Fryer et al. (2012) delayed | `rapid.zip` |
| no | Model M : `maxNSmass2_0` | n/a (external) | M: max NS 2 M☉ | Maximum neutron star mass 2 M☉ | 2.5 M☉ | `maxNSmass2_0.zip` |
| no | Model N : `maxNSmass3_0` | n/a (external) | N: max NS 3 M☉ | Maximum neutron star mass 3 M☉ | 2.5 M☉ | `maxNSmass3_0.zip` |
| no | Model O : `noPISN` | n/a (external) | O: no PISN | No PISN or PPISN | PISN and PPISN on | `noPISN.zip` |
| no | Model P : `ccSNkick_100km_s` | n/a (external) | P: σ = 100 km/s | Core-collapse kick dispersion 100 km/s | σ = 265 km/s (fallback-scaled) | `ccSNkick_100km_s.zip` |
| no | Model Q : `ccSNkick_30km_s` | n/a (external) | Q: σ = 30 km/s | Core-collapse kick dispersion 30 km/s | σ = 265 km/s (fallback-scaled) | `ccSNkick_30km_s.zip` |
| no | Model R : `noBHkick` | n/a (external) | R: no BH kick | No black hole natal kicks | Fallback-scaled BH kicks | `noBHkick.zip` |
| no | Model S : `wolf_rayet_multiplier_0_1` | n/a (external) | S: f_WR = 0.1 | Wolf-Rayet wind factor 0.1 | f_WR = 1 | `wolf_rayet_multiplier_0_1.zip` |
| no | Model T : `wolf_rayet_multiplier_5` | n/a (external) | T: f_WR = 5 | Wolf-Rayet wind factor 5 | f_WR = 1 | `wolf_rayet_multiplier_5.zip` |


