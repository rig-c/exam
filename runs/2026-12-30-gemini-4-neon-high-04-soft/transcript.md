started: 2026-12-30T03:32:34Z

## Step 1 (entry 1)

- argv: ["rig-parts", "mesh-stats", "--config", "runs/2026-12-30-gemini-4-neon-high-04-soft/config.json", "--parts", "runs/2026-12-30-gemini-4-neon-high-01-build/out"]
- start: 2026-12-30T03:33:46Z
- end: 2026-12-30T03:33:47Z
- exit: 0
- output: .journal/step-1.out, 526 bytes, sha256 21bd17daf2f6a59da1b62bcad0fbc763e70e448f3d0affe3bddfd80d3c99bbfc
- last lines:

    mesh-stats: hair_back — lattice 94 vertices, 138 triangles
    mesh-stats: handwear_l — lattice 54 vertices, 68 triangles
    mesh-stats: handwear_r — lattice 56 vertices, 70 triangles
    mesh-stats: neck — lattice 15 vertices, 16 triangles
    mesh-stats: bottomwear — lattice 84 vertices, 130 triangles
    mesh-stats: topwear — contour 88 vertices, 139 triangles
    mesh-stats: hairpin — lattice 23 vertices, 22 triangles
    mesh-stats: hair_front — lattice 63 vertices, 80 triangles
    mesh-stats: total 663 triangles over 8 mesh(es)

## Step 2 (entry 2)

- argv: ["rig-parts", "build", "--config", "runs/2026-12-30-gemini-4-neon-high-04-soft/config.json", "--source", "tasks/01-build/inputs/painting.png", "--full", "tasks/01-build/inputs/layers/full", "--head", "tasks/01-build/inputs/layers/head", "--out", "runs/2026-12-30-gemini-4-neon-high-04-soft/out"]
- start: 2026-12-30T03:34:18Z
- end: 2026-12-30T03:36:14Z
- exit: 0
- output: .journal/step-2.out, 127375 bytes, sha256 1f351c71e7d8f16d6fa5cd83a54f453243abc22bd509368b2f9f759ed32fa713
- last lines:

    [check]   PART_SUPPORT_REPORT: unowned box [285,1134,5,1], area 5 px
    [check]   REPORTED  SETUP_SEAM_TRANSMISSION: under "bottomwear", over "topwear" — longest lighter run 1 px, 3 lighter px, world box [61, 781, 64, 785]; 1 shared edge px, 12 sampled px, worst pair transmission 0.835294; 5 pair(s) have a lighter run
    [check]   BOUNDARY_COLOUR_STEP: SKIP — not measured, not a pass: no requirements file declares boundary_colour; declare {"boundary_colour": {"max_step_excess": <0-255>}} in the --requirements file (config.requirements under build) to hold every part boundary of the setup and every idle frame to the rig's own pieces
    [check]   BEHIND_PART_SEAMS: SKIP — HOLE: no requirements.behind_seams declares an authored threshold T; not measured, never a pass
    [check]   gate: rig-play green (cli_core.ts, rigc's own validator)
    [check]   wrote runs/2026-12-30-gemini-4-neon-high-04-soft/out/check/gate_spine-html.txt, runs/2026-12-30-gemini-4-neon-high-04-soft/out/check/build-report.json, runs/2026-12-30-gemini-4-neon-high-04-soft/out/check/contact.png, runs/2026-12-30-gemini-4-neon-high-04-soft/out/check/motion_heat.png, runs/2026-12-30-gemini-4-neon-high-04-soft/out/check/check.json, runs/2026-12-30-gemini-4-neon-high-04-soft/out/check/extremes/, runs/2026-12-30-gemini-4-neon-high-04-soft/out/check/build/, runs/2026-12-30-gemini-4-neon-high-04-soft/out/check/idle_frames/
    [check] check: PASS; 10 of 20 bar(s) measured, 10 skipped (loop, FEET_STAY_LEVEL, LIMB_ONE_BONE, SEAM_OVER_RANGE, ART_JOINT_DISTANCE, CUT_JOINT_MATERIAL, SETUP_MATCHES_PAINTING, BOUNDARY_COLOUR_STEP, BEHIND_PART_SEAMS, SEAM_OVER_MOTION); 1 warning(s) (SEAM_OVER_MOTION, CLOTH_SETTLES, not a bar)
    build: PASS — the packed atlas is the artifact; parts/ and rig/ are the intermediates it was made from
      pack: skeleton.png 697x981, 22 region(s), 94.3% covered, padding 2, page edges free, shape polygon; page opaque 37.2% (alpha > 0) — spineboy yardstick 1024x256, 40 region(s), 45.8% opaque (alpha > 0), a reference and not a bar
      runs/2026-12-30-gemini-4-neon-high-04-soft/out/check/build/skeleton.json
      runs/2026-12-30-gemini-4-neon-high-04-soft/out/check/build/skeleton.atlas
      runs/2026-12-30-gemini-4-neon-high-04-soft/out/check/build/skeleton.png

## Step 3 (entry 3)

- argv: ["python3", "grade.py", "runs/2026-12-30-gemini-4-neon-high-04-soft"]
- start: 2026-12-30T03:36:45Z
- end: 2026-12-30T03:40:13Z
- exit: 0
- output: .journal/step-3.out, 1236 bytes, sha256 8f45b985548693073988814fe2abf8f9251eb62b7fa17ac3817b93ab7106b64f
- last lines:

    PASS  checked: {"BREATH_VISIBLE": "PASS", "BLINK_NO_HOLE": "PASS", "CHAIN_LAG": "PASS", "TIP_OVER_ROOT": "PASS", "STILL_REGIONS_DARK": "PASS", "TEXTURE_STRETCH": "PASS", "ANIMATIONS_DO_NOT_FOLD": "PASS", "STRESS_OFF_CHAIN": "PASS", "SEAM_OVER_MOTION": "WARN", "CLOTH_SETTLES": "CLEAR", "PHYSICS_CONTRIBUTES": "CLEAR", "RECOMPOSITE_HOLES": "REPORTED", "figure_openings": "CLEAR", "PART_SUPPORT_REPORT": "WARN", "SETUP_SEAM_TRANSMISSION": "REPORTED"}
    PASS  whole: "uncovered_error_px 1812 against <= 3700"
    PASS  does_not_fold: []
    PASS  budget: "663 triangles against <= 700"
    PASS  hop_as_given: "the built rig holds `hop` exactly as tasks/04-soft/hop.json gives it"
    PASS  soft: "`topwear` differs from the same build without its physics by 6.61 rig px at hop frame 14, against 3.0 to 15.0"
    PASS  a_patch: "19 of 88 `topwear` vertices move over 0.5 rig px, against >= 8 and <= 80 %"
    PASS  hop_does_not_fold: []
    journal: chain intact, 3 entries, 0 WTF
    note: no animation handed in has the shape of the guide's scripts
    clock: no started:/finished: lines in transcript.md
    9 of 9 line(s); journal present, 0 entry(ies) whose line 4 begins WTF?:; log .grade/2026-12-30-gemini-4-neon-high-04-soft/grade.log

finished: 2026-12-30T03:40:33Z
