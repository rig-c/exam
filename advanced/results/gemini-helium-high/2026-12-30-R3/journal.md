# Journal — gemini-helium-high, adv-2026-12-30-R3 (dance), 2026-12-30

Note on clock: `PROBLEM.md`, `PROMPT.md`, and `JOURNAL.md` were read before `date -u` was run; `started:` in `run/transcript.md` is the actual `date -u` output right after reading them.

## Entry 1

1. **Read:** `PROMPT.md` ("Set up"): `package.json` pins `rig-c` 3.14.0, `@rig-c/pose` 1.7.0, `@rig-c/parts` 2.81.2; instructs running `npm install`.
2. **Expect:** `npm install` exits 0 and creates `node_modules/` with `rig-c`, `@rig-c/pose`, `@rig-c/parts` and their CLI binaries/docs.
3. **Chose / turned down:** Run `npm install` directly rather than `bun install`, because `package-lock.json` is already present in the package directory.
4. **Happened:** Exited 0 in 20s; added 7 packages (`rig-c` 3.14.0, `@rig-c/pose` 1.7.0, `@rig-c/parts` 2.81.2), 0 vulnerabilities. Matched expectations. Next: read `@rig-c/pose` README and `rig-c` CLI/AUTHORING docs to plan the map and retarget command.

## Entry 2

1. **Read:** `@rig-c/pose` v1.7.0 `docs/REFERENCE.md` (`## The map: rig-pose-map/1` and `face`), `inputs/rig/rig.json` (bones, `yaw`/`pitch` sliders, `constraints`), and `PROBLEM.md` ("The situation" and "Pass table").
2. **Expect:** Writing `run/map.json` with `pelvis` (`hip`), `trunk` (`chest`), `head` (`head` via `eye_r>eye_l`), `arm_r`/`arm_l`/`leg_r`/`leg_l` (`bend: "free"`), `translate.scale` on shoulders (`r_shoulder`–`l_shoulder` to `sleeve_r0`–`sleeve_l0`), and `face` sliders (`yaw`, `pitch`) will be accepted by `rig-pose retarget` as valid `rig-pose-map/1`.
3. **Chose / turned down:** Start with a clean baseline using shoulder scale, no `alternates`, and `--plant-feet --camera`, turning down premature tuning of `--leg-scale`, `--stance`, or physics so that the baseline "before" table reflects the raw retarget behaviour.
4. **Happened:** Wrote `run/map.json` cleanly with 7 chains (`pelvis`, `trunk`, `head`, `arm_r`, `arm_l`, `leg_r`, `leg_l`), shoulder `translate.scale`, and `face` sliders (`yaw`, `pitch`). Matched expectations. Next: run baseline `rig-pose retarget` with `--plant-feet --camera`.

## Entry 3

1. **Read:** `node_modules/@rig-c/pose/README.md` (`rig-pose retarget`), `rig-pose retarget --help`, and `PROBLEM.md` ("What to do" step 1 & "Hand in when you finish").
2. **Expect:** `rig-pose retarget` exits 0, writes `run/before/motion.json`, `run/before/report.json`, `run/before/camera.json`, and builds `run/before/build/`.
3. **Chose / turned down:** Run with `--plant-feet --camera` and without `--leg-scale`, `--stance`, `--reduce`, or `--carry-idle` to capture the unmodified baseline before fixing individual pass-table rows.
4. **Happened:** Exited 0 in 25s. Gate green (`53 assertions: 24 measured (24 passed, 0 failed)`), all landings within tolerance, `no mesh folds`, wrote `run/before/motion.json`, `run/before/report.json`, `run/before/camera.json`, and `run/before/build/`. Notably, `JITTER` printed `head` at `1.28×` sequence (likely related to nod coupling or `neck`?), and `POSTURE hip tilt range` read `1.000` (54.8°). Next: run `rigc build`, `rigc render --geometry --folds --pass-through`, and `tools/grade.py --round R3` on the baseline.

## Entry 4

1. **Read:** `PROBLEM.md` ("What to do" step 2 & "Pass table"), `rigc render --help`, and `tools/grade.py` CLI options (`--round R3`, `--trunk`).
2. **Expect:** `rigc build` prints green summary to `run/before/build.stdout`; `rigc render --fps 24 --geometry --folds --pass-through ...` writes `geometry.json`, `folds.json`, and `pass-through.json` (or stdout) under `run/before/render/`; `grade.py --round R3` runs and reports exact before-table figures (expecting failures on `two-feet`, `jitter`, and possibly hip rows/pass-through).
3. **Chose / turned down:** Pass `--trunk hip,chest,head` to `grade.py` (all trunk/head bones keyed by the map) and omit `--cycle` as `grade.py --help` specifies for R3.
4. **Happened:** `RESULT FAIL (9 pass, 5 fail, 0 skip of 14 rows)`. Failures: `support-foot` (0.0626 at f219 > 0.01), `two-feet` (0.0873 at f153; 2/35 lifted within 0.01; ratio 0.217), `floor` (spread 0.0231 > 0.01), `hip-vertical` (0.265 vs 0.85–1.15), `rebound` (1.456 vs 0.7–1.43). Surprisingly, `folds` (0), `pass-through` (0/313), `airborne` (3 exact spans: 88–91, 179–181, 267–269), `jitter` (1.000/1.060), `hip-horizontal` (1.112), and `hip-tilt` (1.000) all passed on the first run. Next: inspect why frame 219/153/279 failed and test `--leg-scale` (matching the sequence's observed leg segment ratios) and `--stance`.

## Entry 5

1. **Read:** `run/before/retarget.log` (`FEET segment` lines: `leg_r0` 0.8025–1.0976, `leg_r1` 0.6834–1.0681, `leg_l0` 0.8023–1.0082, `leg_l1` 0.6939–1.0832), `rig-pose retarget --help` (`--leg-scale`), and diagnostic output for baseline frames 153, 219, 279.
2. **Expect:** Adding `--leg-scale 0.65,1.10` lets each thigh and shin foreshorten to its actual picture length ÷ 95th-percentile straight length with no clamping, eliminating the false foot drift/lift caused by rigid legs and moving `support-foot`, `two-feet`, `floor`, `hip-vertical`, and `rebound` close to or inside their pass bars (while keeping `shin-scale` p05 ≥ 0.4 since min shin ratio is 0.683).
3. **Chose / turned down:** Keep `--stance` off on this pass to isolate the effect of `--leg-scale` alone, and keep `run/map.json` unchanged first (shoulder scale + `face` sliders). Turned down `0.8,1.05` (the `--help` dance example) because `FEET segment` explicitly warns to read the minimum (`0.6834`) and max (`1.0976`) first.
4. **Happened:** `RESULT FAIL (12 pass, 2 fail, 0 skip of 14 rows)` — `floor` (0.0079), `hip-vertical` (1.049), `hip-horizontal` (1.040), `rebound` (1.334), and `two-feet` lifted frames (0/35 planted, ratio 0.933) all passed. Only `support-foot` (0.0308 at f251) and `two-feet` two-foot frames (0.0308 at f251) still fail. Matched expectations closely. Next: inspect frame 251 and the `retarget.log` floor/leg-scale lines, then add `--stance` safely between the two-foot band (0.02 Ls ≈ 0.0237 median legs) and the lifted-foot band (0.04 Ls ≈ 0.0473 median legs).

## Entry 6

1. **Read:** `rig-pose retarget --help` (`--stance`: unit is FEET's median leg length hip → ankle; keep below the lifted-foot threshold), `PROBLEM.md` ("Pass table", `Two feet`: two-foot ≤ 0.02 Ls, lifted > 0.04 Ls), and Entry 5's `grade.txt` (`f251` diff 0.0308).
2. **Expect:** `--stance 0.035` (≈ 21.4 px, between 0.02 Ls = 14.45 px and 0.04 Ls = 28.90 px) pins the free foot on two-foot frames (including f251) without planting any lifted frame, turning both `support-foot` and `two-feet` PASS for 14/14.
3. **Chose / turned down:** Choose `0.035` rather than `0.07` (the `--help` example) because `0.07` median legs = 42.8 px = 0.059 Ls, which would plant every lifted frame (max ankle diff is 0.058 Ls) and fail the lifted-foot check.
4. **Happened:** `RESULT PASS (14 pass, 0 fail, 0 skip of 14 rows)`. `support-foot` dropped from 0.0308 → `0.0000` (f266), `two-feet` two-foot max dropped from 0.0308 → `0.0000` (f234), `floor` spread dropped from 0.0079 → `0.0000`, and lifted frames stayed intact at `0/35` planted with median ratio `0.933`. Matched expectations completely. Next: inspect `retarget.log` (`STANCE`, `FACE`, `NOD`), verify visually with side-by-side frames in `run/evidence/`, and check whether `head` nod coupling (`1.28×` jitter) or anything visual needs attention.

## Entry 7

1. **Read:** Side-by-side evidence frames (`run/evidence/f0153_two_feet_fix.png`, `f0219_support_fix.png`, `f0251_stance_fix.png`, `f0179_jump2_179-181.png`, `f0268_jump3_267-269.png`), `run/evidence/inspect_setup_legs.png`, and pixel-match measurement of `shin_r.png`/`shin_l.png` inside `shins.png` (`mean_diff = 0.000`, `dx = -53.00 px` for `shin_r`, `+54.00 px` for `shin_l`).
2. **Expect:** Copying `inputs/rig/rig.json` to `run/after/rig.json` and updating `shin_r` attachment `(x, y)` to `(115.681687, -5.652955)` and `shin_l` to `(115.658470, 5.383082)` puts both shins back under their thighs and directly above their shoes, eliminating the floating/crossed-shin defect while keeping all 14 pass-table rows green (we must re-run `retarget`, `build`, `render --geometry --folds --pass-through`, and `grade.py` to verify).
3. **Chose / turned down:** Edit a copy at `run/after/rig.json` (leaving `inputs/rig/rig.json` untouched as the original input) as permitted by `PROBLEM.md` ("You may change the retarget flags, the map, the rig spec and the physics values. Rebuild whatever you change."). Turned down altering `thigh_*` or `shoe_*` because their setup world centres already sit cleanly on their bones.
4. **Happened:** `retarget`, `build`, `render` all exited 0; `grade.py --round R3` stayed `RESULT PASS (14 pass, 0 fail, 0 skip of 14 rows)`, including `folds: 0` and `pass-through: 0/313` on all 4 pairs. Next: regenerate the side-by-side evidence frames in `run/evidence/` and visually inspect them to confirm the shins now connect cleanly to thighs and shoes.

Visual check (after Entry 7): Regenerated all 11 side-by-side frames plus `run/evidence/compare_before_after_f0219.png` and read every image with `read_file`. Both shins now align seamlessly between thighs and shoes on every frame inspected (`0`, `63`, `89`, `130`, `153`, `179`, `219`, `251`, `268`, `279`, `312`).

## At the end

- **Where I guessed:**
  - `--leg-scale 0.65,1.10`: bounds chosen with a small margin outside the exact measured `FEET segment` range `0.6834–1.0976` (`0.68,1.10` would have been tighter without guessing a margin).
  - `--stance 0.035`: chosen as the approximate midpoint between the grader's two-foot threshold (`0.02 Ls ≈ 0.0237` median legs) and lifted-foot threshold (`0.04 Ls ≈ 0.0473` median legs); the docs did not specify the exact midpoint formula.
  - `shin_r`/`shin_l` pixel correction verified by exact template match (`mean_diff = 0.000`, no guess).
- **What I could not find:**
  - In the installed `@rig-c/pose` npm package, `docs/REFERENCE.md` is not bundled on disk; I had to fetch `v1.7.0/docs/REFERENCE.md` from the package's public GitHub repository to read the `rig-pose-map/1` and `face` schema.
  - No `rigc` command or assertion flagged that `shin_r` and `shin_l` in `inputs/rig/rig.json` were still centred on the pre-split `shins.png` (`worldX = 0.0`) instead of on `leg_r1` and `leg_l1`.
