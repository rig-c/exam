# Journal

## Entry 1 (opened 2026-12-30T03:20:13Z)

1. **Read:** AUTHORING Recipe: a soft region driven by physics, 01 check 609 triangles
2. **Expect:** Dry total 610-700 triangles
3. **Chose / turned down:** config.json on 01 geometry with unchanged hop.json, circular region spacing 16 instead of dense 6. Count against existing assembled parts before rebuild.
4. **Happened** (2026-12-30T03:20:22Z): WTF?: ASSEMBLY_CONFIG_STALE at config.motion_seams. The first assembly predates the proposal, so matching plan alone is insufficient.

## Entry 2 (opened 2026-12-30T03:20:22Z)

1. **Read:** ASSEMBLY_CONFIG_STALE re-run assemble from the current config
2. **Expect:** 22 parts written, exit 0
3. **Chose / turned down:** Reassemble 04 config from original inputs instead of deleting seams for a dry count.
4. **Happened** (2026-12-30T03:21:01Z): work/rig/parts.json, 22 PNG(s) in the new assembly.

## Entry 3 (opened 2026-12-30T03:21:01Z)

1. **Read:** AUTHORING soft region dry count
2. **Expect:** 610-700 triangles
3. **Chose / turned down:** Use current work/rig for mesh-stats before committing to two builds.
4. **Happened** (2026-12-30T03:21:07Z): mesh-stats: total 659 triangles over 8 mesh(es), topwear 86 vertices.

## Entry 4 (opened 2026-12-30T03:21:08Z)

1. **Read:** mesh-stats 659 and AUTHORING soft region Limits
2. **Expect:** 9 passes with 3-15 px displacement and under 80 percent affected
3. **Chose / turned down:** Grade the localized spring against physics-off instead of inferring motion from mesh density.
4. **Happened** (2026-12-30T03:23:15Z): 9 of 9 line(s), 659 triangles, 6.61 rig px at hop frame 14, 20 of 86 vertices.

## At the end (2026-12-30T03:23:15Z)

- **Where I guessed:** Estimated center 412,327 from chest and neck, radius 26, spacing 16 and band 20 for budget and falloff. Needed a panel outline with weighted coverage to predict these.
- **What I could not find:** No remaining blocker after refreshing assembly for motion_seams.
