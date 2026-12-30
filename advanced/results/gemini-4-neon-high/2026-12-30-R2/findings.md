# Findings — Advanced R2 (run)

## 1. Sequence and rig geometry analysis

- **Sequence (`inputs/pose/sequence.json`)**: 200 frames at 30 fps (`travel: "in-place"`, 10 repeats of a 20-frame run cycle), already cleaned (`rig-pose-clean/1`, `loop: true`, `legs: 5`, `rest: 5`). No `pelvisTilt` track; pelvic tilt is read directly from `r_hip -> l_hip` (range 14.39°, `-7.38°` to `+7.01°`).
- **Proportions (rig vs sequence)**:
  - Leg length: rig `L = 485.09` units vs sequence `Ls = 399.28` px (`L / Ls = 1.2149`).
  - Hip width: rig `84.00` units (`leg_r0 -> leg_l0`) vs sequence median `82.50` px (`r_hip -> l_hip`, ratio `1.0182`, variation `10.47%` over 77.0–86.0 px).
  - Shoulder width: rig `152.00` units (`sleeve_r0 -> sleeve_l0`) vs sequence median `141.28` px (ratio `1.0759`, variation `22.88%` over 118.6–153.8 px — triggers `SCALE-PAIR WARN` > 13.04%).
  - Trunk (`mid_hip -> neck`): rig `360.00` vs sequence median `202.13` px (ratio `1.7810` — far above both hip and leg ratios; unsuitable for `translate.scale`).
- **Leg foreshortening in the frontal run**:
  - Thighs (`leg_r0`, `leg_l0`): picture length / 95th-percentile straight length runs `0.678–1.055` (right) and `0.670–0.949` (left).
  - Shins (`leg_r1`, `leg_l1`): on back-kick frames the ankle rises above the knee in 2D projection, collapsing projected shin length down to `0.089` (right, 5th pct `0.110`) and `0.094` (left, 5th pct `0.112`).

## 2. Root causes of baseline ("before") failures

Running plain `rig-pose retarget` without `--plant-feet` or `--leg-scale` (with `"bend": "free"` on all 4 limb chains for frontal 2D projection) passed 11/15 rows and failed 4:

1. **Support foot (`0.0210 L > 0.01`) & Slide (`0.00757 L/f > 0.005`)**: Without `--plant-feet`, the hip followed raw scaled `mid_hip` travel rather than planting the supporting ankle on a common floor and closing the in-place loop drift (`feet.closure`).
2. **Two feet lifted ratio (`1.422` vs `0.85–1.15`)**: Without `--leg-scale`, back-kick frames where `l_ankle` or `r_ankle` projected above the knee drew the full-length (`236` unit) shin upward, exaggerating lifted-foot height to 1.422× the sequence and visibly kicking the boot out beside the skirt (`run/evidence/f0001_compare.png`).
3. **Airborne lowest foot (`-0.0056 L` at frame 143 vs `> +0.01`)**: Push-off frames (`3, 13, 23, ..., 143`, the start of each detected jump span `3–9` / `13–19`) had the rigid unscaled push-off leg reaching below the median grounded floor.

## 3. Effect of `--plant-feet --leg-scale 0.42,1.05` and rig/map refinements

- **`--plant-feet` + `--leg-scale 0.42,1.05`**:
  - Clamping shin `scalex` at `0.42` preserves a clean margin above the exact `>= 0.4` `shin-scale` bar (world matrix 5th percentile `0.420`) while shrinking back-kick shins enough to bring `two-feet` median lift ratio from `1.422` into `1.070` (`[0.85, 1.15]`) and lifting push-off feet to `+0.0449 L` above the floor (`> 0.01`).
  - Planting supports on one floor (`143.553` units) and closing the in-place hip drift (`34.97` units over 200 frames) dropped `support-foot` to `0.0000 L` and `slide` to `0.00002 L/f`.
- **Scale pair (`r_hip -> l_hip` vs `r_shoulder -> l_shoulder`)**:
  - Switching `translate.scale` to `r_hip -> l_hip` / `leg_r0 -> leg_l0` cleared `SCALE-PAIR WARN`, placed `scale.factor = 1.01816` inside the `hip` band (`0.97768–1.01816`), centered `hip-horizontal` (`1.059 -> 1.006`) and `rebound` (`1.257 -> 1.202`), and kept `hip-vertical` comfortably in band (`0.885`, bar `0.85–1.15`).
- **Bone inheritance (`noScale` on shins, `onlyTranslation` on feet)**:
  - Under `--leg-scale`, `leg_r1`/`leg_l1` (inheriting `"normal"` from scaled `leg_r0`/`leg_l0`) showed up to `12.09°`/`13.74°` art shear, and `foot_r`/`foot_l` (`"noRotationOrReflection"`) showed up to `38.74°`/`36.51°` boot distortion (`run/exp1/render/run@30fps/f0006.png`).
  - Setting `"inherit": "noScale"` on `leg_r1`/`leg_l1` and `"inherit": "onlyTranslation"` on `foot_r`/`foot_l` in `run/after/rig.json` reduced art shear on all six leg/foot bones to `0.00°` with 0 folds and 0 pass-through frames.
- **Residual limb jitter (`1.039x`, PASS `<= 1.1`)**:
  - World-angle differences `world_angle(leg_r1) - world_angle(leg_r0)` match the sequence at `1.000x` (`28.82°/f²` and `18.20°/f²`), while `P^-1 C` (measured by both `retarget` `JITTER` and `grade.py`) stays at `1.05x`/`1.10x` on `leg_r1`/`leg_l1` (`1.039x` across all 8 limb bones) because `P^-1` includes the thigh's non-uniform `scalex` even when the shin uses `inherit: "noScale"`.
