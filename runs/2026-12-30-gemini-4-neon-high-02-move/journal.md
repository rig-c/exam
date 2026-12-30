# Journal

## Entry 1 (opened 2026-12-30T03:19:41Z)

1. **Read:** tasks/02-move/TASK.md ('Do', 'Pass lines') and node_modules/@rig-c/parts/docs/AUTHORING.md §3.25 ('Recipe: expressions and other named animations', 'Strands that trail')
2. **Expect:** exit 0; rig-parts build gates the physics constraints on 14 hair-strand bones and compiles animations.json ('curious_tilt', 2.0s) with check: PASS
3. **Chose / turned down:** Created runs/2026-12-30-gemini-4-neon-high-02-move/config.json (starting from Task 01's green config, adding 14 physics rotate constraints on hairback_r/l and lock/lock1_ with tapered strengths per AUTHORING §3.25, and motion.animations_from: 'animations.json') and animations.json (curious_tilt: 2.0s lean/drop on chest plus neck/head tilt and brow lift, no limbs keyed and no hair keyed so strands trail purely on physics); turned down keying arms to avoid opening the topwear/handwear seam
4. **Happened** (2026-12-30T03:21:14Z): exit 0; printed "check: PASS; 10 of 20 bar(s) measured, 10 skipped" and "build: PASS — the packed atlas is the artifact" with pack "skeleton.png 697x981, 22 region(s), 94.3% covered".

## Entry 2 (opened 2026-12-30T03:21:21Z)

1. **Read:** tasks/02-move/TASK.md ('Pass lines': Trails, Gestures >= 22 rig px, Holds together, Gesture without folding)
2. **Expect:** exit 0; grade.py passes all 8 lines (Task 01's four plus trails, gestures, holds_together, gesture_without_folding) and writes result.json
3. **Chose / turned down:** Run python3 grade.py runs/2026-12-30-gemini-4-neon-high-02-move after rig-parts build passed to measure face travel, seam-over-motion on topwear/handwear, physics constraints, and folds; turned down running rigc render manually before seeing the grader's exact travel and seam figures
4. **Happened** (2026-12-30T03:22:53Z): exit 0; grade.py passed 8 of 8 lines: "PASS  trails: \"14 bone(s) on a physics constraint\"", "PASS  gestures: \"`curious_tilt`: `face` travels 43.5 rig px at its furthest vertex, measured from the middle of `bottomwear`, against >= 22\"", "PASS  holds_together: {\"opens\": {}, \"not_read\": []", "PASS  gesture_without_folding: []", and "8 of 8 line(s)".

## At the end (2026-12-30T03:23:01Z)

- **Where I guessed:** Physics inertia/strength values for the lock/lock1_ side strands (inertia 0.55, strength 100 down to 65) and the exact keyframe timings/amplitudes for curious_tilt (chest 3.5 deg / -6 px, neck 3 deg, head 8.5 deg, brow +2 px over 2.0s) were chosen by hand within the guidance of AUTHORING §3.25 (hairback inertia 0.7/0.8, strength taper 1 - 0.35*i/(n-1)) and TASK.md's reference gesture range.
- **What I could not find:** Nothing blocked Task 02; AUTHORING §3.25's animations_from section and physics strand recipe covered every required field and constraint.
