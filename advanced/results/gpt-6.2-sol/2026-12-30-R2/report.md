# Advanced R2 run

Model label: `gpt-6.2-sol`, as identified by the launch directory. The supplied copy of the prompt and the bridge message omit the filled model field.

The supplied grader moved from **7/15 to 15/15**. The before and after runs used the original 200-pose source at 30 fps, both named cloth pairs and 44 active physics constraints. The renderer emits an extra endpoint frame. The grader reads the first 200 for paired pose comparisons and all 201 for the shin, fold and pass-through readings.

| Measure | Before | After |
| --- | --- | --- |
| Gate | 21/21 measured assertions, 12/12 landings, worst 0.13 of tolerance | 21/21 measured assertions, 18/18 landings, worst 0.15 of tolerance |
| Support foot | 0.0368 leg lengths max floor error | 0.0000 at printed precision, 60 grounded frames |
| Two feet | No near-level frames. 0/60 lifted feet within the support band, min lift 0.0248, median lift ratio 1.422 | No near-level frames. 0/60 within the band, min lift 0.3645, median ratio 1.064 |
| Shin scale | p05 1.000, min 1.000 | p05 0.420, min 0.420 |
| Slide | 0.01029 leg lengths/frame over 40 steps | 0.00002 over 40 steps, after the report's closure correction |
| Floor | 0.0000 leg lengths between cycles | 0.0000 leg lengths |
| Jitter | Limbs 1.000×, trunk/head 1.000× | Limbs 1.038×, trunk/head 1.000× |
| Folds | 26 frames, all on bottomwear | 0 frames across six meshes |
| Pass-through | 0/201 right, 0/201 left | 0/201 right, 0/201 left |
| Loop | 0.0009° max angle error, 0.0000 leg lengths max position error | 0.0010°, 0.0000 leg lengths |
| Airborne | 20 spans, all matched within one frame. Lowest foot −0.0069 leg lengths above floor | 20 spans, all matched. Lowest foot +0.0475 leg lengths at frame 199 |
| Hip vertical range | 1.466× sequence | 1.032× |
| Hip horizontal range | 1.749× sequence | 0.994× |
| Rebound | 1.466× sequence peak upward acceleration | 1.386× over 19 stance windows |
| Hip tilt | 14.390°, 1.000×, covariance +3.66e+03 | 14.390°, 1.000×, covariance +3.66e+03 |

## Changes and sources

- I mapped the pelvis to the hip line, the chest to mid-hip→neck, the head to the eye line, and the four free-bending chains to the corresponding joint pairs. The rig's leg lists end at the existing ankle positions. The map's translation scale uses the thigh-root span and the matching source hip span. The measured leg-length scale is 485.093/399.276, giving a target rig hip width of about 100.2 units from the median source hip width of 82.50 px. I rounded to 100 and moved the roots symmetrically from ±42 to ±50. This lowered the reported translation scale from 1.78104 to 1.21209 rig units/px. [@rig-c/pose Reference, The map](https://github.com/rig-c/pose/blob/main/docs/REFERENCE.md#the-map-rig-pose-map1)
- I used `--plant-feet --stance 0.025 --leg-scale 0.42,1.20` and the supplied side order to track the in-place supporting ankle. The 12-pass trial declared support through frames 3 and 13, where the independent jump reading had already begun flight. I moved each release one frame earlier. Final support is 0–2 and 10–12, flight is 3–9 and 13–19, repeated ten times. The flights start one frame earlier than the reference, within its declared tolerance. The rebound then rose from −0.059× in the overlapping trial to 1.386×. See the installed `rig-pose retarget --help` for the contact-key states and planting behavior. [@rig-c/pose Reference, The legs](https://github.com/rig-c/pose/blob/main/docs/REFERENCE.md#the-legs-foreshortening-and-planted-feet)
- I set the skirt physics constraints' positive mix to 0.45, keeping the other physics and the two cloth-over-thigh tests active. The original `--folds` output named bottomwear triangles 188 and 189 at frame 31. The final full read recorded zero folds and zero pass-through on both pairs. The tuning run changed hip calibration and skirt mix together, so the magnitude of each change's isolated contribution to the fold count is unknown. See the installed rig-c AUTHORING sections on physics mix, render geometry, folds and pass-through. [rig-c AUTHORING §8.3](https://github.com/rig-c/rig-c/blob/main/docs/AUTHORING.md#83-which-triangles-fold--render---folds)

## Limits

The pass table is complete. The supplied view and art are two-dimensional. On the frame 7 comparison the shorter projected leg now reads as lifted, but the skirt hides the knee and the compressed leg still looks shortened. The art has no alternate bent-knee drawing. The sequence supplies no genuinely near-level two-foot frame, so the two-feet result measures the lifted-foot clause only. The original source video was unavailable for visual comparison. The installed spine profile reported its own skips, including the unlinked Spine runtime parser. The stated gate is the supplied exam grade and the measured rig-c assertions.

See [findings.md](findings.md), [the comparison frames](evidence/README.md), [tools.md](tools.md), and the raw [before](before/grade.log) and [after](after/grade.log) grader output.
