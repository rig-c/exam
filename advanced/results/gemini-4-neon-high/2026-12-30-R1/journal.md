# Journal — gemini-4-neon-high, walk (Advanced R1), 2026-12-30

## Entry 1

1. **Read:** `PROMPT.md` ("Set up") and `PROBLEM.md` ("Tools"), plus `package.json` (`rig-c@3.14.0`, `@rig-c/pose@1.7.0`, `@rig-c/parts@2.81.2`).
2. **Expect:** `npm install` exits 0, populates `node_modules/` with `rig-c`, `@rig-c/pose`, and `@rig-c/parts`, and exposes `rigc`, `rig-pose`, and `rig-parts` under `node_modules/.bin/`.
3. **Chose / turned down:** Run `npm install` as directed instead of `bun install`, because `package-lock.json` is already present in the package root and `PROMPT.md` specifies `npm install`.
4. **Happened:** Exited 0 after 50s (`added 7 packages, and audited 8 packages`). `node_modules/.bin/` now exposes `rigc`, `rig-pose`, `rig-parts`, and `spine-parts`. Matched expectations. Next: read the READMEs and docs of the installed packages and inspect the input rig and sequence.

## Entry 2

1. **Read:** `@rig-c/pose` public `docs/REFERENCE.md` ("The map: `rig-pose-map/1`"), `inputs/rig/rig.json` (bones list), and `inputs/pose/sequence.json` (segment spreads).
2. **Expect:** Creating `run/before/map.json` with valid `rig-pose-map/1` structure mapping `trunk` (`chest`), `head` (`head`), `arm_r`/`arm_l` (`sleeve_*`), `leg_r`/`leg_l` (`leg_*`), and `translate` (`hip` scaled by shoulders) so `rig-pose retarget` accepts it without `MAP_*` refusals.
3. **Chose / turned down:** Used `"bend": "free"` on arms and legs (arms are front-facing per `REFERENCE.md`, and leg setup knee angles are 0.18° and 0.28°, below the 0.5° `"rest"` floor), and chose shoulder width (`r_shoulder`–`l_shoulder` → `sleeve_r0`–`sleeve_l0`, 7.5% spread, ~1.05 units/px) over `mid_hip`–`neck` (14.2% spread, ~1.77 units/px) for `translate.scale`. Left `pelvis` unmapped initially to avoid compounding trunk jitter before measuring baseline.
4. **Happened:** Created `run/before/map.json` cleanly. Matched expectations. Next: run baseline `rig-pose retarget` with default flags to produce the initial `walk` animation and report.

## Entry 3

1. **Read:** `PROBLEM.md` ("What to do" step 1) and `rig-pose --help` (`retarget` section).
2. **Expect:** `rig-pose retarget --rig inputs/rig --map run/before/map.json --sequence inputs/pose/sequence.json --animation walk --out run/before/motion.json --report run/before/report.json` exits 0, prints gate green and landing lines, and writes `run/before/motion.json` and `run/before/report.json` (plus FEET segment length statistics).
3. **Chose / turned down:** Run baseline `retarget` without `--plant-feet`, `--stance`, or `--leg-scale` first so we can capture an honest "before" measurement table and read `FEET` segment ratios before tuning flags. Turned down passing `--build` to `retarget` alone since `tools/grade.py --build` explicitly requires the stdout of `rigc build`.
4. **Happened:** Exited 0 in 1m57s; gate green (`53 assertions: 21 measured (21 passed, 0 failed)`), all 11 landings well under tolerance, all bone jitter ratios 1.00×, `FOLD` reported no mesh folds, and wrote `run/before/motion.json` and `run/before/report.json`. Notable findings in output: `SCALE` warned that `r_shoulder → l_shoulder` (1.05348) falls outside both leg (1.134–1.235) and hip (0.985–1.028) bands; `FEET` reported `leg_r1` min foreshortening `0.4511`, lowest ankle vertical range `0.0600` leg lengths, and `TRAVEL` noted loop closure is off without `--plant-feet`. Matched expectations. Next: compile `run/before/build` with `rigc build` and capture its stdout for `grade.py`.

## Entry 4

1. **Read:** `PROBLEM.md` ("What to do" step 2, "Pass table") and `tools/grade.py` (`--build` requires the stdout of `rigc build`).
2. **Expect:** `rigc build --rig inputs/rig/rig.json --motion run/before/motion.json --images inputs/rig/images --out run/before/build` exits 0, writes `skeleton.json`, `skeleton.atlas`, and `skeleton.model.json` under `run/before/build/`, and prints the gate summary line (`53 assertions: 21 measured (21 passed, 0 failed)`) captured into `run/before/build.stdout.txt`.
3. **Chose / turned down:** Run `rigc build` directly and save stdout via `tee run/before/build.stdout.txt` rather than passing `retarget`'s stdout to `grade.py`, because `PROBLEM.md` and `tools/grade.py` explicitly require `rigc build`'s stdout.
4. **Happened:** Exited 0 in 12s; gate green (`53 assertions: 21 measured (21 passed, 0 failed)`), wrote `skeleton.json`, `skeleton.atlas`, and `skeleton.model.json` to `run/before/build/`, and saved stdout to `run/before/build.stdout.txt`. Matched expectations. Next: render `walk` at 30 fps with `--geometry`, `--folds`, and `--pass-through bottomwear:thigh_r,bottomwear:thigh_l`.

## Entry 5

1. **Read:** `PROBLEM.md` ("What to do" step 2, "Pass table"), `rigc help render` (`--fps`, `--animation`, `--geometry`, `--folds`, `--pass-through`), and `tools/grade.py` (`derive_alignment` requires `--fps 30` to match sequence).
2. **Expect:** `rigc render --candidate run/before/build --animation walk --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/before/render` exits 0 and writes `geometry.json`, `folds.json`, `pass-through.json`, and 224 PNG frames under `run/before/render/walk@30fps/`.
3. **Chose / turned down:** Rendered only `--animation walk` at `--fps 30` with default `--max 256` to keep baseline render fast while producing exact 30 fps alignment for `grade.py`; turned down rendering `idle` as it is not graded.
4. **Happened:** WTF?: Expected 224 PNG frames matching the sequence length, but `rigc render --fps 30` wrote 225 frames (7.467s inclusive of the endpoint) under `run/before/render/walk@30fps/` — nothing in `rigc help render` highlighted that a looping animation renders `N + 1` endpoint-inclusive frames at the sequence fps. Exited 0 in 2m25s; wrote `geometry.json`, `folds.json` (`0 of 6 mesh(es) fold`), and `pass-through.json` (`0 of 2 pair(s) pass through`). Next: run `tools/grade.py --round R1` on the baseline to measure every row before fixing.

## Entry 6

1. **Read:** Baseline `rig-pose retarget` stdout (`SCALE outside both bands: scale.factor 1.05348 sizes the figure as neither its legs nor its hips do — "translate" "scale" r_shoulder → l_shoulder is proportioned unlike the rig; a pair on the legs or hips reads inside a band`) and `inputs/rig/rig.json` (`leg_r0` at `(-42, 0)`, `leg_l0` at `(42, 0)`).
2. **Expect:** Creating `run/after/map.json` with `translate.scale` changed to `pose: ["r_hip", "l_hip"]`, `rig: ["leg_r0", "leg_l0"]` produces a scale factor around `1.028` inside the hip band (`0.98453–1.02835`) and removes the `SCALE outside both bands` warning while keeping all 6 chains valid.
3. **Chose / turned down:** Switched `translate.scale` to the hip pair (`r_hip → l_hip`, 11.1% spread, inside the hip band) rather than a leg pair (18–30% foreshortening spread during walking) or keeping shoulders (outside both bands).
4. **Happened:** Created `run/after/map.json` cleanly. Matched expectations. Next: run `rig-pose retarget` with `--plant-feet --leg-scale 0.45,1.05`.

## Entry 7

1. **Read:** `rig-pose --help` (`--plant-feet`, `--leg-scale`, `--stance`), `@rig-c/pose` public `docs/REFERENCE.md` ("The legs: foreshortening and planted feet"), baseline `retarget` `FEET` segment ratios (`leg_r1` min `0.4511`, max `1.0089`), and `PROBLEM.md` ("Pass table": Support foot, Two feet, Shin scale, Slide).
2. **Expect:** `rig-pose retarget --rig inputs/rig --map run/after/map.json --sequence inputs/pose/sequence.json --animation walk --plant-feet --leg-scale 0.45,1.05 --out run/after/motion.json --report run/after/report.json` exits 0 with gate green, `SCALE` inside the hip band, 0 clamped leg-scale frames, lowest ankle vertical range near 0, `feet.closure` recorded for `in-place`, and no mesh folds.
3. **Chose / turned down:** Used `--leg-scale 0.45,1.05` (just below `leg_r1`'s 0.4511 min and above 1.0089 max, while staying above the 0.4 shin-scale bar) rather than the dance default `0.8,1.05` (which would heavily clamp `leg_r1` and crush lifted-foot height). Deferred `--stance` until we measure whether two-foot frames already pass `<= 0.02` leg lengths without risking over-planting lifted frames.
4. **Happened:** Exited 0 in 31s; gate green, `SCALE` (`1.02835`) is within the hip band, 0 leg-scale frames clamped (`0.451 … 1.009` fits `[0.45, 1.05]`), lowest ankle vertical range dropped to `0.0050` leg lengths (`0.0000` within each support span), jitter ratios `0.96×–1.00×`, and `FOLD` reported no mesh folds. Also noticed `SHEAR` messages: `leg_r1`/`leg_l1` shear up to `2.58°` and `foot_r`/`foot_l` shear up to `13.35°` with y-axis compressed to `0.467` because they inherit parent leg scale (`noRotationOrReflection` still inherits scale). Matched expectations. Next: build `run/after/build` with `rigc build`.

## Entry 8

1. **Read:** `PROBLEM.md` ("What to do" step 3, "Pass table") and `tools/grade.py` (`--build` expects `rigc build` stdout).
2. **Expect:** `rigc build --rig inputs/rig/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build` exits 0 with gate green (`53 assertions: 21 measured (21 passed, 0 failed)`) and writes compiled skeleton files plus `run/after/build.stdout.txt`.
3. **Chose / turned down:** Build directly against unmodified `inputs/rig/rig.json` first to verify whether retarget flags + map alone pass all 10 rows of `grade.py`, before considering any rig spec (`inherit`) edits.
4. **Happened:** Exited 0; gate green (`53 assertions: 21 measured (21 passed, 0 failed)`), wrote `run/after/build/skeleton.{json,atlas,model.json}` and `run/after/build.stdout.txt`. Matched expectations. Next: render `run/after/build` at 30 fps with `--geometry`, `--folds`, and `--pass-through bottomwear:thigh_r,bottomwear:thigh_l`.

## Entry 9

1. **Read:** `PROBLEM.md` ("What to do" step 3, "Pass table") and `rigc help render`.
2. **Expect:** `rigc render --candidate run/after/build --animation walk --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/after/render` exits 0 and writes 225 PNG frames, `geometry.json`, `folds.json` (0 folds), and `pass-through.json` (0 pass-through frames) under `run/after/render/walk@30fps/`.
3. **Chose / turned down:** Rendered `--animation walk` at `--fps 30` with default `--max 256` to match the baseline render and get exact geometry/folds/pass-through outputs for `grade.py`.
4. **Happened:** Exited 0 in 22s; wrote 225 PNG frames, `geometry.json`, `folds.json` (`0 of 6 mesh(es) fold`), and `pass-through.json` (`0 of 2 pair(s) pass through`) under `run/after/render/walk@30fps/`. Matched expectations. Next: run `tools/grade.py --round R1` on `run/after/` to check every pass-table row.

## Entry 10

1. **Read:** Entry 7 `rig-pose retarget` `SHEAR` diagnostics (`"inherit": "noScale" on bone "leg_r1" in the rig spec unshears its art and still turns it with "leg_r0" ("onlyTranslation" also stops the turn)`), visual inspection of `run/after/render/walk@30fps/f0005.png` (the lifted right boot is visibly squashed vertically to ~0.47× because `foot_r` has `"inherit": "noRotationOrReflection"`, which still inherits parent `scalex`), and `PROBLEM.md` ("You may change the retarget flags, the map, the rig spec and the physics values").
2. **Expect:** Writing `run/after/rig.json` from `inputs/rig/rig.json` with `"inherit": "noScale"` on `leg_r1` and `leg_l1` and `"inherit": "onlyTranslation"` on `foot_r` and `foot_l` keeps the input directory untouched and eliminates shin shear and foot vertical squashing under `--leg-scale`.
3. **Chose / turned down:** Copy and modify `rig.json` under `run/after/rig.json` rather than editing `inputs/rig/rig.json` in place (to keep `inputs/` pristine and `run/before/` reproducible), and set `foot_r`/`foot_l` to `"onlyTranslation"` (stopping scale inheritance while keeping their existing non-rotating behavior) rather than leaving `"noRotationOrReflection"`.
4. **Happened:** Wrote `run/after/rig.json` with `leg_r1`/`leg_l1` set to `"inherit": "noScale"` and `foot_r`/`foot_l` set to `"inherit": "onlyTranslation"`. Matched expectations. Next: run `rig-pose retarget` with `--stance 0.025` against `run/after/rig.json` to fix the remaining two-foot frame discrepancy (`0.0209 > 0.02` at frame 203).

## Entry 11

1. **Read:** Entry 9 `grade.py` output (`FAIL two-feet ... two-foot frames: max height difference 0.0209 leg lengths at frame 203 over 35 [bar <= 0.02]; lifted frames ... 0 of 168 ... median rig/sequence lift 0.913`) and `rig-pose --help` (`--stance`: "Keep it below the lifted-foot threshold the material is graded at: a lifted foot under it is planted too", unit = FEET's median leg length `~399 px`, whereas `0.02 Ls = 8.53 px ≈ 0.0214` FEET leg lengths and `0.04 Ls = 17.07 px ≈ 0.0428` FEET leg lengths).
2. **Expect:** `rig-pose retarget --rig run/after/rig.json --base-motion inputs/rig/motion.json --images inputs/rig/images --map run/after/map.json --sequence inputs/pose/sequence.json --animation walk --plant-feet --leg-scale 0.45,1.05 --stance 0.025 --out run/after/motion.json --report run/after/report.json` exits 0 with gate green, `STANCE` planting only frames within `~10 px` (covering all `<= 0.02 Ls` two-foot frames while touching 0 lifted frames `> 0.04 Ls`), `SHEAR` on `leg_r1`/`leg_l1`/`foot_r`/`foot_l` reduced to `0.00°`, and 0 mesh folds.
3. **Chose / turned down:** Chose `--stance 0.025` (≈ 0.0234 `Ls`, strictly between the 0.02 two-foot band and the 0.04 lifted-foot band) rather than the help example `0.07` (which would exceed `0.04 Ls` and falsely plant lifted frames).
4. **Happened:** Exited 0 in 16s; gate green, `SCALE` (`1.02835`) inside hip band, 0 clamped leg-scale frames, lowest ankle vertical range dropped to `0.0000` leg lengths (`0.00` units over all 224 frames), `SHEAR` dropped to `0.00°` on every leg and foot bone (`foot_r`/`foot_l` world axes `1.000 … 1.000`), jitter `0.95×–1.00×`, and 0 mesh folds. Matched expectations. Next: rebuild `run/after/build` from `run/after/rig.json` and `run/after/motion.json`.

## Entry 12

1. **Read:** `PROBLEM.md` ("What to do" step 3, "Pass table") and `tools/grade.py` (`--build`).
2. **Expect:** `rigc build --rig run/after/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build` exits 0 with gate green (`53 assertions: 21 measured (21 passed, 0 failed)`) and writes `run/after/build/skeleton.{json,atlas,model.json}` and `run/after/build.stdout.txt`.
3. **Chose / turned down:** Rebuild against `run/after/rig.json` with `--images inputs/rig/images` so the compiled skeleton incorporates both the `noScale`/`onlyTranslation` inherit fix and the `--stance 0.025` motion.
4. **Happened:** Exited 0; gate green (`53 assertions: 21 measured (21 passed, 0 failed)`), wrote `run/after/build/skeleton.{json,atlas,model.json}` and `run/after/build.stdout.txt`. Matched expectations. Next: render `run/after/build` at 30 fps (`--max 512`) with `--geometry`, `--folds`, and `--pass-through bottomwear:thigh_r,bottomwear:thigh_l`.

## Entry 13

1. **Read:** `PROBLEM.md` ("What to do" steps 2–3, "Pass table") and `rigc help render`.
2. **Expect:** `rigc render --candidate run/after/build --animation walk --fps 30 --max 512 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/after/render` exits 0 and writes 225 crisp PNG frames, `geometry.json`, `folds.json` (0 folds), and `pass-through.json` (0 pass-through frames) under `run/after/render/walk@30fps/`.
3. **Chose / turned down:** Used `--max 512` instead of default `256` for the final render so visual inspection of the unsheared boots and side-by-side evidence frames against `inputs/pose/stick.mp4` are legible while preserving exact world-unit geometry/folds/pass-through measurements.
4. **Happened:** Exited 0 in 25s; wrote 225 318×512 PNG frames, `geometry.json`, `folds.json` (`0 of 6 mesh(es) fold`), and `pass-through.json` (`0 of 2 pair(s) pass through`) under `run/after/render/walk@30fps/`. Matched expectations. Next: run `tools/grade.py --round R1` and visually inspect the unsheared lifted-foot frames.

## Entry 14

1. **Read:** `PROBLEM.md` ("What to do" step 2: "Put evidence frames, side by side with the stick-figure video, in `run/evidence/`") and both `grade.py` runs (key frames: `f0005` right-foot lift peak, `f0011` two-foot transition, `f0020` left-foot lift peak, `f0025` two-foot stance, `f0183` baseline worst support-foot frame, `f0203` two-foot worst frame).
2. **Expect:** Extracting those 6 frames from `inputs/pose/stick.mp4` and compositing `[stick | before | after]` side-by-side PNGs plus a 6-row `overview.png` sheet into `run/evidence/` using `ffmpeg` exits 0 and writes 7 PNGs.
3. **Chose / turned down:** Used `ffmpeg` `select` + `scale=-1:512` + `hstack=inputs=3` directly to show stick figure, baseline (`before`), and final (`after`) side by side on every key frame, rather than showing only `after` beside `stick.mp4`, so the visual improvement in foot lift, floor contact, and boot proportions is directly visible.
4. **Happened:** Exited 0; generated 6 side-by-side `[stick | before | after]` PNGs (`f0005`, `f0011`, `f0020`, `f0025`, `f0183`, `f0203`) plus `overview.png` in `run/evidence/`. Matched expectations. Next: visually verify the evidence frames and write `run/findings.md`, `run/report.md`, and `run/tools.md`.

## Entry 15

1. **Read:** `PROBLEM.md` ("Run directory", "What to do" step 4), `PROMPT.md` ("Last: what the tools were missing"), and `JOURNAL.md` ("At the end").
2. **Expect:** Writing `run/findings.md`, `run/report.md`, and `run/tools.md` records the exact before/after pass tables, root causes, fixes with document/message citations, remaining visual limitations, and real tool gaps encountered during this sitting.
3. **Chose / turned down:** Kept all numbers verbatim from the `grade.py`, `rig-pose retarget`, and `rigc render` outputs and limited `run/tools.md` strictly to the 5 concrete tool friction points logged in the journal/transcript rather than padding with speculation.
4. **Happened:** Wrote `run/findings.md`, `run/report.md`, and `run/tools.md` with exact before/after figures, citations, and the 5 real tool issues observed. Matched expectations. Next: run the final `tools/grade.py --round R1` verification, record `finished:` UTC timestamp in `run/transcript.md`, and submit the five answers plus verbatim grader output through the bridge.

## At the end

- **Where I guessed:**
  - `--stance 0.025`: derived the valid window `(0.0214, 0.0428)` in `FEET` median leg-length units from the grader's `0.02 Ls` and `0.04 Ls` bars and picked `0.025` inside it; a `FEET` distribution of free-ankle heights in both units would have removed manual unit conversion and rounding.
  - `--leg-scale 0.45,1.05`: chose `0.45` just below `leg_r1`'s `0.4511` min and `1.05` above its `1.0089` max (matching the help example's ceiling).
  - `"inherit": "onlyTranslation"` on `foot_r`/`foot_l`: inferred from the `leg_r1` `SHEAR` hint (`"onlyTranslation" also stops the turn`) and visual inspection of `f0005.png`, since the `foot_r`/`foot_l` `SHEAR` line did not suggest it.
- **What I could not find:**
  - `docs/REFERENCE.md` anywhere inside `node_modules/@rig-c/pose/` despite relative links from its `README.md` (resolved via the package's public GitHub page).
  - Documentation in `rigc help render` stating that `--fps` samples endpoint-inclusively (`225` frames for a `224`-frame 30 fps animation).
  - Any supported way to enable `--draw-order depth` on a pre-cleaned sequence lacking a `depth` track without the uncleaned source scan.
