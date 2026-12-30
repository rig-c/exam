# Journal

## Entry 1 (opened 2026-12-30T03:45:52Z)

1. **Read:** tasks/02-move/TASK.md and node_modules/@rig-c/parts/docs/AUTHORING.md §3 (Recipe: expressions and other named animations, Strands that trail)
2. **Expect:** Exit 0; [rig] compiles 14 physics constraints on hairback_r0..2, hairback_l0..2, lock0..3, lock1_0..3 and merges animation tilt (2.0s) from animations.json, [check] reports loop: SKIP (physics-omitted), ANIMATIONS_DO_NOT_FOLD: PASS across idle and tilt, and build: PASS.
3. **Chose / turned down:** Wrote config.json (removing keyframed tracks on hairback_r, hairback_l, lock, lock1_ and replacing them with 14 tapered rotate physics constraints, strength 90->58.5, inertia 0.75-0.8, damping 0.85) and animations.json (a 2.0s head-and-neck tilt with brow lift, leaving sleeves and torso still so topwear|handwear seams cannot open over the gesture), rather than keying chest/sleeves where Task 01's idle showed a 1-cell ghost on topwear|handwear_l.
4. **Happened** (2026-12-30T03:47:35Z): Exit 0; printed "check: PASS; 10 of 20 bar(s) measured, 10 skipped (loop, FEET_STAY_LEVEL, LIMB_ONE_BONE, SEAM_OVER_RANGE, ART_JOINT_DISTANCE, CUT_JOINT_MATERIAL, SETUP_MATCHES_PAINTING, BOUNDARY_COLOUR_STEP, BEHIND_PART_SEAMS, SEAM_OVER_MOTION)" and "build: PASS — the packed atlas is the artifact".

## Entry 2 (opened 2026-12-30T03:47:47Z)

1. **Read:** tasks/02-move/TASK.md (Pass lines) and grade.py
2. **Expect:** Exit 0; PASS on all 8 lines (built, checked, whole, does_not_fold, trails with 14 bones on physics, gestures with face travel >= 22 rig px on tilt, holds_together with 0 frames open on every pair, gesture_without_folding with []), 8 of 8 line(s).
3. **Chose / turned down:** Run python3 grade.py on runs/2026-12-30-gemini-4-carbon-medium-02-move to verify all 8 pass lines and measure exact face travel on tilt.
4. **Happened** (2026-12-30T03:50:12Z): Exit 0; printed "PASS  trails: \"14 bone(s) on a physics constraint: hairback_l0, hairback_l1, hairback_l2, hairback_r0, hairback_r1, hairback_r2, lock0, lock1, lock1_0, lock1_1, lock1_2, lock1_3, lock2, lock3\"", "PASS  gestures: \"`tilt`: `face` travels 48.4 rig px at its furthest vertex, measured from the middle of `bottomwear`, against >= 22\"", "PASS  holds_together", and "8 of 8 line(s); journal present, 0 entry(ies) whose line 4 begins WTF?:".

## At the end (2026-12-30T03:50:41Z)

- **Where I guessed:** Gesture key times and angles in animations.json (2.0s duration, neck rotate -4..+3 deg, head rotate -8.5..+5 deg, brow_r/l translatey +1.5 px) and lock/lock1_ inertia 0.75 (between scarf's 0.7 and demo's 0.8 in AUTHORING.md §3 Strands that trail), chosen from the head->face lever arm (~150 px) to exceed the 22 rig px travel bar while keeping chest and sleeves unmoved.
- **What I could not find:** None for Task 02: AUTHORING.md §3 covered both animations_from (spec rigc-motion/1, absolute curve control points) and Strands that trail (tapered rotate physics on link bones).
