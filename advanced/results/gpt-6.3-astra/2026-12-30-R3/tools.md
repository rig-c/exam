## Missing local map reference
- **I was trying to:** Write the chains and face controls.
- **The tool gave me:** “[What it does](docs/REFERENCE.md#what-it-does)” but “node_modules/@rig-c/pose/docs/REFERENCE.md: No such file or directory”.
- **What would have helped:** Ship the referenced file with the installed version.
- **Cost:** About half a minute. Recovered via the public pose reference and validated locally.

## Lift magnitude after planting
- **I was trying to:** Tell if the rendered foot rose far enough.
- **The tool gave me:** “LIFT   lifted 1 run(s), 41 frame(s), highest 0.0687 leg lengths (r 272–312)” and “0 past the bounds”.
- **What would have helped:** Print median posed lift relative to source on clearly lifted frames, with setup thigh-origin height difference.
- **Cost:** About two minutes including the new retarget, build and render. Geometry exposed the offset and the revised setup passed.
