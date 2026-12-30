# What the tools were missing

## `@rig-c/pose` npm package omits `docs/REFERENCE.md` linked by its README
- **I was trying to:** Write `map.json` (`rig-pose-map/1`) using the installed package's local documentation.
- **The tool gave me:** `node_modules/@rig-c/pose/README.md` links `[docs/REFERENCE.md](docs/REFERENCE.md)` and `[The map](docs/REFERENCE.md#the-map-rig-pose-map1)`, yet `node_modules/@rig-c/pose/` has no `docs/` directory at all, and `rig-pose --help` does not show the `rig-pose-map/1` JSON schema.
- **What would have helped:** Publish `docs/REFERENCE.md` inside `@rig-c/pose` (just as `rig-c` and `@rig-c/parts` ship `docs/AUTHORING.md`), or include a minimal `rig-pose-map/1` example in `rig-pose retarget --help`.
- **Cost:** About 2 minutes to confirm `docs/` was absent locally and fetch `docs/REFERENCE.md` from the package's public GitHub page; got there in the end.

## `rig-pose retarget --help` dumps the entire 36 KB CLI help
- **I was trying to:** Read only the `retarget` subcommand flags (`--plant-feet`, `--leg-scale`, `--stance`, `--reduce`).
- **The tool gave me:** Running `rig-pose retarget --help` printed all 36,589 bytes of the top-level `rig-pose --help` (`extract`, `pelvis`, `clean`, `retarget`, `convert`, `compare`, `cloth`), which truncated the middle of the `retarget` section in terminal output.
- **What would have helped:** Scope `rig-pose <subcommand> --help` (or add `rig-pose help <subcommand>`, matching `rigc help <command>`) to print only that subcommand's flags.
- **Cost:** About 2 minutes and three `sed` slices to read the full `retarget` flags; got there in the end.

## `SHEAR` on `noRotationOrReflection` feet hides the `onlyTranslation` fix
- **I was trying to:** Diagnose why the lifted red boot in `f0005.png` was vertically squashed to `0.467×` and sheared `13.35°` under `--leg-scale`.
- **The tool gave me:** `SHEAR  bone "foot_r": art sheared up to 13.35° (frame 165); world x axis 0.992 … 1.000, y axis 0.467 … 1.009 of setup — a scaled bone, or one under it; a reading; bone "foot_r" inherits "noRotationOrReflection", so the shear is not carried from "leg_r1"` — which sounded like the shear wasn't coming from `leg_r1` and gave no fix, whereas on `leg_r1` it explicitly suggested `"inherit": "noScale"`.
- **What would have helped:** State directly on `foot_r`/`foot_l` that `"noRotationOrReflection"` still inherits parent scale (causing the `0.467` squash and `13.35°` shear) and recommend `"inherit": "onlyTranslation"` in `rig.json`.
- **Cost:** About 2 minutes to inspect `f0005.png`, infer that parent scale inheritance through `noRotationOrReflection` caused the squash, and test `"onlyTranslation"`; got there in the end.

## `--stance` uses median leg length while `--leg-scale` and grading use 95th-percentile leg length
- **I was trying to:** Pick a `--stance` threshold that plants two-foot frames (`<= 0.02 Ls`, 95th percentile) without touching lifted frames (`> 0.04 Ls`).
- **The tool gave me:** `rig-pose --help` warns: `The unit is FEET's leg length — each side's median picture length hip → ankle, in px on the FEET line — not LEG-SCALE's straight length (a 95th percentile)` and cites a dance default (`0.07`) that would plant lifted frames on a walk.
- **What would have helped:** Express `--stance` in the same 95th-percentile straight-leg length used everywhere else, or have `FEET` print a suggested `--stance` ceiling (or free-ankle height gap) in both units when `--plant-feet` runs without `--stance`.
- **Cost:** About 2 minutes of manual unit conversion plus one extra retarget/build/render cycle (~1 minute) after discovering frame 203 missed by `0.0009` leg lengths without `--stance`; got there in the end.

## `rigc help render` does not mention `N + 1` endpoint-inclusive frame count
- **I was trying to:** Render 224 frames matching the 224-frame 30 fps walk sequence.
- **The tool gave me:** `walk 225 frame(s), 7.467s ...` with no mention in `rigc help render --fps` that sampling `[0, duration]` includes the closing endpoint frame at `t = duration`.
- **What would have helped:** One sentence under `--fps` in `rigc help render` stating that sampling is endpoint-inclusive (`round(duration * fps) + 1` frames).
- **Cost:** Under 1 minute of double-checking alignment (and a `WTF?:` journal entry); got there in the end.
