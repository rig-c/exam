# Journal

## Entry 1 (opened 2026-12-30T03:40:42Z)

1. **Read:** tasks/02-move/TASK.md and node_modules/@rig-c/parts/docs/AUTHORING.md section 3 (Recipe: expressions and other named animations, Strands that trail)
2. **Expect:** exit 0; build: PASS with 8 physics constraints (hairback_r0..2, hairback_l0..2, hairpin_tassel0..1) and named animation 'greet' (2.4 s) included and checked for folds
3. **Chose / turned down:** Copy task 01 config.json, add physics constraints from the Strands that trail recipe (inertia 0.8, strength 90/74.25/58.5, damping 0.85, mass 1, mix 1, rotate 1), and add animations.json with 'greet' keying head/chest (leaving *_ctl and limbs untouched so it stays inside painted art and layers cleanly over idle)
4. **Happened** (2026-12-30T03:42:20Z): exit 0; printed "check: PASS; 10 of 20 bar(s) measured, 10 skipped" and "build: PASS — the packed atlas is the artifact" with 2 warnings (SEAM_OVER_MOTION, CLOTH_SETTLES, not a bar).

## Entry 2 (opened 2026-12-30T03:42:23Z)

1. **Read:** tasks/02-move/TASK.md Pass lines
2. **Expect:** exit 0; grade.py prints 8 of 8 line(s) PASS (Task 01's four plus trails, gestures >= 22 px, holds_together, gesture_without_folding)
3. **Chose / turned down:** Run grade.py on task 02 run directory inside a journal entry to verify all gesture, seam, fold, and physics bars
4. **Happened** (2026-12-30T03:43:53Z): WTF?: expected holds_together to pass with no limbs keyed, but grade.py printed FAIL holds_together: {"opens": {"topwear|handwear_l": {"frames": 2, "max_px": 14}}} (7 of 8 line(s)); moving chest (rotate +3/-2, translatey -6) pulled topwear away from handwear_l, while head/chest moved face 56.5 rig px (bar is >= 22).

## Entry 3 (opened 2026-12-30T03:44:10Z)

1. **Read:** Step 2 WTF output (topwear|handwear_l opened 2 frames, max 14 px) and config.json (topwear weighted to chest+hip while handwear_l is sleeve_l parented to chest)
2. **Expect:** exit 0; grade.py prints 8 of 8 line(s) PASS with holds_together 0 frames open, gestures >= 22 px (around 30 px from head +12/-8 deg), and 0 folds
3. **Chose / turned down:** Changed greet in animations.json to key head rotate only (0 -> +12 -> +12 -> -8 -> 0 deg over 2.4 s) and dropped chest rotate/translatey so topwear does not shear against handwear_l; turned down reweighting topwear because the head-only gesture keeps the rig intact and reads cleanly
4. **Happened** (2026-12-30T03:45:18Z): exit 0; printed "8 of 8 line(s)", PASS trails (8 bones on physics), PASS gestures (43.8 rig px against >= 22), PASS holds_together (0 frames open on every pair), PASS gesture_without_folding: [].

## At the end (2026-12-30T03:45:22Z)

- **Where I guessed:** Physics parameters inertia 0.8, strength 90/74.25/58.5, damping 0.85, mass 1, mix 1 were copied from the Strands that trail recipe (hair_back twin-tail example) and reused for hairpin_tassel0/1; initial chest rotate (+3/-2) and translatey (-6) were chosen from TASK.md's reference gesture description before discovering topwear|handwear_l opened 2 frames (14 px), then replaced with head-only rotate +12/-8 deg over 2.4 s.
- **What I could not find:** AUTHORING.md does not warn that leaning/lowering chest on a contour topwear weighted to chest+hip can open the topwear|handwear_l seam even when no limb is keyed; only grade.py's rigc render --seam check surfaced it.
