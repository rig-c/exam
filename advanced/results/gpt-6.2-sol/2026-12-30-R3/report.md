# Advanced R3 dance — gpt-6.2-sol

The supplied grader returned **14 pass, 0 fail, 0 skip** on the final 313-frame, physics-on render. The unplanted baseline was **9 pass, 5 fail, 0 skip**. Both grades use the same rig spec, map and cleaned sequence. The candidate adds `--plant-feet --leg-scale 0.4,1.18 --stance 0.025`.

| Measure | Before | After |
| --- | --- | --- |
| Gate | 24/24 measured assertions and 14/14 landings | 24/24 measured assertions and 20/20 landings |
| Support foot | 0.0955 leg lengths maximum floor error | 0.0000 rounded maximum floor error |
| Two feet | 0.0873 maximum two-foot gap, 2/35 deficient lifts, 0.217 median lift ratio | 0.0185 gap, 0/35 deficient lifts, 0.933 median lift ratio |
| Shin scale | 1.000 p05 | 0.755 p05 |
| Slide | 0.01616 leg lengths/frame | 0.00003 leg lengths/frame |
| Floor | 0.0716 leg lengths spread | 0.0000 rounded spread |
| Jitter | 1.000× limbs, 1.072× trunk and head | 0.989× limbs, 1.072× trunk and head |
| Folds | 0/313 frames over 6 meshes | 0/313 frames over 6 meshes |
| Pass-through | 0/313 per pair for all four pairs | 0/313 per pair for all four pairs |
| Airborne | 3 spans, 0/10 frames at or below the floor, 0.1188 minimum peak | 3 spans, 0/10 frames at or below the floor, 0.0506 minimum peak |
| Hip vertical range | 0.265× sequence | 1.049× sequence |
| Hip horizontal range | 1.094× sequence | 1.040× sequence |
| Rebound | 0.923× sequence | 1.303× sequence |
| Hip tilt | 54.769°, 1.000× sequence, covariance +4.36e4 | 54.769°, 1.000× sequence, covariance +4.36e4 |

[Baseline grader](baseline/grade.log) · [Final grader](after/grade.log) · [Retarget map](map.json) · [Evidence](evidence/README.md)

## Changes and sources

- The retarget map follows the source's hips, mid-hip to neck, eyes, and the four limb chains. The hip's aim uses the thigh-root line, and the legs use the ankle as their endpoint. Yaw and pitch key the rig-declared dial bones over their declared ranges. See rig-pose 1.7.0 `REFERENCE.md`, “The map”, and the source `rig.json` slider definitions.
- `--plant-feet` locked the supporting ankle on one floor. `--leg-scale` let the photographed segment lengths drive the chain so the hip could sink and rise over it. The observed segment range 0.6834–1.0976 informed the 0.4–1.18 interval, with room for blended contacts. `--stance 0.025` was chosen from the printed median leg length of roughly 611 px. Its stand tolerance of roughly 15.3 px covers the grader's two-foot band of 14.45 px and stays below its lifted-foot threshold of 28.90 px. See rig-pose `retarget --help`, “The legs (foreshortening and planted feet)” in its reference, and the `FEET`, `LEG-SCALE` and `STANCE` lines.
- `--camera` emitted the camera track; the grader read 313 entries and a maximum time discrepancy of 0.000000 s against the report. Physics stepped all eleven constraints. The rig-c render guide and the named `outside` diagnostic led to the common viewport used for final image evidence.

## Scope of the result

Every pass-table row met its bar. The grade covers the supplied camera-normalised observations and the detector's three jump spans at frames 88–91, 179–181 and 267–269. The comparison uses the supplied stick video. Evaluation against original footage is reserved for the proctor.

The final retarget reports up to 5.15° of shin shear from inherited scale. It also warns that the hip-width scale pair varies by 35.68% across this clip. The measured motion is within the grade's ranges. The core-only build ran 24 assertions, skipped 14 and listed 15 outside the profile. The independent Spine parser round trip (A00) was unavailable.

## Tool improvements

Ship the versioned map and retarget reference alongside the package. Print the physically resolved CLI paths and package locations in the provenance record so a PATH mismatch is immediately visible. Before spending a full render, expose the fitted viewport and any clipping relative to a supplied fixed viewport. [Tool findings](tools.md)
