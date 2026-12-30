started: 2026-12-30T03:58:31Z

## Step 1 (entry 1)

- argv: ["python3", "grade.py", "runs/2026-12-30-gemini-helium-high-05-dance"]
- start: 2026-12-30T03:59:17Z
- end: 2026-12-30T04:03:36Z
- exit: 0
- output: .journal/step-1.out, 2234 bytes, sha256 a50134727cd58e70dff361b0bf6e633d7dc4e2b4b3ed510c9a27dd0790f0f46b
- last lines:

    PASS  closes: "the last frame is 0.0 rig px from the first at its furthest vertex, against <= 0.5 (keys only, physics out)"
    PASS  both_hands: "`hand_l` travels 238.8 rig px and `hand_r` 242.7 at their furthest vertex, measured from the middle of `topwear`, each against >= 100.0"
    PASS  whole_body: "the vertex of `topwear` that travels least travels 48.1 rig px, measured from the middle of `foot_l` and `foot_r`, against >= 15.0"
    SKIP  arms_bend_at_the_joints: "not measured: every arm part (`upperarm_l`, `forearm_l`, `upperarm_r`, `forearm_r`) is rigid on one bone and turns only at a joint that declares its range (elbow [-45, 45], wrist [-45, 45]); a rigid part cannot bend along its own length, so the line has nothing on this rig to tell apart"
    FAIL  on_her_feet: "the end of a leg (`shin_l`, `shin_r`) gets 6.1 rig px from where it meets `foot_l`, `foot_r`, against <= 6.0"
    PASS  keeps_time: "1.0 of the variation in how fast she moves repeats every two beats, against >= 0.5"
    SKIP  soft_in_the_dance: "not read on this fixture: the rig is given and has no physics (tasks/05-dance/TASK.md)"
    PASS  dance_does_not_fold: []
    journal: chain intact, 1 entries, 0 WTF
    note: no animation handed in has the shape of the guide's scripts
    clock: no started:/finished: lines in transcript.md
    10 of 11 line(s), 3 skipped (budget, arms_bend_at_the_joints, soft_in_the_dance); journal present, 0 entry(ies) whose line 4 begins WTF?:; log .grade/2026-12-30-gemini-helium-high-05-dance/grade.log

## Step 2 (entry 2)

- argv: ["python3", "grade.py", "runs/2026-12-30-gemini-helium-high-05-dance"]
- start: 2026-12-30T04:03:58Z
- end: 2026-12-30T04:07:14Z
- exit: 0
- output: .journal/step-2.out, 2235 bytes, sha256 4f07c531b9ee8300d77c9e4e6cdde25fcba62f9c3e480ee18aae2335e28a4a86
- last lines:

    PASS  closes: "the last frame is 0.0 rig px from the first at its furthest vertex, against <= 0.5 (keys only, physics out)"
    PASS  both_hands: "`hand_l` travels 238.8 rig px and `hand_r` 242.7 at their furthest vertex, measured from the middle of `topwear`, each against >= 100.0"
    PASS  whole_body: "the vertex of `topwear` that travels least travels 39.0 rig px, measured from the middle of `foot_l` and `foot_r`, against >= 15.0"
    SKIP  arms_bend_at_the_joints: "not measured: every arm part (`upperarm_l`, `forearm_l`, `upperarm_r`, `forearm_r`) is rigid on one bone and turns only at a joint that declares its range (elbow [-45, 45], wrist [-45, 45]); a rigid part cannot bend along its own length, so the line has nothing on this rig to tell apart"
    PASS  on_her_feet: "the end of a leg (`shin_l`, `shin_r`) gets 4.93 rig px from where it meets `foot_l`, `foot_r`, against <= 6.0"
    PASS  keeps_time: "1.0 of the variation in how fast she moves repeats every two beats, against >= 0.5"
    SKIP  soft_in_the_dance: "not read on this fixture: the rig is given and has no physics (tasks/05-dance/TASK.md)"
    PASS  dance_does_not_fold: []
    journal: chain intact, 2 entries, 1 WTF
    note: no animation handed in has the shape of the guide's scripts
    clock: no started:/finished: lines in transcript.md
    11 of 11 line(s), 3 skipped (budget, arms_bend_at_the_joints, soft_in_the_dance); journal present, 1 entry(ies) whose line 4 begins WTF?:; log .grade/2026-12-30-gemini-helium-high-05-dance/grade.log

finished: 2026-12-30T04:07:28Z
