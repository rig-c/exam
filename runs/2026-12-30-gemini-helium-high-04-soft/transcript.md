started: 2026-12-30T03:53:03Z

## Step 1 (entry 1)

- argv: ["rig-parts", "mesh-stats", "--config", "runs/2026-12-30-gemini-helium-high-04-soft/config.json", "--parts", "runs/2026-12-30-gemini-helium-high-01-build/work/rig"]
- start: 2026-12-30T03:53:36Z
- end: 2026-12-30T03:53:37Z
- exit: 1
- output: .journal/step-1.out, 244 bytes, sha256 e824b8aca15a56cbcf065243ae6f73119fcf2019332b15c7e22e6458c6e0c6bd
- last lines:

      FAIL  ASSEMBLY_CONFIG_STALE: runs/2026-12-30-gemini-helium-high-04-soft/config.json — assembly config changed at config.motion_seams; re-run assemble from the current config (see rig-parts guide ASSEMBLY_CONFIG_STALE)
    refused: 1 problem(s)

## Step 2 (entry 2)

- argv: ["rig-parts", "mesh-stats", "--config", "runs/2026-12-30-gemini-helium-high-04-soft/config.json", "--parts", "runs/2026-12-30-gemini-helium-high-01-build/out/rig"]
- start: 2026-12-30T03:53:54Z
- end: 2026-12-30T03:53:54Z
- exit: 1
- output: .journal/step-2.out, 295 bytes, sha256 64ecd10cfc6d35a5a952bc9ba8d2513cfafc70bca6c6a68a672abf0f2ab0e54f
- last lines:

      FAIL  PARTS_FILE_PRESENT: runs/2026-12-30-gemini-helium-high-01-build/out/rig/parts.json — no such file; --parts names the directory holding parts.json and parts/ (work/rig from assemble --out work, or out from build --out out) (see rig-parts guide PARTS_FILE_PRESENT)
    refused: 1 problem(s)

## Step 3 (entry 3)

- argv: ["rig-parts", "mesh-stats", "--config", "runs/2026-12-30-gemini-helium-high-04-soft/config.json", "--parts", "runs/2026-12-30-gemini-helium-high-01-build/out"]
- start: 2026-12-30T03:54:11Z
- end: 2026-12-30T03:54:11Z
- exit: 0
- output: .journal/step-3.out, 526 bytes, sha256 ba7361ec74bdd28e96ea68c8db5ee4cd5ff1704c7ed4f405781bdb7e41efa39f
- last lines:

    mesh-stats: hair_back — lattice 94 vertices, 138 triangles
    mesh-stats: handwear_l — lattice 54 vertices, 68 triangles
    mesh-stats: handwear_r — lattice 56 vertices, 70 triangles
    mesh-stats: neck — lattice 15 vertices, 16 triangles
    mesh-stats: bottomwear — lattice 84 vertices, 130 triangles
    mesh-stats: topwear — contour 79 vertices, 121 triangles
    mesh-stats: hairpin — lattice 23 vertices, 22 triangles
    mesh-stats: hair_front — lattice 63 vertices, 80 triangles
    mesh-stats: total 645 triangles over 8 mesh(es)

## Step 4 (entry 4)

- argv: ["python3", "grade.py", "runs/2026-12-30-gemini-helium-high-04-soft"]
- start: 2026-12-30T03:54:26Z
- end: 2026-12-30T03:58:20Z
- exit: 0
- output: .journal/step-4.out, 1236 bytes, sha256 b6248e80cab0727b0f7a3f7e04cbfe6914756bea3ba8a8be7f2114cf138d3929
- last lines:

    PASS  checked: {"BREATH_VISIBLE": "PASS", "BLINK_NO_HOLE": "PASS", "CHAIN_LAG": "PASS", "TIP_OVER_ROOT": "PASS", "STILL_REGIONS_DARK": "PASS", "TEXTURE_STRETCH": "PASS", "ANIMATIONS_DO_NOT_FOLD": "PASS", "STRESS_OFF_CHAIN": "PASS", "SEAM_OVER_MOTION": "WARN", "CLOTH_SETTLES": "CLEAR", "PHYSICS_CONTRIBUTES": "CLEAR", "RECOMPOSITE_HOLES": "REPORTED", "figure_openings": "CLEAR", "PART_SUPPORT_REPORT": "WARN", "SETUP_SEAM_TRANSMISSION": "REPORTED"}
    PASS  whole: "uncovered_error_px 1812 against <= 3700"
    PASS  does_not_fold: []
    PASS  budget: "645 triangles against <= 700"
    PASS  hop_as_given: "the built rig holds `hop` exactly as tasks/04-soft/hop.json gives it"
    PASS  soft: "`topwear` differs from the same build without its physics by 6.61 rig px at hop frame 14, against 3.0 to 15.0"
    PASS  a_patch: "15 of 79 `topwear` vertices move over 0.5 rig px, against >= 8 and <= 80 %"
    PASS  hop_does_not_fold: []
    journal: chain intact, 4 entries, 2 WTF
    note: no animation handed in has the shape of the guide's scripts
    clock: no started:/finished: lines in transcript.md
    9 of 9 line(s); journal present, 2 entry(ies) whose line 4 begins WTF?:; log .grade/2026-12-30-gemini-helium-high-04-soft/grade.log

finished: 2026-12-30T03:58:31Z
