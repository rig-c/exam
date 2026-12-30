# Journal

## Entry 1 (opened 2026-12-30T03:33:03Z)

1. **Read:** node_modules/@rig-c/parts/docs/AUTHORING.md §4 (The command order, step 3) and tasks/01-build/inputs/seethrough.json
2. **Expect:** Exit 0; prints a table of full-run layers at 1024x1024 with drawn(a>8) and opaque(a>=250) boxes, body-group union height around 911 input-canvas px, and any WARN lines for implausible layers.
3. **Chose / turned down:** Inspect both tasks/01-build/inputs/layers/full and head via rig-parts layers (starting with full) before proposing the assemble plan, rather than skipping straight to assemble --propose-plan without checking layer extents and warnings.
4. **Happened** (2026-12-30T03:33:21Z): Exit 0; printed "canvas 1024x1024, 29 layer(s), back to front", "body-group union [opaque(a>=250)]: 265,43 to 770,954; size 505x911; height 911 INPUT-CANVAS px", and "0 WARN line(s)". At 911 * 2432 / 1024 = 2163.6 painting px, rig_scale 0.5 gives ~1082-1100 rig px height.

## Entry 2 (opened 2026-12-30T03:33:34Z)

1. **Read:** node_modules/@rig-c/parts/docs/AUTHORING.md §4 (step 3) and cli.ts help for layers
2. **Expect:** Exit 0; prints a table of head-run layers at 1024x1024 with higher pixel counts on face, eyes, brows and mouth than the full run, plus any WARN lines for implausible head-run layers.
3. **Chose / turned down:** Run rig-parts layers on tasks/01-build/inputs/layers/head before assemble --propose-plan so any implausible head-run layer is known beforehand, rather than proposing the plan blind to head-run warnings.
4. **Happened** (2026-12-30T03:33:49Z): Exit 0; printed "rig-parts layers: ComfyUI wrapper form, tasks/01-build/inputs/layers/head/layers.json", "body-group union [opaque(a>=250)]: 139,60 to 918,1024; size 779x964; height 964 INPUT-CANVAS px", and "0 WARN line(s)".

## Entry 3 (opened 2026-12-30T03:33:57Z)

1. **Read:** node_modules/@rig-c/parts/docs/AUTHORING.md §4 (step 6, assemble --propose-plan) and §3 (assemble.rig_scale)
2. **Expect:** Exit 0; prints JSON containing plan and extend_below_crop plus notes for unplanned/empty layers, and updates config.json in place with assemble.plan and assemble.extend_below_crop.
3. **Chose / turned down:** Wrote runs/2026-12-30-gemini-4-carbon-medium-01-build/config.json with seethrough from tasks/01-build/inputs/seethrough.json and assemble.rig_scale 0.5 (rather than 1.0 or 0.25, keeping figure height near 1,100 rig px), and run assemble --propose-plan --write-config.
4. **Happened** (2026-12-30T03:35:12Z): WTF?: Exit 0 and wrote 22 plan rows plus 2 extend_below_crop entries into config.json as expected, but notes also included three "WARN  PLAN_HEAD_GARMENT_OVERLAP" lines on hair_back, neck, and hair_front overlapping full-run topwear — AUTHORING.md §4 step 6 ("Read notes:") did not mention that --propose-plan emits PLAN_HEAD_GARMENT_OVERLAP warnings or whether non-turn builds should ignore them.

## Entry 4 (opened 2026-12-30T03:35:30Z)

1. **Read:** node_modules/@rig-c/parts/docs/AUTHORING.md §4 (step 7, assemble) and tasks/01-build/TASK.md (Whole: uncovered_error_px <= 3,700)
2. **Expect:** Exit 0; writes 22 part PNGs and parts.json under work/rig plus recomposite_rig.png and recomposite_error_rig.png under work/render, and prints recomposite vs source with uncovered error px well below 3,700.
3. **Chose / turned down:** Assemble with the proposed 22-part plan and default core/near-white rules into runs/2026-12-30-gemini-4-carbon-medium-01-build/work, rather than switching head parts to full run before measuring actual recomposite error and holes.
4. **Happened** (2026-12-30T03:36:48Z): Exit 0; printed "recomposite vs source: mean |d|=1.09, within 8: 97.6%, error px > 40: 7465, uncovered error px: 1812", with largest uncovered hole 94 px at 458,203 11x53 and only 29 px on no layer, well within <= 3,700.

## Entry 5 (opened 2026-12-30T03:36:59Z)

1. **Read:** node_modules/@rig-c/parts/cli.ts (propose help and cmdPropose) and src/propose.ts (PROPOSE_BUST_INPUT)
2. **Expect:** Exit 0; writes proposal.json, basis.json, and landmarks.png (+_head) under work, updates config.json with bones, meshes, regions, motion, motion_seams, and proposed_rig_scale, and prints notes, LINT summary, and coverage lines.
3. **Chose / turned down:** Pass --no-bust "no bust landmarks supplied for task 01" and --write-config to propose (since src/propose.ts refuses chest-holding topwear without either --bust-landmarks or --no-bust, unlike README's loop which only showed --bust-landmarks), rather than inventing bust landmarks.
4. **Happened** (2026-12-30T03:37:32Z): Exit 0; printed "wrote proposal.json (23 bone entries, 8 meshes) and render/landmarks.png (+_head)", "0 LINT line(s) over 8 mesh(es) and the hip", and "coverage: 47 bone(s) — 39 checked and clean, 0 checked with a LINT line, 8 not checked".

## Entry 6 (opened 2026-12-30T03:38:08Z)

1. **Read:** tasks/01-build/TASK.md (Do & Pass lines) and node_modules/@rig-c/parts/docs/AUTHORING.md §4 (step 9, build)
2. **Expect:** Exit 0; [assemble], [rig], and [check] all pass, check prints PASS across all measured bars (including ANIMATIONS_DO_NOT_FOLD with 0 folding meshes) and uncovered_error_px 1812 (<= 3,700), ending with build: PASS and the three skeleton artifact paths.
3. **Chose / turned down:** Run rig-parts build directly on the proposed config.json (which passed propose with 0 LINT lines) into runs/2026-12-30-gemini-4-carbon-medium-01-build/out, rather than modifying amplitudes or bone coordinates before measuring check's judgement lines.
4. **Happened** (2026-12-30T03:39:57Z): Exit 0; printed "check: PASS; 11 of 20 bar(s) measured, 9 skipped" and "build: PASS — the packed atlas is the artifact; parts/ and rig/ are the intermediates it was made from", with pack skeleton.png 697x981, 22 region(s).

## Entry 7 (opened 2026-12-30T03:40:12Z)

1. **Read:** tasks/01-build/TASK.md (Pass lines) and grade.py
2. **Expect:** Exit 0; PASS on all 4 lines (built, checked, whole with uncovered_error_px 1812 <= 3700, does_not_fold with []), journal: chain intact, and 4 of 4 line(s).
3. **Chose / turned down:** Run python3 grade.py on runs/2026-12-30-gemini-4-carbon-medium-01-build to verify the isolated rebuild and all 4 pass lines before closing Task 01.
4. **Happened** (2026-12-30T03:42:04Z): Exit 0; printed "PASS  built: \"rig-parts build exit 0\"", "PASS  whole: \"uncovered_error_px 1812 against <= 3700\"", "PASS  does_not_fold: []", and "4 of 4 line(s); journal present, 1 entry(ies) whose line 4 begins WTF?:".

## At the end (2026-12-30T03:42:28Z)

- **Where I guessed:** None: seethrough came from tasks/01-build/inputs/seethrough.json, rig_scale 0.5 from AUTHORING.md §3 and the 911-px full-run body-group union, and plan, bones, meshes, regions, and motion came from assemble --propose-plan and propose.
- **What I could not find:** AUTHORING.md §4 step 6 did not explain whether WARN PLAN_HEAD_GARMENT_OVERLAP in assemble --propose-plan notes requires action when no independent neck/body turn is authored, and README.md's agent loop omitted --no-bust as the required alternative when no bust-landmarks.json is given.
