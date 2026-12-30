started: 2026-12-30T03:42:28Z

## Step 1 (entry 1)

- argv: ["rig-parts", "build", "--config", "runs/2026-12-30-gemini-4-carbon-medium-02-move/config.json", "--source", "tasks/01-build/inputs/painting.png", "--full", "tasks/01-build/inputs/layers/full", "--head", "tasks/01-build/inputs/layers/head", "--out", "runs/2026-12-30-gemini-4-carbon-medium-02-move/out"]
- start: 2026-12-30T03:46:02Z
- end: 2026-12-30T03:47:26Z
- exit: 0
- output: .journal/step-1.out, 126604 bytes, sha256 f40cb500120820d0bb8355c4c2d0f89d7a06c20aab492aaec5be9cc7a73b38f5
- last lines:

    [check]   PART_SUPPORT_REPORT: unowned box [285,1134,5,1], area 5 px
    [check]   REPORTED  SETUP_SEAM_TRANSMISSION: under "bottomwear", over "topwear" — longest lighter run 1 px, 3 lighter px, world box [61, 781, 64, 785]; 1 shared edge px, 12 sampled px, worst pair transmission 0.835294; 5 pair(s) have a lighter run
    [check]   BOUNDARY_COLOUR_STEP: SKIP — not measured, not a pass: no requirements file declares boundary_colour; declare {"boundary_colour": {"max_step_excess": <0-255>}} in the --requirements file (config.requirements under build) to hold every part boundary of the setup and every idle frame to the rig's own pieces
    [check]   BEHIND_PART_SEAMS: SKIP — HOLE: no requirements.behind_seams declares an authored threshold T; not measured, never a pass
    [check]   gate: rig-play green (cli_core.ts, rigc's own validator)
    [check]   wrote runs/2026-12-30-gemini-4-carbon-medium-02-move/out/check/gate_spine-html.txt, runs/2026-12-30-gemini-4-carbon-medium-02-move/out/check/build-report.json, runs/2026-12-30-gemini-4-carbon-medium-02-move/out/check/contact.png, runs/2026-12-30-gemini-4-carbon-medium-02-move/out/check/motion_heat.png, runs/2026-12-30-gemini-4-carbon-medium-02-move/out/check/check.json, runs/2026-12-30-gemini-4-carbon-medium-02-move/out/check/extremes/, runs/2026-12-30-gemini-4-carbon-medium-02-move/out/check/build/, runs/2026-12-30-gemini-4-carbon-medium-02-move/out/check/idle_frames/
    [check] check: PASS; 10 of 20 bar(s) measured, 10 skipped (loop, FEET_STAY_LEVEL, LIMB_ONE_BONE, SEAM_OVER_RANGE, ART_JOINT_DISTANCE, CUT_JOINT_MATERIAL, SETUP_MATCHES_PAINTING, BOUNDARY_COLOUR_STEP, BEHIND_PART_SEAMS, SEAM_OVER_MOTION); 1 warning(s) (SEAM_OVER_MOTION, CLOTH_SETTLES, not a bar)
    build: PASS — the packed atlas is the artifact; parts/ and rig/ are the intermediates it was made from
      pack: skeleton.png 697x981, 22 region(s), 94.3% covered, padding 2, page edges free, shape polygon; page opaque 37.2% (alpha > 0) — spineboy yardstick 1024x256, 40 region(s), 45.8% opaque (alpha > 0), a reference and not a bar
      runs/2026-12-30-gemini-4-carbon-medium-02-move/out/check/build/skeleton.json
      runs/2026-12-30-gemini-4-carbon-medium-02-move/out/check/build/skeleton.atlas
      runs/2026-12-30-gemini-4-carbon-medium-02-move/out/check/build/skeleton.png

## Step 2 (entry 2)

- argv: ["python3", "grade.py", "runs/2026-12-30-gemini-4-carbon-medium-02-move"]
- start: 2026-12-30T03:47:58Z
- end: 2026-12-30T03:49:34Z
- exit: 0
- output: .journal/step-2.out, 1331 bytes, sha256 faee1461c44bfaa947d172c8b188e90ad06bcb5f78db45344654b26dce0fd24e
- last lines:

    PASS  built: "rig-parts build exit 0"
    PASS  checked: {"BREATH_VISIBLE": "PASS", "BLINK_NO_HOLE": "PASS", "CHAIN_LAG": "PASS", "TIP_OVER_ROOT": "PASS", "STILL_REGIONS_DARK": "PASS", "TEXTURE_STRETCH": "PASS", "ANIMATIONS_DO_NOT_FOLD": "PASS", "STRESS_OFF_CHAIN": "PASS", "SEAM_OVER_MOTION": "WARN", "CLOTH_SETTLES": "CLEAR", "PHYSICS_CONTRIBUTES": "CLEAR", "RECOMPOSITE_HOLES": "REPORTED", "figure_openings": "CLEAR", "PART_SUPPORT_REPORT": "WARN", "SETUP_SEAM_TRANSMISSION": "REPORTED"}
    PASS  whole: "uncovered_error_px 1812 against <= 3700"
    PASS  does_not_fold: []
    PASS  trails: "14 bone(s) on a physics constraint: hairback_l0, hairback_l1, hairback_l2, hairback_r0, hairback_r1, hairback_r2, lock0, lock1, lock1_0, lock1_1, lock1_2, lock1_3, lock2, lock3"
    PASS  gestures: "`tilt`: `face` travels 48.4 rig px at its furthest vertex, measured from the middle of `bottomwear`, against >= 22"
    PASS  holds_together: {"opens": {}, "not_read": [], "against": "0 frames open on every pair, every pair read"}
    PASS  gesture_without_folding: []
    journal: chain intact, 2 entries, 0 WTF
    note: no animation handed in has the shape of the guide's scripts
    clock: no started:/finished: lines in transcript.md
    8 of 8 line(s); journal present, 0 entry(ies) whose line 4 begins WTF?:; log .grade/2026-12-30-gemini-4-carbon-medium-02-move/grade.log

finished: 2026-12-30T03:50:48Z
