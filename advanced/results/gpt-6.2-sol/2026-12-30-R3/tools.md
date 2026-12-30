# Tool findings

## Installed reference missing

- **I was trying to:** Write the map using the schema supported by the pinned release.
- **The tool gave me:** The installed README links to “The map” in `docs/REFERENCE.md`. The package has no `docs/` directory.
- **What would have helped:** Ship the tagged reference with the npm package, or link to that exact tag in the README.
- **Cost:** Under a minute. The public v1.7.0 reference supplied the accepted schema.

## CLI path and version ambiguity

- **I was trying to:** Run the pinned CLI from the package and trust the help I had just read.
- **The tool gave me:** “rig-pose retarget: unknown flag --sequence”, followed by `MAP_KEYS` refusals of `nod` and `slider`. The bare command had resolved to a system-level install; the package-local help includes those forms.
- **What would have helped:** Print the resolved executable, package root and dependency root in `--version` and at the head of `retarget` output.
- **Cost:** About one minute of setup and a preliminary retarget. Explicit package-local PATH and version checks resolved it.

## Bun bootstrap

- **I was trying to:** Launch the package's CLI after installing the three dependencies.
- **The tool gave me:** “rig-pose runs on Bun, which was not found on PATH — install it from https://bun.sh”.
- **What would have helped:** An example of installing Bun under a local prefix and invoking the package's pinned CLI without changing the machine.
- **Cost:** About twenty seconds for the local Bun install, then both pinned CLIs ran.

## Viewport fit available after the render

- **I was trying to:** Use the same framing in the baseline and candidate panels.
- **The tool gave me:** `slot "forearm_r" reaches past the box on 2 frame(s) [277-278]`, with a 1.69-unit maximum crop, during the full candidate render.
- **What would have helped:** A viewport-only command that emits the fitted world box and tests a proposed shared box without rasterizing the timeline or running other diagnostics.
- **Cost:** One extra full render and regrade. The union of the two fitted boxes cleared the reported crop.
