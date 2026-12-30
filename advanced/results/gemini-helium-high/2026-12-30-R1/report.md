# Report — walk (Advanced R1)

Model: `gemini-helium-high`  
Round: `R1`  
Packages: `rig-c 3.14.0`, `@rig-c/pose 1.7.0`, `@rig-c/parts 2.81.2`  
Artifacts:
- Baseline: `run/baseline/` (`map.json`, `motion.json`, `report.json`, `build-check/`, `build.stdout.txt`, `render/walk@30fps/`, `grade.txt`)
- Final: `run/after/` (`map.json`, `motion.json`, `report.json`, `build/`, `build-check/`, `build.stdout.txt`, `render/walk@30fps/`, `grade.txt`)
- Evidence: `run/evidence/` (`compare_f0000.png` … `compare_f0203.png`, `evidence_sheet_1.png`, `evidence_sheet_2.png`)

## Pass table: before → after

| Measure | Bar | Before (baseline) | After (final) | Verdict |
| --- | --- | --- | --- | --- |
| Gate | green, every bone landed | green (53: 21 passed, 0 failed); 11/11 landings (worst 0.12) | green (53: 21 passed, 0 failed); 18/18 landings (worst 0.16) | PASS → PASS |
| Support foot | ≤ 0.01 leg lengths | 0.0330 leg lengths (f183, floor 131.988) | 0.0000 leg lengths (f194, floor 153.428) | FAIL → PASS |
| Two feet | 2-ft ≤ 0.02; lifted 0; ratio 0.85–1.15 | 2-ft 0.0074 (f203, 35 fr); lifted 168/168 (lowest -0.0097 f42); ratio -0.010 | 2-ft 0.0000 (f203, 35 fr); lifted 0/168 (lowest 0.0231 f221); ratio 0.938 | FAIL → PASS |
| Shin scale | p5 ≥ 0.4 | p5 1.000 (min 1.000 f81) | p5 0.631 (min 0.451 f165 `leg_r1`) | PASS → PASS |
| Slide | ≤ 0.005 leg lengths/frame | 0.00552 (foot_l f104→105, closure 0) | 0.00003 (foot_r f13→14, closure -0.14457 u/f) | FAIL → PASS |
| Floor | spread ≤ 0.01 leg lengths | 0.0000 (7 cycles) | 0.0000 (7 cycles) | PASS → PASS |
| Jitter | limbs ≤ 1.1×, trunk+head ≤ 1.1× | limbs 1.000× (0.941/0.941), trunk+head 1.000× (0.719/0.719) | limbs 0.989× (1.084/1.097), trunk+head 1.000× (1.126/1.126) [`--trunk hip,chest,head`]; limbs 0.990×, trunk+head 1.000× [`--trunk chest,head`] | PASS → PASS |
| Folds | 0, physics on | 0 over 6 meshes | 0 over 6 meshes | PASS → PASS |
| Pass-through | 0 frames (`bottomwear:thigh_r,bottomwear:thigh_l`) | 0/225, 0/225 | 0/225, 0/225 | PASS → PASS |
| Loop | ≤ 1°, ≤ 0.01 leg lengths | 0.0000° (sleeve_l1 c26), 0.0000 (foot_r c10) | 0.0000° (sleeve_l1 c26), 0.0000 (foot_r c9) | PASS → PASS |

Grader summary:
- Before: `RESULT FAIL (7 pass, 3 fail, 0 skip of 10 rows)`
- After: `RESULT PASS (10 pass, 0 fail, 0 skip of 10 rows)` (verified with both `--trunk hip,chest,head` and `--trunk chest,head`)

## What I fixed and where I found how

1. **Map `translate.scale` pair = shoulders (`r_shoulder`, `l_shoulder` → `sleeve_r0`, `sleeve_l0`) and `bend: "free"` on arms/legs** — `run/pose-REFERENCE.md` (fetched from `https://raw.githubusercontent.com/rig-c/pose/v1.7.0/docs/REFERENCE.md`, section `## The map: rig-pose-map/1`). Avoided the example's `mid_hip -> neck` pair because it varied 13.12% (> 13.04% warning) and scaled 1.771× vs the rig/sequence leg ratio of 1.137×; shoulders varied 7.30% and gave 1.05348× (producing lift ratio `0.938`).
2. **`--plant-feet` and `--leg-scale 0.45,1.05`** — `rig-pose retarget --help` and `REFERENCE.md` (`### The legs: foreshortening and planted feet`). Baseline `retarget.log` printed `FEET segment` min `0.4511` on `leg_r1`, so the card's `0.8,1.05` would clamp the lifted right shin. Using `0.45,1.05` avoided clamping every frame, enabled in-place loop closure (`drift 32.24` over 224 frames), dropped `support-foot` from `0.0330` to `0.0045`, `slide` from `0.00552` to `0.00002`, and fixed all 168 lifted frames (`ratio 0.913`), keeping `shin-scale` p5 at `0.631` (≥ 0.4).
3. **`pelvis` chain on `hip` (`joints: ["r_hip", "l_hip"]`, `aim: ["leg_r0>leg_l0"]`)** — `REFERENCE.md` (`## The map: rig-pose-map/1`). Attempt 1 missed `two-feet` at frame 203 (c11) by `0.0009` (`0.0209 > 0.02`); measuring `geometry.json` vs `sequence.json` showed hip tilt (`+3.00°` at f11, `-3.47°` at f26) accounted for nearly all of the foot height discrepancy (`+0.0104` vs `+0.0091` at f11; `-0.0116` vs `-0.0119` at f26). Adding `pelvis` brought f11 to `0.0118` (exact match to `seq_dy`) and `two-feet` to `0.0130`, lift ratio `0.938`.
4. **`--stance 0.025`** — `rig-pose retarget --help` and `REFERENCE.md` (`### The legs: foreshortening and planted feet`, `--stance`). After adding `pelvis`, frame 27's free left foot dipped `0.0130` below the still-supporting right foot (hand-over waits until f28 under the `0.02`/`0.1 s` rule), failing `support-foot`. Setting `--stance 0.025` (`0.0234 Ls`, between the `0.02` two-foot bar and `0.04` lifted threshold) planted both feet cleanly on f11–12 and f24–27 without disturbing any lifted frame, dropping both `support-foot` and `two-feet` (two-foot frames) to `0.0000`.

## What I could not fix and why

- **Foot vertical squashing (`SHEAR` readings):** `foot_r` (`world y 0.467 … 1.009`, `13.35°` at f165) and `foot_l` (`world y 0.739 … 0.984`, `9.03°` at f83) inherit `noRotationOrReflection` from the foreshortened shins (`leg_r1`, `leg_l1`). Minor shin shear (`1.94°`/`2.58°`) also remains from thigh `scalex`. Left `inputs/rig/rig.json` unchanged because all 10 pass-table rows are green and on `evidence_sheet_1.png` / `evidence_sheet_2.png` the lifted boot compression reads as reasonable foreshortening.
- **Frontal draw order on leg crossing:** The sequence carries no derived depth track (`clean --depth walk` was not re-run because the problem supplied a pre-cleaned sequence), so draw order stays fixed (`thigh_l` / `shin_l` / `foot_l` over right).
- **Frontal support detection warning:** `retarget` detected that ankle vertical speed contradicted ankle height on 42/224 frames (`18.8 %`), but fell back to ankle height because ground speed was under `0.01 leg lengths/frame` (`#379`). No `--contact-keys` file was supplied, and `--stance 0.025` cleanly resolved the resulting f27 dip.
- **Dropped idle tracks:** 13 idle tracks (breathing, hairpin tassel, robe sway) are not carried (`--carry-idle` off); skirt and hair physics constraints (44) remain active and produce natural sway with 0 folds and 0 pass-through.

## What the tools should have done

- Ship `docs/REFERENCE.md` (at least the `rig-pose-map/1` schema) inside the `@rig-c/pose` npm package instead of linking only to GitHub.
- Warn when a sequence has nontrivial hip tilt (`> 2°`) and the map omits a `pelvis` chain, showing the implied vertical foot discrepancy.
- Provide a walk-appropriate note or warning on `--stance` and `--leg-scale` (beyond repeating the dance card defaults `0.07` and `0.8,1.05`) and flag when a free foot dips below the floor on a frame delayed by the support hand-over hysteresis.
- Explain clearly in `SHEAR` whether `inherit: "onlyTranslation"` on a foot bone safely decouples vertical squashing from a foreshortened shin while keeping the ankle origin pinned.
- Offer an option on `rigc render` (or match the sequence duration cleanly) so a 224-frame 30 fps loop does not emit 225 frames requiring grader truncation.
