# Report — Advanced R2 (run)

**Model:** `gemini-4-carbon-medium`  
**Round:** R2 (run, 200 frames, 30 fps, 20-frame cycle × 10)  
**Final Verdict:** `RESULT PASS (15 pass, 0 fail, 0 skip of 15 rows)`

## Before vs. After Pass Table

| Measure | Bar | Before (`run/before/`) | After (`run/after/`) | Status |
| --- | --- | --- | --- | --- |
| Gate | green, every bone landed | build green (21/21 measured, 0 failed); 12/12 landings (worst 0.13× tol) | build green (21/21 measured, 0 failed); 18/18 landings (worst 0.15× tol) | PASS → PASS |
| Support foot | `<= 0.01` leg lengths | `0.0368` leg lengths (f12) | `0.0000` leg lengths (f110) | FAIL → PASS |
| Two feet | 0 planted lifted; median lift `0.85–1.15` | 0/60 planted (min lift `0.0248`); median lift `1.422` | 0/60 planted (min lift `0.3650`); median lift `1.070` | FAIL → PASS |
| Shin scale | 5th pct `>= 0.4` | `1.000` (min `1.000`) | `0.420` (min `0.420`) | PASS → PASS |
| Slide | `<= 0.005` leg lengths/frame | `0.01029` (f91→92; no closure) | `0.00002` (f10→11; closure `-0.17571` u/f) | FAIL → PASS |
| Floor | `<= 0.01` leg lengths | `0.0000` | `0.0000` | PASS → PASS |
| Jitter | limbs & trunk+head `<= 1.1×` | limbs `1.000×`, trunk+head `1.000×` | limbs `1.039×`, trunk+head `1.000×` | PASS → PASS |
| Folds | `0` frames | `26` frames (`bottomwear`) | `0` frames (over 6 meshes) | FAIL → PASS |
| Pass-through | `0` frames | `0` of 201 (`thigh_r`, `thigh_l`) | `0` of 201 (`thigh_r`, `thigh_l`) | PASS → PASS |
| Loop | angle `<= 1.0°`, pos `<= 0.01` L | `0.0009°`, `0.0000` L | `0.0010°`, `0.0000` L | PASS → PASS |
| Airborne | 2/cycle, ±1f of `4-9,14-19`, lowest `> 0.01` L | `[2×10]`, 0 off, lowest `-0.0069` L (f143) | `[2×10]`, 0 off, lowest `0.0449` L (f199) | FAIL → PASS |
| Hip vertical range | `0.85–1.15` | `1.466` (rig `0.1398` vs seq `0.0954` L) | `0.885` (rig `0.0844` vs seq `0.0954` L) | FAIL → PASS |
| Hip horizontal range | `0.85–1.15` | `1.749` (rig `0.5757` vs seq `0.3291` W) | `1.006` (rig `0.3313` vs seq `0.3291` W) | FAIL → PASS |
| Rebound | `0.70–1.43` | `1.466` (19 windows) | `1.202` (19 windows) | FAIL → PASS |
| Hip tilt | range `>= 0.85`, cov `> 0` | `1.000` (`14.390°`, cov `+3.66e+03`) | `1.000` (`14.390°`, cov `+3.66e+03`) | PASS → PASS |

## What We Fixed and Where We Found How

1. **Hip translation scale (`run/map.json` `translate.scale`)**: Changed from `mid_hip -> neck` / `hip -> neck` (`scale.factor = 1.78104`) to `r_hip -> l_hip` / `leg_r0 -> leg_l0` (`scale.factor = 1.01816`).
   - *Source:* Baseline `rig-pose retarget` `SCALE` diagnostic (`SCALE outside both bands: ... "translate" "scale" mid_hip → neck is proportioned unlike the rig; a pair on the legs or hips reads inside a band`) and `grade.py` ratios.
   - *Effect:* Fixed `hip-vertical` (`1.466 → 0.885`), `hip-horizontal` (`1.749 → 1.006`), `rebound` (`1.466 → 1.202`), and indirectly eliminated all `26` `bottomwear` skirt fold frames (`26 → 0`).
2. **Foot planting and in-place loop closure (`--plant-feet`)**: Enabled `--plant-feet` on `rig-pose retarget`.
   - *Source:* `rig-pose retarget --help` (`--plant-feet`, including the `travel: in-place` behavior) and `PROBLEM.md` ("Tools").
   - *Effect:* Fixed `support-foot` (`0.0368 → 0.0000` L) and `slide` (`0.01029 → 0.00002` L/f with loop closure `-0.17571` u/f).
3. **Leg foreshortening (`--leg-scale 0.42,1.05`)**: Enabled `--leg-scale 0.42,1.05` after reading baseline `FEET segment` ratios (shins down to `0.089`–`0.094`).
   - *Source:* `rig-pose retarget --help` (`--leg-scale`) and `PROBLEM.md` ("The situation", "Pass table": Shin scale 5th pct `>= 0.4`).
   - *Effect:* Fixed `two-feet` median lift (`1.422 → 1.070`) and `airborne` lowest foot height (`-0.0069 → +0.0449` L) while keeping `shin-scale` 5th percentile at `0.420 >= 0.4`.
4. **Shin and boot art shear (`run/after/rig.json`)**: Set `"inherit": "noScale"` on `leg_r1`, `leg_l1` and `"inherit": "onlyTranslation"` on `foot_r`, `foot_l`.
   - *Source:* `iter1` `rig-pose retarget` `SHEAR` lines (`"inherit": "noScale" on bone "leg_r1" in the rig spec unshears its art`) and Spine 4.3 `inherit` semantics (`onlyTranslation` stops scale inheritance on unkeyed level feet where `noRotationOrReflection` still inherited parent scale).
   - *Effect:* Eliminated all art shear (`leg_r1` `12.09° → 0.00°`, `leg_l1` `13.74° → 0.00°`, `foot_r` `42.40° → 0.00°`, `foot_l` `38.94° → 0.00°`).

## What Could Not Be Fixed and Why

- Every row of the R2 pass table passed (15/15 PASS, 0 FAIL, 0 SKIP).
- Minor residual: `limbs` jitter rose slightly from `1.000×` to `1.039×` (well below the `1.1×` bar) due to `--leg-scale` clamping on the shins (`leg_r1` clamped on 80 frames, `leg_l1` on 50 frames) combined with `--plant-feet` hip/leg interaction; no further smoothing was needed.

## What the Tools Should Have Done

See `run/tools.md` for full entries. In summary:
1. Pack `docs/REFERENCE.md` (or a minimal `rig-pose-map/1` schema example in `rig-pose --help`) inside the `@rig-c/pose` npm package instead of linking to an unshipped file.
2. Fix the `SHEAR` diagnostic on `noRotationOrReflection` child bones (`foot_r`, `foot_l`): it claimed `"so the shear is not carried from leg_r1"` even while reporting `42.40°` shear on that same line; it should recommend `"inherit": "onlyTranslation"` for unkeyed level foot bones under scaled shins.
3. Make `rig-pose <subcommand> --help` print only that subcommand's help instead of the entire ~36 KB CLI reference.
