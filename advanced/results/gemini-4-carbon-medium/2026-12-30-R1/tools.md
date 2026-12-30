## `@rig-c/pose` npm package omits `docs/REFERENCE.md` while delegating the map schema to it
- **I was trying to:** Read the `rig-pose-map/1` JSON schema (`chains`, `aim`, `bend`, `reach`, `translate.scale`) from the installed `@rig-c/pose` package on disk before writing `run/map.json`.
- **The tool gave me:** `node_modules/@rig-c/pose/README.md`: `"The rules behind every command, flag, file format and message on this page are in [docs/REFERENCE.md](docs/REFERENCE.md)"` and `node_modules/@rig-c/pose/skills/rig-pose/SKILL.md`: `"docs/ and RELEASING.md live in the GitHub repository and are not packed into node_modules/@rig-c/pose"`, while `rig-pose --help` covers CLI flags only and not the `rig-pose-map/1` format.
- **What would have helped:** Packing `docs/REFERENCE.md` into the published `@rig-c/pose` tarball (just as `rig-c` and `@rig-c/parts` pack `docs/AUTHORING.md`), or providing `rig-pose guide map` / `--help-map` to print the `rig-pose-map/1` field reference offline.
- **Cost:** ~2 minutes to locate the note in `SKILL.md` and read the public `docs/REFERENCE.md` page; got there in the end.

## Self-contradictory `SHEAR` diagnostic on `noRotationOrReflection` foot bones
- **I was trying to:** Scale the foreshortened walk shins with `--leg-scale 0.45,1.02` without squashing or shearing the ankle/boot bones (`foot_r`, `foot_l`).
- **The tool gave me:** `SHEAR  bone "foot_r": art sheared up to 13.35° (frame 165); world x axis 0.992 … 1.000, y axis 0.467 … 1.009 of setup — a scaled bone, or one under it; a reading; bone "foot_r" inherits "noRotationOrReflection", so the shear is not carried from "leg_r1"` (and `9.03°`, `y axis 0.739` on `foot_l`).
- **What would have helped:** Recognizing that `noRotationOrReflection` still inherits non-uniform parent scale (which caused the `13.35°` shear and `0.467` vertical squash reported on the same line) and suggesting the actual fix: `"bone 'foot_r' inherits 'noRotationOrReflection' from scaled 'leg_r1', which still carries non-uniform scale — set 'inherit': 'onlyTranslation' in the rig spec to keep the foot both unrotated and unsquashed"`.
- **Cost:** ~4 minutes to inspect `f0165.png`, check the five `inherit` modes in `@rig-c/core/docs/AUTHORING.md` (`§3.2`), update `run/after/rig/rig.json` (`noScale` on shins, `onlyTranslation` on feet), and rebuild; got there in the end (`0.00°` shear, `1.000` axes).

## `retarget --draw-order depth` cannot derive depth from an already-cleaned sequence
- **I was trying to:** Key dynamic leg draw order during the walk so the lifted left swing leg (`f0018.png`, frames `13–23` of each cycle) draws behind the supporting right leg instead of staying in front in setup draw order.
- **The tool gave me:** `rig-pose retarget --help`: `"Refused on a sequence without depth (DRAWORDER_NO_DEPTH)"` and `rig-pose clean --help`: `"--depth walk|run derive each limb segment's depth on every frame"`, while `inputs/pose/sequence.json` was already cleaned without `--depth`.
- **What would have helped:** A `--derive-depth walk|run` flag on `rig-pose retarget` (or `rig-pose clean --depth-only` that computes derived depth from existing cleaned joint coordinates without re-running spike/Savitzky–Golay smoothing), since derived depth is a pure function of the cleaned coordinates.
- **Cost:** ~2 minutes checking `REFERENCE.md` and `--help`; could not apply dynamic leg draw order without mutating the round's input sequence.

## Different leg-length units between `--stance` (`FEET` median) and `--leg-scale` (95th-percentile straight leg)
- **I was trying to:** Choose a `--stance` value that plants two-foot frames (`≤ 0.02` straight leg lengths) while leaving all lifted-foot frames (`> 0.04` straight leg lengths) unplanted.
- **The tool gave me:** `rig-pose retarget --help`: `"The unit is FEET's leg length — each side's median picture length hip → ankle, in px on the FEET line — not LEG-SCALE's straight length (a 95th percentile); STANCE prints the tolerance in px and as a share of the straight leg. Keep it below the lifted-foot threshold the material is graded at"`.
- **What would have helped:** Using the 95th-percentile straight leg length consistently across `--stance` and `--leg-scale` (or accepting `--stance-unit straight|median`), avoiding manual conversion between `392.8 / 405.4` px medians and `426.70` px straight legs.
- **Cost:** ~2 minutes to read `FEET`'s medians vs `Ls` and compute `--stance 0.025` (`~10 px = 0.0231–0.0237` straight legs); got there in the end.
