# Report — R2 (run), adv-r2-helium (gemini-helium-high)

Final grader verdict (`run/after/grade.txt`): **`RESULT PASS (15 pass, 0 fail, 0 skip of 15 rows)`**.

## Before → After (`tools/grade.py --round R2`)

| Row | Before (`run/base`) | After (`run/after`) | Bar |
| --- | --- | --- | --- |
| Gate | PASS — 53 assertions (21 measured, 0 failed); 12/12 landings (worst 0.13×) | PASS — 53 assertions (21 measured, 0 failed); 18/18 landings (worst 0.15×) | green, every bone landed |
| Support foot | FAIL — `0.0368` leg lengths (f12) | PASS — `0.0000` leg lengths (f110, floor `143.577`) | `<= 0.01` |
| Two feet | FAIL — lifted `0/60`, lowest `0.0248` (f80), median rig/seq `1.422` | PASS — lifted `0/60`, lowest `0.3696` (f80), median rig/seq `1.063` | 0 planted; median `0.85–1.15` |
| Shin scale | PASS — `1.000` (min `1.000` f143) | PASS — `0.410` (min `0.410` f173 `leg_r1`) | `>= 0.4` (5th pct) |
| Slide | FAIL — `0.01029` leg lengths/frame (`foot_l` f91→92) | PASS — `0.00003` leg lengths/frame (`foot_l` f171→172, closure `-0.08227` u/f) | `<= 0.005` |
| Floor | PASS — `0.0000` leg lengths | PASS — `0.0000` leg lengths | `<= 0.01` |
| Jitter | PASS — limbs `1.000x`, trunk+head `1.000x` | PASS — limbs `1.039x`, trunk+head `1.000x` | `<= 1.1x` |
| Folds | FAIL — `26` frames (`bottomwear`) | PASS — `0` frames over 6 meshes | `0` |
| Pass-through | PASS — `0/201` (`thigh_r`, `thigh_l`) | PASS — `0/201` (`thigh_r`, `thigh_l`) | `0` |
| Loop | PASS — `0.0009 deg`, `0.0000` leg lengths | PASS — `0.0010 deg`, `0.0000` leg lengths | `<= 1.0°`, `<= 0.01` leg |
| Airborne | FAIL — lowest `-0.0069` leg lengths (f143) | PASS — `[2×10]`, 0 off `[(4,9),(14,19)] ± 1`, lowest `0.0456` (f199) | 2/cycle, `±1`, `> 0.01` |
| Hip vertical range | FAIL — `1.466` (`0.1398` vs `0.0954`) | PASS — `0.928` (`0.0885` vs `0.0954`) | `0.85–1.15` |
| Hip horizontal range | FAIL — `1.749` (`0.5757` vs `0.3291`) | PASS — `1.059` (`0.3485` vs `0.3291`) | `0.85–1.15` |
| Rebound | FAIL — `1.466` (19 windows) | PASS — `1.257` (19 windows) | `0.7–1.43` |
| Hip tilt | PASS — `14.390°` (`1.000x`, cov `+3.66e+03`) | PASS — `14.390°` (`1.000x`, cov `+3.66e+03`) | `>= 0.85`, cov `> 0` |

Intermediate run (`run/try1`, trunk scale + `--plant-feet --leg-scale 0.4,1.05`): 10 pass, 5 fail — `shin-scale` hit `0.3999997511039518` (`FAIL`), `folds 16`, `hip-vertical 1.460`, `hip-horizontal 1.712`, `rebound 1.929`.

## What was fixed and where the answer came from

1. **Front-facing hinge bends (`run/map.json`)**: Added `"bend": "free"` on `leg_r`/`leg_l` (from `inputs/rig/rig.json` rest rotations `0.179°`, `0.279° < 0.5°`) and then on `arm_r`/`arm_l` (from Entry 1's `POSE_BEND_ONE_WAY` failure message).
2. **Floor pinning, slide, loop closure, airborne clearance, and lift ratio**: Enabled `--plant-feet` and `--leg-scale 0.41,1.05` (from `rig-pose retarget --help` and `try1`'s `shin-scale` rounding result `0.3999997511039518` against `PROBLEM.md`'s `>= 0.4` bar).
3. **Hip vertical/horizontal range, rebound, and `bottomwear` folds**: Switched `translate.scale` in `run/map.json` from `mid_hip, neck` / `hip, neck` (`1.78104`) to `r_shoulder, l_shoulder` / `sleeve_r0, sleeve_l0` (`1.07585`), following the shoulder-pair example in `docs/REFERENCE.md` ("The map: `rig-pose-map/1`"). That single change moved all three hip rows inside their bars and reduced hip swing enough that `bottomwear` stopped folding (`26 → 0` frames) with no edit to `inputs/rig/rig.json`.

## What could not be fixed (and why)

- **Foot/shin shear on strongly foreshortened lifted legs** (`run/evidence/f0143_shin_min.png`): `retarget.log` reports up to `13.74°` shear on `leg_l1` and `37.49°` on `foot_l` because `leg_r1`/`leg_l1` use `"inherit": "normal"` in `inputs/rig/rig.json`. Fixing this requires editing the source rig spec (`"inherit": "noScale"`), which was not needed to pass the 15-row table and was left untouched.
- **Unresolved `SCALE-PAIR WARN` on shoulders**: `r_shoulder → l_shoulder` varies by `22.88%` (`(max-min)/max`), triggering an advisory warning, even though it is the only anatomical pair on this rig inside the joint `hip-vertical` / `hip-horizontal` / `rebound` window.
- **`bottomwear` skirt physics damping mismatch**: Triangles `[110, 188, 189]` straddle adjacent skirt chains with different `damping` (`0.85` vs `0.70`) in `inputs/rig/rig.json`. Zero folds hold at scale `1.07585`, so the rig physics were not edited, though the seam remains sensitive to larger motion scales.

## What the tools should have done

- `rig-pose retarget --leg-scale <min>,<max>` should guard its clamped float32/matrix output so the posed bone's world `|(a, c)|` never falls `2.5e-7` below `<min>` when a user passes the exact bar value (`0.4`).
- `docs/REFERENCE.md` should be shipped inside the `@rig-c/pose` npm package instead of only linked on GitHub.
- `rig-pose retarget`'s `SCALE` diagnostic should compute and print the overlap of rig/pose scale ratios across hip width, leg length, trunk, and shoulders (rather than only checking leg and hip bands and warning `outside both bands` on the one pair that passes all hip rows).
