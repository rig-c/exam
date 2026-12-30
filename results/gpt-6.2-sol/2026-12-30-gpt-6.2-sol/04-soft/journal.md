# Journal

## Entry 1 (opened 2026-12-30T03:19:26Z)

1. **Read:** Parts AUTHORING, Recipe: a soft region driven by physics; task 01's topwear image, parts.json and mesh_report.json.
2. **Expect:** The 611-triangle base plus the 22px patch and 17px band at spacing 12 stays within 700 triangles.
3. **Chose / turned down:** Add one contour region on chest_patch and use the documented x/y spring. Dry-count using the task 01 build's assembled parts before rendering the unchanged supplied hop.
4. **Happened** (2026-12-30T03:19:31Z): The dry count prints 'total 693 triangles over 8 mesh(es)', with 108 vertices and 173 triangles in topwear.

## Entry 2 (opened 2026-12-30T03:19:34Z)

1. **Read:** Task 04, Parts AUTHORING soft-region recipe and its Limits, and mesh-stats at 693 triangles.
2. **Expect:** Exact hop, 693 triangles, 3–15 rig px of physics-only topwear movement, and at least 8 but at most 80% of the vertices affected without folds.
3. **Chose / turned down:** Grade the first spring and region with the exact hop file; the grader's paired physics/no-physics rebuild reads magnitude and support that mesh-stats does not.
4. **Happened** (2026-12-30T03:22:28Z): The paired measurement found '6.61 rig px at hop frame 14' and '30 of 108' vertices above 0.5 px. The 693-triangle build passed all nine lines.

## At the end (2026-12-30T03:22:30Z)

- **Where I guessed:** Center [426,355] was read from the cropped garment and its rig-space origin. I chose r 22, band 17 and spacing 12 against the documented counting rule. Spring values come from the recipe.
- **What I could not find:** mesh-stats gives total triangles and vertices but not the region's reached/whole counts. The paired render is needed for the motion footprint.
