## Missing local map reference
- **I was trying to:** write chains and aim the pelvis.
- **The tool gave me:** "[The map](docs/REFERENCE.md#the-map-rig-pose-map1)" and "node_modules/@rig-c/pose/docs/REFERENCE.md: No such file or directory".
- **What would have helped:** Ship the linked reference with the pinned npm version.
- **Cost:** About a minute. I found the public pose reference and checked the schema with the installed CLI.

## Different rig arguments
- **I was trying to:** build the same rig that retarget accepted.
- **The tool gave me:** "rigc build --rig <path>" and then "--rig names a directory; it wants the rig spec file".
- **What would have helped:** Show --rig <rig.json> in build usage.
- **Cost:** About half a minute. The error gave the right file.

## Scale floor precision
- **I was trying to:** preserve a rendered shin minimum of 0.4.
- **The tool gave me:** "leg-scale 0.4–1.05" in the retarget summary. The measured percentile was 0.3999997511039518.
- **What would have helped:** Warn that a key clamp does not guarantee the same bound on a rounded world matrix.
- **Cost:** About another minute and a half for a successful build and render at 0.41.
