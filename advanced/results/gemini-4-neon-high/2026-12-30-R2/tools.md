# Tools feedback

## `@rig-c/pose` does not ship `docs/REFERENCE.md` or the `rig-pose-map/1` schema on disk
- **I was trying to:** Write a valid `rig-pose-map/1` JSON (`run/map.json`) from the installed package documentation before running `rig-pose retarget`.
- **The tool gave me:** `node_modules/@rig-c/pose/README.md` linked to `[docs/REFERENCE.md](docs/REFERENCE.md)` (which failed with `file does not exist`), and `node_modules/@rig-c/pose/skills/rig-pose/SKILL.md` said: `` `docs/` and `RELEASING.md` live in the GitHub repository and are not packed into `node_modules/@rig-c/pose`; use the links above, and run `rig-pose --help` (or `rig-pose <command> --help`) for the installed version's flags on disk. `` Neither `README.md` nor `rig-pose --help` includes the `rig-pose-map/1` JSON structure (`chains`, `aim`, `bend`, `translate.scale`).
- **What would have helped:** Packing `docs/REFERENCE.md` into the npm tarball (as `rig-c` and `@rig-c/parts` do with `docs/AUTHORING.md`), or printing a minimal `rig-pose-map/1` example in `README.md` and `rig-pose retarget --help`.
- **Cost:** ~2 minutes to discover `docs/REFERENCE.md` was absent locally and fetch the relevant sections from GitHub via `curl`; got there cleanly in the end.

## `rig-pose <subcommand> --help` prints all commands instead of the requested subcommand
- **I was trying to:** Read only the `retarget` flags (`--plant-feet`, `--leg-scale`, `--stance`, `--reduce`) via `npx rig-pose retarget --help`.
- **The tool gave me:** The entire ~74 KB combined usage text for all seven commands (`extract`, `pelvis`, `clean`, `retarget`, `convert`, `compare`, `cloth`), starting with `rig-pose 1.7.0 — motion from a pose sequence onto a rig-c rig`, which overflowed output truncation right in the middle of the `retarget` flag descriptions.
- **What would have helped:** Making `rig-pose <subcommand> --help` print only that subcommand's usage and flags (matching `rigc <command> --help`).
- **Cost:** ~1–2 minutes across three extra `sed` slices to read the truncated middle of `retarget`'s flags; got there in the end.

## Misleading `SHEAR` hint on foot bones using `inherit: "noRotationOrReflection"`
- **I was trying to:** Understand why `foot_r` and `foot_l` showed severe boot distortion (`38.74°` / `36.51°` shear) under `--leg-scale 0.42,1.05` and how to unshear them in the rig spec.
- **The tool gave me:** `SHEAR  bone "foot_r": art sheared up to 38.74° (frame 173); world x axis 0.622 … 1.000, y axis 0.427 … 1.036 of setup — a scaled bone, or one under it; a reading; bone "foot_r" inherits "noRotationOrReflection", so the shear is not carried from "leg_r1"` — simultaneously reporting 38.74° of shear and saying shear is not carried, with no fix suggestion for `foot_r`/`foot_l` (unlike `leg_r1`/`leg_l1`, which explicitly suggested `"inherit": "noScale"` and mentioned `"onlyTranslation"`).
- **What would have helped:** Recognizing that `"noRotationOrReflection"` still inherits parent scale (causing non-uniform squash/shear when a scaled shin rotates) and recommending `"inherit": "onlyTranslation"` directly on foot bones when a parent leg chain is scaled.
- **Cost:** ~1–2 minutes to cross-check the visual distortion in `f0006.png`, infer that `"onlyTranslation"` was needed on `foot_r`/`foot_l`, and verify in a second build/render that all six leg/foot bones dropped to `0.00°` shear; got there in the end.

## `rig-pose retarget --build` does not save the raw `rigc build` gate output
- **I was trying to:** Pass the final build's gate output to `grade.py --build` after running `rig-pose retarget --build run/after/build`.
- **The tool gave me:** Only a single summary line inside `retarget`'s output (`GATE   rigc build --profile spine: green — 53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"`) and `retarget.json` inside the build directory, without the full `rigc build` stdout.
- **What would have helped:** Writing `build.log` (or supporting `--build-report` passthrough to `rigc build --report`) beside `retarget.json` when `--build <dir>` is passed, avoiding a redundant `rigc build` invocation.
- **Cost:** ~1 minute of extra command wiring and runtime across each build cycle; worked around easily by running `rigc build` immediately after `retarget`.
