# Findings — walk (Advanced R1)

## 1. Sequence characteristics (`inputs/pose/sequence.json`)

- 224 frames at 30 fps (7.467 s), `travel: "in-place"`, already cleaned (`rig-pose-clean/1`, `loop: true`, `legs: 5`, `rest: 7`).
- Exact 32-frame cycle repeated 7× (`frame 0` vs `frame 32` max joint delta `0.000000 px`).
- Sequence leg length: `Ls = 426.70 px` (95th-percentile hip → ankle, mean of sides). `FEET` median leg length: `r 392.8 px`, `l 405.4 px`, mean `399.10 px` (`0.9353 Ls`).
- Rig leg length: `L = 485.0928 units` (setup pose `leg_l0 -> foot_l`, `leg_r0 -> foot_r`). `L / Ls = 1.137`.
- Segment foreshortening (`picture length / straight length`, 95th percentile):
  - `r_thigh`: `0.8496 … 0.9794` (median `0.9246`)
  - `r_shin`: **`0.4511` … `1.0089`** (median `0.8408`) — minimum at frame 5 (and repeats, e.g. frame 165)
  - `l_thigh`: `0.8816 … 1.0074` (median `0.9411`)
  - `l_shin`: `0.7196 … 0.9839` (median `0.8548`)
- `translate.scale` pair choice:
  - `r_shoulder -> l_shoulder`: median `144.28 px`, spread `7.30%`, rig `152.00 units` → factor `1.05348` (`0.927 × L/Ls`, ideal for matching lift heights).
  - `mid_hip -> neck`: median `203.31 px`, spread `13.12%` (past the `13.04%` `SCALE-PAIR` warning bar), rig `360.00 units` → factor `1.771` (would inflate lift ratio well above `1.15`).
- Pelvis tilt in the sequence: `-3.47°` (f26) to `+3.01°` (f10), swing `6.48°`.

## 2. Iterative measurements

| Step | Change | Result | Key failure / finding |
| --- | --- | --- | --- |
| Baseline | `shoulders` scale, `bend: "free"`, default retarget flags | FAIL (7/10) | `support-foot 0.0330`, `two-feet` lifted `168/168` (`median ratio -0.010`), `slide 0.00552` |
| Attempt 1 | Added `--plant-feet --leg-scale 0.45,1.05` | FAIL (9/10) | `two-feet` two-foot frames `0.0209` at f203 (c11) vs bar `<= 0.02`; lifted `0/168`, lift ratio `0.913`, `support-foot 0.0045`, `slide 0.00002` |
| Attempt 2 | Added `pelvis` chain (`hip`, `r_hip->l_hip`, `aim: ["leg_r0>leg_l0"]`) | FAIL (9/10) | `two-feet` dropped `0.0209 -> 0.0130` (f11 now `0.0118` matching `seq_dy +0.0118`), lift ratio `0.938`; BUT `support-foot` rose `0.0045 -> 0.0130` at f27 because `r` was still support until f28 while `l` dipped `0.0130` below it |
| Attempt 3 (final) | Added `--stance 0.025` (`0.0234 Ls`, between `0.02` and `0.04`) | **PASS (10/10)** | `support-foot 0.0000`, `two-feet 0.0000` (35 frames) / `0/168` lifted / `0.938` ratio, `slide 0.00003`, `floor 0.0000`, `shin-scale` p5 `0.631` (min `0.451`), `jitter 0.989x / 1.000x`, `folds 0`, `pass-through 0`, `loop 0.0000° / 0.0000` |

## 3. Root cause of attempt 1 `two-feet` failure (0.0209 at c11)

Without a `pelvis` chain, the rig hip stayed horizontal while the sequence hip tilted:

| Frame (cycle) | `seq_dy` (`Ls`) | Attempt 1 `rig_dy` (`L`) | Error (`rig - seq`) | `-(l_hip.y - r_hip.y) / Ls` | Hip tilt |
| --- | ---: | ---: | ---: | ---: | ---: |
| f11 (c11) | `+0.0118` | `+0.0209` | `+0.0091` | `+0.0104` | `+3.00°` |
| f25 (c25) | `-0.0054` | `-0.0129` | `-0.0075` | `-0.0076` | `-2.37°` |
| f26 (c26) | `-0.0022` | `-0.0141` | `-0.0119` | `-0.0116` | `-3.47°` |
| f27 (c27) | `+0.0148` | `+0.0045` | `-0.0103` | `-0.0094` | `-2.81°` |

Adding the `pelvis` chain eliminated the offset (f11 became `+0.0118` vs `+0.0118`).

## 4. Visual inspection (`run/evidence/`)

- Evidence sheets: [evidence_sheet_1.png](evidence/evidence_sheet_1.png) (frames 0, 5, 11, 27) and [evidence_sheet_2.png](evidence/evidence_sheet_2.png) (frames 17, 24, 165, 203), comparing `stick.mp4` | `baseline` | `after`.
- **Lift fidelity:** On frames 5 / 165 (`r_shin` min `0.451`), baseline keeps both boots flat on the floor; after lifts the right boot clearly matching the stick figure. On frame 17, after lifts the left boot cleanly off the floor while the right supports.
- **Two-foot frames:** On frames 11, 24, 27, 203, both boots sit level on the floor line with natural skirt and hair motion and zero folds or thigh pass-through.
- **Remaining visual artifacts (not graded as FAIL):**
  - `foot_r` / `foot_l` inherit `noRotationOrReflection` from scaled `leg_r1` / `leg_l1`, so `foot_r` compresses vertically (`world y axis 0.467 … 1.009`, shear reading `13.35°` at f165) and `foot_l` (`world y axis 0.739 … 0.984`, shear `9.03°` at f83). Visually on f5/f165 this reads reasonably like perspective foreshortening of the lifted red boot rather than a broken silhouette.
  - `leg_r1` / `leg_l1` inherit `normal` from scaled thighs, showing minor shear readings (`1.94°` / `2.58°`).
  - Fixed draw order keeps `thigh_l` / `shin_l` / `foot_l` in front of the right leg even on crossing frames (e.g. f17), because the input sequence carries no depth track (`clean --depth walk` was not re-run since the exam supplied a pre-cleaned sequence).
  - `retarget` reported `FEET support: ankle height — vertical speed contradicts it on 42 of 224 frame(s) (18.8 %, past 5 %) but the ground moves under 0.01 leg lengths a frame` (`#379`).
  - `retarget` dropped 13 idle tracks (breath, hairpin tassel, robe sway) because `--carry-idle` was left off; hair and skirt still move via the 44 physics constraints.
