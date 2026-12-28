# vanson-2022-nopeaks: paper summary

Paper: van Son et al. (2022), "No peaks without valleys: The stable mass transfer channel for gravitational-wave sources in light of the neutron star–black hole mass gap", ApJ, 940, 184 ([DOI](https://doi.org/10.3847/1538-4357/ac9b0a)).

## Goal and findings

**What question does the paper ask?**

Can the stable mass transfer (SMT) channel explain both the shortage of low-mass black holes ($3–5\,M_\odot$) and the peak near $9\,M_\odot$ in the GW-inferred primary-mass distribution, without requiring the gap to originate during black-hole formation? **[Abstract; Section 5, finding 3]**

**What did they find? (the main results)**

Under their fiducial assumptions, the stable channel produces a shortage of primary masses between $2.5–6\,M_\odot$, a peak around $8–10\,M_\odot$, and a BBH merger rate of approximately $20\,\mathrm{Gpc}^{-3}\,\mathrm{yr}^{-1}$ at $z=0.2$. **[Figure 1; Section 5, finding 1]**
The requirement that both mass transfer episodes remain stable, together with the relationship between initial stellar masses and final compact-object masses, imposes a lower cutoff on the primary mass, for which the analytical prediction agrees well with the simulations. **[Sections 2.2 and 3.1; Figure 3, left panels; Section 5, finding 2]**
Variations in mass transfer stability, accretion efficiency, core mass fraction, supernova remnant formation and angular momentum loss change the predicted mass distributions and peak locations. **[Sections 3.2–3.3; Figures 3–5; Section 5, finding 5]**

**Why does it matter / what does it change?**

Binary evolution through the stable channel can produce an apparent neutron star–black hole mass gap in GW sources, even if the underlying compact-remnant mass distribution does not contain such a gap. **[Section 4.1; Section 5, finding 3]**
If electromagnetic observations reveal black holes within the apparent gap while it persists in GW observations, this could indicate a dominant contribution from the stable channel in this mass range. **[Section 4.1; Section 5, finding 6]**

**Which section or figure did I get each of these from?**

References are given alongside each statement above.

## DCO types studied

| DCO type | Studied in the paper? (yes / no) |
|---|---|
| BBH (black hole + black hole) | Yes |
| BHNS (black hole + neutron star) | Yes |
| BNS (neutron star + neutron star) | No |
| Other (please specify) | No |

Notes: The paper discusses BBH and BHNS systems, but the data files also contain BNS rows.

## Figures that can be reproduced with the data
| Figure | What it shows (one line) | x-axis | y-axis or colour scale (with units) | Quantity: number of systems / formation efficiency / intrinsic rate | DCO type | Submodels shown | Checked by co-lead? |
|---|---|---|---|---|---|---|---|
| Fig. 3 (right, top) | Primary-mass distributions for variations in mass transfer stability at $z=0.2$ | $M_{\rm primary}$ [$M_\odot$] | $dR/dM_{\rm primary}$ [$\mathrm{Gpc}^{-3}\,\mathrm{yr}^{-1}\,M_\odot^{-1}$] | Intrinsic rate | BBH + BHNS | $\zeta_{\rm eff}=3.5,4.5,5.5,6.0,6.5$ | Pending |
| Fig. 3 (right, middle) | Primary-mass distributions for variations in accretion efficiency at $z=0.2$ | $M_{\rm primary}$ [$M_\odot$] | $dR/dM_{\rm primary}$ [$\mathrm{Gpc}^{-3}\,\mathrm{yr}^{-1}\,M_\odot^{-1}$] | Intrinsic rate | BBH + BHNS | $\beta_{\rm acc}=0,0.25,0.5,0.75,1$ | Pending |
| Fig. 3 (right, bottom) | Primary-mass distributions for variations in core mass fraction at $z=0.2$ | $M_{\rm primary}$ [$M_\odot$] | $dR/dM_{\rm primary}$ [$\mathrm{Gpc}^{-3}\,\mathrm{yr}^{-1}\,M_\odot^{-1}$] | Intrinsic rate | BBH + BHNS | $f_{\rm core}=0.28,0.31,0.34,0.38,0.41$ | Pending |
| Fig. 4 | Primary-mass distributions (KDEs) for variations in the supernova remnant prescription at $z=0.2$ | $M_{\rm primary}$ [$M_\odot$] | $dR/dM_{\rm primary}$ [$\mathrm{Gpc}^{-3}\,\mathrm{yr}^{-1}\,M_\odot^{-1}$] | Intrinsic rate | BBH + BHNS | Fryer et al. (2022), $f_{\rm mix}=0.5,1.0,2.0,2.8,4.0$ | Pending |
| Fig. 5 (right) | Primary-mass distributions for variations in angular momentum loss through a circumbinary disk at $z=0.2$ | $M_{\rm primary}$ [$M_\odot$] | $dR/dM_{\rm primary}$ [$\mathrm{Gpc}^{-3}\,\mathrm{yr}^{-1}\,M_\odot^{-1}$] | Intrinsic rate | BBH + BHNS | $f_{\rm disk}=0,0.25,0.5,0.75,1$ | Pending |
| Fig. 7 (Appendix C, left) | Chirp-mass distributions for the parameter variations in Fig. 3 | $\mathcal{M}_{\rm chirp}$ [$M_\odot$] | $dR/d\mathcal{M}_{\rm chirp}$ [$\mathrm{Gpc}^{-3}\,\mathrm{yr}^{-1}\,M_\odot^{-1}$] | Intrinsic rate | BBH + BHNS | Same stability, accretion efficiency and core mass fraction variations as Fig. 3 | Pending |
| Fig. 7 (Appendix C, right) | Final mass-ratio distributions for the parameter variations in Fig. 3 | $q_{\rm final}=M_{\rm secondary}/M_{\rm primary}$ (dimensionless) | $dR/dq_{\rm final}$ [$\mathrm{Gpc}^{-3}\,\mathrm{yr}^{-1}$] | Intrinsic rate | BBH + BHNS | Same variations as Fig. 3 | Pending |

Useful tables in the paper (e.g. the table of physics settings and submodels):

- Table 1: Physics parameters, reference values and explored variations; useful for interpreting the submodel names.
- Table 2: Separate BBH, BHNS and combined merger rates at $z=0.2$ for variations in core mass fraction, mass transfer stability and accretion efficiency.
- Table 3: Corresponding merger rates for variations in the supernova remnant prescription and angular momentum loss; includes $f_{\rm mix}=0.7$ and $1.4$, which are not plotted in Fig. 4.
