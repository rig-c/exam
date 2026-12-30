# Tools — what was missing

## `docs/REFERENCE.md` is not shipped inside `@rig-c/pose`
- **I was trying to:** Look up the `rig-pose-map/1` schema (`chains`, `aim`, `bend`, `translate.scale`, `pelvis`) before writing `run/baseline/map.json`.
- **The tool gave me:** `node_modules/@rig-c/pose/README.md` linked to `docs/REFERENCE.md` (`[The map](docs/REFERENCE.md#the-map-rig-pose-map1)`), which does not exist in `node_modules/@rig-c/pose/`. `skills/rig-pose/SKILL.md` explicitly noted: `` `docs/` and `RELEASING.md` live in the GitHub repository and are not packed into `node_modules/@rig-c/pose` ``.
- **What would have helped:** Packing `docs/REFERENCE.md` (or at minimum a local schema reference for `rig-pose-map/1` in `README.md` / `rig-pose retarget --help`) into the npm tarball.
- **Cost:** ~1 minute to fetch `docs/REFERENCE.md` from the public GitHub `v1.7.0` tag; got the exact schema.

## No warning when hip tilt exists in the sequence without a `pelvis` chain
- **I was trying to:** Bring two-foot height differences on frames 11/203 below `0.02` leg lengths.
- **The tool gave me:** `rig-pose retarget` succeeded cleanly with `LAND` worst `0.00123°` and gave no hint that the rig's horizontal hip was missing the sequence's `6.48°` pelvis tilt (which caused a `0.0091–0.0119` leg-length foot height error on f11 and f26).
- **What would have helped:** A `PELVIS` diagnostic when the sequence's `r_hip -> l_hip` line swings past e.g. `2°` and no chain maps `hip`, noting the implied ankle height offset.
- **Cost:** ~10 minutes (one full render/grade cycle + custom Python correlation script across `geometry.json` and `sequence.json`); resolved by adding the `pelvis` chain.

## `SCALE` band warning flags `shoulders` without reporting the resulting lift ratio
- **I was trying to:** Pick a `translate.scale` pair that stays steady and keeps rig/sequence lift inside `0.85–1.15`.
- **The tool gave me:** `SCALE  outside both bands: scale.factor 1.05348 sizes the figure as neither its legs nor its hips do — "translate" "scale" r_shoulder → l_shoulder is proportioned unlike the rig; a pair on the legs or hips reads inside a band` — even though `shoulders` (spread `7.30%`, `1.05348` vs `L/Ls = 1.137`) gave a lift ratio of `0.938`, while the README's example pair `mid_hip -> neck` would have produced `1.771×` (`~1.56×` lift ratio).
- **What would have helped:** Showing the ratio `scale.factor / (rig L / seq Ls)` alongside the `SCALE` bands so the user sees immediately how `translate.scale` affects vertical lift proportions.
- **Cost:** ~2 minutes to double-check mathematically before trusting `shoulders`; kept `shoulders` and got `0.938`.

## `FEET` / `SHEAR` does not note foot vertical squashing remedy
- **I was trying to:** Decide whether to modify `inputs/rig/rig.json` to stop `foot_r` from compressing vertically (`world y 0.467 … 1.009`) when `leg_r1` scales to `0.451`.
- **The tool gave me:** `SHEAR  bone "foot_r": art sheared up to 13.35° (frame 165); world x axis 0.992 … 1.000, y axis 0.467 … 1.009 of setup — a scaled bone, or one under it; a reading; bone "foot_r" inherits "noRotationOrReflection", so the shear is not carried from "leg_r1"`. Unlike `leg_r1` (which explicitly suggested `"inherit": "noScale"`), `foot_r` gave no hint for decoupling the inherited y-axis squash (e.g. `onlyTranslation` or whether changing it breaks `noRotationOrReflection` expectations).
- **What would have helped:** A brief note on whether `"inherit": "onlyTranslation"` keeps the ankle pinned without squashing the shoe art under `--leg-scale`.
- **Cost:** ~3 minutes evaluating `evidence_sheet_1.png` / `evidence_sheet_2.png`; left the rig untouched since it passed 10/10 and looked acceptable.

## `rigc render --fps 30` emits 225 frames for a 224-frame 30 fps sequence
- **I was trying to:** Render the exact 224 frames of `sequence.json` (`t = 0.0 … 7.43333 s`) so geometry and sequence match 1:1.
- **The tool gave me:** `rigc render` wrote `225 frame(s), 7.467s`, and `tools/grade.py` printed `NOTE  geometry has 225 frames, the pose 224: rows read the first 224`.
- **What would have helped:** An option such as `--frames 224` or `--loop-exclusive` on `rigc render` (or `retarget` documenting the endpoint frame convention).
- **Cost:** Minor (~1 minute verifying the note wasn't a mismatch error); did not block grading.
