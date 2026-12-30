# Journal

## Entry 1 (opened 2026-12-30T03:33:46Z)

1. **Read:** tasks/01-build/TASK.md and node_modules/@rig-c/parts/docs/AUTHORING.md section 4 step 3
2. **Expect:** exit 0; layer table for tasks/01-build/inputs/layers/full with drawn/opaque boxes, depth medians, and CORE body-group union height (and any WARN lines)
3. **Chose / turned down:** Run rig-parts layers on the full run first to inspect layer plausibility and depths before proposing the assemble plan; skipped re-running inputs/head-box since seethrough.json already supplies head_box [584, 69, 1111, 596]
4. **Happened** (2026-12-30T03:33:57Z): exit 0; printed "29 layer(s): 29 with opaque pixels, 0 with none", "height 911 INPUT-CANVAS px", and "0 WARN line(s)". Unused tags (neckwear, tail, wings, objects, eyewear, earwear) have only translucent haze and no opaque(a>=250) box.

## Entry 2 (opened 2026-12-30T03:34:00Z)

1. **Read:** tasks/01-build/TASK.md and node_modules/@rig-c/parts/docs/AUTHORING.md section 4 step 3
2. **Expect:** exit 0; layer table for tasks/01-build/inputs/layers/head showing eye/brow/mouth/face/hair layers with larger opaque boxes than the full run
3. **Chose / turned down:** Inspect the head run with rig-parts layers before proposing the assemble plan, so we know which head layers are present and valid
4. **Happened** (2026-12-30T03:34:09Z): exit 0; printed "29 layer(s): 29 with opaque pixels, 0 with none" and "0 WARN line(s)". Head eye layers are much larger (e.g. eyewhite-r 100x61 vs 25x15 in full), and front hair reaches y=1023 at the crop bottom.

## Entry 3 (opened 2026-12-30T03:34:16Z)

1. **Read:** node_modules/@rig-c/parts/docs/AUTHORING.md section 4 step 6
2. **Expect:** exit 0; writes assemble.plan and assemble.extend_below_crop into config.json, selecting head run for face/eyes/brows/mouth/hair and full run for body/arms/legs/footwear
3. **Chose / turned down:** Use assemble --propose-plan --write-config with rig_scale 0.5 and supplied head_box [584, 69, 1111, 596]; turned down hand-authoring the plan before seeing what the proposer selects
4. **Happened** (2026-12-30T03:34:53Z): exit 0; printed "added assemble.plan" and "added assemble.extend_below_crop" (hair_front, hair_back). 22 parts planned; headwear selected from full run (526 < 0.8 x 1516); nose omitted by proposer; 3 WARN PLAN_HEAD_GARMENT_OVERLAP lines (hair_back, neck, hair_front vs topwear).

## Entry 4 (opened 2026-12-30T03:34:57Z)

1. **Read:** node_modules/@rig-c/parts/docs/AUTHORING.md section 4 step 7 and tasks/01-build/TASK.md
2. **Expect:** exit 0; writes work/rig/parts.json, work/rig/parts/*.png, work/render/recomposite_error_rig.png, and prints uncovered_error_px count and uncovered hole lines (target <= 3,700 px)
3. **Chose / turned down:** Run assemble with the proposed plan under default seam (near-white) and project (core) rules first to measure baseline uncovered_error_px and inspect holes before tuning
4. **Happened** (2026-12-30T03:35:42Z): exit 0; printed "recomposite vs source: mean |d|=1.09, within 8: 97.6%, error px > 40: 7465, uncovered error px: 1812" (well under the 3,700 bar) and "uncovered holes (8-connected): 672" with largest 94 px at 458,203.

## Entry 5 (opened 2026-12-30T03:35:52Z)

1. **Read:** rig-parts propose --help and node_modules/@rig-c/parts/docs/AUTHORING.md section 4 step 8
2. **Expect:** exit 0; writes work/proposal.json, work/basis.json, work/render/landmarks.png and landmarks_head.png; prints notes, LINT lines (if any), and coverage summary
3. **Chose / turned down:** Run propose with --no-bust reason because Task 01 asks only for a base rig that passes check; turned down fabricating bust landmarks without a review act
4. **Happened** (2026-12-30T03:36:20Z): exit 0; printed "wrote proposal.json (23 bone entries, 8 meshes)", "0 LINT line(s) over 8 mesh(es) and the hip", and "coverage: 47 bone(s) — 39 checked and clean, 0 checked with a LINT line, 8 not checked". Mesh spacing grid 29 (H 1087 rig px). Hairpin tassel chain proposed.

## Entry 6 (opened 2026-12-30T03:36:30Z)

1. **Read:** tasks/01-build/TASK.md and node_modules/@rig-c/parts/docs/AUTHORING.md section 4 step 9
2. **Expect:** exit 0; build: PASS with packed atlas out/check/build/skeleton.{json,atlas,png}, check PASS, uncovered_error_px 1812 (<= 3,700), and zero folds
3. **Chose / turned down:** Copy bones, meshes, regions, motion, motion_seams, and proposed_rig_scale from work/proposal.json directly into runs/2026-12-30-gemini-helium-high-01-build/config.json because propose emitted 0 LINT lines and landmarks.png places bones cleanly on the art; turned down hand-tuning before seeing check's numbers
4. **Happened** (2026-12-30T03:38:16Z): exit 0; printed "check: PASS; 11 of 20 bar(s) measured, 9 skipped" and "build: PASS — the packed atlas is the artifact" with pack "skeleton.png 697x981, 22 region(s), 94.3% covered, padding 2, page edges free, shape polygon; page opaque 37.2% (alpha > 0)".

## Entry 7 (opened 2026-12-30T03:38:22Z)

1. **Read:** tasks/01-build/TASK.md Pass lines and README.md Submitting
2. **Expect:** exit 0; grade.py rebuilds from config.json and prints PASS on Built, Checked, Whole (<= 3,700), and Does not fold (0 folds)
3. **Chose / turned down:** Run grade.py inside a journal entry to verify all task 01 bars against the isolated grader rebuild; turned down assuming our manual build output alone suffices
4. **Happened** (2026-12-30T03:40:03Z): exit 0; printed "4 of 4 line(s)", PASS built, PASS checked (all 8 judged bars PASS, SEAM_OVER_MOTION WARN, PART_SUPPORT_REPORT WARN), PASS whole ("uncovered_error_px 1812 against <= 3700"), PASS does_not_fold: [].

## At the end (2026-12-30T03:40:09Z)

- **Where I guessed:** assemble.rig_scale 0.5 was taken from AUTHORING section 3's example for 1664x2432 paintings rather than computed from the full-run 911 px body union (which gave H=1087 rig px, slightly below 1106-1185 calibration range); config key 'task01' was chosen freely.
- **What I could not find:** None required for Task 01's bars; SEAM_OVER_MOTION and PART_SUPPORT_REPORT emitted WARNs (not bars), and nose was omitted by the proposer so head pitch was not read.
