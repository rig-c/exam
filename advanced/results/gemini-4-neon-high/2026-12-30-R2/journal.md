# Journal — gemini-4-neon-high, run (R2), 2026-12-30

## Entry 1

1. **Read:** `node_modules/@rig-c/pose/README.md` ("What the rig needs"), `@rig-c/pose` `docs/REFERENCE.md` ("The map: `rig-pose-map/1`"), and `inputs/rig/rig.json` bone hierarchy (`hip`, `chest`, `neck`, `head`, `eye_r`/`eye_l`, `sleeve_r0`/`r1`, `sleeve_l0`/`l1`, `leg_r0`/`r1`, `leg_l0`/`l1`).
2. **Expect:** Creating `run/map.json` with `spec: "rig-pose-map/1"`, seven chains (`pelvis`, `trunk`, `head`, `arm_r`, `arm_l`, `leg_r`, `leg_l`), `bend: "free"` on legs (whose rest knee rotations 0.18° and 0.28° are under the 0.5° straight-rest threshold), and shoulder-width `translate.scale` (`r_shoulder`→`l_shoulder` to `sleeve_r0`→`sleeve_l0`, ratio ~1.076) will be valid JSON accepted by `rig-pose retarget`.
3. **Chose / turned down:** Chose shoulder-width scale over `mid_hip`→`neck` trunk scale (which gives 1.781 vs leg-length ratio 1.215 and hip-width ratio 1.018 and would blow up hip horizontal/vertical range) and left `reach` off on `trunk` to avoid the documented jitter amplification from `chest` being partway up `hip`→`neck`. Left `arm_r`/`arm_l` at default `bend: "rest"` to observe whether arms violate hinge direction in this run clip.
4. **Happened:** Created `run/map.json` cleanly; matches expectation. Ready to run the baseline `rig-pose retarget`.

## Entry 2

1. **Read:** `node_modules/@rig-c/pose/README.md` (`rig-pose retarget`), `rig-pose --help` (`retarget` flags), and `PROBLEM.md` ("What to do" step 1).
2. **Expect:** `npx rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --out run/before/motion.json --animation run --build run/before/build --report run/before/report.json` exits 0, passes the rigc gate, and writes `run/before/motion.json`, `run/before/report.json`, and `run/before/build/`.
3. **Chose / turned down:** Chose a plain baseline retarget (no `--plant-feet`, `--leg-scale`, `--stance`, or `--reduce`) first so we have an honest "before" measurement against the R2 pass table, rather than jumping straight to tuned flags without baseline figures.
4. **Happened:** `WTF?:` Exited 1 with `POSE_BEND_ONE_WAY` on both `arm_r` (130 frames, worst 110.1°) and `arm_l` (40 frames, worst -169.0°), writing nothing — I assumed `arm_r`/`arm_l` might stay on their rest bend side, whereas the error message itself states that for front-facing material `"bend": "free"` is required on every hinge chain because 2D projection flips elbows too. Next: add `"bend": "free"` to `arm_r` and `arm_l` in `run/map.json`.

## Entry 3

1. **Read:** The `FAIL  POSE_BEND_ONE_WAY` message from Entry 2 ("for front-facing material state `\"bend\": \"free\"` on chain `arm_r` / `arm_l`").
2. **Expect:** Editing `run/map.json` to add `"bend": "free"` to `arm_r` and `arm_l` produces valid JSON and resolves both `POSE_BEND_ONE_WAY` refusals on the next `retarget` run.
3. **Chose / turned down:** Chose `"bend": "free"` in the map over `--bends clamp` on the CLI, because clamping would artificially straighten a front-facing elbow whose 2D projection legitimately crosses straight during arm swing.
4. **Happened:** Added `"bend": "free"` to `arm_r` and `arm_l` in `run/map.json`; matches expectation. Next: re-run baseline `rig-pose retarget`.

## Entry 4

1. **Read:** `rig-pose --help` (`retarget`) and the `POSE_BEND_ONE_WAY` fix from Entry 3.
2. **Expect:** `npx rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --out run/before/motion.json --animation run --build run/before/build --report run/before/report.json` exits 0, prints green gate and landings, and writes `run/before/motion.json`, `run/before/report.json`, and `run/before/build/`.
3. **Chose / turned down:** Kept all optional leg/plant/reduce flags off for this first green run to establish a clean baseline measurement (`before`).
4. **Happened:** Exited 0, gated green, and wrote `run/before/motion.json`, `run/before/report.json`, and `run/before/build/`; matches expectation. Notable signals from the output: `SCALE-PAIR WARN` on shoulders (22.9% variation, outside both leg and hip bands), `FEET` jumps detected as `3–9, 13–19, ...` (20 spans, 2 per cycle), `lowest ankle vertical range 0.0376 leg lengths`, `no mesh folds`. Next: run `rigc build` (to capture build stdout for the grader) and `rigc render` at 30 fps with `--geometry`, `--folds`, and `--pass-through bottomwear:thigh_r,bottomwear:thigh_l`, then run `grade.py`.

## Entry 5

1. **Read:** `node_modules/rig-c/docs/AUTHORING.md` (`§0` `build` and `render` flags), `PROBLEM.md` ("What to do" step 2, Pass table), and `tools/grade.py` docstring (required inputs: `--build` from `rigc build` stdout, `--geometry`, `--folds`, `--passthrough` at sequence fps 30).
2. **Expect:** `npx rigc build` exits 0 and writes `run/before/build/` + `run/before/build.txt` with green gate summary; `npx rigc render --candidate run/before/build --animation run --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/before/render` exits 0 and writes `geometry.json`, `folds.json`, and `pass-through.json` under `run/before/render/run@30fps/`.
3. **Chose / turned down:** Rendered at 30 fps (`--fps 30`) rather than the 12 fps default because `grade.py` requires geometry at the sequence's own frame rate (30 fps) to align frames 1:1.
4. **Happened:** Exited 0; `rigc build` wrote green build and `run/before/build.txt`, and `rigc render` wrote 201 frames + `geometry.json` + `folds.json` (0 of 6 meshes fold) + `pass-through.json` (0 of 2 pairs pass through) to `run/before/render/run@30fps/`; matches expectation. Next: run `tools/grade.py --round R2` to inspect the baseline ("before") pass table.

## Entry 6

1. **Read:** `rig-pose --help` (`--plant-feet`, `--leg-scale`), `@rig-c/pose` `docs/REFERENCE.md` ("The legs: foreshortening and planted feet"), and the baseline `grade.py` output (4 FAILs: `support-foot` 0.0210, `two-feet` lift ratio 1.422, `slide` 0.00757, `airborne` lowest foot -0.0056 at frame 143).
2. **Expect:** Running `rig-pose retarget` with `--plant-feet --leg-scale 0.42,1.05` into `run/exp1/`, followed by `rigc build` and `rigc render --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l`, exits 0 with green gate, brings `support-foot` <= 0.01 and `slide` <= 0.005, brings `two-feet` lift ratio down from 1.422 toward 0.85–1.15, keeps `shin-scale` 5th percentile >= 0.42 (safely above 0.4 without float-rounding risk), and raises `airborne` lowest foot above +0.01.
3. **Chose / turned down:** Chose `--leg-scale 0.42,1.05` over `0.8,1.05` (the dance default would clamp shins at 0.8 and still exaggerate the flipped back-kick shin height) and over `0.40,1.05` (to leave margin above the exact `>= 0.4` shin-scale bar against world-matrix float error). Kept `--stance` off because the sequence has no two-foot frames (`two-foot frames: none in the sequence`).
4. **Happened:** Exited 0; `rigc build` green, `rigc render` wrote 201 frames with 0 folds and 0 pass-throughs, and `tools/grade.py --round R2` returned **PASS (15/15 rows)**: `support-foot` 0.0000, `two-feet` 1.069, `shin-scale` 0.420, `slide` 0.00003, `floor` 0.0000, `jitter` limbs 1.039x / trunk+head 1.000x, `folds` 0, `pass-through` 0, `loop` 0.0010 deg / 0.0000 L, `airborne` lowest +0.0456 L, `hip-vertical` 0.928, `hip-horizontal` 1.059, `rebound` 1.257, `hip-tilt` 1.000. Matches expectation! Two remaining quality diagnostics from `retarget.txt`: (1) `SCALE-PAIR WARN` on shoulders (22.9% variation, outside hip/leg bands) and (2) `SHEAR` up to 12.1°/13.7° on `leg_r1`/`leg_l1` (which also bumped limb jitter from 1.000x to 1.039x), with the tool explicitly recommending `"inherit": "noScale"` on `leg_r1` and `leg_l1`. Next: inspect rendered frames visually, then test hip-width scale + `"inherit": "noScale"` on `leg_r1`/`leg_l1` for `run/after/`.

## Entry 7

1. **Read:** `run/exp1/retarget.txt` (`SCALE-PAIR WARN` on shoulders 22.9% > 13.04%, `SCALE bands` outside both leg and hip bands; `SHEAR` lines recommending `"inherit": "noScale"` on `leg_r1` and `leg_l1` and noting `"onlyTranslation"` stops scale+rotation inheritance), and `inputs/rig/rig.json` (`foot_r`/`foot_l` already use `"inherit": "noRotationOrReflection"`).
2. **Expect:** Writing `run/after/rig.json` (copy of `inputs/rig/rig.json` with `"inherit": "noScale"` on `leg_r1`/`leg_l1` and `"inherit": "onlyTranslation"` on `foot_r`/`foot_l`) and `run/after/map.json` (switching `translate.scale` to `r_hip`→`l_hip` / `leg_r0`→`leg_l0`, variation 10.5% < 13.04%) creates both valid specs without modifying `inputs/`.
3. **Chose / turned down:** Chose to copy `rig.json` into `run/after/` rather than editing `inputs/rig/rig.json` in place (keeps `inputs/` untouched and keeps all outputs under `run/`). Chose hip-width scale over shoulder-width scale to eliminate `SCALE-PAIR WARN` and stay inside the `hip` scale band, while checking next whether `hip-vertical` remains comfortably inside 0.85–1.15.
4. **Happened:** Created `run/after/rig.json` (`leg_r1`/`leg_l1` `inherit: "noScale"`, `foot_r`/`foot_l` `inherit: "onlyTranslation"`) and `run/after/map.json` (hip-width scale); matches expectation. Next: retarget, build, render, and grade `run/after/`.

## Entry 8

1. **Read:** `rig-pose --help` (`--rig`, `--base-motion`, `--images`, `--plant-feet`, `--leg-scale`) and Entry 7's `run/after/rig.json` + `run/after/map.json`.
2. **Expect:** `rig-pose retarget` with `--rig run/after/rig.json --base-motion inputs/rig/motion.json --images inputs/rig/images --map run/after/map.json --plant-feet --leg-scale 0.42,1.05`, followed by `rigc build` and `rigc render --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l`, exits 0, clears `SCALE-PAIR WARN` (scale inside the hip band), drops `SHEAR` on `leg_r1`/`leg_l1`/`foot_r`/`foot_l` to 0°, improves limb jitter from 1.039x toward 1.000x, keeps `folds` = 0 and `pass-through` = 0, and passes all 15 rows of `tools/grade.py --round R2`.
3. **Chose / turned down:** Chose to keep `--leg-scale 0.42,1.05` and `--plant-feet` without `--reduce` or `--carry-idle` (`--reduce` is unnecessary while jitter is already ~1.00x and could risk slide/loop margin; `--carry-idle` repeats the 3.333s / 100-frame idle twice across 200 frames, putting cycle 1 and cycle 10 at different idle phases).
4. **Happened:** `WTF?:` Exited 0 and passed all 15 rows of `tools/grade.py --round R2` (`hip-horizontal` improved 1.059 → 1.006, `rebound` 1.257 → 1.202, `hip-vertical` 0.885, `SCALE-PAIR WARN` cleared with scale inside the `hip` band, and `SHEAR` on all 6 leg/foot bones dropped to 0.00° — removing the visible boot distortion in `f0006.png`), **but** limb jitter stayed at `1.039x` instead of dropping toward `1.000x`. Checking `geometry.json` and `motion.json` showed that while `world_angle(leg_r1) - world_angle(leg_r0)` matches the sequence 1.000x (28.82°/f² and 18.20°/f²), both the authored `rotate` keys and `P^-1 C` remain 1.05x/1.10x even under `inherit: "noScale"` because Spine's `noScale` still rotates along the parent's scaled axis before orthonormalising and `P^-1` still divides by the parent's non-uniform scale. Next: generate side-by-side evidence frames (`stick.mp4` | `before` | `after`) in `run/evidence/`.

## Entry 9

1. **Read:** `PROBLEM.md` ("What to do" step 2: "Put evidence frames, side by side with the stick-figure video, in `run/evidence/`", and "Run directory") and `ffprobe` metadata for `inputs/pose/stick.mp4` (960×1080, 30 fps, 200 frames).
2. **Expect:** Extracting 8 representative frames from cycle 0 of `inputs/pose/stick.mp4` (frames 0, 1, 3, 6, 10, 11, 13, 16 covering right stance/back-kick, push-off, right-to-left flight peak, left stance/back-kick, push-off, left-to-right flight peak) and compositing each side-by-side as `[stick.mp4 | before | after]` with frame labels writes 8 PNGs (`f0000_compare.png` … `f0016_compare.png`) plus an overview contact sheet `run/evidence/cycle0_sheet.png`.
3. **Chose / turned down:** Chose 3-panel `[stick | before | after]` composites on 8 key gait phases (plus a combined sheet) rather than dumping all 200 frames into `run/evidence/`, so the proctor can verify stance planting, back-kick shin length, boot unshearing, and airborne lift against the stick figure immediately.
4. **Happened:** `WTF?:` `ffmpeg` exited 8 with `Unrecognized option 'vsync'` (newer Homebrew ffmpeg dropped `-vsync` in favor of `-fps_mode` or `-frames:v 20`), so no evidence PNGs were written. Next: re-run using `-frames:v 20` without `-vsync`.

## Entry 10

1. **Read:** The `ffmpeg` error from Entry 9 (`Unrecognized option 'vsync'`).
2. **Expect:** Replacing `-vf select=lt(n,20) -vsync 0` with `-frames:v 20` extracts frames 0–19 of `inputs/pose/stick.mp4` cleanly and writes the 8 side-by-side PNGs (`f0000_compare.png` … `f0016_compare.png`) plus `run/evidence/cycle0_sheet.png`.
3. **Chose / turned down:** Used `-frames:v 20` instead of `-fps_mode passthrough` with `select` because `stick.mp4` is already constant 30 fps (200 frames = 6.667 s) and `-frames:v 20` directly outputs frames 0–19 in order.
4. **Happened:** Exited 0; wrote 8 side-by-side PNGs (`f0000_compare.png` … `f0016_compare.png`) and `run/evidence/cycle0_sheet.png` (2318×2224); matches expectation. Next: inspect `cycle0_sheet.png` visually and write `run/findings.md`, `run/report.md`, and `run/tools.md`.

## Entry 11

1. **Read:** `PROBLEM.md` ("Run directory", "What to do" step 4, "Answer when you finish"), `PROMPT.md` ("Last: what the tools were missing"), `run/before/` and `run/after/` grader outputs, `retarget.txt` logs, and `run/evidence/cycle0_sheet.png`.
2. **Expect:** Writing `run/findings.md`, `run/report.md`, and `run/tools.md` completes all required run documents with exact before/after figures, root causes, document references, and concrete tool gaps grounded in this session's journal and transcript.
3. **Chose / turned down:** Kept every figure directly from `grade.py` and `retarget.txt` output and limited `tools.md` strictly to the four friction points actually encountered during this sitting (no padding).
4. **Happened:** Wrote `run/findings.md`, `run/report.md`, and `run/tools.md` with exact measured figures from `before` and `after`; matches expectation. Next: run final `tools/grade.py --round R2`, clock `finished:` into `run/transcript.md`, and send the bridge reply.

## At the end

- **Where I guessed:**
  - `--leg-scale` lower bound `0.42` (upper bound `1.05` came from `rig-pose --help`'s documented range; the `0.4` floor came from `PROBLEM.md`'s `Shin scale >= 0.4` bar, and I added `+0.02` margin to avoid float-rounding risk at the exact `0.4` boundary — no doc specified a recommended shin-scale margin).
  - Switching `foot_r`/`foot_l` from `"noRotationOrReflection"` to `"onlyTranslation"` in `run/after/rig.json` (inferred from the `leg_r1`/`leg_l1` `SHEAR` hint mentioning `"onlyTranslation"` and from visual boot distortion in `f0006.png`, since the `foot_r`/`foot_l` `SHEAR` lines gave no fix hint).
- **What I could not find:**
  - The `rig-pose-map/1` JSON schema anywhere inside the installed `node_modules/@rig-c/pose/` directory (had to fetch `docs/REFERENCE.md` from `@rig-c/pose`'s public GitHub page).
  - Why `leg_r1`/`leg_l1` authored local rotations and `P^-1 C` remain 1.05x/1.10x sequence jitter even under `"inherit": "noScale"` (verified empirically from `geometry.json` and `motion.json`, not explained in the package docs).
