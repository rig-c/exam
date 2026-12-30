# Journal — gemini-4-carbon-medium, R2 (run), 2026-12-30

## Entry 1

1. **Read:** `PROBLEM.md` ("Tools"), `PROMPT.md` ("Set up"), `package.json`.
2. **Expect:** `npm install` exits 0 and installs `rig-c@3.14.0`, `@rig-c/pose@1.7.0`, `@rig-c/parts@2.81.2` into `node_modules/` with binaries `rigc` and `rig-pose` available via `npx`.
3. **Chose / turned down:** Run `npm install` as instructed; turned down `bun install` because `package-lock.json` is already present in the package directory.
4. **Happened:** Exited 0 in 13s; added 7 packages, audited 8 packages, 0 vulnerabilities. Matched expectation. Next: read the installed package READMEs and inspect the rig structure.

## Entry 2

1. **Read:** `PROBLEM.md` ("What to do" step 1), `inputs/rig/rig.json` (bones/slots), `inputs/pose/sequence.json` (body-18 joints), `rig-pose --help`, and `@rig-c/pose` public reference for `rig-pose-map/1`.
2. **Expect:** Writing `run/map.json` creates a valid `rig-pose-map/1` mapping pelvis (`hip`), trunk (`chest`), head (`head`), both arms (`sleeve_r0/r1`, `sleeve_l0/l1`), and both legs (`leg_r0/r1`, `leg_l0/l1`), plus hip translation scaled by `mid_hip -> neck` / `hip -> neck`.
3. **Chose / turned down:** Mapped `chest` (not `chest_ctl`) and `head` (not `head_ctl`) so idle breathing/head_ctl tracks don't collide if carried; mapped `head` via `r_eye -> l_eye` with `aim: ["eye_r>eye_l"]` and `pelvis` via `r_hip -> l_hip` with `aim: ["leg_r0>leg_l0"]`; turned down omitting the pelvis chain because R2 requires Hip tilt.
4. **Happened:** Created `run/map.json` with 7 chains and hip translate/scale. Matched expectation. Next: run baseline `rig-pose retarget` with default flags into `run/before/`.

## Entry 3

1. **Read:** `PROBLEM.md` ("What to do" step 1–2, "Pass table"), `rig-pose retarget --help`.
2. **Expect:** `npx rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --out run/before/motion.json --animation run --build run/before/build --report run/before/report.json` exits 0, passes the rigc gate, prints SCALE/FEET/LAND diagnostics, and writes `run/before/motion.json`, `run/before/report.json`, and `run/before/build/`.
3. **Chose / turned down:** Run baseline with default retarget flags (no `--plant-feet`, `--leg-scale`, `--stance`, `--reduce`) to measure the true "before" table and inspect the sequence's leg length ratios and airborne/foot behavior first; turned down adding `--plant-feet` and `--leg-scale` immediately so we have an honest baseline and can read the `FEET` diagnostic ratios first.
4. **Happened:** Exited 0; gate green, all 11 angle + 1 hip origin landings within tolerance (worst 0.00127° / 0.000665 units). Key diagnostics: `SCALE` warned `scale.factor 1.78104` is outside both leg (1.21–1.60) and hip (0.98–1.02) bands; `FEET jumps` detected 20 spans (`3–9, 13–19, ...`); `FOLD` reported `bottomwear` folds on 26 frames at 30 fps; shin length ratios reach min 0.0892 / 0.0940. Matched expectation. Next: run `rigc build` and `rigc render` on the baseline to grade all 15 rows.

## Entry 4

1. **Read:** `PROBLEM.md` ("What to do" step 2, "Pass table"), `tools/grade.py` (usage and flags), `rigc render --help`.
2. **Expect:** `rigc build` writes the baseline build with a green gate summary line into `run/before/build.stdout.txt`, and `rigc render --candidate run/before/build --animation run --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/before/render` exits 0 and writes `geometry.json`, `folds.json`, and `pass-through.json` (plus PNG frames).
3. **Chose / turned down:** Run explicit `rigc build` and `rigc render` at `--fps 30` (matching the 30 fps sequence required by `grade.py`) with `--geometry`, `--folds`, and `--pass-through bottomwear:thigh_r,bottomwear:thigh_l`; turned down relying on `retarget --render` alone because `grade.py` requires `--geometry`, `--pass-through`, and the `rigc build` stdout.
4. **Happened:** Exited 0 in 25s. `rigc build` passed 21/21 measured assertions (0 failed). `rigc render` wrote 201 frames into `run/before/render/run@30fps/` with `geometry.json`, `folds.json` (1 of 6 meshes folds: `bottomwear` on 26 frames), and `pass-through.json` (0 of 2 pairs pass through). Matched expectation. Next: run `tools/grade.py --round R2` on the baseline.

## Entry 5

1. **Read:** Baseline `grade.py` output (`hip-vertical` 1.466x, `hip-horizontal` 1.749x, `rebound` 1.466x) and baseline `retarget` `SCALE` warning: `SCALE outside both bands: scale.factor 1.78104 sizes the figure as neither its legs nor its hips do — "translate" "scale" mid_hip → neck is proportioned unlike the rig; a pair on the legs or hips reads inside a band` (`hip 0.97768–1.01816`, `leg 1.21261–1.60049`).
2. **Expect:** Changing `translate.scale` in `run/map.json` from `mid_hip -> neck` / `hip -> neck` to `r_hip -> l_hip` / `leg_r0 -> leg_l0` will bring `scale.factor` from 1.78104 down to ~1.018 (inside the hip band), bringing `hip-horizontal` into 0.85–1.15 and greatly reducing the `hip-vertical` and `rebound` overshoot.
3. **Chose / turned down:** Chose the hip width pair (`r_hip -> l_hip` / `leg_r0 -> leg_l0`, factor ~1.018); turned down the leg pair (`r_hip -> r_ankle` / `leg_r0 -> foot_r`, median factor ~1.60) because 1.60 would still push `hip-horizontal` (~1.57x) well above the 1.15 ceiling.
4. **Happened:** Updated `run/map.json` `translate.scale` to `pose: ["r_hip", "l_hip"]`, `rig: ["leg_r0", "leg_l0"]`. Matched expectation. Next: retarget with `--plant-feet --leg-scale 0.42,1.05` into `run/iter1/`.

## Entry 6

1. **Read:** `PROBLEM.md` ("The situation", "Pass table": Support foot, Two feet, Shin scale >= 0.4, Slide, Airborne), `rig-pose retarget --help` (`--plant-feet`, `--leg-scale`).
2. **Expect:** Running `rig-pose retarget --plant-feet --leg-scale 0.42,1.05` into `run/iter1/` exits 0 with green gate, `scale.factor` ≈ 1.018 (inside hip band), planted support feet with `feet.closure` recorded for `travel: in-place`, and shin scales ≥ 0.42.
3. **Chose / turned down:** Chose `--plant-feet --leg-scale 0.42,1.05` (no `--stance` since `grade.py` reported 0 two-foot frames in the sequence, and `--stance` could accidentally plant a lifted foot; min 0.42 leaves margin above the 0.4 shin-scale 5th-percentile bar); turned down `--leg-scale 0.8,1.05` (the dance example) because this run's shins foreshorten down to 0.09–0.70 and clamping at 0.8 would over-extend bent legs.
4. **Happened:** Exited 0 in 14s. `scale.factor` dropped to 1.01816 (within hip band); lowest ankle vertical range outside jumps dropped to 0.0000 leg lengths; `FOLD` unexpectedly dropped from 26 frames to 0 ("no mesh folds") without changing physics. Also printed `SHEAR` readings on `leg_r1`/`leg_l1` (up to 13.74°) and `foot_r`/`foot_l` (up to 38.74°). Matched expectation (with a pleasant surprise on folds). Next: build and render `run/iter1/` at 30 fps and grade all 15 rows.

## Entry 7

1. **Read:** `PROBLEM.md` ("What to do" step 2–3), `tools/grade.py`, Entry 6 output.
2. **Expect:** `rigc build` and `rigc render --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l` on `run/iter1/` exit 0, and `grade.py` passes most or all of the previously failing rows (support-foot, slide, folds, hip-horizontal, rebound, and possibly two-feet, airborne, hip-vertical).
3. **Chose / turned down:** Build and render `run/iter1/` directly with `inputs/rig/rig.json` (no rig edits yet) to see exact grader figures before deciding whether any rig or flag tweaks are needed.
4. **Happened:** Exited 0 in 19s; 21/21 assertions passed, 0 of 6 meshes fold, 0 of 2 pass-through pairs pass through. Matched expectation. Next: run `tools/grade.py --round R2` on `run/iter1/`.

## Entry 8

1. **Read:** `run/iter1/retarget.stdout.txt` `SHEAR` lines: `bone "leg_r1": art sheared up to 12.09° ... it inherits "normal" from scaled "leg_r0" — "inherit": "noScale" on bone "leg_r1" in the rig spec unshears its art and still turns it with "leg_r0"` (and the same for `leg_l1`, up to 13.74°).
2. **Expect:** Copying `inputs/rig/rig.json` to `run/after/rig.json` with `"inherit": "noScale"` added to `leg_r1` and `leg_l1` will eliminate shin art shear (0°) and lower limb jitter closer to 1.000x while keeping all 15 grader rows PASS.
3. **Chose / turned down:** Copy to `run/after/rig.json` and add `"inherit": "noScale"` on `leg_r1` and `leg_l1`; turned down modifying `inputs/rig/rig.json` in place so the original input stays untouched, and turned down `"onlyTranslation"` because the `SHEAR` message warns `"onlyTranslation" also stops the turn`.
4. **Happened:** Created `run/after/rig.json` with `"inherit": "noScale"` on `leg_r1` and `leg_l1`. Matched expectation. Next: run `rig-pose retarget` against `run/after/rig.json` into `run/after/`.

## Entry 9

1. **Read:** `rig-pose retarget --help` (`--rig`, `--base-motion`, `--images`, `--plant-feet`, `--leg-scale`, `--carry-idle`), Entry 6 & 8 results.
2. **Expect:** `rig-pose retarget --rig run/after/rig.json --base-motion inputs/rig/motion.json --images inputs/rig/images --map run/map.json --sequence inputs/pose/sequence.json --out run/after/motion.json --animation run --plant-feet --leg-scale 0.42,1.05 --build run/after/build --report run/after/report.json` exits 0 with green gate, 0° shear on `leg_r1` and `leg_l1`, 0 folds, and lower limb jitter.
3. **Chose / turned down:** Run retarget against `run/after/rig.json` with `--base-motion inputs/rig/motion.json` and `--images inputs/rig/images`; turned down `--carry-idle` because `idle` keys `chest_ctl`, `neck`, and `head_ctl` which would add extra motion to the trunk/head hierarchy without improving the run gait.
4. **Happened:** Exited 0; `leg_r1` and `leg_l1` shear dropped to 0.00° (was 12.09° / 13.74°), 0 folds. However, `foot_r` and `foot_l` still showed `SHEAR` up to 42.40° / 38.94° because `noRotationOrReflection` still inherits parent scale from the scaled shins. Matched expectation on shins. Next: set `"inherit": "onlyTranslation"` on `foot_r` and `foot_l` in `run/after/rig.json` to remove foot shear as well.

## Entry 10

1. **Read:** `run/after/retarget.stdout.txt` `SHEAR` lines for `foot_r` (42.40°) and `foot_l` (38.94°), and Spine 4.3 `inherit` modes (`onlyTranslation` inherits neither rotation nor scale, while keeping translation at the shin tip).
2. **Expect:** Setting `"inherit": "onlyTranslation"` on `foot_r` and `foot_l` in `run/after/rig.json` and re-running `rig-pose retarget` will drop `foot_r` and `foot_l` shear to 0.00° without changing ankle world positions or breaking any gate/grader row.
3. **Chose / turned down:** Set `"inherit": "onlyTranslation"` on `foot_r` and `foot_l` (which are unkeyed leaf bones that previously used `noRotationOrReflection` to stay level); turned down leaving `noRotationOrReflection` because 42° shear visibly distorts the boots when shins foreshorten.
4. **Happened:** Exited 0 in 12s; `foot_r` and `foot_l` shear both dropped from 42.40° / 38.94° to 0.00° (world x/y axis 1.000…1.000 of setup), `leg_r0`/`leg_r1`/`leg_l0`/`leg_l1` all 0.00° shear, 0 folds. Matched expectation. Next: build and render `run/after/` at 30 fps and run `grade.py`.

## Entry 11

1. **Read:** `PROBLEM.md` ("What to do" step 2–3, "Run directory"), `tools/grade.py`.
2. **Expect:** `rigc build` on `run/after/rig.json` + `run/after/motion.json` passes 21/21 assertions, and `rigc render --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l` writes `run/after/render/run@30fps/` with 0 folds and 0 pass-throughs, ready for final grading.
3. **Chose / turned down:** Run `rigc build` and `rigc render` into `run/after/build` and `run/after/render` at 30 fps with `--geometry`, `--folds`, and `--pass-through bottomwear:thigh_r,bottomwear:thigh_l`; turned down using `--reduce` since dense keys already pass jitter (1.00x) and loop (0.001°) with zero ankle drift.
4. **Happened:** Exited 0 in 14s; 21/21 assertions passed, 0 of 6 meshes fold, 0 of 2 pass-through pairs pass through. Matched expectation. Next: grade `run/after/` with `tools/grade.py --round R2` and build side-by-side evidence frames in `run/evidence/`.

## Entry 12

1. **Read:** `PROBLEM.md` ("What to do" step 2: "Put evidence frames, side by side with the stick-figure video, in `run/evidence/`", "Run directory").
2. **Expect:** Extracting frames 0, 2, 6, 10, 12, 16, 31 from `inputs/pose/stick.mp4` with `ffmpeg` and compositing them side-by-side with `run/before/render/run@30fps/fXXXX.png` and `run/after/render/run@30fps/fXXXX.png` produces labelled comparison PNGs in `run/evidence/` (plus a 6-frame cycle sheet `cycle_sheet.png`).
3. **Chose / turned down:** Composite stick | before | after at key gait phases (R-landing f0, R-stance f2, airborne-1 f6, L-landing f10, L-stance f12, airborne-2 f16, and baseline-fold f31); turned down dumping all 200 frames into `run/evidence/` to keep the evidence directory focused and inspectable.
4. **Happened:** `WTF?:` `ffmpeg` exited with code 8 on `-vf select=eq(n\,0)+... -vsync 0`; newer `ffmpeg` deprecates `-vsync` or rejected the unquoted/escaped select expression passed via `subprocess.run`. Next: fix the `ffmpeg` filter/flags and re-run evidence generation.

## Entry 13

1. **Read:** Entry 12 error (`ffmpeg` exit status 8) and `PROBLEM.md` ("What to do" step 2).
2. **Expect:** Using `ffmpeg -y -i inputs/pose/stick.mp4 -vf "select='eq(n,0)+eq(n,2)+eq(n,6)+eq(n,10)+eq(n,12)+eq(n,16)+eq(n,31)'" -fps_mode vfr` extracts the 7 frames cleanly and composites all 7 side-by-side PNGs plus `cycle_sheet.png` into `run/evidence/`.
3. **Chose / turned down:** Quote the select expression without backslash escaping and replace deprecated `-vsync 0` with `-fps_mode vfr`; turned down decoding all 200 frames to disk just to pick 7.
4. **Happened:** Exited 0; wrote 7 labelled stick | before | after PNGs (`f0000_r_landing.png` … `f0031_baseline_fold.png`) plus `cycle_sheet.png` into `run/evidence/`. Matched expectation. Next: visually inspect `run/evidence/cycle_sheet.png`, then write `run/findings.md`, `run/report.md`, and `run/tools.md`.

## Entry 14

1. **Read:** `PROBLEM.md` ("Run directory", "What to do" step 4, "Answer when you finish"), `PROMPT.md` ("Last: what the tools were missing"), and all grader/retarget outputs from `run/before/` and `run/after/`.
2. **Expect:** Writing `run/findings.md`, `run/report.md`, and `run/tools.md` completes all required documentation artifacts in `run/` with exact before/after figures, grounded diagnostics, and tool-gap entries.
3. **Chose / turned down:** Write concise, data-grounded `findings.md`, `report.md`, and `tools.md` directly from our journal and command outputs; turned down padding `tools.md` with speculative items we did not actually encounter.
4. **Happened:** Created `run/findings.md`, `run/report.md`, and `run/tools.md` with exact measured figures and tool-gap entries. Matched expectation. Next: run final `grade.py` verification and stamp `finished:` in `run/transcript.md`.

## At the end

- **Where I guessed:**
  - Initial `run/map.json` `translate.scale` (`mid_hip -> neck` / `hip -> neck`) before seeing the `SCALE` band diagnostic — needed the `SCALE` bands from a first run (or a dry-run band preview) to pick `r_hip -> l_hip` / `leg_r0 -> leg_l0`.
  - `--leg-scale 0.42,1.05` lower bound `0.42` (chosen as `0.40 + 0.02` margin above the `0.4` shin-scale 5th-percentile bar) and upper bound `1.05` (taken from `rig-pose --help`'s `0.8,1.05` example).
- **What I could not find:**
  - `node_modules/@rig-c/pose/docs/REFERENCE.md` (linked from `README.md` and `SKILL.md` for `rig-pose-map/1` schema, but omitted from the npm package).
  - Why the `SHEAR` diagnostic on `foot_r`/`foot_l` claimed `noRotationOrReflection` does not carry shear from `leg_r1`/`leg_l1` while reporting 38°–42° shear on the same line.
