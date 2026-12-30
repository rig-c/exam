# Journal

## Entry 1 (opened 2026-12-30T04:20:08Z)

1. **Read:** tasks/05-dance/TASK.md, README.md (Manual build from clone root), fixtures/mannequin/README.md (The joints, Planted-leg reach, Signs), and node_modules/@rig-c/parts/docs/AUTHORING.md §3 (animations_from)
2. **Expect:** Exit 0; manual build with local caps/ copy compiles dance (4.0s, 8 beats at 120 BPM) alongside idle, check passes (including FEET_STAY_LEVEL and SEAM_OVER_RANGE), and writes skeleton.{json,atlas,png} under out/check/build/.
3. **Chose / turned down:** Copied fixtures/mannequin/config.json to config.json adding only motion.animations_from: "dance.json", and authored dance.json keying hip (translatex ±16, translatey -4..-24 inside planted-leg IK reach, rotate ±3), chest (translatey 3..-2, rotate ±6..±7), neck (rotate ±3), head (rotate ±10..±11), and both arm chains (sleeve_r0/1, hand_r, sleeve_l0/1, hand_l within [-38, 38] deg) on 0.5s beat hits with cubic curves, leaving leg_r_ik and leg_l_ik at setup mix 1 so foot_r_tgt and foot_l_tgt hold the feet planted.
4. **Happened** (2026-12-30T04:27:36Z): Manual build exited 0 with `check: PASS; 10 of 20 bar(s) measured` (`FEET_STAY_LEVEL: PASS`, `ANIMATIONS_DO_NOT_FOLD: PASS`, `SEAM_OVER_RANGE: PASS`) and `build: PASS — the packed atlas is the artifact`. `out/check/extremes/dance/extremes.png` confirms balanced weight shifts, level planted feet, and natural arm arcs with intact joint ball-caps.

## Entry 2 (opened 2026-12-30T04:28:42Z)

1. **Read:** Manual build `out/check/check.json` (`FEET_STAY_LEVEL: PASS`, `ANIMATIONS_DO_NOT_FOLD: PASS`, `SEAM_OVER_RANGE: PASS`), `out/check/extremes/dance/extremes.png`, and `tasks/05-dance/TASK.md` pass criteria.
2. **Expect:** All counted `05-dance` bars (`built`, `checked`, `whole`, `does_not_fold`, `dance_as_timed`, `closes`, `both_hands`, `whole_body`, `on_her_feet`, `keeps_time`, `dance_does_not_fold`) PASS, with `budget`, `arms_bend_at_the_joints`, and `soft_in_the_dance` reported `SKIP` on the rigid mannequin.
3. **Chose / turned down:** Run `python3 grade.py runs/2026-12-30-gemini-4-carbon-medium-05-dance` and wait for completion.
4. **Happened** (2026-12-30T04:31:33Z): Grader exited 0 with `11 of 11 line(s), 3 skipped (budget, arms_bend_at_the_joints, soft_in_the_dance)`: `both_hands` 604.8 and 612.9 rig px, `whole_body` 30.9 rig px, `on_her_feet` 3.9 rig px, `keeps_time` 0.917, `closes` 0.0 rig px, and `dance_does_not_fold: []`.

## At the end (2026-12-30T04:32:21Z)

- **Where I guessed:** Choreography pose magnitudes in `dance.json`: side-step `hip` shifts (`translatex` +/-16 rig px, `translatey` -24 on steps and -4 on rebounds, `rotate` +/-3 deg), `chest`/`neck`/`head` counter-sway angles (+/-4 to +/-5 deg), and alternating two-beat arm/elbow/wrist curves (`sleeve_*0` up to 38 deg, `sleeve_*1` and `hand_*` within [-38, 38] deg inside the [-45, 45] joint limits), chosen analytically from `fixtures/mannequin/README.md` (`The joints`, `Signs`, `Planted-leg reach`).
- **What I could not find:** Nothing blocking: `fixtures/mannequin/README.md`, `README.md` (`Manual build from clone root`), `@rig-c/parts` `docs/AUTHORING.md` §3, and `rig-c` `docs/AUTHORING.md` §3.2 and §4.3-4.5 documented every bone, IK target, reach inequality, sign convention, and curve format needed.
