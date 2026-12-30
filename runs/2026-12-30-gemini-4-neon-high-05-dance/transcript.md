started: 2026-12-30T03:40:33Z

## Step 1 (entry 1)

- argv: ["rig-parts", "build", "--config", "runs/2026-12-30-gemini-4-neon-high-05-dance/config.json", "--source", "fixtures/mannequin/inputs/painting.png", "--full", "fixtures/mannequin/inputs/layers/full", "--head", "fixtures/mannequin/inputs/layers/head", "--out", "runs/2026-12-30-gemini-4-neon-high-05-dance/out"]
- start: 2026-12-30T03:42:25Z
- end: 2026-12-30T03:44:11Z
- exit: 0
- output: .journal/step-1.out, 75031 bytes, sha256 e1e7bd16670d110ef0d6e5b2b94cbbbcb5eddb9bf0b980ffaf359066b8ae57a5
- last lines:

    [check]   PART_SUPPORT_REPORT: unowned box [274,1141,1,1], area 1 px
    [check]   REPORTED  SETUP_SEAM_TRANSMISSION: under "topwear", over "neckpiece" — longest lighter run 49 px, 227 lighter px, world box [-48, 958, 52, 966]; 105 shared edge px, 426 sampled px, worst pair transmission 0.718016; 8 pair(s) have a lighter run
    [check]   BOUNDARY_COLOUR_STEP: SKIP — not measured, not a pass: no requirements file declares boundary_colour; declare {"boundary_colour": {"max_step_excess": <0-255>}} in the --requirements file (config.requirements under build) to hold every part boundary of the setup and every idle frame to the rig's own pieces
    [check]   BEHIND_PART_SEAMS: SKIP — HOLE: no requirements.behind_seams declares an authored threshold T; not measured, never a pass
    [check]   gate: rig-play green (cli_core.ts, rigc's own validator)
    [check]   wrote runs/2026-12-30-gemini-4-neon-high-05-dance/out/check/gate_spine-html.txt, runs/2026-12-30-gemini-4-neon-high-05-dance/out/check/build-report.json, runs/2026-12-30-gemini-4-neon-high-05-dance/out/check/contact.png, runs/2026-12-30-gemini-4-neon-high-05-dance/out/check/motion_heat.png, runs/2026-12-30-gemini-4-neon-high-05-dance/out/check/check.json, runs/2026-12-30-gemini-4-neon-high-05-dance/out/check/extremes/, runs/2026-12-30-gemini-4-neon-high-05-dance/out/check/build/, runs/2026-12-30-gemini-4-neon-high-05-dance/out/check/idle_frames/
    [check] check: PASS; 10 of 20 bar(s) measured, 10 skipped (BLINK_NO_HOLE, TIP_OVER_ROOT, TEXTURE_STRETCH, STRESS_OFF_CHAIN, ART_JOINT_DISTANCE, CUT_JOINT_MATERIAL, SETUP_MATCHES_PAINTING, BOUNDARY_COLOUR_STEP, BEHIND_PART_SEAMS, SEAM_OVER_MOTION); 3 warning(s) (SEAM_OVER_MOTION, not a bar)
    build: PASS — the packed atlas is the artifact; parts/ and rig/ are the intermediates it was made from
      pack: skeleton.png 349x1029, 16 region(s), 83.3% covered, padding 2, page edges free, shape polygon; page opaque 40.7% (alpha > 0) — spineboy yardstick 1024x256, 40 region(s), 45.8% opaque (alpha > 0), a reference and not a bar
      runs/2026-12-30-gemini-4-neon-high-05-dance/out/check/build/skeleton.json
      runs/2026-12-30-gemini-4-neon-high-05-dance/out/check/build/skeleton.atlas
      runs/2026-12-30-gemini-4-neon-high-05-dance/out/check/build/skeleton.png

## Step 2 (entry 2)

- argv: ["rigc", "render", "--candidate", "runs/2026-12-30-gemini-4-neon-high-05-dance/out/check/build", "--animation", "dance", "--fps", "6", "--out", "runs/2026-12-30-gemini-4-neon-high-05-dance/work_render"]
- start: 2026-12-30T03:44:50Z
- end: 2026-12-30T03:44:50Z
- exit: 0
- output: .journal/step-2.out, 1306 bytes, sha256 4c0e5384bf7df0aa8e3dfc3298eaa5c43998fafabf5baff163ce416b106f8b34
- last lines:

    rigc render
      ..    skeleton /Users/firejune/Library/Caches/rig-lanes/exam-2026-12-30-gemini-4-neon-high/exam-gemini-4-neon-high/runs/2026-12-30-gemini-4-neon-high-05-dance/out/check/build/skeleton.json
      ..    atlas    /Users/firejune/Library/Caches/rig-lanes/exam-2026-12-30-gemini-4-neon-high/exam-gemini-4-neon-high/runs/2026-12-30-gemini-4-neon-high-05-dance/out/check/build/skeleton.atlas
      ..    poser    rigc core — /Users/firejune/Library/Caches/rig-lanes/exam-2026-12-30-gemini-4-neon-high/exam-gemini-4-neon-high/runs/2026-12-30-gemini-4-neon-high-05-dance/out/check/build/skeleton.model.json
      ..    217x256px at 6 fps, 1 set(s) -> /Users/firejune/Library/Caches/rig-lanes/exam-2026-12-30-gemini-4-neon-high/exam-gemini-4-neon-high/runs/2026-12-30-gemini-4-neon-high-05-dance/work_render
      ..    physics: none in this rig — it declares no physics constraint, so no frame steps one
      ..    dance            25 frame(s), 4.000s + contact.png -> /Users/firejune/Library/Caches/rig-lanes/exam-2026-12-30-gemini-4-neon-high/exam-gemini-4-neon-high/runs/2026-12-30-gemini-4-neon-high-05-dance/work_render/dance@6fps
    rigc: wrote /Users/firejune/Library/Caches/rig-lanes/exam-2026-12-30-gemini-4-neon-high/exam-gemini-4-neon-high/runs/2026-12-30-gemini-4-neon-high-05-dance/work_render/frames.json

## Step 3 (entry 3)

- argv: ["python3", "grade.py", "runs/2026-12-30-gemini-4-neon-high-05-dance"]
- start: 2026-12-30T03:45:26Z
- end: 2026-12-30T03:49:22Z
- exit: 0
- output: .journal/step-3.out, 2235 bytes, sha256 1d533bb96370c9ed624c20e8944095acc5777b034aa02600599ef18fdf302b74
- last lines:

    PASS  closes: "the last frame is 0.0 rig px from the first at its furthest vertex, against <= 0.5 (keys only, physics out)"
    PASS  both_hands: "`hand_l` travels 583.8 rig px and `hand_r` 592.5 at their furthest vertex, measured from the middle of `topwear`, each against >= 100.0"
    PASS  whole_body: "the vertex of `topwear` that travels least travels 52.4 rig px, measured from the middle of `foot_l` and `foot_r`, against >= 15.0"
    SKIP  arms_bend_at_the_joints: "not measured: every arm part (`upperarm_l`, `forearm_l`, `upperarm_r`, `forearm_r`) is rigid on one bone and turns only at a joint that declares its range (elbow [-45, 45], wrist [-45, 45]); a rigid part cannot bend along its own length, so the line has nothing on this rig to tell apart"
    PASS  on_her_feet: "the end of a leg (`shin_l`, `shin_r`) gets 4.94 rig px from where it meets `foot_l`, `foot_r`, against <= 6.0"
    PASS  keeps_time: "1.0 of the variation in how fast she moves repeats every two beats, against >= 0.5"
    SKIP  soft_in_the_dance: "not read on this fixture: the rig is given and has no physics (tasks/05-dance/TASK.md)"
    PASS  dance_does_not_fold: []
    journal: chain intact, 3 entries, 0 WTF
    note: no animation handed in has the shape of the guide's scripts
    clock: no started:/finished: lines in transcript.md
    11 of 11 line(s), 3 skipped (budget, arms_bend_at_the_joints, soft_in_the_dance); journal present, 0 entry(ies) whose line 4 begins WTF?:; log .grade/2026-12-30-gemini-4-neon-high-05-dance/grade.log

finished: 2026-12-30T03:49:45Z
