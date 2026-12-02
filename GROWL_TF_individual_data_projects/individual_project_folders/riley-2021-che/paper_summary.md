# riley-2021-che: paper summary

Paper: Riley et al. (2021), "Chemically homogeneous evolution: a rapid population synthesis approach", MNRAS 505, 663–676.

## Goal and findings

**What question does the paper ask?** The paper studies how two massive stars in a tight orbit can mix throughout their interiors, stay compact through chemically homogeneous evolution (CHE), and later form merging binary black holes (Sections 2 and 3.1.1).

**What did they find?** The authors simulated 12 million binaries across 30 metallicities and four Wolf–Rayet wind strengths (Section 4; Table 1). The model produces heavy merging BBHs with a detectable mass distribution broadly consistent with the observations available to the authors, but it predicts more detections than were observed (Abstract; Sections 4.4.4–4.4.5; Figures 12 and 14).

**Why does it matter?** CHE may produce a substantial fraction of the heaviest detectable BBH mergers, while the excess predicted rate shows that wind physics and the cosmic star-formation model remain important uncertainties (Section 5).

This wording adapts Hamza's earlier supplied summary with his approved corrections: internal mixing keeps the stars compact, and excess predicted detections are not "false detections."

## DCO types studied

| DCO type | Studied in the paper? (yes / no) |
|---|---|
| BBH (black hole + black hole) | yes |
| BHNS (black hole + neutron star) | no |
| BNS (neutron star + neutron star) | no |
| Other | no |

The paper focuses on BBHs. The released main file nevertheless contains 260,622 BBHs, 19,383 BHNS systems and 11,248 BNS systems (stellar types 14 and 13). Catalog calculations should therefore keep the three file populations separate rather than assuming the file contains only BBHs.

## Figures that can be reproduced with the data

Only direct population-synthesis quantities are listed. Co-lead approval remains pending.

| Figure | What it shows | x-axis | y-axis or colour scale (with units) | Quantity | DCO type | Submodels shown | Checked by co-lead? |
|---|---|---|---|---|---|---|---|
| 2 | Initial binary parameters and final outcomes | Initial total mass [Msun] | Initial orbital period [days]; colours classify outcomes | Number of simulated systems | All simulated binaries | Four fWR settings combined | pending |
| 4 | CHE progenitors of BBHs merging within 14 Gyr | Initial total mass [Msun] | Initial orbital period [days]; colour is metallicity Z | Number of systems | BBH | fWR = 1 | pending; 2,306 points reproduced locally |
| 6 | CHE BBHs immediately after formation | BBH total mass [Msun] | Orbital period [days]; colour is metallicity Z | Number of systems | BBH | fWR = 0.2 | pending |
| 7 | Merging-BBH yield versus metallicity | Metallicity Z | Formation efficiency [Msun^-1] | Formation efficiency | BBH | Four fWR settings; all BBHs and CHE subset | pending Task 8 normalization |
| 8 | Formation-rate density versus redshift | Redshift z | BBH formation rate [Gpc^-3 yr^-1] | Intrinsic formation rate | BBH | Four fWR settings; all BBHs and CHE subset | pending; confirm formation-rate eligibility |
| 9 | Formation-to-merger delay distribution | Delay time [Myr/Gyr, logarithmic] | Arbitrary counts in uniform log-delay bins | Number of systems | BBH | Four fWR settings; all BBHs and CHE subset | pending |
| 10 | Merger-rate density versus redshift | Redshift z | BBH merger rate [Gpc^-3 yr^-1, source time] | Intrinsic merger rate | BBH | Four fWR settings; all BBHs and CHE subset | pending Task 9 |

**Useful table:** Table 1 lists the four wind submodels and population counts. The released file reproduces the CHE-merging subset (9,062 total and 2,306 for fWR=1) but not every total-BBH or Hubble-time count; the discrepancy must be reported, not forced away.

**Figures excluded or uncertain:** Figure 1 is an external cosmic star-formation model; Figure 3 is an analytic CHE boundary; Figure 5 follows one star; Figures 11–15 include detector selection or observational comparison. Figure 8 is retained as uncertain because it is an intrinsic formation rate rather than an intrinsic merger rate. Appendix figures are stellar-model calibrations, not DCO population counts.

## Review status

Captions for Figures 2, 4 and 6–10 were checked against arXiv v2 on 2026-12-01. Co-lead review of the final list is still required; no reviewer is claimed yet.
