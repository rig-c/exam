# Journal — adv-r2-helium (gemini-helium-high), R2 run, 2026-12-30

## Entry 1

1. **Read:** `PROBLEM.md` ("What to do", "Pass table"), `inputs/rig/rig.json` (bone list and rest rotations), and `docs/REFERENCE.md` ("The map: `rig-pose-map/1`", fetched from github.com/rig-c/pose). `leg_r1` rest rotation is `0.179°` and `leg_l1` is `0.279°` (both under `0.5°`).
2. **Expect:** Writing `run/map.json` with `pelvis` (`hip`), `trunk` (`chest`), `head` (`head`), `arm_r`, `arm_l`, `leg_r` (`bend: "free"`), `leg_l` (`bend: "free"`), and `translate.scale` from `mid_hip→neck` / `hip→neck`, then running `rig-pose retarget` with default flags (`--animation run --build run/base/build --report run/base/report.json`) will exit 0, write `run/base/motion.json`, and produce a green build.
3. **Chose / turned down:** Included `pelvis` chain (`r_hip→l_hip` aiming `leg_r0>leg_l0`) and `bend: "free"` on both legs (avoiding `MAP_BEND_SIDE` from `< 0.5°` rest bends). Kept `translate.scale` on the trunk pair from REFERENCE.md's example as the baseline before testing flags or alternative scale pairs. Turned down passing `--plant-feet` / `--leg-scale` on the first run so we have a clean un-tuned baseline.
4. **Happened:** `WTF?:` `rig-pose retarget` refused with 2 `POSE_BEND_ONE_WAY` failures (`arm_r` r_elbow 130 frames worst `110.1°`, `arm_l` l_elbow 40 frames worst `-169.0°`) and wrote nothing; I only checked leg rest bends and forgot that front-facing elbows cross straight and need `"bend": "free"` too. Next: add `"bend": "free"` to `arm_r` and `arm_l` in `run/map.json` and re-run baseline retarget.

## Entry 2

1. **Read:** `rig-pose retarget` failure output from Entry 1 (`POSE_BEND_ONE_WAY: ... for front-facing material state "bend": "free" on chain "arm_r" ... and "arm_l"`).
2. **Expect:** Adding `"bend": "free"` to `arm_r` and `arm_l` in `run/map.json` and running baseline `rig-pose retarget` exits `0`, writes `run/base/motion.json`, `run/base/report.json`, and green `run/base/build`.
3. **Chose / turned down:** Put `"bend": "free"` on `arm_r` and `arm_l` instead of `--bends clamp`, because the footage is front-facing and elbows legitimately swing past 0° in 2D projection.
4. **Happened:** `rig-pose retarget` exited `0` and wrote `run/base/motion.json`, `run/base/report.json`, and `run/base/build/`. Notable readings: `SCALE 1.78104` (outside leg `1.21–1.60` and hip `0.98–1.02` bands), `FEET jumps` at `3–9, 13–19` (each cycle), `FOLD` on `bottomwear` (26 frames), `LAND` all ≤ `0.00127°`, `JITTER` all `1.00×`. Next: run `rigc build`, `rigc render --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l`, and `tools/grade.py --round R2` to record the full baseline table.

## Entry 3

1. **Read:** `PROBLEM.md` ("What to do" step 2, "Pass table") and `tools/grade.py` docstring (inputs required: `--geometry`, `--sequence`, `--report`, `--build`, `--folds`, `--passthrough`, `--map`, `--cycle 20`, `--trunk`).
2. **Expect:** `rigc build` exits `0` (green), `rigc render --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l` writes `geometry.json`, `folds.json`, and pass-through log, and `grade.py --round R2` prints all 15 rows with `gate`, `jitter`, and `airborne` passing and `support-foot`, `two-feet`, `slide`, `folds`, `pass-through`, `hip-vertical`, `hip-horizontal`, etc. failing or showing the exact baseline gaps.
3. **Chose / turned down:** Rendered `--fps 30` (matching the 30 fps sequence) with `--animation run` (Wait: `rigc render` renders all animations or can filter with `--animation`? Checking with `--animation run` via the render help or rendering `run/base/build` directly — wait, `motion.json` has `idle` and `run`, so `--animation run` avoids wasting time rendering `idle`). Also saved `rigc build` stdout to `run/base/build.log` for `grade.py --build`.
4. **Happened:** `rigc build` exited `0` (53 assertions: 21 measured, 0 failed), `rigc render` exited `0` (201 frames, `folds.json` reported 26 folded frames in `bottomwear`, `pass-through.json` reported 0 of 2 pairs). `grade.py --round R2` printed `RESULT FAIL (7 pass, 8 fail, 0 skip of 15 rows)`: PASS `gate`, `shin-scale` (`1.000`), `floor` (`0.0000`), `jitter` (`1.000x` / `1.000x`), `pass-through` (`0`), `loop` (`0.0009 deg`, `0.0000 leg`), `hip-tilt` (`1.000`, cov `+3.66e+03`); FAIL `support-foot` (`0.0368`), `two-feet` (`lift 1.422`), `slide` (`0.01029`), `folds` (`26`), `airborne` (`lowest -0.0069 at f143`), `hip-vertical` (`1.466`), `hip-horizontal` (`1.749`), `rebound` (`1.466`). Notice the three hip rows are all scaled up by `1.466x` / `1.749x` because `translate.scale` uses trunk (`1.78104`). Next: add `--plant-feet --leg-scale 0.4,1.05` (keeping `map.json` unchanged to isolate the flags).

## Entry 4

1. **Read:** `rig-pose retarget --help` (`--plant-feet`, `--leg-scale`) and baseline `grade.txt` / `retarget.log`. `leg_r1` min picture/straight is `0.0892`, `leg_l1` is `0.0940`, and `PROBLEM.md` sets `shin-scale` 5th percentile `>= 0.4`.
2. **Expect:** Running `rig-pose retarget` with `--plant-feet --leg-scale 0.4,1.05` (into `run/try1/`) exits `0`, fixes `support-foot` and `slide` and likely `airborne`, keeps `shin-scale >= 0.400`, while `hip-vertical`, `hip-horizontal`, and `rebound` may still fail from trunk `scale` `1.78104`, and `folds` will still show `bottomwear` folds.
3. **Chose / turned down:** Kept `map.json` unchanged (`translate.scale` still on trunk) and left `--stance` off (`two-feet` had no two-foot frames in the sequence anyway) to test `--plant-feet --leg-scale 0.4,1.05` in isolation. Chose `0.4` as min (matching `shin-scale` bar) and `1.05` as max (from `--help` default upper bound).
4. **Happened:** `rig-pose retarget` exited `0` (17 tracks). Lowest ankle vertical range outside jumps dropped to `0.0000 leg lengths`; `leg_r0` clamped 10 frames over 1.05 (asked `1.055`), `leg_r1` clamped 80 frames under 0.4, `leg_l1` clamped 50 frames under 0.4; `FOLD` dropped from `26` to `16` frames (`bottomwear`). Next: build, render (`--fps 30`), and grade `run/try1`.

## Entry 5

1. **Read:** `run/try1/retarget.log` and `tools/grade.py` (`--round R2`).
2. **Expect:** `rigc build` and `rigc render` exit `0`; `grade.py --round R2` passes `support-foot`, `slide`, `shin-scale`, `airborne` (or shows exact airborne/two-feet effects), while `folds` (`16`) and trunk-scaled `hip-vertical`/`hip-horizontal`/`rebound` remain failing.
3. **Chose / turned down:** Running full build+render+grade on `try1` so we know exact numbers for `--plant-feet --leg-scale 0.4,1.05` before changing `translate.scale` or fixing `bottomwear` physics.
4. **Happened:** `WTF?:` `grade.py` gave `RESULT FAIL (10 pass, 5 fail, 0 skip)`: `support-foot` (`0.0000`), `two-feet` (`lift 1.044`, `lowest 0.3741`), `slide` (`0.00003`), `airborne` (`lowest 0.0513 at f143`) all passed, and `jitter` stayed well under bar (`limbs 1.039x`, `trunk+head 1.000x`), **but** `shin-scale` failed at `0.400 (0.3999997511039518)` because passing `0.4` as the `--leg-scale` floor landed `2.5e-7` below `0.4` after matrix rounding, and `rebound` jumped from `1.466` to `1.929` (with `hip-vertical 1.460`, `hip-horizontal 1.712`, `folds 16`). Next: move `translate.scale` to the shoulders pair (`r_shoulder,l_shoulder` / `sleeve_r0,sleeve_l0`, ratio ~`1.076` vs trunk's `1.781`) and bump `--leg-scale` floor to `0.41` (`0.41,1.05`) in `run/try2`.

## Entry 6

1. **Read:** `docs/REFERENCE.md` ("The map: `rig-pose-map/1`": shoulder scale pair example) and `run/try1/grade.txt`. Ratios against `try1`: trunk `scale 1.78104` gave `hip-vertical 1.460`, `hip-horizontal 1.712`, `rebound 1.929`; shoulders ratio `152 / 141.2 ≈ 1.076` scales all three down by `~0.604x` into `[0.88, 1.03, 1.17]` (all inside their bars).
2. **Expect:** `run/try2` (with `translate.scale` on shoulders and `--plant-feet --leg-scale 0.41,1.05`) exits `0` and passes 14 of 15 rows — fixing `shin-scale`, `hip-vertical`, `hip-horizontal`, and `rebound` — leaving only `folds` (`bottomwear`). Note: `airborne` lowest foot (`0.0513` at f143) may drop slightly with lower scale or higher `0.41` min, so we will inspect it carefully.
3. **Chose / turned down:** Chose the shoulder pair (`r_shoulder,l_shoulder` / `sleeve_r0,sleeve_l0`) over hips (`ratio ~1.018`, which would drop `hip-vertical` to `~0.835`, below `0.85`) and over legs (`ratio ~1.213`, which would push `hip-horizontal` to `~1.19`, above `1.15`). Kept `run/map.json` updated to the shoulder pair. Bumped `--leg-scale` min from `0.4` to `0.41` to clear float rounding above `0.4`.
4. **Happened:** `WTF?:` `grade.py` gave `RESULT PASS (15 pass, 0 fail, 0 skip of 15 rows)` — I expected `folds` to stay failing until we tuned the skirt physics, **but** reducing `translate.scale` from `1.78104` to `1.07585` reduced the hip swing enough that `bottomwear` dropped all the way to `0` folded frames on its own. Every single R1 and R2 row passed cleanly: `support-foot 0.0000`, `two-feet lift 1.063 (lowest 0.3696)`, `shin-scale 0.410`, `slide 0.00003`, `floor 0.0000`, `jitter 1.039x / 1.000x`, `folds 0`, `pass-through 0`, `loop 0.0010 deg / 0.0000 leg`, `airborne lowest 0.0456 at f199`, `hip-vertical 0.928`, `hip-horizontal 1.059`, `rebound 1.257`, `hip-tilt 1.000 (cov +3.66e+03)`. Next: check `try2/retarget.log`, inspect `bottomwear` margin/visual evidence frames beside `stick.mp4`, and produce the clean final `run/after/` build, render, and grader run.

## Entry 7

1. **Read:** `PROBLEM.md` ("Run directory": `after/` motion · build · render, `evidence/` side by side with the stick-figure video) and `run/try2/grade.txt` (15/15 PASS).
2. **Expect:** Re-running the winning `rig-pose retarget` → `rigc build` → `rigc render` → `grade.py` cleanly into `run/after/` yields identical `RESULT PASS (15 pass, 0 fail, 0 skip of 15 rows)` with `report.json` and `retarget.json` referencing `run/map.json` and `run/after/`; extracting key frames of `inputs/pose/stick.mp4` beside `run/after/render/run@30fps/fXXXX.png` produces readable side-by-side PNGs in `run/evidence/`.
3. **Chose / turned down:** Re-ran directly into `run/after/` instead of renaming `run/try2/` so every recorded path in `retarget.json` and `report.json` matches the final location. Left `inputs/rig/rig.json` untouched (no `noScale` edit) because every graded row passes cleanly without altering the source rig; we will inspect `evidence/` visually and note `SHEAR` in `findings.md` and `report.md`.
4. **Happened:** `run/after/` completed with identical `RESULT PASS (15 pass, 0 fail, 0 skip of 15 rows)`. Next: generate side-by-side evidence PNGs in `run/evidence/` comparing `inputs/pose/stick.mp4` frames against `run/after/render/run@30fps/`, remove the temporary 200-frame dump, and visually inspect the sheets.

## Entry 8

1. **Read:** `PROBLEM.md` ("What to do" step 2: "Put evidence frames, side by side with the stick-figure video, in `run/evidence/`.") and `run/after/grade.txt` (key frames: 0, 2, 4, 7, 10, 12, 14, 17, 19 for cycle 0; 143 for min shin/baseline air fail; 199 for after lowest airborne foot).
2. **Expect:** Python/PIL writes `run/evidence/cycle0_sheet.png` and individual side-by-side PNGs (`f0000_r_stance.png`, `f0007_air_r_to_l.png`, `f0010_l_stance.png`, `f0017_air_l_to_r.png`, `f0143_shin_min.png`, `f0199_air_lowest.png`), matching `stick.mp4` frame index `i` (file `s{i+1:04d}.png`) against render `f{i:04d}.png`, and cleans up `run/evidence/stick_tmp/`.
3. **Chose / turned down:** Built side-by-side composites with PIL at uniform height (`384 px` per frame) instead of keeping 960×1080 raw frames so the images are light, labelled clearly, and easy to inspect. Included baseline vs after for frame 31 (`folds` in baseline, clean in after) as an extra comparison PNG.
4. **Happened:** All 8 evidence PNGs were written and `stick_tmp/` removed. Visually inspected `cycle0_sheet.png`, `f0007_air_r_to_l.png`, `f0143_shin_min.png`, and `f0031_base_vs_after_fold.png`: the pose tracks `stick.mp4` cleanly through stance and airborne frames; at frame 143 the lifted left foot is noticeably squashed/sheared by inherited `scalex` (matching the `SHEAR` reading of `37.49°`). Note: PIL's default font rendered em-dash as a box in individual image headers (minor label cosmetic issue).

## At the end

- **Where I guessed:**
  - Initially picked `0.4` as `--leg-scale` min directly from the `shin-scale` bar (`>= 0.4`), then bumped to `0.41` after `0.3999997511039518` failed the strict `>= 0.4` check — a safer value than guessing `0.4001`, though no doc told me the matrix-rounding margin needed.
  - Chose `1.05` as `--leg-scale` max from `rig-pose retarget --help`'s example (`0.8,1.05`).
- **What I could not find:**
  - `node_modules/@rig-c/pose/docs/REFERENCE.md` is not packed inside the npm tarball (I had to fetch it from its public GitHub raw URL).
  - No single `retarget` line reports which `translate.scale` pair satisfies `hip-vertical`, `hip-horizontal`, and `rebound` simultaneously when trunk, leg, and hip proportions all differ.
