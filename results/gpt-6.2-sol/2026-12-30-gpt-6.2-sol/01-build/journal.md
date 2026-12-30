# Journal

## Entry 1 (opened 2026-12-30T03:12:15Z)

1. **Read:** Parts AUTHORING §§1, 3 and 4, and the supplied inputs/seethrough.json.
2. **Expect:** Exit 0 and write assemble.plan and crop extensions.
3. **Chose / turned down:** Start config at the documented 0.5 scale with visible projection and the supplied head box. Use the layer-based plan instead of writing a stacking order by hand.
4. **Happened** (2026-12-30T03:12:28Z): The expected fields were written ('added assemble.plan' and 'added assemble.extend_below_crop'). It also reports garment overlaps that need checking.

## Entry 2 (opened 2026-12-30T03:12:31Z)

1. **Read:** Parts README, The loop for an agent, and plan warnings for neck and hair against topwear.
2. **Expect:** Assemble writes parts.json and reports uncovered painting pixels.
3. **Chose / turned down:** Inspect the original plan as a baseline before changing layer sources; the warning describes support overlap and cannot on its own locate uncovered pixels.
4. **Happened** (2026-12-30T03:13:01Z): Assembly wrote parts.json for 22 PNGs and reported 'uncovered error px: 111', below the 3,700 limit.

## Entry 3 (opened 2026-12-30T03:13:03Z)

1. **Read:** Parts README's drafting loop and AUTHORING §3, drafting the chest, and Command reference, Saving proposed config fields.
2. **Expect:** Write the draft skeleton, meshes, regions and idle at scale 0.5.
3. **Chose / turned down:** Retain the measured coverage plan. Use --no-bust because this task asks for basic idle and supplies no chest landmarks; avoid inventing them.
4. **Happened** (2026-12-30T03:13:10Z): The writer 'added proposed_rig_scale' and produced '0 LINT line(s) over 8 mesh(es) and the hip'.

## Entry 4 (opened 2026-12-30T03:13:12Z)

1. **Read:** Task 01 pass lines and the current proposal's zero lint lines.
2. **Expect:** Grader rebuild exits 0, coverage stays below 3,700, and the idle has zero fold meshes. Check may expose a deformation issue that lint does not cover.
3. **Chose / turned down:** Grade the proposed config as written, so the rebuild and check provide evidence before corrections.
4. **Happened** (2026-12-30T03:14:38Z): The grader printed '4 of 4 line(s); journal present', with no folded meshes and check PASS. The clock display requires a finish line, which is written after grading.

## At the end (2026-12-30T03:14:40Z)

- **Where I guessed:** The key is an authored identifier. Scale 0.5 and visible projection follow AUTHORING §§1 and 3; all other numerical inputs came from the fixture and proposer.
- **What I could not find:** The plan warnings quantify overlap but neither that warning nor the plan establishes whether the overlap ruins visible motion.
