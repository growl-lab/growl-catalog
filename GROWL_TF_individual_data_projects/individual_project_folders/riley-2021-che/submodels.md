# riley-2021-che: submodels

## Summary

| Item | Finding and evidence |
|---|---|
| Number of wind submodels in the paper | Four: f_WR = 0, 0.2, 0.6, 1.0 (Section 3.1.3; Table 1). |
| Number in the inspected main product | Four, encoded by SystemParameters/WR_Multiplier in one COMPAS_Output.h5; 3,000,000 binaries each. |
| Fiducial | f_WR = 1.0, explicitly called the default in Section 3.1.3. |
| Sampling | Section 4: 30 metallicities × 4 wind settings × 100,000 binaries = 12 million. |
| Downloaded | Main COMPAS_Output.zip, containing all four wind settings. SampledZ is not downloaded. |

## All wind submodels

Floor confirmed that these names “sound good” in #individual-hamza-che-riley on 2026-12-02 at 09:36 PT. There are no named submodel folders inside the archive, so the parameter value distinguishes the mixed populations. No local submodel folder has been renamed or created yet. This approval covers names; the SEED-based record assignment still needs discussion.

| Fiducial? | Name in archive | Proposed GROWL name | Plot label | What varies | Fiducial value | Archive |
|---|---|---|---|---|---|---|
| no | WR_Multiplier = 0 | COMPAS_Output_fWR0_0 | f_WR = 0 | WR wind multiplier: 0 | 1 | COMPAS_Output.zip |
| no | WR_Multiplier = 0.2 | COMPAS_Output_fWR0_2 | f_WR = 0.2 | WR wind multiplier: 0.2 | 1 | COMPAS_Output.zip |
| no | WR_Multiplier = 0.6 | COMPAS_Output_fWR0_6 | f_WR = 0.6 | WR wind multiplier: 0.6 | 1 | COMPAS_Output.zip |
| yes | WR_Multiplier = 1 | COMPAS_Output_fWR1_0 | fiducial | WR wind multiplier: 1 | 1 | COMPAS_Output.zip |

## Separate sampling product

The Zenodo description identifies `COMPAS_Output_SampledZ.h5` as the source for Figure 14. Section 4.4.5 explicitly uses `f_WR = 1.0` and continuous metallicity sampling to avoid artificial steps caused by the main product's discrete metallicity grid. It compares the detectable chirp-mass distributions of all BBHs and CHE BBHs at aLIGO O1 sensitivity, including sampling fluctuations for sets of ten detections.

Thus the release has four wind-physics submodels and two sampling products. SampledZ is an additional continuously sampled realization of the fiducial wind model, not a fifth wind variation. This classification comes from the paper and release description; the archive itself remains undownloaded and its groups, counts, metallicity distribution and settings have not been verified. Whether GROWL should process it as a separate catalog product remains a mentor decision. Do not combine its rows with the fixed-grid product or reuse the fixed-grid normalization without checking its sampling.

## Joining records safely

SystemParameters contains the wind selector. Rows in DoubleCompactObjects, Supernovae and CommonEnvelopes must be assigned using their SEED, not by assuming that row numbers match the systems table. System seeds were previously verified unique, 0 through 11,999,999; recheck this invariant before making submodel files.

## Version resolved from the paper

The Acknowledgements explicitly say the simulations used v02.11.01a, built specifically for this study, and that its functionality was integrated into public v02.11.04. These are two different version roles, not interchangeable run versions. The HDF5 has no Run_Details, so this is paper provenance rather than an embedded run record.
