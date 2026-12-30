# Tools Feedback — What the Packages Were Missing

## `rig-pose-map/1` schema missing from the installed `@rig-c/pose` package
- **I was trying to:** Write a valid `map.json` (`rig-pose-map/1`) with chains, `aim`, `bend`, and `translate.scale` using the installed package documentation.
- **The tool gave me:** `node_modules/@rig-c/pose/README.md` linked repeatedly to `docs/REFERENCE.md#the-map-rig-pose-map1`, which does not exist in `node_modules/@rig-c/pose/` (`SKILL.md` notes at the bottom: `` `docs/` and `RELEASING.md` live in the GitHub repository and are not packed into `node_modules/@rig-c/pose` ``), and `rig-pose --help` only mentions `rig-pose-map/1: which bones carry which joints` without showing the JSON structure.
- **What would have helped:** Packing `docs/REFERENCE.md` in the npm package, or printing a 15-line minimal `rig-pose-map/1` JSON example in `rig-pose retarget --help`.
- **Cost:** ~2 minutes searching the public GitHub page to confirm the exact field names (`chains`, `aim`, `translate.scale.pose/rig`); got there in the end.

## Misleading `SHEAR` hint for `noRotationOrReflection` foot bones
- **I was trying to:** Eliminate the `38.74°–42.40°` art shear on `foot_r` and `foot_l` after fixing shin shear with `"inherit": "noScale"` on `leg_r1` and `leg_l1`.
- **The tool gave me:** `SHEAR  bone "foot_r": art sheared up to 42.40° (frame 173); world x axis 0.662 … 1.000, y axis 0.427 … 1.036 of setup — a scaled bone, or one under it; a reading; bone "foot_r" inherits "noRotationOrReflection", so the shear is not carried from "leg_r1"`
- **What would have helped:** The message contradicted its own measurement (`42.40°` shear, `y axis 0.427`). Saying that `noRotationOrReflection` still inherits parent scale (causing shear when the parent is rotated and scaled) and suggesting `"inherit": "onlyTranslation"` for unkeyed level feet would have pointed straight to the fix.
- **Cost:** ~2 minutes diagnosing the contradiction and verifying `"inherit": "onlyTranslation"` in `run/after/rig.json`; got there in the end (`0.00°` shear on both feet).

## `rig-pose <subcommand> --help` dumps all subcommands
- **I was trying to:** Read only the `retarget` flags via `npx rig-pose retarget --help`.
- **The tool gave me:** The full 36.5 KB help text for every subcommand (`extract`, `pelvis`, `clean`, `retarget`, `convert`, `compare`, `cloth`), which overflowed tool output truncation right in the middle of `retarget`'s flags (`--plant-feet`, `--stance`, `--reduce`).
- **What would have helped:** Scoping `rig-pose <subcommand> --help` to print only `<subcommand>`'s flags (the way `rigc render --help` does).
- **Cost:** ~1 minute running two `awk` slices to read the truncated middle of `retarget` help; got there in the end.
