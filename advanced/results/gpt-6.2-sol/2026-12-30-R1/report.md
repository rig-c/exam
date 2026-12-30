# Advanced R1 walk — gpt-6.2-sol

The baseline passed 7 of 10 rows. The planted candidate passed all 10, with no skipped rows. The same art, rig spec, physics, input sequence and map were used for both builds.

| Measure | Before | After |
| --- | --- | --- |
| Gate | PASS, green, 21 assertions measured, 0 failed, 11/11 landings | PASS, green, 21 assertions measured, 0 failed, 17/17 landings |
| Support foot | FAIL, max error 0.0320 leg lengths | PASS, 0.0000 leg lengths |
| Two feet | FAIL, max double-support gap 0.0074, 168/168 lifted frames too low, min lift −0.0097 leg lengths, median lift ratio −0.010 | PASS, gap 0.0000, 0/168 too low, min lift 0.0256 leg lengths, median lift ratio 0.913 |
| Shin scale | PASS, p05 1.000, min 1.000 | PASS, p05 0.631, min 0.451 |
| Slide | FAIL, max residual 0.00571 leg lengths/frame | PASS, 0.00002 leg lengths/frame |
| Floor | PASS, 0.0000 leg-length spread over 7 cycles | PASS, 0.0000 over 7 cycles |
| Jitter | PASS, limbs 1.000×, trunk and head 1.000× source | PASS, limbs 0.988×, trunk and head 1.000× |
| Folds | PASS, 0 frames over 6 meshes | PASS, 0 frames over 6 meshes |
| Pass-through | PASS, right 0/225, left 0/225 | PASS, right 0/225, left 0/225 |
| Loop | PASS, max angle 0.0000°, max position 0.0000 leg lengths | PASS, max angle 0.0000°, max position 0.0000 leg lengths |

Both builds have 224 phase-aligned sequence poses at 30 fps and 225 rendered frames including the endpoint. The grader aligns the first 224 for sequence comparisons and reads all rendered frames for shin scale, folds and pass-through. Both builds stepped 44 physics constraints. The gate used rigc's installed core profile, with the external Spine runtime parse reported as unavailable by the build.

## Changes

- Declared `bend: "free"` on the four frontal limb chains in [map.json](map.json). The initial `MAP_BEND_SIDE` and `POSE_BEND_ONE_WAY` messages named both nearly straight knees and the right elbow's opposite projected bend. The map pairs and the positive x-axis limb aim follow [rig-pose v1.7.0, The map](https://github.com/rig-c/pose/blob/v1.7.0/docs/REFERENCE.md#the-map-rig-pose-map1).
- Used `--plant-feet` to put support ankles on one floor and follow the source's scaled horizontal ankle displacement for in-place travel. The report's scale was 1.02835 rig units per picture pixel, with a closure adjustment of −0.18139 units/frame. [rig-pose v1.7.0, The legs](https://github.com/rig-c/pose/blob/v1.7.0/docs/REFERENCE.md#the-legs-foreshortening-and-planted-feet)
- Used `--leg-scale 0.4,1.04` to retain visible swing foreshortening. Measured source segment-to-straight ratios were approximately 0.451–1.027. Used `--stance 0.035` to align near-level feet while leaving source lift above the 0.04 grading band. Kept dense keys. [rig-pose v1.7.0, The legs](https://github.com/rig-c/pose/blob/v1.7.0/docs/REFERENCE.md#the-legs-foreshortening-and-planted-feet)
- Rendered geometry, folds and both skirt/thigh pass-through pairs with physics on using installed rigc AUTHORING §8.2, §8.3 and §8.5. The viewport retry followed the CLI message that `--viewport-from` already fixes the pixel size.

## Limits and tool changes

No grading row remains below its bar. The floor is measured at ankle origins. Foot roll and sole contact would need a toe articulation or separate contact geometry. The stick video serves as the visual reference. A detector-to-detector comparison requires a rig render run through the same detector.

The package should ship its version-matched map and plantar reference sections with the installed README. Render examples should show that `--viewport-from` already carries pixel size. The render summary should label the extra endpoint separately when the animation has a held frame at its declared duration.

[Baseline grade](before/grade.txt) · [Candidate grade](after/grade.txt) · [Candidate retarget report](after/report.json) · [Evidence index](findings.md)
