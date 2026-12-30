# Journal

## Entry 1 (opened 2026-12-30T04:08:07Z)

1. **Read:** tasks/04-soft/TASK.md, tasks/04-soft/hop.json, and node_modules/@rig-c/parts/docs/AUTHORING.md §3 (Recipe: a soft region driven by physics) & §4 (mesh-stats)
2. **Expect:** Exit 0; writes 22 assembled parts into runs/2026-12-30-gemini-4-carbon-medium-04-soft/work/rig with uncovered error px: 1812 so mesh-stats can count total triangles against the <= 700 budget before building.
3. **Chose / turned down:** Wrote config.json (starting from Task 01's config, adding bone chest_jiggle at [427, 352] under chest, contour region bust circle r=28 band=18 spacing=12 on topwear, physics constraint bust_phys with x=0.5 y=1 inertia=0.25 strength=120 damping=0.92, and motion.animations_from hop.json) plus hop.json verbatim from tasks/04-soft/hop.json, and run assemble first so we can check mesh-stats before a full build (as the recipe recommends instead of copying spacing=6 blindly).
4. **Happened** (2026-12-30T04:09:49Z): Exit 0; printed "recomposite vs source: mean |d|=1.09, within 8: 97.6%, error px > 40: 7465, uncovered error px: 1812" and wrote 22 PNG(s) in runs/2026-12-30-gemini-4-carbon-medium-04-soft/work/rig/parts.

## Entry 2 (opened 2026-12-30T04:10:04Z)

1. **Read:** node_modules/@rig-c/parts/docs/AUTHORING.md §4 (Counting the triangles before a build, mesh-stats) and tasks/04-soft/TASK.md (Budget <= 700)
2. **Expect:** Exit 0; prints vertex and triangle counts for all 8 meshes with total triangles <= 700 over 8 mesh(es) (around 660-690 triangles with topwear bust region at spacing 12).
3. **Chose / turned down:** Run rig-parts mesh-stats against work/rig before running a full build so we can verify or tune region spacing against the 700-triangle budget in seconds.
4. **Happened** (2026-12-30T04:10:37Z): WTF?: Exit 0, but printed "mesh-stats: topwear — contour 116 vertices, 195 triangles" and "mesh-stats: total 719 triangles over 8 mesh(es)", 19 triangles over the <= 700 budget — I underestimated the extra ring-sample triangles added by r=28 + band=18 (radius 46) at spacing 12.

## Entry 3 (opened 2026-12-30T04:10:52Z)

1. **Read:** Entry 2 mesh-stats output (719 triangles) and node_modules/@rig-c/parts/docs/AUTHORING.md §3 (Choose region spacing against the triangle budget)
2. **Expect:** Exit 0; topwear drops from 195 triangles to around 145-165 triangles, bringing total triangles below 700 (around 670-690 triangles) while keeping enough interior/ring vertices (>= 8 and <= 80%).
3. **Chose / turned down:** Edited config.json topwear contour region bust from r=28, band=18, spacing=12 to r=26, band=16, spacing=14 (rather than coarsening other meshes' 29-px lattices) and re-run mesh-stats.
4. **Happened** (2026-12-30T04:11:20Z): Exit 0; printed "mesh-stats: topwear — contour 92 vertices, 147 triangles" and "mesh-stats: total 671 triangles over 8 mesh(es)", 29 triangles under the <= 700 budget.

## Entry 4 (opened 2026-12-30T04:11:38Z)

1. **Read:** tasks/04-soft/TASK.md and Entry 3 mesh-stats output (671 triangles)
2. **Expect:** Exit 0; [rig] compiles chest_jiggle + bust_phys + hop.json, [check] prints PASS with TEXTURE_STRETCH triangles 671 (<= 700), ANIMATIONS_DO_NOT_FOLD: PASS across idle and hop (physics on and off), and build: PASS.
3. **Chose / turned down:** Run rig-parts build on the verified 671-triangle config into runs/2026-12-30-gemini-4-carbon-medium-04-soft/out.
4. **Happened** (2026-12-30T04:12:46Z): Exit 0; printed "check: PASS; 10 of 20 bar(s) measured, 10 skipped" and "build: PASS — the packed atlas is the artifact".

## Entry 5 (opened 2026-12-30T04:13:08Z)

1. **Read:** tasks/04-soft/TASK.md (Pass lines), out/rig/mesh_report.json (topwear 92 vertices, 147 triangles, bust reached 37, whole 19), and grade.py
2. **Expect:** Exit 0; PASS on all 9 lines (built, checked, whole, does_not_fold, budget with 671 <= 700, hop_as_given, soft with ~6.7 rig px inside 3.0..15.0, a_patch with between 19 and 37 of 92 vertices moving > 0.5 rig px inside >= 8 and <= 80%, hop_does_not_fold with []), 9 of 9 line(s).
3. **Chose / turned down:** Run python3 grade.py on runs/2026-12-30-gemini-4-carbon-medium-04-soft to verify the physics vs without-physics hop comparison and all 9 pass lines.
4. **Happened** (2026-12-30T04:15:49Z): Exit 0; printed "PASS  budget: \"671 triangles against <= 700\"", "PASS  soft: \"`topwear` differs from the same build without its physics by 6.61 rig px at hop frame 14, against 3.0 to 15.0\"", "PASS  a_patch: \"23 of 92 `topwear` vertices move over 0.5 rig px, against >= 8 and <= 80 %\"", and "9 of 9 line(s)".

## At the end (2026-12-30T04:16:06Z)

- **Where I guessed:** Bust circle centre [427, 352] (read off topwear.png 178x190 @ 338, 246 at the bodice chest centre below the bow tie) and radius r=26, band=16, spacing=14 (tuned via mesh-stats from r=28, band=18, spacing=12 after 719 triangles exceeded 700); bust_phys parameters (x=0.5, y=1, inertia=0.25, strength=120, damping=0.92, mass=1, mix=1) came directly from AUTHORING.md §3 Recipe: a soft region driven by physics.
- **What I could not find:** AUTHORING.md §3's T_est(s) formula requires a calibration run first because sampled region rings and outline cuts add triangles beyond a raw area / spacing^2 estimate (giving 719 triangles at spacing 12 before mesh-stats caught it).
