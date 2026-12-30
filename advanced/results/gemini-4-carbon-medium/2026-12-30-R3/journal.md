# Journal — gemini-4-carbon-medium, R3 (dance), 2026-12-30

## Entry 1

1. **Read:** `PROMPT.md` ("Set up: Run: `npm install`") and `package.json` (`rig-c` 3.14.0, `@rig-c/pose` 1.7.0, `@rig-c/parts` 2.81.2).
2. **Expect:** `npm install` exits 0, installs `rig-c@3.14.0`, `@rig-c/pose@1.7.0`, and `@rig-c/parts@2.81.2` into `node_modules/`, and exposes the `rigc` and `rig-pose` binaries under `node_modules/.bin/`.
3. **Chose / turned down:** Chose `npm install` over `bun install` because `PROMPT.md` specifies `npm install` directly.
4. **Happened:** `npm install` exited 0 (`added 7 packages, and audited 8 packages in 739ms`, 0 vulnerabilities), installing the three pinned packages under `node_modules/`.

## Entry 2

1. **Read:** `@rig-c/pose` public `docs/REFERENCE.md` ("## The map: `rig-pose-map/1`"), `PROBLEM.md` ("The `face` block of the map (`map.json`) can connect the head turn (`yaw`, `pitch`) to them"), and `inputs/rig/rig.json` (bones `hip`, `chest`, `neck`, `head`, `eye_r`, `eye_l`, `sleeve_r0`/`r1`, `sleeve_l0`/`l1`, `leg_r0`/`r1`, `leg_l0`/`l1`, and slider constraints `yaw` and `pitch`).
2. **Expect:** Writing `run/before/map.json` creates a valid `rig-pose-map/1` JSON mapping `pelvis` (`hip` via `leg_r0>leg_l0`), `trunk` (`chest` via `neck`), `head` (`head` via `eye_r>eye_l`), both 2-bone arms and 2-bone legs with `"bend": "free"`, `translate` on `hip` (`mid_hip`, scaled by `mid_hip -> neck` vs `hip -> neck`), and `face` sliders `yaw` and `pitch`.
3. **Chose / turned down:** Chose `"bend": "free"` on all four limbs because `REFERENCE.md` warns that front-facing elbows and knees cross both sides of straight in 2D; turned down `"reach": true` on `trunk` because `chest` sits halfway (`y=100` of `201`) up `hip -> neck`, which `REFERENCE.md` ("REACH-ORIGIN") warns multiplies trunk jitter ~2x.
4. **Happened:** Wrote `run/before/map.json` (72 lines) with 7 chains, `translate` on `hip`, and `face` sliders `yaw` and `pitch`.

## Entry 3

1. **Read:** `PROBLEM.md` ("1. Put it on: retarget the sequence onto the rig with `rig-pose retarget` (including `--camera`)") and `rig-pose retarget --help` (`--rig`, `--map`, `--sequence`, `--out`, `--animation`, `--build`, `--report`, `--camera`).
2. **Expect:** `rig-pose retarget` exits 0 with a green gate and every mapped bone landing within tolerance, writing `run/before/motion.json`, `run/before/report.json`, `run/before/camera.json`, and `run/before/build/`; `SCALE` will print `SCALE-PAIR WARN` and `outside both bands` (`~0.465` vs leg/hip ratios), and `FOLD` will report mesh folds on unswitched `topwear` and/or `bottomwear`.
3. **Chose / turned down:** Chose passing `--rig inputs/rig` (the directory, so `inputs/rig/motion.json` with `turn` and `tilt` slider animations is read) with default retarget flags first so we get an un-tuned baseline ("before") table before enabling `--plant-feet`, `--stance`, `--leg-scale`, or `alternates`.
4. **Happened:** WTF?: `rig-pose retarget` exited 0 with gate green, `SCALE-PAIR WARN` (27.97% variation) and `outside both bands` (`0.46463`), and 3 jumps (`88–91, 179–181, 267–269`), but `FOLD` printed `no mesh folds` instead of folding — I had assumed the unswitched torso/skirt meshes would fold on raised-arm dance frames, forgetting that the arms are rigid region attachments and the skirt has clamp transforms. Also noticed `NOD` coupled into `head` rotate (`+1.6°/unit`), pushing `head` jitter to `1.28×`.

## Entry 4

1. **Read:** `PROBLEM.md` ("the standard output of the last `rigc build` (not retarget's output)"), `tools/grade.py` (`--build`: "the stdout of the final `rigc build` — the gate line"), and `node_modules/rig-c/README.md` (`rigc build --rig ... --motion ... --images ... --out ...`).
2. **Expect:** `rigc build --rig inputs/rig/rig.json --motion run/before/motion.json --images inputs/rig/images --out run/before/build` exits 0, prints the assertion summary line (`N assertions: M measured (P passed, 0 failed)`) into `run/before/build.stdout.txt`, and writes `skeleton.json`, `skeleton.atlas`, and `skeleton.model.json` under `run/before/build/`.
3. **Chose / turned down:** Chose running `rigc build` explicitly to capture its gate stdout rather than passing `run/before/retarget.stdout.txt` to `grade.py`, because `PROBLEM.md` and `grade.py` explicitly forbid using retarget's stdout for `--build`.
4. **Happened:** `rigc build` exited 0 (`53 assertions: 24 measured (24 passed, 0 failed), 14 skipped, 15 not in profile "spine"`), writing `run/before/build.stdout.txt` and the three compiled files in `run/before/build/`.

## Entry 5

1. **Read:** `PROBLEM.md` ("2. Measure: read the figures in the table below from `rigc render --geometry`", "`--pass-through bottomwear:thigh_r,bottomwear:thigh_l,bottomwear:shin_r,bottomwear:shin_l` 0 frames", "Folds: 0, with physics on") and `rigc render --help` (`--fps 24` writes `dance@24fps/` with `geometry.json`, `folds.json`, and `pass-through.json`).
2. **Expect:** `rigc render` exits 0, writing 313 PNG frames, `contact.png`, `geometry.json`, `folds.json` (0 folds), and `pass-through.json` (0 pass-through frames thanks to `skirt_r_stop_aim`/`skirt_l_stop_aim` IK stops and clamp transforms, or listing any frames that cross) into `run/before/render/dance@24fps/`.
3. **Chose / turned down:** Chose `--fps 24` to match the 24 fps sequence frame-for-frame (required by `tools/grade.py`'s `derive_alignment`) and `--max 512` so rendered PNGs are crisp enough for side-by-side evidence frames with `stick.mp4`, keeping `--physics on` (default).
4. **Happened:** `rigc render` exited 0 in 19 s, stepping 11 physics constraints at 24 fps and writing 313 frames, `geometry.json`, `folds.json` (`0 of 6 mesh(es) fold`), and `pass-through.json` (`0 of 4 pair(s) pass through`) under `run/before/render/dance@24fps/`.

## Entry 6

1. **Read:** `PROBLEM.md` ("2. Measure: read the figures in the table below from `rigc render --geometry`. Put evidence frames, side by side with the stick-figure video, in `run/evidence/`") and the baseline `tools/grade.py --round R3` output (worst frames: 137 support-foot, 153 two-feet, 217 slide, 279 lifted-foot, plus gesture/jump frames 0, 32, 89, 100).
2. **Expect:** A Python script using `cv2` and `PIL` exits 0 and writes 8 side-by-side PNGs (`run/evidence/before_f0000.png` … `before_f0279.png`) plus `run/evidence/before_sheet.png`, pairing `inputs/pose/stick.mp4` frames with `run/before/render/dance@24fps/f####.png`.
3. **Chose / turned down:** Chose `cv2.VideoCapture` + `PIL` height-matched horizontal concatenation over `ffmpeg` filtergraphs so exact 0-indexed frame numbers (`0, 32, 89, 100, 137, 153, 217, 279`) are paired and labelled without frame-rate rounding drift.
4. **Happened:** Exited 0 and wrote 8 side-by-side PNGs (`run/evidence/before_f0000.png` … `before_f0279.png`, 693×512 each) plus `run/evidence/before_sheet.png` (2772×1024).

## Entry 7

1. **Read:** `run/evidence/before_sheet.png` (shins visibly detached and overlapping at the midline `worldX = 0`), `inputs/rig/images/shins.png` vs `shin_r.png`/`shin_l.png` (exact zero-diff sub-crops at `dx=0..76` → `worldX = -53.0` and `dx=108..182` → `worldX = +54.0`, `worldY = 275.5`), and `@rig-c/pose` `docs/REFERENCE.md` ("`SHEAR` — ... `\"inherit\": \"noScale\"` on that bone in the rig spec is the fix").
2. **Expect:** Writing `run/after/rig/rig.json` (with `inputs/rig/motion.json` copied beside it) exits 0, updating `shin_r` attachment offset to `(115.681703, -5.653007)`, `shin_l` to `(115.658478, 5.383175)`, and setting `"inherit": "noScale"` on `leg_r1`, `leg_l1`, `foot_r`, and `foot_l`.
3. **Chose / turned down:** Chose deriving `shin_r`/`shin_l` local offsets mathematically from their exact 0-diff pixel sub-boxes inside `shins.png` via `leg_r1`/`leg_l1` setup inverse matrices rather than eyeballing offsets; also added `"inherit": "noScale"` on the shins and feet so `--leg-scale` will not shear the socks or squash the shoes.
4. **Happened:** Wrote `run/after/rig/rig.json` with fixed `shin_r`/`shin_l` offsets and `"inherit": "noScale"` on `leg_r1`, `leg_l1`, `foot_r`, and `foot_l`, plus copied `motion.json` beside it.

## Entry 8

1. **Read:** `@rig-c/pose` `docs/REFERENCE.md` ("`nod: false`", "`SCALE` ... `outside both bands` ... a pair on the legs or hips reads inside a band", "### Alternate drawings: `alternates`", "A stopgap window: `frames`"), `inputs/rig/motion.json` (`set_K0`…`set_K4`), and `inputs/pose/sequence.json` (`cleaned.params.hipsInferred.read` on `0–49, 64–74` vs `declined: "covered: a wrist in front of the waist"` on `50–51, 61, 182–242, 244–266`).
2. **Expect:** Writing `run/after/map.json` exits 0 and produces a `rig-pose-map/1` file adding `"nod": false` on `head`, changing `translate.scale` to `r_hip -> l_hip` vs `leg_r0 -> leg_l0`, and declaring `alternates` `K0`…`K4` with `frames` windows separating `K0` (`[[0, 23], [63, 81]]`) from `K2` (`[[53, 62], [182, 266]]`).
3. **Chose / turned down:** Chose omitting `turn`, `symmetric`, `support`, `anchor`, and `place` on the `alternates` sets so arm `rotate` tracks follow the sequence angles unchanged (keeping limb jitter at `1.000×`) while swapping in the behind-torso/behind-head drawings (`K0`…`K4`).
4. **Happened:** Wrote `run/after/map.json` (266 lines) with `"nod": false` on `head`, hip-width `translate.scale`, and the 5 alternate sets `K0`…`K4`.

## Entry 9

1. **Read:** `@rig-c/pose` `docs/REFERENCE.md` ("### The legs: foreshortening and planted feet" — `--plant-feet`, `--stance`, `--leg-scale`), Entry 3's `FEET segment` ratios (`min 0.6834 … max 1.0976`), and the sequence ankle-height gap between two-foot frames (`≤ 0.0230` FEET legs) and lifted frames (`≥ 0.0490` FEET legs).
2. **Expect:** `rig-pose retarget --rig run/after/rig --images inputs/rig/images --map run/after/map.json --sequence inputs/pose/sequence.json --out run/after/motion.json --animation dance --plant-feet --stance 0.038 --leg-scale 0.68,1.10 --build run/after/build --report run/after/report.json --camera run/after/camera.json` exits 0 with gate green, `SCALE` inside the hip band (`0.663`), `JITTER` `1.00×` on all 11 bones, `SHEAR` `0.00°`, `SWITCH` spans for `K0`…`K4`, and `FOLD: no mesh folds`.
3. **Chose / turned down:** Chose `--leg-scale 0.68,1.10` over the card example `0.8,1.05` so none of the `0.6834–1.0976` segment ratios clamps a free lifted ankle, and chose `--stance 0.038` over `0.07` so two-foot frames stay below the `0.8 × 0.038 = 0.0304` re-entry threshold while every lifted frame (`≥ 0.0490` FEET legs) stays unplanted.
4. **Happened:** WTF?: Exited 0 with gate green, `SCALE` `0.66299` inside the hip band, `SHEAR` `0.00°`, supporting-ankle drift `0.0000` leg lengths, and `FOLD: no mesh folds`, as expected — except `JITTER` was not `1.00×` on all 11 bones: `sleeve_r1` rose to `1.22×` (`sleeve_l1` `1.02×`) because `K1` fragmented across `frames 94–176` at `--switch-tolerance 25` (`artTurn` up to 39°) and `retarget` bridged the behind-torso gaps in joint space (overall 8-limb jitter is still ~1.025×).

## Entry 10

1. **Read:** `PROBLEM.md` ("the standard output of the last `rigc build` (not retarget's output)") and `tools/grade.py` (`--build`).
2. **Expect:** `rigc build --rig run/after/rig/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build` exits 0 with `53 assertions: 25 measured (25 passed, 0 failed)` (or 24–25 measured with `attachment` timelines), writing `run/after/build.stdout.txt` and `skeleton.{json,atlas,model.json}`.
3. **Chose / turned down:** Chose compiling `run/after/rig/rig.json` + `run/after/motion.json` directly into `run/after/build` and saving stdout to `run/after/build.stdout.txt` for `tools/grade.py`.
4. **Happened:** `rigc build` exited 0 (`53 assertions: 24 measured (24 passed, 0 failed), 14 skipped, 15 not in profile "spine"`), writing `run/after/build.stdout.txt` and `run/after/build/skeleton.{json,atlas,model.json}`.

## Entry 11

1. **Read:** `PROBLEM.md` ("2. Measure: read the figures in the table below from `rigc render --geometry`", "Folds: 0, with physics on", "Pass-through: `--pass-through bottomwear:thigh_r,bottomwear:thigh_l,bottomwear:shin_r,bottomwear:shin_l` 0 frames").
2. **Expect:** `rigc render --candidate run/after/build --animation dance --fps 24 --max 512 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l,bottomwear:shin_r,bottomwear:shin_l --out run/after/render` exits 0, writing 313 PNGs, `geometry.json`, `folds.json` (0 folds across all meshes including `K0_topwear`…`K4_topwear`), and `pass-through.json` (0 frames on all 4 `bottomwear` pairs).
3. **Chose / turned down:** Chose the identical `--fps 24 --max 512` and physics-on defaults as Entry 5 so `before` and `after` renders share the exact frame rate and image resolution for grading and side-by-side comparison.
4. **Happened:** Exited 0, stepping 11 physics constraints at 24 fps and writing 313 frames, `geometry.json`, `folds.json` (`0 of 11 mesh(es) fold`), and `pass-through.json` (`0 of 4 pair(s) pass through`) under `run/after/render/dance@24fps/`.

## Entry 12

1. **Read:** `PROBLEM.md` ("2. Measure: ... Put evidence frames, side by side with the stick-figure video, in `run/evidence/`") and Entry 6's 8 target frames (`0, 32, 89, 100, 137, 153, 217, 279`).
2. **Expect:** A Python script exits 0 and writes `run/evidence/after_f0000.png` … `after_f0279.png` (pairing `stick.mp4` with `run/after/render/dance@24fps/f####.png`), `run/evidence/after_sheet.png`, and 3-way `stick | before | after` panels (`run/evidence/compare_f####.png`) so visual integrity of the shin fix and `K0`…`K4` switches can be verified directly.
3. **Chose / turned down:** Chose generating both `stick | after` pairs and `stick | before | after` triplets on the same 8 frames so visual inspection catches any remaining art discontinuity (such as `K1` dropping out on frame 153 if `artTurn > 25°`).
4. **Happened:** Exited 0 and wrote `run/evidence/after_f0000.png` … `after_f0279.png`, `run/evidence/compare_f0000.png` … `compare_f0279.png`, and `run/evidence/after_sheet.png` (2768×1024).

## Entry 13

1. **Read:** `run/evidence/after_sheet.png` (`after f0089` shows bent behind-back forearms on the wide-open T-arm jump because `retarget`'s `#136` behind-torso hold bridged `K0` on `63–80` into `K1` on `94–176`) and `@rig-c/pose` `docs/REFERENCE.md` ("Bound frames: `bind` — No behind-the-torso hold or bridge (#136) reaches a bound frame, so only the bound drawing shows there").
2. **Expect:** Editing `run/after/map.json` to add alternate set `"base_open"` with `"bind": [[82, 92]]` showing the 6 setup front/torso arm attachments (`forearm_r`, `upperarm_r`, `forearm_l`, `upperarm_l`, `topwear`, `sleevefront_l`) and `"hides": []` writes a valid `rig-pose-map/1` JSON.
3. **Chose / turned down:** Chose `"bind": [[82, 92]]` on an explicit base-art set over widening or shrinking `--switch-tolerance`, because `#136` holds behind-torso slots across any unswitched gap between two behind-torso sets (`K0` and `K1`) regardless of tolerance unless a bound set claims those frames.
4. **Happened:** Updated `run/after/map.json` with the `"base_open"` alternate set bound to `[[82, 92]]`.

## Entry 14

1. **Read:** `@rig-c/pose` `docs/REFERENCE.md` ("`SWITCH-BIND` — one per set with a `bind`: the frames it is bound on as runs, the `bind` they came from, and on how many of them it shows (`shown on N/N`)").
2. **Expect:** Re-running `rig-pose retarget` with `run/after/map.json` exits 0 with gate green, prints `SWITCH-BIND` showing `base_open` on `11/11` frames (`82–92`), keeps `FOLD: no mesh folds` and supporting-ankle drift `0.0000` leg lengths, and updates `run/after/{motion.json,report.json,camera.json,build/}` (with `sleeve_r1` jitter still ~`1.1–1.22×` from `K1`'s internal gaps, overall 8-limb jitter `≤ 1.03×`).
3. **Chose / turned down:** Chose keeping `--plant-feet --stance 0.038 --leg-scale 0.68,1.10` unchanged because all 14 pass-table rows already cleared on Entry 11 and only the jump-1 arm drawing needed the bound override.
4. **Happened:** Exited 0 with gate green, `SWITCH` and `SWITCH-BIND` showing `base_open` on `11/11` frames (`82–92`), `FOLD: no mesh folds`, and updated `run/after/{motion.json,report.json,camera.json,build/}`.

## Entry 15

1. **Read:** `PROBLEM.md` ("3. Fix: ... Rebuild whatever you change", "the standard output of the last `rigc build` (not retarget's output)").
2. **Expect:** `rigc build --rig run/after/rig/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build` exits 0 (`53 assertions: 24 measured (24 passed, 0 failed)`), updating `run/after/build.stdout.txt` and `run/after/build/skeleton.{json,atlas,model.json}`.
3. **Chose / turned down:** Chose re-running `rigc build` explicitly so `run/after/build.stdout.txt` reflects the final `motion.json` build.
4. **Happened:** Exited 0 (`53 assertions: 24 measured (24 passed, 0 failed)`), updating `run/after/build.stdout.txt` and `run/after/build/skeleton.{json,atlas,model.json}`.

## Entry 16

1. **Read:** `PROBLEM.md` ("2. Measure: read the figures in the table below from `rigc render --geometry`. Put evidence frames, side by side with the stick-figure video, in `run/evidence/`") and Entry 13 (`base_open` bound on `82–92`).
2. **Expect:** `rigc render --candidate run/after/build --animation dance --fps 24 --max 512 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l,bottomwear:shin_r,bottomwear:shin_l --out run/after/render` followed by regenerating `run/evidence/after_*` and `compare_*` exits 0, produces `0 of 11 mesh(es) fold` and `0 of 4 pair(s) pass through`, and draws straight open arms on `after f0089`.
3. **Chose / turned down:** Chose running the full `rigc render` (not `--frames-at`) so `geometry.json`, `folds.json`, and `pass-through.json` are all freshly emitted for the final `tools/grade.py` check.
4. **Happened:** Exited 0 (`0 of 11 mesh(es) fold`, `0 of 4 pair(s) pass through`) and refreshed `run/evidence/after_f####.png`, `compare_f####.png`, and `after_sheet.png` (2792×1024).

## Entry 17

1. **Read:** `PROBLEM.md` ("Run directory: ... `findings.md` · ... `report.md` · `tools.md`", "4. Report: `run/report.md`: the table before and after, what you fixed and where you found how, what you could not fix and why, and what the tools should have done") and `PROMPT.md` ("Last: what the tools were missing — Before you hand in, write `run/tools.md`").
2. **Expect:** Writing `run/findings.md`, `run/report.md`, and `run/tools.md` creates the three hand-in markdown documents recording the exact before/after 14-row pass table, every fix and its document/diagnostic source, and the four concrete package gaps encountered during the sitting.
3. **Chose / turned down:** Chose reporting `Jitter` figures under both `--trunk chest,head` (`1.101×` FAIL → `1.000×` PASS) and `--trunk hip,chest,head` (`1.060×` PASS → `1.000×` PASS) so the before/after table is unambiguous regardless of whether `pelvis` (`hip`) is grouped with trunk+head or limbs.
4. **Happened:** Wrote `run/findings.md`, `run/report.md`, and `run/tools.md` covering all 14 pass-table rows, the 7 fixes with their exact document/diagnostic sources, and the 4 package tooling gaps.

## At the end

- **Where I guessed:** The exact boundary frames of the `"base_open"` jump-1 bind (`[[82, 92]]` rather than `[[81, 93]]`) and assigning the short low-hands transition `frames 53–62` to `K2` rather than `K0`. While `sequence.json`'s `cleaned.params.hipsInferred` waistband occlusion log established that hands were behind the back on `0–49, 64–74` (`read`) and in front of the waist on `50–51, 61, 182–266` (`"covered: a wrist in front of the waist"`), seeing the original source video (withheld by the exam) would have been needed to avoid inferring those boundary frames from 2D elbow angles and waistband occlusion notes.
- **What I could not find:** (1) `docs/REFERENCE.md` inside `node_modules/@rig-c/pose/` — the npm package links to it from `README.md` for the `rig-pose-map/1` specification, so I had to read it from `@rig-c/pose`'s public v1.7.0 repository page. (2) Whether the proctor passes `--trunk chest,head` or `--trunk hip,chest,head` to `tools/grade.py --round R3` (`--feet` and `--hip` have defaults in `grade.py`, while `--trunk` has none; setting `"nod": false` made both groupings `1.000×` PASS).























