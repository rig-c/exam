# What the tools were missing

## `@rig-c/pose` does not pack `docs/REFERENCE.md` in npm
- **I was trying to:** Look up the exact `rig-pose-map/1` JSON schema (`chains`, `aim`, `translate.scale`, `face` slider block) and `--reduce` rules locally inside `node_modules/@rig-c/pose/`.
- **The tool gave me:** `node_modules/@rig-c/pose/README.md` said `The rules behind every command, flag, file format and message on this page are in [docs/REFERENCE.md](docs/REFERENCE.md)`, and `skills/rig-pose/SKILL.md` admitted `` `docs/` and `RELEASING.md` live in the GitHub repository and are not packed into `node_modules/@rig-c/pose` ``.
- **What would have helped:** Packing `docs/REFERENCE.md` inside `@rig-c/pose` on npm (matching `rig-c/docs/AUTHORING.md` and `@rig-c/parts/docs/AUTHORING.md`), or including a minimal `rig-pose-map/1` schema example directly in `rig-pose retarget --help`.
- **Cost:** ~2 minutes to discover `docs/` was absent locally and fetch the v1.7.0 `REFERENCE.md` sections from the package's public GitHub page; got there in the end.

## No warning when region attachments sit far off their bone in setup pose
- **I was trying to:** Verify that the retargeted rig animated cleanly after passing the gate and all 14 numeric pass-table rows.
- **The tool gave me:** Green `rigc build` (`24 passed, 0 failed`), green `rig-pose retarget` (`20/20 landings within tolerance`), `FOLD: no mesh folds`, and `pass-through: 0 of 313 frames` — with zero warnings even though `inputs/rig/rig.json` had `shin_r` (`y: +47.33`) and `shin_l` (`y: -48.60`) stacked at setup world `x = 0`, detaching both shins from the knees and shoes whenever the legs spread (`f0220.png`).
- **What would have helped:** A setup-pose attachment sanity warning in `rigc build` or `rig-pose retarget` flagging region attachments whose setup centre sits laterally far from their bone axis (e.g., `|y| > 0.5 × image width` on a limb bone, or two sibling limb attachments overlapping at the same world centre).
- **Cost:** ~4 minutes to spot in `f0220.png`, inspect with `rigc inspect`, pixel-match `shin_r.png`/`shin_l.png` against `inputs/rig/painting.png`, patch `run/after/rig.json`, and rebuild/re-render; got there in the end.

## `--stance` unit differs from straight leg length (`Ls`) and `FEET` omits ankle-gap distribution
- **I was trying to:** Choose a `--stance` value that plants two-foot frames (`<= 0.02 Ls`) without planting lifted-foot frames (`> 0.04 Ls`).
- **The tool gave me:** `rig-pose --help` warned `The unit is FEET's leg length — each side's median picture length hip → ankle, in px on the FEET line — not LEG-SCALE's straight length (a 95th percentile)... Keep it below the lifted-foot threshold the material is graded at... (default: off; 0.07 is the card's)`. Without `--stance`, `FEET` printed median leg lengths (`608.6 / 613.1 px`) but did not print the ratio to the 95th-percentile straight leg (`722.45 px`) or the sequence's grounded ankle-height gap distribution.
- **What would have helped:** Printing `median/straight = 0.846` and the grounded ankle-height difference percentiles (or accepting `--stance` in straight leg lengths `Ls`) so users do not accidentally apply the README's `0.07` (~`0.059 Ls`) and plant lifted frames.
- **Cost:** ~1 minute of hand unit conversion (`0.02 * 722.45 / 610.85 = 0.024` vs `0.04 * 722.45 / 610.85 = 0.047` → chose `0.035`); got there on the first try.

## `JITTER` output omits grouped `trunk+head` ratio and `NOD`-driven risk
- **I was trying to:** Check whether the dense retarget met the jitter bar (`<= 1.1×`) before spending time on `--reduce`.
- **The tool gave me:** Individual bone lines (`JITTER bone "chest" ... (1.00×)`, `JITTER bone "head" ... (1.28×)`) alongside `NOD ... clamp ±1.421 units ... coupled in phase into bone "head"'s rotate (+1.6°/unit)` — with no grouped trunk+head summary and no hint that `NOD` pushed `chest,head` to `1.121×` (`FAIL` under `--trunk chest,head`).
- **What would have helped:** A `JITTER` summary line grouping limb vs trunk+head ratios (or a one-line hint when `NOD` pushes `head` above `1.1×` pointing to `--reduce` with `#116` trunk smoothing).
- **Cost:** ~2 minutes for an extra retarget + build + render pass after catching the `1.121×` fail by testing `--trunk chest,head`; got there in the end (`0.875×` / `0.926×`).

## `rigc inspect --out` expects a `.png` file path while `build`/`render --out` expect a directory
- **I was trying to:** Save an `inspect` diagnostic view with `npx rigc inspect --candidate run/after/build --show art,bones,names --dim --out run/inspect_setup ...`.
- **The tool gave me:** Exit code 2: `rigc inspect: --out run/inspect_setup: the picture is a PNG, so --out names a .png file (its legend is written beside it as .json)`.
- **What would have helped:** Either accepting a directory path for `--out` (writing `<dir>/inspect.png` and `<dir>/inspect.json`) or showing `--out <file.png>` explicitly in `rigc --help`'s `inspect` example.
- **Cost:** <30 seconds; re-ran with `.png` suffix and succeeded immediately.
