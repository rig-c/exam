# Journal

## Entry 1 (opened 2026-12-30T03:45:36Z)

1. **Read:** tasks/03-correct/TASK.md, tasks/03-correct/edition.json, and tasks/03-correct/inputs/draft.json
2. **Expect:** exit 0; grade.py evaluates the unedited draft.json and prints which of the 6 pass lines (built, checked, whole <= 3500, does_not_fold, kept >= 8, still_moves >= 23) fail
3. **Chose / turned down:** Copy tasks/03-correct/inputs/draft.json verbatim into config.json and run grade.py first to measure the exact baseline failures before editing anything
4. **Happened** (2026-12-30T03:46:48Z): exit 0; printed "5 of 6 line(s)", with FAIL still_moves: "the back hair travels 20.088 rig px against the head over the idle, against >= 23"; built, checked, whole (1726 <= 3500), does_not_fold, and kept (8 >= 8) passed.

## Entry 2 (opened 2026-12-30T03:46:52Z)

1. **Read:** tasks/03-correct/TASK.md and node_modules/@rig-c/parts/docs/AUTHORING.md section 4 step 7
2. **Expect:** exit 0; writes work/rig/parts.json and work/render/recomposite_error_rig.png with uncovered_error_px around 1726 so we can run propose --from-config and inspect the draft's bones and overlay
3. **Chose / turned down:** Assemble draft.json into work/ first to inspect its parts, holes, and bone overlay via propose --from-config; turned down editing amps blindly before inspecting the whole draft
4. **Happened** (2026-12-30T03:47:33Z): exit 0; HUGE finding in assemble output: bottomwear has drift=21999 (36.2% of core) and seam=22338 in a 21971 px body at 298,653 215x153 where painting matches "legwear" (21839 px behind "bottomwear") instead of "bottomwear".

## Entry 3 (opened 2026-12-30T03:47:39Z)

1. **Read:** node_modules/@rig-c/parts/docs/AUTHORING.md section 4 step 8
2. **Expect:** exit 0 or 1; writes work/render/landmarks.png and prints LINT lines for draft.json's bones/meshes/motion
3. **Chose / turned down:** Run propose --from-config on draft.json (without keypoints first) to inspect every LINT warning and see the bone overlay on the seated painting
4. **Happened** (2026-12-30T03:47:49Z): exit 0; printed "0 LINT line(s) over 8 mesh(es) and the hip" and "coverage: 45 bone(s) — 37 checked and clean, 0 checked with a LINT line, 8 not checked".

## Entry 4 (opened 2026-12-30T03:48:05Z)

1. **Read:** Step 2 assemble drift output (bottomwear drift=21999 matching legwear 21839 px behind it) and AUTHORING.md assemble.yield_refused
2. **Expect:** exit 0; bottomwear yields the ~21,971 px thigh/knee region so legwear shows cleanly underneath without pulling the skirt's upper waist edge away, and uncovered_error_px stays <= 3,500
3. **Chose / turned down:** Set assemble.yield_refused to ["bottomwear"] (minimum scope) and raise hairback_r/hairback_l amps from [0.15, 0.35, 0.6] to [0.6, 1.4, 2.4] to address both the drift body and the 20.088 px still_moves failure; turned down swapping bottomwear behind legwear because legwear.png extends brownish thigh-top art above the hem
4. **Happened** (2026-12-30T03:48:47Z): exit 0; bottomwear seam dropped from 22338 to 548 and opaque from 75233 to 53234: "yielded 22013 px to top-most opaque behind holders matching the painting (listed in assemble.yield_refused; alpha only)".

## Entry 5 (opened 2026-12-30T03:48:53Z)

1. **Read:** Step 4 bottomwear.png after yield_refused and AUTHORING.md section 4 step 8
2. **Expect:** exit 0 or 1; propose --from-config reports whether skirt_r/c/l links now sit off the yielded bottomwear mesh
3. **Chose / turned down:** Run propose --from-config against the updated work/rig parts to check if any skirt links are now off-art before running grade.py
4. **Happened** (2026-12-30T03:49:22Z): exit 1; printed "LINT skirt_r2 at [347, 715] is off the art of mesh \x27bottomwear\x27", "LINT skirt_l2 at [470, 715] is off the art of mesh \x27bottomwear\x27", and "2 LINT line(s) over 8 mesh(es) and the hip" — confirming the lower skirt links sat on the yielded thigh pixels.

## Entry 6 (opened 2026-12-30T03:49:40Z)

1. **Read:** Step 5 LINT output (skirt_r2 and skirt_l2 off-art) and bottomwear.png alpha check (all updated skirt points at alpha 255)
2. **Expect:** exit 0; propose --from-config prints 0 LINT line(s) over 8 mesh(es) and the hip
3. **Chose / turned down:** Repositioned skirt_r, skirt_c, and skirt_l chains onto the opaque skirt pleats on both sides of the thighs and above the hem in the center; turned down leaving skirt_r2/skirt_l2 on yielded thigh space
4. **Happened** (2026-12-30T03:49:53Z): exit 0; printed "0 LINT line(s) over 8 mesh(es) and the hip" and "coverage: 45 bone(s) — 37 checked and clean, 0 checked with a LINT line, 8 not checked".

## Entry 7 (opened 2026-12-30T03:49:56Z)

1. **Read:** tasks/03-correct/TASK.md Pass lines and Step 6 clean LINT
2. **Expect:** exit 0; grade.py prints 6 of 6 line(s) PASS, with still_moves >= 23 rig px, kept >= 8, whole <= 3500, and 0 folds
3. **Chose / turned down:** Run grade.py on the corrected config.json (yield_refused: ["bottomwear"], skirt chains repositioned onto skirt fabric, hairback_r/l amps raised to [0.6, 1.4, 2.4])
4. **Happened** (2026-12-30T03:52:57Z): exit 0; printed "6 of 6 line(s)", PASS still_moves ("the back hair travels 45.881 rig px against the head over the idle, against >= 23"), PASS whole (1726 <= 3500), PASS kept (8 >= 8), PASS does_not_fold: [].

## At the end (2026-12-30T03:53:03Z)

- **Where I guessed:** hairback_r/l amps [0.6, 1.4, 2.4] were borrowed from Task 01's proposed idle values (moving back hair 45.881 px vs 23 px bar); skirt_r/c/l new coordinates were read visually off bottomwear.png after yield_refused and confirmed at alpha 255.
- **What I could not find:** draft.json had no note explaining why hairback amps were lowered to [0.15, 0.35, 0.6]; propose --from-config did not flag the 21,971 px bottomwear-over-legwear drift body (only assemble's drift line and bottomwear.png showed it), and before yield_refused skirt_r2/skirt_l2 looked clean because they sat on the un-yielded thigh pixels.
