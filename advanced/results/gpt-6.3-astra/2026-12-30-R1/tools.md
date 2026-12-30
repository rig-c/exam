## Missing map reference
- **I was trying to:** Write the first valid map with eye aim and hinge behavior.
- **The tool gave me:** The pose README links “[The map](docs/REFERENCE.md#the-map-rig-pose-map1)”. Locally I got “grep: node_modules/@rig-c/pose/docs/REFERENCE.md: No such file or directory”.
- **What would have helped:** Ship REFERENCE.md or link directly to the versioned public page with a minimal map.
- **Cost:** About a minute. Recovered via the public pose documentation.

## Runtime discovery
- **I was trying to:** Read retarget help after npm install.
- **The tool gave me:** “rig-pose runs on Bun, which was not found on PATH — install it from https://bun.sh”
- **What would have helped:** Include a project-local Bun installation and PATH example for isolated work.
- **Cost:** About a minute including a 33-second install. Local Bun worked.
