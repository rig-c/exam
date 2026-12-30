# Journal — gemini-4-carbon-medium, Advanced R1 (walk), 2026-12-30

## Entry 1

1. **Read:** `PROBLEM.md` ("Tools": "`package.json` pins the versions. Run `npm install` or `bun install`.") and `package.json` (`rig-c@3.14.0`, `@rig-c/pose@1.7.0`, `@rig-c/parts@2.81.2`).
2. **Expect:** `npm install` exits with code 0 and installs `rig-c`, `@rig-c/pose`, and `@rig-c/parts` into `node_modules/` with `npx rigc` and `npx rig-pose` executables available under `node_modules/.bin/`.
3. **Chose / turned down:** Chose `npm install` over `bun install` because `package-lock.json` is shipped in the package directory alongside `package.json`.
4. **Happened:** `npm install` exited with code 0 (`added 7 packages, and audited 8 packages in 43s`, `found 0 vulnerabilities`) and linked `rigc`, `rig-pose`, `rig-parts`, and `spine-parts` into `node_modules/.bin/`. Next: read the installed package documentation and inspect `inputs/` before writing `map.json`.

## Entry 2

1. **Read:** `@rig-c/pose` public `docs/REFERENCE.md` ("The map: `rig-pose-map/1`"), `inputs/rig/rig.json` (`bones`), and `inputs/rig/config.json` (`limbs`).
2. **Expect:** Writing `run/map.json` creates a valid `rig-pose-map/1` JSON file mapping `trunk` (`chest`, `mid_hip -> neck`, `aim: ["neck"]`), `head` (`head`, `r_eye -> l_eye`, `aim: ["eye_r>eye_l"]`), `arm_r` (`sleeve_r0, sleeve_r1`), `arm_l` (`sleeve_l0, sleeve_l1`), `leg_r` (`leg_r0, leg_r1`), and `leg_l` (`leg_l0, leg_l1`) with `"bend": "free"` on all four limbs (since front-facing limbs cross and `leg_r1`/`leg_l1` rest rotations are `0.18°`/`0.28° < 0.5°`), excluding unkeyed `foot_r`/`foot_l`, and translating `hip` from `mid_hip` scaled by `r_shoulder -> l_shoulder` against `sleeve_r0 -> sleeve_l0`.
3. **Chose / turned down:** Chose `aim: ["neck"]` without `reach: true` on `trunk` because `chest` sits halfway (`180 / 360 = 0.50`) up `hip -> neck` (above the `0.20` `REACH_ORIGIN` lever warning that doubles trunk jitter), and chose shoulder width (`sleeve_r0` to `sleeve_l0`, `152` units) over `hip -> neck` (`360` units) for `translate.scale` because `hip -> neck` on this character is `1.72x` the pose's trunk while shoulders (`~1.10x`) sit between the hip-width (`~0.98x`) and leg-length (`~1.18x`) ratios.
4. **Happened:** Wrote `run/map.json` (6 chains, 10 mapped bones, `hip` translated from `mid_hip`). Next: run baseline `rig-pose retarget` into `run/before/` to put the sequence on the rig and read its diagnostic lines.

## Entry 3

1. **Read:** `PROBLEM.md` ("What to do" item 1: "Put it on: retarget the sequence onto the rig with `rig-pose retarget`... The gate must be green.") and `rig-pose retarget --help` (`--rig`, `--map`, `--sequence`, `--animation`, `--out`, `--report`, `--build`).
2. **Expect:** `npx rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --animation walk --out run/before/motion.json --report run/before/report.json --build run/before/build` exits 0 with a green gate and all mapped bones landing within `0.01°` / `0.01` units, prints `SCALE`, `TRAVEL` (`--plant-feet` off), `FEET` segment ratios, `JITTER` ratios near `1.0x`, and `FOLD` readings, and writes `run/before/motion.json`, `run/before/report.json`, and `run/before/build/`.
3. **Chose / turned down:** Chose an unflagged baseline `retarget` first (turning down `--plant-feet`, `--leg-scale`, and `--stance` on the initial pass) so we can measure the true "before" figures required by `PROBLEM.md` and read the `FEET` segment min/median/max ratios before choosing `--leg-scale` and `--stance` values; chose `--rig inputs/rig` (directory) over `inputs/rig/rig.json` so `motion.json` is read too.
4. **Happened:** WTF?: The command exited 0 with a green gate (`53 assertions: 21 measured (21 passed, 0 failed)`), 11/11 landings, `1.00x` jitter on all 10 bones, and `FOLD: no mesh folds`, and wrote `run/before/{motion.json,report.json,build/}`, but `SCALE` printed `outside both bands: scale.factor 1.05348 sizes the figure as neither its legs nor its hips do` — I misread "between the hip and leg ratios" as safe, whereas `1.05348` sits in the gap between the hip band (`0.98453–1.02835`) and the leg band (`1.13419–1.23535`), and `FEET` revealed `leg_r1` foreshortens down to `0.4511` of straight length with unplanted lowest-ankle vertical range `0.0600` leg lengths and support horizontal drift `0.1153` leg lengths.

## Entry 4

1. **Read:** `PROBLEM.md` ("Pass table": "the build output = the standard output of the last `rigc build` (not retarget's output)") and `rigc --help` (`rigc build --rig <path> --motion <path> --out <dir> [--images <dir>]`).
2. **Expect:** `npx rigc build --rig inputs/rig/rig.json --motion run/before/motion.json --images inputs/rig/images --out run/before/rigc-build` exits 0, writes `skeleton.json`, `skeleton.atlas`, and `skeleton.model.json` into `run/before/rigc-build/`, and emits the `53 assertions: 21 measured (21 passed, 0 failed)` summary line captured to `run/before/build.txt` for `tools/grade.py --build`.
3. **Chose / turned down:** Chose writing to `run/before/rigc-build` and saving stdout to `run/before/build.txt` instead of overwriting `run/before/build` (so `retarget.json` from Entry 3 stays intact) or passing `retarget`'s stdout to `grade.py` (which `PROBLEM.md` explicitly forbids).
4. **Happened:** Exited 0, wrote `skeleton.json`, `skeleton.atlas`, and `skeleton.model.json` into `run/before/rigc-build/`, and recorded `53 assertions: 21 measured (21 passed, 0 failed)` in `run/before/build.txt`, matching Entry 4 line 2. Next: render `walk` at 30 fps with `--geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l`.

## Entry 5

1. **Read:** `PROBLEM.md` ("What to do" item 2 and "Pass table": `rigc render --geometry`, `--folds` with physics on, `--pass-through bottomwear:thigh_r,bottomwear:thigh_l`), `tools/grade.py` (`derive_alignment`: render at `--fps 30` to match the 30 fps sequence), and `rigc render --help`.
2. **Expect:** `npx rigc render --candidate run/before/rigc-build --animation walk --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/before/render` exits 0 with physics on by default, writes `geometry.json`, `folds.json`, `pass-through.json`, `contact.png`, and frame PNGs under `run/before/render/walk@30fps/`, reports 0 folded frames, and reports whether `bottomwear` passes through `thigh_r` or `thigh_l` on any frame.
3. **Chose / turned down:** Chose `--fps 30` over the default `12` fps because `grade.py` refuses unaligned frame rates, and kept `--physics` at its default `on` (turning down `--physics off` because the `Folds` bar requires physics on).
4. **Happened:** Exited 0, rendered 225 frames (`158x256px` at 30 fps) with 44 physics constraints stepped into `run/before/render/walk@30fps/`, writing `geometry.json`, `folds.json` (`0 of 6 mesh(es) fold`), and `pass-through.json` (`0 of 2 pair(s) pass through` on `bottomwear:thigh_r` and `bottomwear:thigh_l`), matching line 2. Next: run `tools/grade.py --round R1` on the baseline output to record the exact "before" pass table.

## Entry 6

1. **Read:** `PROBLEM.md` ("Pass table") and `tools/grade.py` (`main` flags: `--round R1 --geometry ... --sequence ... --report ... --build ... --folds ... --passthrough ... --map ... --cycle 32 --feet foot_l,foot_r --hip hip --trunk chest,head`).
2. **Expect:** `python3 tools/grade.py --round R1 ... > run/before/grade.txt` exits with code 1 (`RESULT FAIL`): `Gate`, `Shin scale` (`1.000`), `Floor` (`~0.0000`), `Jitter` (`~1.000x`), `Folds` (`0`), `Pass-through` (`0`), and `Loop` (`~0`) will PASS (7 rows), while `Support foot` (unplanted range `0.0600` leg lengths -> max deviation `~0.03 > 0.01`), `Two feet` (unscaled shins prevent the foreshortened swing leg from lifting), and `Slide` (unplanted support foot) will FAIL (3 rows).
3. **Chose / turned down:** Chose `--trunk chest,head` because `chest` and `head` are the two keyed non-limb bones in `run/map.json`, and `--cycle 32` as stated in `PROBLEM.md` ("one cycle, 32 frames, ×7").
4. **Happened:** Exited with code 1 (`RESULT FAIL (7 pass, 3 fail, 0 skip of 10 rows)`), matching line 2: `Gate`, `Shin scale` (`1.000`), `Floor` (`0.0000`), `Jitter` (`1.000x` limbs, `1.000x` trunk+head), `Folds` (`0`), `Pass-through` (`0`), and `Loop` (`0.0000 deg`, `0.0000 leg lengths`) passed; `Support foot` (`0.0330 > 0.01` at frame 183), `Two feet` (`168/168` lifted frames within `0.01` of support foot, median lift ratio `-0.010` vs `0.85-1.15`), and `Slide` (`0.00552 > 0.005` at frame `104->105`) failed. Next: write `run/after/map.json` fixing `translate.scale` to the hip pair and retarget with `--plant-feet`, `--leg-scale`, and `--stance`.

## Entry 7

1. **Read:** Entry 3's `SCALE` message (`outside both bands: scale.factor 1.05348 sizes the figure as neither its legs nor its hips do — "translate" "scale" r_shoulder → l_shoulder is proportioned unlike the rig; a pair on the legs or hips reads inside a band`) and `docs/REFERENCE.md` ("The map: `rig-pose-map/1`" — `translate.scale`).
2. **Expect:** Writing `run/after/map.json` with `translate.scale` set to `{"pose": ["r_hip", "l_hip"], "rig": ["leg_r0", "leg_l0"]}` (keeping the 6 chains unchanged) produces a valid `rig-pose-map/1` file while preserving `run/map.json` intact for `run/before/report.json`'s `inputs.map.sha256`.
3. **Chose / turned down:** Chose `r_hip -> l_hip` / `leg_r0 -> leg_l0` (`84` rig units, hip band `0.98453–1.02835`) over a single leg pair (`r_hip -> r_ankle`) because each leg foreshortens during its swing phase (exceeding the `13.04%` `SCALE-PAIR WARN` spread), whereas the frontal walk's hip width stays steady (`yaw` within `13°`); wrote to `run/after/map.json` instead of overwriting `run/map.json` so the baseline report's SHA-256 binding stays valid.
4. **Happened:** Wrote `run/after/map.json` with `translate.scale` on `r_hip -> l_hip` / `leg_r0 -> leg_l0`. Next: run `rig-pose retarget` with `--plant-feet`, `--leg-scale 0.45,1.02`, and `--stance 0.025`.

## Entry 8

1. **Read:** `docs/REFERENCE.md` ("The legs: foreshortening and planted feet" — `--leg-scale`, `--plant-feet`, `--stance`), Entry 3's `FEET` segment ratios (`leg_r1` min `0.4511`, max `1.0089`; `FEET` leg lengths `r 392.8px, l 405.4px`), and `PROBLEM.md` ("Pass table": `Support foot <= 0.01`, `Two feet` two-foot `<= 0.02` / lifted `> 0.04` with lift ratio `0.85–1.15`, `Shin scale >= 0.4`, `Slide <= 0.005`).
2. **Expect:** `npx rig-pose retarget --rig inputs/rig --map run/after/map.json --sequence inputs/pose/sequence.json --animation walk --plant-feet --leg-scale 0.45,1.02 --stance 0.025 --out run/after/motion.json --report run/after/report.json --build run/after/retarget-build` exits 0 with a green gate and all aim, scale, origin, and ankle landings passing, prints `SCALE` inside the hip band, `LEG-SCALE` with 0 clamped frames, `FEET` planted on one floor with in-place loop closure, `STANCE` planting two-foot spans while keeping lifted runs unplanted, and `SHEAR` reporting non-zero shear/squash on `leg_r1`/`leg_l1`/`foot_r`/`foot_l` because `leg_r1`/`leg_l1` inherit `normal` and `foot_r`/`foot_l` inherit `noRotationOrReflection` under scaled parents.
3. **Chose / turned down:** Chose `--leg-scale 0.45,1.02` over the README dance example `0.8,1.05` because Entry 3 measured `leg_r1` down to `0.4511` (`0.8` would clamp the lifted right shin and fail `Two feet`, while `0.45 >= 0.4` satisfies `Shin scale`); chose `--stance 0.025` (`~10 px`, above the `0.02 Ls = 8.53 px` two-foot band and well below the `0.04 Ls = 17.07 px` lifted-foot threshold) over `0.07` (which `REFERENCE.md` warns would plant a walk's lifted feet).
4. **Happened:** WTF?: Exited 0 with a green gate, 17/17 landings, `SCALE` inside the hip band (`1.02835`), 0 clamped frames on `LEG-SCALE`, `0.0000` leg-length lowest-ankle range on `FEET`, `0.95x–1.00x` jitter, and 0 mesh folds as expected, but `SHEAR` printed a self-contradictory diagnostic on `foot_r` (`art sheared up to 13.35° (frame 165); world x axis 0.992 … 1.000, y axis 0.467 … 1.009 ... bone "foot_r" inherits "noRotationOrReflection", so the shear is not carried from "leg_r1"`) and `foot_l` (`9.03°`, `y axis 0.739`) — `noRotationOrReflection` still inherits non-uniform scale from `leg_r1`/`leg_l1`, squashing and shearing the shoe even though the message claims the shear is not carried. Next: run `rigc build`, `rigc render`, and `grade.py` to measure all 10 rows before deciding on rig-spec `inherit` and physics fixes.

## Entry 9

1. **Read:** `PROBLEM.md` ("Pass table": `the build output = the standard output of the last rigc build (not retarget's output)`) and `rigc --help`.
2. **Expect:** `npx rigc build --rig inputs/rig/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build > run/after/build.txt` exits 0, writes `skeleton.json`, `skeleton.atlas`, and `skeleton.model.json` into `run/after/build/`, and records `53 assertions: 21 measured (21 passed, 0 failed)` in `run/after/build.txt`.
3. **Chose / turned down:** Chose `run/after/build` for the `rigc build` output directory (matching `PROBLEM.md`'s `after/ (motion · build · render)` layout) instead of reusing `run/after/retarget-build`.
4. **Happened:** Exited 0, wrote `skeleton.json`, `skeleton.atlas`, and `skeleton.model.json` into `run/after/build/`, and recorded `53 assertions: 21 measured (21 passed, 0 failed)` in `run/after/build.txt`, matching line 2. Next: render `walk` at 30 fps with `--geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l` into `run/after/render`.

## Entry 10

1. **Read:** `PROBLEM.md` ("Pass table": `--geometry`, `--folds` with physics on, `--pass-through bottomwear:thigh_r,bottomwear:thigh_l`) and `rigc render --help`.
2. **Expect:** `npx rigc render --candidate run/after/build --animation walk --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/after/render` exits 0, steps 44 physics constraints over 225 frames at 30 fps, writes `geometry.json`, `folds.json` (`0 of 6 mesh(es) fold`), and `pass-through.json` (`0 of 2 pair(s) pass through`), plus PNG frames and `contact.png` under `run/after/render/walk@30fps/`.
3. **Chose / turned down:** Chose rendering with physics on (`--physics on`, default) at `--fps 30` so `grade.py` can read all 10 R1 rows on aligned 30 fps frames.
4. **Happened:** Exited 0, rendered 225 frames (`159x256px` at 30 fps) with 44 physics constraints stepped, writing `geometry.json`, `folds.json` (`0 of 6 mesh(es) fold`), and `pass-through.json` (`0 of 2 pair(s) pass through`), matching line 2. Next: run `tools/grade.py --round R1` on `run/after/` to check all 10 rows.

## Entry 11

1. **Read:** `PROBLEM.md` ("Pass table") and `tools/grade.py` (`--round R1 --geometry ... --sequence ... --report ... --build ... --folds ... --passthrough ... --map ... --cycle 32 --feet foot_l,foot_r --hip hip --trunk chest,head`).
2. **Expect:** `python3 tools/grade.py --round R1 ... > run/after/grade.txt` exits with code 0 (`RESULT PASS (10 pass, 0 fail, 0 skip of 10 rows)`), with `Support foot <= 0.01`, `Two feet` two-foot `<= 0.02` and lifted ratio in `0.85-1.15`, `Shin scale >= 0.4`, `Slide <= 0.005`, `Floor <= 0.01`, `Jitter <= 1.1`, `Folds == 0`, `Pass-through == 0`, and `Loop <= 1.0 deg` and `<= 0.01` leg lengths.
3. **Chose / turned down:** Chose grading this `inputs/rig` build before touching `rig.json` so we isolate the effect of the retarget flags and map scale fix first.
4. **Happened:** Exited 0 with `RESULT PASS (10 pass, 0 fail, 0 skip of 10 rows)`, matching line 2: `Support foot` dropped `0.0330 -> 0.0000`, `Two feet` went from `168/168` unlifted (`-0.010` lift ratio) to `0/168` unlifted (`0.0000` two-foot diff, `0.913` median lift ratio), `Shin scale` p05 `0.631` (min `0.451`), `Slide` dropped `0.00552 -> 0.00002`, `Floor` `0.0000`, `Jitter` `0.988x` limbs / `1.000x` trunk+head, `Folds` `0`, `Pass-through` `0`, and `Loop` `0.0000 deg` / `0.0000 leg lengths`. Next: inspect rendered frames visually to check the shoe squash/shear reported by `SHEAR` and leg crossing draw order.

## Entry 12

1. **Read:** Entry 8's `SHEAR` output (`"inherit": "noScale" on bone "leg_r1" in the rig spec unshears its art and still turns it with "leg_r0" ("onlyTranslation" also stops the turn)`), visual inspection of `run/after/render/walk@30fps/f0165.png` (where `foot_r` is visibly squashed to `0.467` vertically), `node_modules/@rig-c/core/docs/AUTHORING.md` (`§3.2`/`§4.4`: `onlyTranslation` inherits position alone, `noScale` everything but scale), and `PROBLEM.md` ("You may change the retarget flags, the map, the rig spec and the physics values. Rebuild whatever you change.").
2. **Expect:** Copying `inputs/rig/{rig.json,motion.json}` to `run/after/rig/` and updating `run/after/rig/rig.json` so `images` points to `../../../inputs/rig/images`, `leg_r1` and `leg_l1` set `"inherit": "noScale"`, and `foot_r` and `foot_l` set `"inherit": "onlyTranslation"` produces a valid `rigc-rig/1` spec with identical setup bone positions (`L = 485.0928`) while decoupling shin and shoe art from parent non-uniform `scalex`.
3. **Chose / turned down:** Chose writing to `run/after/rig/rig.json` instead of mutating `inputs/rig/rig.json` in place so the package inputs and `run/before/` stay untouched; chose `"onlyTranslation"` over `"noScale"` on `foot_r`/`foot_l` because the feet previously used `"noRotationOrReflection"` (must neither rotate with the shin nor inherit its `scalex`).
4. **Happened:** Created `run/after/rig/{rig.json,motion.json}` with `leg_r1`/`leg_l1` set to `noScale`, `foot_r`/`foot_l` set to `onlyTranslation`, and `images` pointing to `../../../inputs/rig/images` (exit 0). Next: re-run `rig-pose retarget` against `run/after/rig` so shin rotate/scale keys are solved under `noScale` and verify `SHEAR` drops to `0.00°`.

## Entry 13

1. **Read:** `docs/REFERENCE.md` ("The legs: foreshortening and planted feet": under `noScale`, `s'` is the bone's own asked scale directly and `SHEAR` drops to `0.00°`) and `PROBLEM.md` ("Rebuild whatever you change.").
2. **Expect:** `npx rig-pose retarget --rig run/after/rig --map run/after/map.json --sequence inputs/pose/sequence.json --animation walk --plant-feet --leg-scale 0.45,1.02 --stance 0.025 --out run/after/motion.json --report run/after/report.json --build run/after/retarget-build` exits 0 with a green gate and 17/17 landings, and `SHEAR` prints `0.00°` on `leg_r0`, `leg_r1`, `leg_l0`, `leg_l1`, `foot_r`, and `foot_l`, with `foot_r`/`foot_l` world x and y axes at `1.000 … 1.000` of setup.
3. **Chose / turned down:** Chose keeping `--plant-feet --leg-scale 0.45,1.02 --stance 0.025` unchanged so only the `inherit` fix on `run/after/rig` changes.
4. **Happened:** Exited 0 with a green gate, 17/17 landings, `0.0000` leg-length lowest-ankle range, `0.95x–1.00x` jitter, 0 mesh folds, and `0.00°` shear across all six leg/foot bones (`foot_r` and `foot_l` world x and y axes both `1.000 … 1.000`), matching line 2. Next: rebuild `run/after/build` with `rigc build` against `run/after/rig/rig.json` and `run/after/motion.json`.

## Entry 14

1. **Read:** `PROBLEM.md` ("Rebuild whatever you change." and "the build output = the standard output of the last `rigc build` (not retarget's output)") and `rigc --help`.
2. **Expect:** `npx rigc build --rig run/after/rig/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build > run/after/build.txt` exits 0, overwrites `run/after/build/{skeleton.json,skeleton.atlas,skeleton.model.json}`, and records `53 assertions: 21 measured (21 passed, 0 failed)` in `run/after/build.txt`.
3. **Chose / turned down:** Chose building from `run/after/rig/rig.json` (not `inputs/rig/rig.json`) so the compiled model carries `noScale` on `leg_r1`/`leg_l1` and `onlyTranslation` on `foot_r`/`foot_l` matching the keys `retarget` solved in Entry 13.
4. **Happened:** Exited 0, wrote `skeleton.json`, `skeleton.atlas`, and `skeleton.model.json` into `run/after/build/`, and recorded `53 assertions: 21 measured (21 passed, 0 failed)` in `run/after/build.txt`, matching line 2. Next: re-render `walk` at 30 fps with `--geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l`.

## Entry 15

1. **Read:** `PROBLEM.md` ("Rebuild whatever you change." and "Pass table") and `rigc render --help`.
2. **Expect:** `npx rigc render --candidate run/after/build --animation walk --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/after/render` exits 0, renders 225 frames at 30 fps with physics on, writes `geometry.json`, `folds.json` (`0 of 6 mesh(es) fold`), and `pass-through.json` (`0 of 2 pair(s) pass through`), and draws `foot_r`/`foot_l` un-squashed on lifted frames such as `f0165.png`.
3. **Chose / turned down:** Chose re-rendering the entire 30 fps set into `run/after/render` (turning down `--frames-at` because `--geometry`, `--folds`, and `--pass-through` are whole-set flags).
4. **Happened:** Exited 0, rendered 225 frames (`159x256px` at 30 fps) with 44 physics constraints stepped, `0 of 6 mesh(es) fold`, and `0 of 2 pair(s) pass through`, matching line 2. Next: run `tools/grade.py --round R1` to verify all 10 rows remain PASS with the unsheared rig spec.

## Entry 16

1. **Read:** `PROBLEM.md` ("Pass table") and `tools/grade.py`.
2. **Expect:** `python3 tools/grade.py --round R1 ... > run/after/grade.txt` exits with code 0 (`RESULT PASS (10 pass, 0 fail, 0 skip of 10 rows)`), preserving `0.0000` support-foot error, `0.0000` two-foot height difference, `0.913` median lift ratio, `>= 0.4` 5th-percentile shin x-scale (`0.631`), `<= 0.005` slide (`0.00002`), `0.0000` floor spread, `<= 1.1` jitter, `0` folds, `0` pass-through, and `0.0000` loop drift.
3. **Chose / turned down:** Chose verifying `grade.py` immediately after re-rendering `run/after/` so we confirm `noScale` on `leg_r1`/`leg_l1` and `onlyTranslation` on `foot_r`/`foot_l` keep `Shin scale` and every ankle reading green before generating `run/evidence/` and writing the reports.
4. **Happened:** Exited 0 with `RESULT PASS (10 pass, 0 fail, 0 skip of 10 rows)`, matching line 2 (`Support foot` `0.0000` at frame 183, `Two feet` `0.0000` two-foot diff and `0.913` median lift ratio, `Shin scale` p05 `0.631` / min `0.451`, `Slide` `0.00002`, `Floor` `0.0000`, `Jitter` `0.988x` / `1.000x`, `Folds` `0`, `Pass-through` `0`, `Loop` `0.0000 deg` / `0.0000 leg lengths`), and visual inspection of `run/after/render/walk@30fps/f0165.png` confirmed `foot_r` is no longer squashed. Next: generate side-by-side evidence frames (`stick.mp4` | `before` | `after`) in `run/evidence/`.

## Entry 17

1. **Read:** `PROBLEM.md` ("What to do" item 2: "Put evidence frames, side by side with the stick-figure video, in `run/evidence/`") and the worst-case frame indices named by `run/before/grade.txt` and `run/after/grade.txt` (`0`, `5`, `11`, `18`, `42`, `105`, `165`, `183`, `203`).
2. **Expect:** Running `ffmpeg` to extract frames `0, 5, 11, 18, 42, 105, 165, 183, 203` from `inputs/pose/stick.mp4` scaled to height `256` and horizontally stacking each beside `run/before/render/walk@30fps/f<NNNN>.png` and `run/after/render/walk@30fps/f<NNNN>.png` exits 0 and writes 9 side-by-side PNG files (`run/evidence/frame_0000.png` through `run/evidence/frame_0203.png`).
3. **Chose / turned down:** Chose stacking all three panels (`stick.mp4` | `before` | `after`) at height `256` on the diagnostic frames (`0` cycle start, `5` right lift peak, `11`/`203` two-foot stance, `18` left lift / draw-order crossing, `42` worst before lift `-0.0097`, `105` worst before slide `0.00552`, `165` min shin scale `0.451` / boot unsquash, `183` worst before support-foot error `0.0330`) over copying raw render frames alone so each image directly compares the pose reference, the unfixed baseline, and the fixed render.
4. **Happened:** Exited 0 and wrote 9 side-by-side PNG composites (`frame_0000.png` through `frame_0203.png`) into `run/evidence/`, matching line 2. Next: write `run/findings.md` documenting the measured diagnostics and evidence frames.

## Entry 18

1. **Read:** `PROBLEM.md` ("Run directory": `findings.md`), `run/before/grade.txt`, `run/after/grade.txt`, and the `retarget`/`render` outputs from Entries 3, 8, 13, and 15.
2. **Expect:** Writing `run/findings.md` records every measured diagnostic figure (rig/sequence leg lengths, segment foreshortening bounds, baseline failures, `SCALE` and `SHEAR` findings, final 10/10 pass readings, visual draw-order observations, and an index of the 9 `run/evidence/` plates).
3. **Chose / turned down:** Chose organising `run/findings.md` strictly around measured figures and frame indices from `report.json`, `geometry.json`, and `grade.py` rather than prose commentary so `run/report.md` can stay concise and focused on the four questions `PROBLEM.md` asks.
4. **Happened:** Wrote `run/findings.md` covering input measurements, baseline failures, the `SHEAR` fix, remaining visual limits, and the 9 evidence plates, matching line 2. Next: write `run/report.md`.

## Entry 19

1. **Read:** `PROBLEM.md` ("What to do" item 4: "`run/report.md`: the table before and after, what you fixed and where you found how, what you could not fix and why, and **what the tools should have done**"), `run/before/grade.txt`, and `run/after/grade.txt`.
2. **Expect:** Writing `run/report.md` produces a complete report containing the 10-row before-and-after pass table with exact figures and bars, every fix linked to its document section or CLI diagnostic line, what could not be fixed within the round's inputs and why, and concrete recommendations for what `rig-pose`, `rig-parts`, and `rigc` should have done.
3. **Chose / turned down:** Chose quoting exact `tools/grade.py` figures and exact `retarget` / `AUTHORING.md` / `REFERENCE.md` citations for every row and fix instead of paraphrasing numbers.
4. **Happened:** Wrote `run/report.md` with the before-and-after table (`7/10` → `10/10` PASS), all six fixes with their exact sources, the two unfixed visual limitations and why, and four tool improvements, matching line 2. Next: write `run/tools.md` in the format `PROMPT.md` specifies.

## Entry 20

1. **Read:** `PROMPT.md` ("Last: what the tools were missing": `## <a short title>` with `I was trying to`, `The tool gave me`, `What would have helped`, `Cost`), `run/journal.md` (Entries 2, 3, 8, 12, 18), and `run/transcript.md`.
2. **Expect:** Writing `run/tools.md` records four concrete entries drawn directly from this sitting: (1) `@rig-c/pose` npm tarball omitting `docs/REFERENCE.md`, (2) the self-contradictory `SHEAR` diagnostic on `noRotationOrReflection` foot bones, (3) `retarget --draw-order depth` offering no way to derive depth from an already-cleaned sequence, and (4) the median-vs-95th-percentile leg-length unit split between `--stance` and `--leg-scale`.
3. **Chose / turned down:** Chose including only the four tool gaps actually encountered during this sitting (turning down speculative suggestions) per `PROMPT.md`'s rule `"Write what you actually ran into, from your journal and transcript. Do not pad it."`
4. **Happened:** Wrote `run/tools.md` with four entries matching line 2. Next: run the final `tools/grade.py --round R1` check and immediately record `finished: <date -u>` as the last line of `run/transcript.md`.

## Entry 21

1. **Read:** `PROMPT.md` ("After your last grader run, run it [`date -u +%Y-%m-%dT%H:%M:%SZ`] again and make it the last line, as `finished: <output>`. Do not estimate either.") and `PROBLEM.md` ("Journal and record rules").
2. **Expect:** Running `python3 tools/grade.py --round R1 ...` exits 0 (`RESULT PASS (10 pass, 0 fail, 0 skip of 10 rows)`), and immediately running `date -u +%Y-%m-%dT%H:%M:%SZ` appends the final grader run and `finished: <UTC timestamp>` as the last line of `run/transcript.md`.
3. **Chose / turned down:** Chose running the final grader verification and `date -u` back-to-back after all `run/` files were written so `finished:` accurately clocks the end of the round and sits on the final line of `run/transcript.md`; left `run/usage.json` out because the agent harness exposes no exact session token counter (`"If it cannot report, leave the file out. Do not estimate."`).
4. **Happened:** Exited 0 (`RESULT PASS (10 pass, 0 fail, 0 skip of 10 rows)`) and appended `finished: 2026-12-30T05:17:50Z` as the last line of `run/transcript.md`, matching line 2.

## At the end

- **Where I guessed:**
  - The model identifier `<MODEL>` in the journal header (`gemini-4-carbon-medium`): the sitting prompt arrived with the generic `PROMPT.md` body rather than a substituted `<MODEL>` line, so I took the exact identifier from the package lane directory name (`adv-2026-12-30-R1-gemini-4-carbon-medium`); an explicit `Model: <MODEL>` line in the prompt message would have removed that inference.
  - The upper bound `1.02` in `--leg-scale 0.45,1.02` and `0.025` in `--stance 0.025`: both were chosen inside measured bounds (`FEET` segment max `1.0089` → `1.02`; two-foot band `0.02 Ls = 8.53 px` vs lifted threshold `0.04 Ls = 17.07 px` → `0.025` `FEET` leg lengths = `9.8 / 10.1 px`), not copied from a single prescribed constant.
- **What I could not find:**
  - `docs/REFERENCE.md` inside `node_modules/@rig-c/pose/` on disk (it is linked throughout `node_modules/@rig-c/pose/README.md` but omitted from the published npm tarball, so it had to be read from `@rig-c/pose`'s public GitHub page).
  - Any CLI flag on `rig-pose retarget` (or depth-only mode on `rig-pose clean`) to derive segment depth from an already-cleaned `rig-pose-sequence/1` file so `--draw-order depth` could swap the left swing leg behind the right supporting leg without re-cleaning `inputs/pose/sequence.json`.
  - Any ground-truth contact table for the `42` frames where `FEET` reported ankle vertical speed contradicting ankle height under the `0.01` leg-length/frame ground-speed floor (`rig-c/pose#379`), since only the proctor has the source video.























