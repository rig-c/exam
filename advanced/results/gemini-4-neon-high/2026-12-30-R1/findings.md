# Findings — walk (Advanced R1)

## 1. Input Characteristics

- **Rig (`inputs/rig/rig.json`)**: `wind_painting` (`rigc-rig/1`), 81 bones, 28 slots, 6 weighted meshes (`hair_back`, `hairpin`, `neck`, `bottomwear`, `topwear`, `hair_front`), 44 physics constraints, 4 transform constraints.
  - Setup leg length $L = 485.0928$ rig units (`leg_l0 -> foot_l`, `leg_r0 -> foot_r` mean); setup hip width $= 84.0000$ units (`leg_r0` at `(-42, 0)`, `leg_l0` at `(42, 0)`).
  - Setup knee angles are nearly straight (`leg_r1`: `+0.179°`, `leg_l1`: `+0.279°`), both below the `0.5°` minimum required for `"bend": "rest"`.
  - Foot bones (`foot_r`, `foot_l`) ship with `"inherit": "noRotationOrReflection"`, which suppresses rotation inheritance but **still inherits parent scale**.
- **Sequence (`inputs/pose/sequence.json`)**: 224 frames, 30 fps (7.467 s), `travel: "in-place"`, already cleaned (`rig-pose-clean/1`, 32-frame cycle repeated 7×, no camera track, no depth track).
  - Sequence leg length $L_s = 426.70$ px (95th-percentile hip → ankle, mean of sides).
  - Median `FEET` leg length: right `392.8` px, left `405.4` px (~`399.1` px mean).
  - Foreshortening ratios (`picture length ÷ 95th-percentile straight length`):
    - `leg_r0` (`r_hip → r_knee`): `0.850 … 0.979` (median `0.925`)
    - `leg_r1` (`r_knee → r_ankle`): `0.451 … 1.009` (median `0.841`) — deepest foreshortening at `f0005` (`0.4511`)
    - `leg_l0` (`l_hip → l_knee`): `0.882 … 1.007` (median `0.941`)
    - `leg_l1` (`l_knee → l_ankle`): `0.720 … 0.984` (median `0.855`)
  - 15 support spans (alternating L/R every ~16 frames), 0 jumps, 0 steps.

## 2. Baseline (`run/before/`) Failures

Retargeting with default flags (`rig-pose retarget` without `--plant-feet`, `--leg-scale`, or `--stance`) passed 7 of 10 rows and failed 3:

1. **Support foot (FAIL — `0.0330` vs bar `<= 0.01` leg lengths)**: Without `--plant-feet`, the hip follows raw `mid_hip` translation while rigid legs extend downward, so the lower foot floats and sinks by `0.0330` leg lengths across the cycle (worst at frame 183).
2. **Two feet (FAIL — `168/168` lifted frames planted, median rig/sequence lift `-0.010` vs bar `0.85–1.15`)**: Because the camera is face-on, knee flexion appears primarily as shin foreshortening (`leg_r1` down to `0.451`). Without `--leg-scale`, both legs stay rigid at `1.0×` setup length, leaving the swinging foot level with the support foot on every lifted frame (clearly visible in `run/evidence/f0005_stick_before_after.png` and `f0020_stick_before_after.png`).
3. **Slide (FAIL — `0.00552` vs bar `<= 0.005` leg lengths/frame)**: Without `--plant-feet`, the supporting foot is not pinned to the sequence's scaled ankle `x` trajectory and `feet.closure` is absent, causing `0.00552` leg lengths/frame residual slip at frame `104 -> 105`.
4. **Scale band warning**: Mapping `translate.scale` to shoulders (`r_shoulder → l_shoulder`, factor `1.05348`) triggered `SCALE outside both bands` because the rig's shoulder-to-leg proportion differs from the sequence's.

## 3. Intermediate Fix & Two Subtle Discoveries

1. **Adding `--plant-feet --leg-scale 0.45,1.05` + hip scale pair (`run/after/map.json`)** resolved Support foot (`0.0045`), Slide (`0.00002`), lifted frames (`0/168` planted, median lift `0.913`), Shin scale (`p05 = 0.631`, min `0.451 >= 0.4`), and put `SCALE` (`1.02835`) inside the hip band — leaving **one** failure:
   - **Two feet — two-foot frames (`0.0209 > 0.02` at frame 203)**: Without `--stance`, minor vertical discrepancy on double-support frames nudged frame 203 `0.0009` leg lengths past the `0.02` bar.
   - **Unit conversion for `--stance`**: `--stance` is expressed in `FEET`'s median hip→ankle length (~`399.1` px), while the grader's bands use `Ls` (`426.70` px). Converting `0.02 Ls = 8.53 px ≈ 0.0214` and `0.04 Ls = 17.07 px ≈ 0.0428` yielded `--stance 0.025` (strictly between the two bands), driving two-foot error to `0.0000` while keeping all 168 lifted frames untouched.
2. **Visual & `SHEAR` inspection of `f0005.png` under `--leg-scale`**:
   - Inspecting `f0005.png` revealed the lifted right red boot was visibly squashed vertically (`y` axis `0.467×`, sheared `13.35°`), and `leg_r1`/`leg_l1` had `1.94°`/`2.58°` shear.
   - Root cause: `leg_r1`/`leg_l1` had default `"inherit": "normal"` (inheriting `leg_r0`/`leg_l0`'s `scalex`), and `foot_r`/`foot_l` had `"inherit": "noRotationOrReflection"` (which still inherits parent `leg_r1`/`leg_l1` `scalex`).
   - Fix (`run/after/rig.json`): set `"inherit": "noScale"` on `leg_r1`/`leg_l1` and `"inherit": "onlyTranslation"` on `foot_r`/`foot_l`. Every leg and foot bone dropped to `0.00°` shear (`foot_r`/`foot_l` world axes `1.000 … 1.000`), and the lifted boot in `run/evidence/f0005_stick_before_after.png` retained its full natural shape.

## 4. Evidence Frames (`run/evidence/`)

All 6 key frames are composited side by side as `[stick.mp4 | before | after]` at 512 px height, plus a 6-row summary sheet (`run/evidence/overview.png`):

- `f0005_stick_before_after.png`: Right-foot lift peak (`d_seq = -0.2333`, `leg_r1` scale `0.451`). Shows rigid flat feet in `before` vs. matching lift and unsquashed boot in `after`.
- `f0011_stick_before_after.png`: Two-foot transition (`d_seq = -0.0118`).
- `f0020_stick_before_after.png`: Left-foot lift peak (`d_seq = +0.1373`, `leg_l1` scale `0.751`).
- `f0025_stick_before_after.png`: Two-foot stance (`d_seq = +0.0054`).
- `f0183_stick_before_after.png`: Baseline worst `support-foot` frame (`0.0330 L` -> `0.0000 L`).
- `f0203_stick_before_after.png`: Worst `two-feet` double-support frame (`0.0209 L` without `--stance` -> `0.0000 L` with `--stance 0.025`).
