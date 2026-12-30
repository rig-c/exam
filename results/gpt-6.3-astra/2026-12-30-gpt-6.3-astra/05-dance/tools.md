## A complete seed for the loop
- **I was trying to:** get a plan from the two supplied layer runs.
- **The tool gave me:** “the config needs assemble.rig_scale” in The loop, then “CONFIG_FIELD_PRESENT: config.key — is absent and required”.
- **What would have helped:** Show {"key":"example","assemble":{"rig_scale":0.5}} alongside the first command and indicate where seethrough goes.
- **Cost:** About ten seconds. The field table resolved it.

## Show the no-bust alternative inline
- **I was trying to:** draft an ordinary idle without a landmark file.
- **The tool gave me:** “PROPOSE_BUST_INPUT: chest-holding torso "topwear" — needs a declared bust”.
- **What would have helped:** Put the --no-bust "<reason>" alternative next to --bust-landmarks in The loop.
- **Cost:** About ten seconds. The refusal had the answer.

## Flag stale parts before the dry count
- **I was trying to:** reuse the initial assembly for a soft-region triangle count.
- **The tool gave me:** “assembly config changed at config.motion_seams; re-run assemble from the current config”.
- **What would have helped:** In the soft region recipe, mention that adopting proposed motion_seams can invalidate the work/rig from before proposal.
- **Cost:** About 50 seconds including reassembly. The refreshed dry count matched the build.
