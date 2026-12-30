# Journal

## Entry 1 (opened 2026-12-30T03:53:31Z)

1. **Read:** tasks/04-soft/TASK.md and node_modules/@rig-c/parts/docs/AUTHORING.md section 3 (Recipe: a soft region driven by physics, Choose region spacing against the triangle budget)
2. **Expect:** exit 0; mesh-stats prints per-mesh vertex/triangle counts and total triangles <= 700 (Task 01 baseline was 609)
3. **Chose / turned down:** Add chest_jiggle bone at [418, 342], circular bust region (r 26, band 16, spacing 18 instead of the recipe's 6 to respect the 700-triangle budget), and bust_phys constraint (inertia 0.25, strength 120, damping 0.92, mass 1, mix 1, x 0.5, y 1) from the soft-region recipe; use hop.json verbatim via animations_from
4. **Happened** (2026-12-30T03:53:42Z): WTF?: expected mesh-stats to read 01-build/work/rig, but it refused with exit 1: FAIL ASSEMBLY_CONFIG_STALE: assembly config changed at config.motion_seams because work/rig was assembled before propose added motion_seams (01-build/out/rig was assembled during build with motion_seams).

## Entry 2 (opened 2026-12-30T03:53:49Z)

1. **Read:** Step 1 ASSEMBLY_CONFIG_STALE refusal and AUTHORING.md Recipe: a soft region driven by physics (mesh-stats --parts out)
2. **Expect:** exit 0; mesh-stats prints per-mesh counts and total triangles for config.json with bust region spacing 18 (checking against <= 700 budget)
3. **Chose / turned down:** Point --parts at runs/2026-12-30-gemini-helium-high-01-build/out/rig (which matches config.motion_seams) instead of stale 01-build/work/rig
4. **Happened** (2026-12-30T03:54:00Z): WTF?: expected out/rig to hold parts.json, but build writes parts.json directly under out: FAIL PARTS_FILE_PRESENT: runs/2026-12-30-gemini-helium-high-01-build/out/rig/parts.json — no such file; --parts names the directory holding parts.json and parts/ (work/rig from assemble --out work, or out from build --out out).

## Entry 3 (opened 2026-12-30T03:54:05Z)

1. **Read:** Step 2 PARTS_FILE_PRESENT message naming out from build --out out
2. **Expect:** exit 0; mesh-stats prints per-mesh vertex/triangle counts and total triangles for config.json (checking against <= 700)
3. **Chose / turned down:** Pass runs/2026-12-30-gemini-helium-high-01-build/out as --parts instead of out/rig
4. **Happened** (2026-12-30T03:54:16Z): exit 0; printed "mesh-stats: topwear — contour 79 vertices, 121 triangles" and "mesh-stats: total 645 triangles over 8 mesh(es)" (55 triangles under the 700 budget).

## Entry 4 (opened 2026-12-30T03:54:22Z)

1. **Read:** tasks/04-soft/TASK.md Pass lines and Step 3 mesh-stats (645 triangles <= 700)
2. **Expect:** exit 0; grade.py evaluates all 9 bars (built, checked, whole, does_not_fold, hop_as_given, soft 3..15 px, patch 8..80%, hop_does_not_fold, budget <= 700)
3. **Chose / turned down:** Run grade.py on task 04 config.json + hop.json to measure the exact soft displacement, patch vertex share, and fold/stretch status before tuning physics parameters
4. **Happened** (2026-12-30T03:58:26Z): exit 0; printed "9 of 9 line(s)", PASS budget ("645 triangles against <= 700"), PASS hop_as_given, PASS soft (6.61 rig px at hop frame 14 against 3.0 to 15.0), PASS a_patch ("15 of 79 `topwear` vertices move over 0.5 rig px"), PASS hop_does_not_fold: [].

## At the end (2026-12-30T03:58:31Z)

- **Where I guessed:** Bust region circle (cx 418, cy 342, r 26, band 16) was read visually from landmarks.png over topwear; spacing 18 was chosen to stay comfortably under the 700-triangle budget (result 645); physics parameters inertia 0.25, strength 120, damping 0.92, mass 1, mix 1, x 0.5, y 1 were copied from the soft-region recipe in AUTHORING.md section 3.
- **What I could not find:** Passing 01-build/work/rig to mesh-stats failed with ASSEMBLY_CONFIG_STALE (motion_seams added later by propose), and passing 01-build/out/rig failed with PARTS_FILE_PRESENT because build writes parts.json directly under out/ rather than out/rig/.
