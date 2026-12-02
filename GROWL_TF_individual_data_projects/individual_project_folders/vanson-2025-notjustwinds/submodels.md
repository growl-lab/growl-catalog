<!--
TEMPLATE for Task 3. Copy to individual_project_folders/<dataset-name>/submodels.md and replace
every <...>. Remove this comment.
-->

# &lt;dataset-name&gt;: submodels

## Summary

| | |
|---|---|
| **Number of submodels in the paper** | 10 (9 variations+1 fiducial)|
| **Number of submodels published as data** (can differ from the paper) | 10 (9 variations+1 fiducial)|
| **Fiducial model** (name, and where the paper says so; or "none (not defined in the paper)") | NewWinds_RemFryer2012 , the paper names the 9 other variations  and this is the fiducial model|
| **Where the paper lists the submodels** (section, table, figure) | Section 5|
| **Which submodels I downloaded** | All|

## All submodels

One row per submodel, including the ones you did not download. The GROWL name follows the naming
rules in Task 3; a mentor confirms the names before they are used. If the dataset contains only
one simulation, keep only the first row (see Task 3, "If your dataset has only one simulation").
If the paper does not define a fiducial model, write "no" in the first column of every row and
leave the column "Fiducial value" empty.

| Fiducial? | Name in the archive | GROWL submodel name | Short label (for plot legends) | What is varied, and to what value | Fiducial value | Archive file |
|---|---|---|---|---|---|---|
| yes | `NewWinds_RemFryer2012` | `NewWinds_RemFryer2012` | fiducial | (nothing) | (n/a) | `simulations.tar.gz` (`<simulations1.tar.xz>`) |
| no | `NewWinds_RemFryer2012_noBHkick` | `NewWinds_RemFryer2012_noBHkick` | no BH kick | Black hole natal kicks turned off . | Fiducial BH natal kicks enabled | `simulations.tar.gz` (`<simulations1.tar.xz>`) |
| no | `NewWinds_RemFryer2012_noCHE` | `NewWinds_RemFryer2012_noCHE` | no CHE | Chemically homogeneous evolution (CHE) disabled | CHE enabled | `simulations.tar.gz` (`<simulations2.tar.xz>`) |
| no | `NewWinds_RemFryer2012_noMSwinds` | `NewWinds_RemFryer2012_noMSwinds` | no MS winds | Main-sequence (MS) stellar wind mass loss turned off | Updated MS winds (`NewWinds`) | `simulations.tar.gz` (`<simulations2.tar.xz>`) |
| no | `NewWinds_RemFryer2012_noNSBHkick` | `NewWinds_RemFryer2012_noNSBHkick` | no NS/BH kick | Natal kicks turned off for both neutron stars and black holes (`0 km/s`) | Fiducial NS and BH natal kicks enabled | `simulations.tar.gz` (`<simulations3.tar.xz>`) |
| no | `NewWinds_RemFryer2012_noWRwinds` | `NewWinds_RemFryer2012_noWRwinds` | no WR winds | Wolf-Rayet (WR) stellar wind mass loss turned off | Updated WR winds (`NewWinds`) | `simulations.tar.gz` (`<simulations3.tar.xz>`) |
| no | `NewWinds_RemFryer2012_oldRSG` | `NewWinds_RemFryer2012_oldRSG` | old RSG winds | Red supergiant (RSG) wind mass-loss rates reverted to older prescription | Updated RSG winds (`NewWinds`) | `simulations.tar.gz` (`<simulations4.tar.xz>`) |
| no | `NewWinds_RemMullerMandel` | `NewWinds_RemMullerMandel` | Muller-Mandel remnants | Remnant mass prescription changed to Müller & Mandel | Fryer et al. (2012) delayed remnant prescription (`RemFryer2012`) | `simulations.tar.gz` (`<simulations4.tar.xz>`) |
| no | `OldWinds_RemFryer2012` | `OldWinds_RemFryer2012` | old winds | All stellar wind mass-loss prescriptions reverted to older COMPAS defaults (`OldWinds`) | Updated stellar wind prescriptions (`NewWinds`) | `simulations.tar.gz` (`<simulations5.tar.xz>`) |
| no | `RemFryer2012_NOwinds` | `RemFryer2012_NOwinds` | no winds | All stellar wind mass loss completely disabled | Updated stellar wind prescriptions (`NewWinds`) | `simulations.tar.gz` (`<simulations5.tar.xz>`) |

## Notes

Open questions, things that do not match the paper, names you could not decode.
