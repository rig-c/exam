# Journal

## Entry 1 (opened 2026-12-30T03:33:38Z)

1. **Read:** tasks/04-soft/TASK.md ('Do', 'Pass lines': <= 700 triangles, 3..15 rig px soft diff, 8..80% vertices) and node_modules/@rig-c/parts/docs/AUTHORING.md §3.26 ('Recipe: a soft region driven by physics', mesh-stats)
2. **Expect:** exit 0; rig-parts mesh-stats reports topwear contour vertices/triangles and total triangles <= 700 (baseline Task 01 had 609 triangles)
3. **Chose / turned down:** Copied tasks/04-soft/hop.json beside runs/2026-12-30-gemini-4-neon-high-04-soft/config.json, added boob_r [388,362] and boob_l [466,362] under chest with two circular contour regions (r=18, band=18, spacing=18) and physics constraints (x=0.4, y=1, inertia=0.25, strength=120, damping=0.92), and ran rig-parts mesh-stats against Task 01's assembled parts first to verify the <=700 triangle budget before running a full build; turned down running a full 1-minute build before checking triangle count
4. **Happened** (2026-12-30T03:33:55Z): exit 0; printed "mesh-stats: topwear — contour 88 vertices, 139 triangles" and "mesh-stats: total 663 triangles over 8 mesh(es)" (within the <= 700 budget).

## Entry 2 (opened 2026-12-30T03:34:07Z)

1. **Read:** tasks/04-soft/TASK.md ('Do', 'Pass lines') and step-1.out (663 triangles)
2. **Expect:** exit 0; rig-parts build passes assemble, rig, and check with build: PASS, check: PASS, 663 triangles, and no folds on idle or hop
3. **Chose / turned down:** Run rig-parts build on runs/2026-12-30-gemini-4-neon-high-04-soft/config.json to verify check and inspect mesh_report.json before running grade.py; turned down skipping directly to grade.py so we can inspect out/rig/mesh_report.json if anything needs tuning
4. **Happened** (2026-12-30T03:36:24Z): exit 0; printed "check: PASS; 10 of 20 bar(s) measured, 10 skipped" and "build: PASS — the packed atlas is the artifact" with pack "skeleton.png 697x981, 22 region(s), 94.3% covered".

## Entry 3 (opened 2026-12-30T03:36:37Z)

1. **Read:** tasks/04-soft/TASK.md ('Pass lines': hop as given, soft 3..15 rig px, patch 8..80% vertices, hop does not fold, budget <= 700) and out/rig/mesh_report.json (topwear 88 vertices, bust_r reached 15)
2. **Expect:** exit 0; grade.py passes all 9 pass lines (Task 01's 4 plus hop_as_given, soft in 3..15 rig px, patch in 8..80%, hop_does_not_fold, budget 663 <= 700)
3. **Chose / turned down:** Run python3 grade.py runs/2026-12-30-gemini-4-neon-high-04-soft after verifying build: PASS and 663 total triangles; turned down adjusting physics strength before seeing grade.py's exact topwear displacement on hop
4. **Happened** (2026-12-30T03:40:23Z): exit 0; grade.py passed 9 of 9 lines: "PASS  budget: \"663 triangles against <= 700\"", "PASS  soft: \"`topwear` differs from the same build without its physics by 6.61 rig px at hop frame 14, against 3.0 to 15.0\"", "PASS  a_patch: \"19 of 88 `topwear` vertices move over 0.5 rig px, against >= 8 and <= 80 %\"", "PASS  hop_does_not_fold: []", and "9 of 9 line(s)".

## At the end (2026-12-30T03:40:33Z)

- **Where I guessed:** The two bust circle positions ([388, 362] and [466, 362]), radii (r=18, band=18), and region spacing (18) were chosen by reading topwear's bounding box (178x190 @ 338, 246) and visual inspection of out/parts/topwear.png, then verified with rig-parts mesh-stats before building; the physics parameters (inertia 0.25, strength 120, damping 0.92, y=1) came directly from AUTHORING §3.26's reference-sample recipe (with x=0.4 instead of 0.5).
- **What I could not find:** Nothing blocked Task 04; AUTHORING §3.26's soft-region recipe and rig-parts mesh-stats answered every question.
