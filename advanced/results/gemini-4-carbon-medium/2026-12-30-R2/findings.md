# Findings — Advanced R2 (run)

## 1. Baseline Diagnosis (`run/before/`)

Using `run/map.json` with `translate.scale` on `mid_hip -> neck` / `hip -> neck` and default retarget flags (no `--plant-feet`, no `--leg-scale`):

- **Result:** 7 PASS, 8 FAIL, 0 SKIP of 15 rows.
- **Scale mismatch caused 4 failures directly (and 1 indirectly):**
  - `scale.factor = 1.78104` was outside both the leg band (`1.21261–1.60049`) and the hip band (`0.97768–1.01816`).
  - Because `rig L / seq Ls = 485.0928 / 399.28 = 1.2149` and `rig hip_width / seq hip_width = 84.0 / 82.5 = 1.018`, the 1.78104 scale inflated `hip-vertical` and `rebound` by `1.78104 / 1.2149 = 1.466x` and `hip-horizontal` by `1.78104 / 1.018 = 1.749x`.
  - The oversized hip motion also drove `bottomwear` skirt physics into **26 folded frames** (`folds` FAIL).
- **Unplanted feet and unscaled legs caused the other 4 failures:**
  - Without `--plant-feet`, `support-foot` drifted by `0.0368` leg lengths (bar `<= 0.01`), `slide` reached `0.01029` leg lengths/frame (bar `<= 0.005`), and `feet.closure` was absent for `travel: in-place`.
  - Without `--leg-scale`, the bent legs stayed at setup length (`1.0`), producing `two-feet` median rig/sequence lift `1.422` (bar `0.85–1.15`) and pushing the lowest airborne foot below the floor (`-0.0069` leg lengths at frame 143; bar `> 0.01`).

## 2. Scale + Foot Planting + Leg Foreshortening (`run/iter1/`)

- Switched `translate.scale` in `run/map.json` to `pose: ["r_hip", "l_hip"]`, `rig: ["leg_r0", "leg_l0"]` (`scale.factor = 1.01816`, within the hip band).
- Enabled `--plant-feet --leg-scale 0.42,1.05`:
  - `FEET` segment ratios showed shins foreshortening down to `0.089`–`0.094` of straight length; clamping at `0.42` keeps the 5th-percentile shin x-scale at `0.420 >= 0.4` while restoring natural knee-bend lift (`1.070`, within `0.85–1.15`) and airborne clearance (`+0.0449 > 0.01`).
  - All 15/15 rows passed, and `bottomwear` folds dropped from 26 frames to **0** without altering skirt physics.

## 3. Eliminating Art Shear on Shins and Boots (`run/after/`)

- `iter1` retarget printed `SHEAR` warnings on `leg_r1` (up to `12.09°`), `leg_l1` (up to `13.74°`), `foot_r` (up to `38.74°`), and `foot_l` (up to `36.51°`).
- Adding `"inherit": "noScale"` to `leg_r1` and `leg_l1` in `run/after/rig.json` dropped shin shear to `0.00°`.
- However, `foot_r` and `foot_l` still sheared up to `42.40°` / `38.94°` under `"inherit": "noRotationOrReflection"`, because that mode still inherits parent scale from the foreshortened shins.
- Changing `foot_r` and `foot_l` to `"inherit": "onlyTranslation"` dropped all 6 leg/foot bone shears to `0.00°` (world x/y axes `1.000` of setup on both boots) while keeping all 15/15 grader rows PASS.
- Visual verification on `run/evidence/cycle_sheet.png` confirms clean gait silhouettes, grounded support feet, bent lifted legs, level unsheared boots, and fold-free skirt motion.
