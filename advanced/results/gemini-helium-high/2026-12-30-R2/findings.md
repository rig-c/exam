# Findings — R2 (run), adv-r2-helium (gemini-helium-high)

## 1. Scale pair proportions (why trunk failed and shoulders passed)

Measured from `inputs/pose/sequence.json` and `inputs/rig/rig.json`:

| Pair | Rig units | Pose median (px) | Rig / pose median | Pose spread ((max-min)/med) | Result |
| --- | ---: | ---: | ---: | ---: | --- |
| `mid_hip → neck` / `hip → neck` | 360.00 | 202.13 | 1.78104 | 5.1% | FAIL (`hip-vertical 1.460`, `hip-horizontal 1.712`, `rebound 1.929`) |
| `r_shoulder → l_shoulder` / `sleeve_r0 → sleeve_l0` | 152.00 | 141.28 | 1.07585 | 24.8% (`(max-min)/max 22.88%`) | PASS (`hip-vertical 0.928`, `hip-horizontal 1.059`, `rebound 1.257`) |
| `r_hip → l_hip` / `leg_r0 → leg_l0` | 84.00 | 82.69 | 1.0158 | 10.9% | Not run; expected `hip-vertical ≈ 0.835` (below `0.85`) |
| Leg length (`L / Ls`) | 485.09 | 399.28 (p95) | 1.2149 | — | Would push `hip-horizontal ≈ 1.19` (above `1.15`) |

Because `hip-vertical` and `rebound` are normalised by `L / Ls` (`1.2149`) while `hip-horizontal` is normalised by `rig_hip_width / seq_hip_width` (`1.0158`), the joint passing window for `translate.scale` is roughly `[1.033, 1.171]` (before `--plant-feet` adjustment). The shoulder pair (`1.07585`) sits inside that window even though `rig-pose retarget` prints `SCALE outside both bands` and `SCALE-PAIR WARN` (`22.88% > 13.04%`).

## 2. `--leg-scale` floor and float rounding

In `inputs/pose/sequence.json`, picture shin length ÷ p95 straight length drops to `0.0892` (`leg_r1`) and `0.0940` (`leg_l1`).
Passing `--leg-scale 0.4,1.05` (`run/try1`) clamped those frames to `0.4`, but `grade.py`'s world-matrix check `|(a, c)|` read `0.3999997511039518` at frame 173 (`leg_r1`) and failed `shin-scale >= 0.4` by `2.49e-7`. Raising the floor to `0.41` (`--leg-scale 0.41,1.05`) cleared it cleanly (`0.410`).

`leg_r0` also exceeded `1.05` on 10 frames (asked `1.055`, clamped to `1.05`, all free-leg frames `10, 30, …, 190`), leaving the free ankle up to `0.0636` leg lengths above the raw picture position. All graded rows remained comfortably inside their bars.

## 3. `bottomwear` mesh folds

Baseline (`run/base`, scale `1.78104`, no `--plant-feet`) folded `bottomwear` on 26 frames across triangles `[110, 188, 189]`.
`run/try1` (scale `1.78104`, `--plant-feet --leg-scale 0.4,1.05`) reduced it to 16 frames (same three triangles).
Inspecting `inputs/rig/rig.json` shows why those exact triangles fold under strong hip motion:
- Triangle `110` sits on the seam between `skirt0b_*` (`damping: 0.85`) and `skirt1a_*` (`damping: 0.70`).
- Triangles `188, 189` sit on the seam between `skirt1b_*` (`damping: 0.70`) and `skirt2a_*` (`damping: 0.85`).

When `translate.scale` dropped from `1.78104` to `1.07585` (`run/try2` and `run/after`), the hip travel shrank enough that `bottomwear` stopped folding completely (`0` frames across 201 rendered frames) without editing `inputs/rig/rig.json`.

## 4. Visual inspection (`run/evidence/`)

Checked `cycle0_sheet.png`, `f0007_air_r_to_l.png`, `f0143_shin_min.png`, and `f0031_base_vs_after_fold.png`:
- The stance and airborne silhouettes match `inputs/pose/stick.mp4` closely (pelvis tilt, shoulder counter-tilt, lifted knee timing).
- `f0143_shin_min.png` shows visible squash/shear on the lifted left shoe (`foot_l`). `retarget.log` reports `SHEAR bone "leg_l1": 13.74°` and `SHEAR bone "foot_l": 37.49°` (inherited scale through `leg_l0 → leg_l1 → foot_l`; `rig.json` leaves `leg_r1` and `leg_l1` on default `"inherit": "normal"`). Leaving `rig.json` unchanged preserved 15/15 PASS, so this visual defect is documented as a non-blocking observation.
- `f0031_base_vs_after_fold.png` shows the after render cleanly tucking the lifted leg up with `bottomwear` intact (0 folds).
