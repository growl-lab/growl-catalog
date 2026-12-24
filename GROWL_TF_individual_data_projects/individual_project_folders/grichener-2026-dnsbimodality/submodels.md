# grichener-2026-dnsbimodality: submodels

## Summary

| | |
|---|---|
| **Number of submodels in the paper** | 10 |
| **Number of submodels published as data** | 10 |
| **Fiducial model** | `MM_USSN_kick_0` (M&M,0). Main illustrative model in Section 3.2 and Figures 1–3; used as the comparison model in Appendix A. (Not explicitly designated as fiducial in the paper.) |
| **Where the paper lists the submodels** | Section 3.2; Appendix A, models (i)–(iii), Figures A1 and A2 |
| **Which submodels I downloaded** | All 10 (Zenodo V2) |


## All submodels

All submodels are located in the archive file `EccentricityBimodality.zip`.

| Fiducial? | Name in the archive | GROWL submodel name | Short label (for plot legends) | What is varied, and to what value | Fiducial value
|---|---|---|---|---|---|
| Yes | `MM_USSN_kick_0` | `MM_USSN_kick_0` | M&M,0 | (nothing) | (n/a) | 
| No | `MM_normal` | `MM_normal` | M&M | USSN kicks follow the standard Mandel–Müller prescription | USSN kick = 0 km/s |
| No | `Fryer` | `Fryer` | Fryer | Fryer (2012) delayed remnant-mass prescription; Maxwellian kicks with sigma = 217 km/s (CCSN), 30 km/s (ECSN), and 30 km/s (USSN) | Mandel–Müller remnant-mass and kick prescriptions; USSN kick = 0 km/s |
| No | `Fryer_USSN_kick_0` | `Fryer_USSN_kick_0` | Fryer,0 | Fryer (2012) delayed remnant-mass prescription; Maxwellian kicks with sigma = 217 km/s (CCSN), 30 km/s (ECSN), and 0 km/s (USSN) | Mandel–Müller remnant-mass and kick prescriptions; USSN kick = 0 km/s |
| No | `MM_USSN_kick_5` | `MM_USSN_kick_5` | M&M,5 | USSN kick = 5 km/s | 0 km/s |
| No | `MM_USSN_kick_10` | `MM_USSN_kick_10` | M&M,10 | USSN kick = 10 km/s | 0 km/s | 
| No | `MM_USSN_kick_20` | `MM_USSN_kick_20` | M&M,20 | USSN kick = 20 km/s | 0 km/s | 
| No | `MM_USSN_kick_30` | `MM_USSN_kick_30` | M&M,30 | USSN kick = 30 km/s | 0 km/s | 
| No | `MM_USSN_kick_40` | `MM_USSN_kick_40` | M&M,40 | USSN kick = 40 km/s | 0 km/s | 
| No | `MM_USSN_kick_50` | `MM_USSN_kick_50` | M&M,50 | USSN kick = 50 km/s | 0 km/s | 

Sources: [Grichener et al. (2026)](https://doi.org/10.3847/1538-4357/aebf5e),
Section 3.2 and Appendix A (models i–iii and Figures A1–A2);
[Zenodo V2 description](https://zenodo.org/records/24169339).

## COMPAS command-line configuration

All simulations use COMPAS v03.27.01. The common configuration,
as documented on Zenodo, is:

```bash
./COMPAS --number-of-systems 1000000 --initial-mass-max 100 --mass-ratio-min 0.1 --semi-major-axis-min 0.1 --logfile-type CSV --random-seed 1744598622
```

The following model-specific options are appended to the common command.
Unspecified options follow the COMPAS v03.27.01 defaults.

### MM_normal

```bash
--muller-mandel-kick-multiplier-NS 630 --muller-mandel-sigma-kick-NS 0.45
```

### MM_USSN_kick_X

Use the `MM_normal` configuration with the additional options:

```bash
--USSN-kicks-override-mandel-muller --kick-magnitude-sigma-USSN X
```

where X = 0, 5, 10, 20, 30, 40, or 50 km/s, corresponding to the
value in the directory name.

### Fryer

```bash
--remnant-mass-prescription FRYER2012 --kick-magnitude-distribution MAXWELLIAN
```

### Fryer_USSN_kick_0

Use the `Fryer` configuration with the additional option:

```bash
--kick-magnitude-sigma-USSN 0
```


## Notes

- Proposed GROWL submodel names retain the original archive directory
  names. Names, short labels, and fiducial model designation are
  pending mentor confirmation.
- All simulations use COMPAS v03.27.01 at fixed metallicity
  Z = 0.0142.
- The numbers in the `MM_USSN_kick_X` directory names refer to
  USSN kick magnitudes, whereas the Fryer models use Maxwellian
  kick distribution parameters.
- Unspecified COMPAS settings follow the v03.27.01 defaults.
  Relevant defaults will be verified in Task 7.
- CCSN: core-collapse supernova; ECSN: electron-capture supernova;
  USSN: ultra-stripped supernova.
