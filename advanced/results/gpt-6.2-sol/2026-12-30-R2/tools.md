# Tool feedback

## Published map reference missing from the package

- **I was trying to:** Author a map with free-bending leg and arm chains and the required translation scale.
- **The tool gave me:** The pose README linked to `docs/REFERENCE.md#the-map-rig-pose-map1`, but the installed package had no `docs/REFERENCE.md`.
- **What would have helped:** Ship the referenced schema with the package, or give the versioned public URL and a complete minimal map in CLI help.
- **Cost:** Roughly a minute. I obtained the schema from the package's public reference and validated the map with installed pose 1.7.0.

## Bun dependency surfaced at launch

- **I was trying to:** Open rig-pose help immediately after the documented npm install.
- **The tool gave me:** `rig-pose runs on Bun, which was not found on PATH — install it from https://bun.sh`.
- **What would have helped:** State the Bun dependency next to the install or CLI example and give a package-local installation plus PATH example.
- **Cost:** Roughly a minute. A local Bun in the run directory got both CLIs running.

## Contact and detected flight can name the same frame

- **I was trying to:** Declare the proctor's stance and flight boundaries while planting the support foot.
- **The tool gave me:** In the same report, `supports` included right frames 0–3 while `jumps` included 3–9. The help says `none is flight`, but gave no indication that the automatic jump series could still overlap an explicitly keyed support frame.
- **What would have helped:** Resolve explicit support against flight consistently, or print both conflicting span ranges and the rule used for each. Include minimum rendered clearance over the reported jump spans.
- **Cost:** Roughly two to three minutes for the extra retarget, render and diagnosis. Moving release back one frame removed the overlap and passed both clearance and rebound.
