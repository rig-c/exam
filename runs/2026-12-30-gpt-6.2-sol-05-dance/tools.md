## Show the coverage result near the top of assembly output
- **I was trying to:** Find how much of the painting no part held before drafting bones.
- **The tool gave me:** `EDGE_PAIR_RESIDUAL: 23 of 231 pairs measured, 190 skipped, 18 unavailable; 8 candidate px, 355 unassigned error px; painting ownership unproven; report only`, then a row per pair before the recomposite summary.
- **What would have helped:** Print the global recomposite and uncovered-hole summary before the pair-by-pair detail, or offer a summary view with a path to the detailed report.
- **Cost:** About 30 seconds including assembly. The final lines gave me `uncovered error px: 111` and the five largest holes.

## Read a part's travel relative to its carrier
- **I was trying to:** Tell whether the back hair in the supplied idle moved appreciably away from its first pose relative to the head.
- **The tool gave me:** `TEXTURE_STRETCH: PASS` and `ANIMATIONS_DO_NOT_FOLD: PASS`. The Parts AUTHORING bar descriptions explain those readings and describe relative travel for handwear and bottomwear.
- **What would have helped:** A Core render geometry summary accepting a slot and reference bone, with the greatest relative vertex travel and the frame and vertex where it occurs.
- **Cost:** About two minutes for the two graded builds around the edit. The grader's geometry reading gave me 20.088 px before and 32.578 px after.

## Report soft-region support in the dry count
- **I was trying to:** Check whether my circle and transition band covered a patch of the garment while leaving room under the triangle budget.
- **The tool gave me:** `mesh-stats: topwear — contour 108 vertices, 173 triangles`. The soft-region recipe points to `mesh_report.json` for region `reached` and `whole`.
- **What would have helped:** Include each region's supported vertex count beside the dry triangle count. This would let me check the footprint before posing the hop.
- **Cost:** The dry count took under a second. The paired build and pose took about three minutes and established that 30 of 108 vertices moved by more than 0.5 rig px.
