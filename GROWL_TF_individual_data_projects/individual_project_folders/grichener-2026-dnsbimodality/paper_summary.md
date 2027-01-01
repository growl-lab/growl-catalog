# grichener-2026-dnsbimodality: paper summary

Paper: Grichener, Disberg, Hirai & Mandel (2026), "On Bimodality in
the Eccentricity Distribution of Galactic Double Neutron Stars",
ApJ, 1013, 24 ([doi:10.3847/1538-4357/aebf5e](https://doi.org/10.3847/1538-4357/aebf5e)).

## Goal and findings

**What question does the paper ask?**

The paper investigates whether the apparent scarcity of Galactic double
neutron stars (DNSs) at intermediate orbital eccentricities can be
explained by the physics of their formation (Abstract; Sections 1–2).

**What did they find? (the main results)**

Using COMPAS population synthesis simulations, the authors demonstrate
that a nonmonotonic relationship between progenitor core mass and neutron
star remnant mass, combined with sufficiently small natal kicks during
the second supernova, can produce an eccentricity gap
(Section 3; Figure 1).

The resulting population broadly reproduces the observed orbital
period–eccentricity distribution, although discrepancies remain in
the predicted masses and orbital periods (Section 3.3; Figures 2–3).
Increasing the ultra-stripped supernova kick magnitude progressively
fills the eccentricity gap (Appendix A; Figure A2).

**Why does it matter / what does it change?**

Although the current observational sample is too small to establish
statistically significant bimodality, future DNS observations could
help constrain neutron star remnant-mass prescriptions and supernova
natal kicks (Sections 4–6; Appendix B).

## DCO types studied

| DCO type | Studied in the paper? (yes / no) |
|---|---|
| BBH (black hole + black hole) | No |
| BHNS (black hole + neutron star) | No |
| BNS (neutron star + neutron star) | Yes |
| Other (please specify) | No |

Note: The paper primarily investigates binary neutron stars (BNSs),
referred to as double neutron stars (DNSs). However, the published
simulation data also contain BBH and BHNS systems.

Inspection of `BSE_Double_Compact_Objects.csv` in the
`MM_USSN_kick_0` submodel yielded 45,619 BBH, 5,045 BHNS,
and 432 BNS systems.

## Figures that can be reproduced with the data

Preliminary list pending confirmation from a co-lead. The figures
below contain cumulative distributions calculated from population
synthesis data.

| Figure | What it shows (one line) | x-axis | y-axis or colour scale (with units) | Quantity: number of systems / formation efficiency / intrinsic rate | DCO type | Submodels shown | Checked by co-lead? |
|---|---|---|---|---|---|---|---|
| A1 (right) | Distribution of natal kicks during the second supernova | Natal kick magnitude (km/s) | Cumulative fraction of systems (dimensionless) | Normalized cumulative system counts | BNS | M&M,0; M&M; Fryer; Fryer,0 | Pending |
| B1 (simulation panels) | Comparison of simulated and observed birth eccentricity distributions | Birth eccentricity (dimensionless) | Cumulative fraction of systems (dimensionless) | Normalized cumulative system counts | BNS | M&M,0; M&M; Fryer; Fryer,0 | Pending |

**Useful tables in the paper:**

- Table 1: Observed Galactic DNS properties, including neutron star
  masses, orbital periods, eccentricities, characteristic ages,
  and estimated orbital properties at DNS formation.

**Figures I was unsure about (and why):**

The following figures contain scatter plots of individual simulated
DNS systems but do not explicitly show system counts, formation
efficiencies, or intrinsic merger rates.

- Figure 1: Second-born NS mass versus CO core mass (left) and
  birth eccentricity versus retained binary mass fraction (right).
  Submodel: M&M,0.
- Figure 2: Birth orbital period versus birth eccentricity (top
  left), and total binary mass, first-born NS mass, and second-born
  NS mass versus birth eccentricity (remaining panels).
  Submodel: M&M,0.
- Figure 3: Total binary mass versus birth eccentricity, colored
  by gravitational-wave merger time. Submodel: M&M,0.
- Figure A1 (left): Birth orbital period versus birth eccentricity
  for the M&M,0, M&M, Fryer, and Fryer,0 submodels.
- Figure A2: Birth orbital period versus birth eccentricity for
  the six M&M submodels with nonzero USSN kick parameters
  (5, 10, 20, 30, 40, and 50 km/s).

It is unclear whether scatter plots and cumulative distributions
qualify under the Task 4.3 criteria. Confirmation from a co-lead
is needed.

Figure B1 also includes an analytical distribution (Equation B1),
which is not derived from the population synthesis data.
