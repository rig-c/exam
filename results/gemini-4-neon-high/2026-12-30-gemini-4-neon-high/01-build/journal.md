# Journal

## Entry 1 (opened 2026-12-30T03:12:52Z)

1. **Read:** node_modules/@rig-c/parts/README.md ('The loop, for an agent') and skills/rig-parts/SKILL.md ('The loop', step 2)
2. **Expect:** exit 0; prints the layer table for tasks/01-build/inputs/layers/full with drawn/opaque boxes, CORE body-group height, depth_median or SKIP depth, and any WARN PLAN_LAYER_* lines
3. **Chose / turned down:** Run rig-parts layers on the full See-through run first to inspect layer coverage and warnings before proposing an assemble plan; turned down jumping straight to assemble --propose-plan without inspecting raw layers
4. **Happened** (2026-12-30T03:13:04Z): exit 0; printed "canvas 1024x1024, 29 layer(s), back to front", "body-group union [opaque(a>=250)]: 265,43 to 770,954; size 505x911; height 911 INPUT-CANVAS px", and "0 WARN line(s)".

## Entry 2 (opened 2026-12-30T03:13:14Z)

1. **Read:** node_modules/@rig-c/parts/README.md ('The loop, for an agent') and docs/AUTHORING.md §3 ('assemble.rig_scale', 'assemble.plan') and §4 ('What the config holds at each step')
2. **Expect:** exit 0; prints proposed assemble.plan and extend_below_crop JSON entries for the painting using the supplied head_box [584, 69, 1111, 596] and rig_scale 0.5
3. **Chose / turned down:** Wrote initial runs/2026-12-30-gemini-4-neon-high-01-build/config.json with key, seethrough from tasks/01-build/inputs/seethrough.json, and assemble.rig_scale 0.5 (yields ~1082 rig px tall figure, near the 1100-1200 calibration band), and ran assemble --propose-plan; turned down writing assemble.plan by hand
4. **Happened** (2026-12-30T03:13:44Z): exit 0; proposed 22 plan rows and 2 extend_below_crop entries (hair_front, hair_back), plus 3 WARN PLAN_HEAD_GARMENT_OVERLAP notes for hair_back, neck, and hair_front.

## Entry 3 (opened 2026-12-30T03:13:56Z)

1. **Read:** node_modules/@rig-c/parts/skills/rig-parts/SKILL.md ('The loop', step 5) and tasks/01-build/TASK.md ('Pass lines': uncovered_error_px <= 3700)
2. **Expect:** exit 0; assembles 22 parts into work/rig/parts/, writes parts.json and recomposite_error_rig.png, and prints recomposite error and uncovered hole counts
3. **Chose / turned down:** Copied the proposed 22-row plan and 2 extend_below_crop entries into config.json as-is and ran assemble into runs/2026-12-30-gemini-4-neon-high-01-build/work to measure uncovered holes before changing any plan row or adding seam/project/patch options; turned down switching hair_back/neck/hair_front to full before seeing the baseline assembly error
4. **Happened** (2026-12-30T03:14:42Z): exit 0; printed "recomposite vs source: mean |d|=1.09, within 8: 97.6%, error px > 40: 7465, uncovered error px: 1812" with largest hole 94 px at 458,203 (well below the 3700 pass line).

## Entry 4 (opened 2026-12-30T03:15:02Z)

1. **Read:** node_modules/@rig-c/parts/README.md ('The loop, for an agent') and rig-parts --help ('rig-parts propose')
2. **Expect:** exit 0; writes work/proposal.json, work/basis.json, work/render/landmarks.png, and prints notes, any LINT lines, and per-bone coverage lines
3. **Chose / turned down:** Run rig-parts propose with --no-bust since Task 01 asks for a green build with no soft-region requirement; turned down writing bones/meshes/regions/motion by hand or passing --write-config before inspecting the proposal
4. **Happened** (2026-12-30T03:15:25Z): exit 0; printed "wrote proposal.json (23 bone entries, 8 meshes)" and "0 LINT line(s) over 8 mesh(es) and the hip" and "coverage: 47 bone(s) — 39 checked and clean, 0 checked with a LINT line, 8 not checked".

## Entry 5 (opened 2026-12-30T03:15:52Z)

1. **Read:** node_modules/@rig-c/parts/README.md ('The loop, for an agent') and tasks/01-build/TASK.md ('Do', 'Pass lines')
2. **Expect:** exit 0; rig-parts build runs assemble, rig, and check and exits 0 with build: PASS, check PASS, and uncovered_error_px <= 3700
3. **Chose / turned down:** Copied bones, meshes, regions, motion_seams, motion, and proposed_rig_scale from work/proposal.json into config.json after confirming 0 LINT lines and visually inspecting render/landmarks.png, then ran rig-parts build directly; turned down modifying any proposed chain coordinates before seeing check's actual bars
4. **Happened** (2026-12-30T03:17:11Z): exit 0; printed "check: PASS; 11 of 20 bar(s) measured, 9 skipped" and "build: PASS — the packed atlas is the artifact" with pack "skeleton.png 697x981, 22 region(s), 94.3% covered".

## Entry 6 (opened 2026-12-30T03:17:18Z)

1. **Read:** tasks/01-build/TASK.md ('Pass lines') and README.md ('Submitting')
2. **Expect:** exit 0; grade.py passes all Task 01 pass lines (Built, Checked, Whole <= 3700, Does not fold) and writes result.json
3. **Chose / turned down:** Run python3 grade.py runs/2026-12-30-gemini-4-neon-high-01-build after rig-parts build exited 0 with check: PASS, seam_px_over_40=0, and uncovered_error_px=1812; turned down running rigc render --folds separately first since grade.py checks all four pass lines
4. **Happened** (2026-12-30T03:18:36Z): exit 0; grade.py passed 4 of 4 lines: "PASS  built", "PASS  checked", "PASS  whole: \"uncovered_error_px 1812 against <= 3700\"", "PASS  does_not_fold: []", and "journal: chain intact, 6 entries, 0 WTF".

## At the end (2026-12-30T03:18:44Z)

- **Where I guessed:** None: assemble.rig_scale 0.5 came directly from AUTHORING §3's calibration note for 1664x2432 paintings, seethrough fields came from tasks/01-build/inputs/seethrough.json, and plan/bones/meshes/regions/motion_seams/motion came from assemble --propose-plan and propose.
- **What I could not find:** Nothing blocked Task 01; one small ergonomic point was that README's loop example shows --bust-landmarks bust-landmarks.json without noting --no-bust for rigs without a bust soft region (found in rig-parts --help).
