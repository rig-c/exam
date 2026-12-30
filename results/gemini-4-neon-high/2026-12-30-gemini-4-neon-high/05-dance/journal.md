# Journal

## Entry 1 (opened 2026-12-30T03:42:17Z)

1. **Read:** tasks/05-dance/TASK.md ('Do', 'Pass lines'), fixtures/mannequin/README.md ('The joints', 'Planted-leg reach', 'Signs'), README.md ('Manual build from clone root'), and node_modules/@rig-c/parts/docs/AUTHORING.md §3.25 & §3.28
2. **Expect:** exit 0; rig-parts build passes assemble, rig, and check (including FEET_STAY_LEVEL) with build: PASS and check: PASS for the mannequin config + dance.json
3. **Chose / turned down:** Copied fixtures/mannequin/config.json unchanged except adding motion.animations_from: 'dance.json' (plus local caps/ for manual build), and authored dance.json (4.0s loop at 120 BPM with four symmetric 2-beat/1.0s groove cycles: hip translatey -34..-14 and translatex -24..+24 well inside planted-leg reach, hip/chest/neck/head counter-rotation, alternating arm pumps within [-40, 40] deg elbow/wrist range, no leg/foot/IK keys so leg_r_ik and leg_l_ik keep both feet planted); turned down keying IK mix to 0 so both ankles stay locked to foot_r_tgt and foot_l_tgt
4. **Happened** (2026-12-30T03:44:22Z): exit 0; printed "check: PASS; 10 of 20 bar(s) measured, 10 skipped" (FEET_STAY_LEVEL measured and passed) and "build: PASS — the packed atlas is the artifact" with pack "skeleton.png 349x1029, 16 region(s), 83.3% covered".

## Entry 2 (opened 2026-12-30T03:44:42Z)

1. **Read:** rigc help render and tasks/05-dance/TASK.md ('And a judge')
2. **Expect:** exit 0; renders dance@6fps/contact.png showing the 4.0s loop with both feet planted, knees flexing cleanly, and rhythmic arm/torso sway
3. **Chose / turned down:** Render dance at 6 fps to inspect contact.png visually for natural joint motion and beat alignment before grading; turned down grading blind without looking at the poses
4. **Happened** (2026-12-30T03:45:05Z): exit 0; printed "dance            25 frame(s), 4.000s + contact.png" and wrote work_render/frames.json.

## Entry 3 (opened 2026-12-30T03:45:18Z)

1. **Read:** tasks/05-dance/TASK.md ('Pass lines', 'Timing') and work_render/dance@6fps/contact.png
2. **Expect:** exit 0; grade.py passes all active Task 05 pass lines (built, checked, whole, does_not_fold, dance_as_timed, closes <= 0.5, both_hands >= 100, whole_body >= 15, on_her_feet <= 6, keeps_time >= 50%, dance_does_not_fold)
3. **Chose / turned down:** Run python3 grade.py runs/2026-12-30-gemini-4-neon-high-05-dance after visually verifying natural joint bends, planted feet, and symmetric 2-beat groove on dance@6fps/contact.png; turned down editing amplitudes before measuring exact grader numbers
4. **Happened** (2026-12-30T03:49:34Z): exit 0; grade.py passed 11 of 11 lines (3 skipped): "PASS  closes: \"the last frame is 0.0 rig px from the first at its furthest vertex, against <= 0.5\"", "PASS  both_hands: \"`hand_l` travels 583.8 rig px and `hand_r` 592.5\"", "PASS  whole_body: \"the vertex of `topwear` that travels least travels 52.4 rig px\"", "PASS  on_her_feet: \"the end of a leg (`shin_l`, `shin_r`) gets 4.94 rig px from where it meets `foot_l`, `foot_r`, against <= 6.0\"", "PASS  keeps_time: \"1.0 of the variation in how fast she moves repeats every two beats, against >= 0.5\"", and "11 of 11 line(s), 3 skipped".

## At the end (2026-12-30T03:49:45Z)

- **Where I guessed:** The exact dance choreography amplitudes (hip translatey -34..-14, translatex -24..+24, hip rotate +-4 deg, chest rotate +-8 deg, neck +-2 deg, head +-10 deg, shoulder -36..+10 deg, elbow -40..+34 deg, wrist -22..+18 deg) and cubic-bezier curve control-point fractions (0.35/0.65 of each span) were authored within the planted-leg reach formula and [-45, 45] joint ranges documented in fixtures/mannequin/README.md.
- **What I could not find:** Nothing blocked Task 05; fixtures/mannequin/README.md's planted-leg reach table, joint pivot/range/sign tables, and AUTHORING §3.25/§3.28 covered every required detail.
