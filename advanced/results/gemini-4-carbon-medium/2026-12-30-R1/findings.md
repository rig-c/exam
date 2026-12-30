# Findings — Advanced R1 (walk)

## 1. Input geometry and sequence units

- **Rig (`inputs/rig/rig.json`, `wind_painting`):**
  - Setup leg length `L = 485.0928` world units (`leg_l0 -> foot_l`, `leg_r0 -> foot_r` mean; `r = 485.1861`, `l = 485.0014`).
  - Setup hip width (`leg_r0 <-> leg_l0`) `= 84.0000` world units (`hip` at `(0, 604)`, `leg_r0` at `(-42, 604)`, `leg_l0` at `(42, 604)`).
  - Setup trunk layout: `chest_ctl`/`chest` at `(0, 784)` (`180` units above `hip`, halfway to `neck` at `(0, 964)`), shoulders `sleeve_r0`/`sleeve_l0` at `(±76, 944)` (`152.00` units apart).
  - Limb bone rest inheritance in `inputs/rig/rig.json`: `leg_r0`, `leg_r1`, `leg_l0`, `leg_l1` default to `"normal"`; `foot_r` and `foot_l` carry `"inherit": "noRotationOrReflection"`; shin rest angles are near-straight (`leg_r1 = 0.179268°`, `leg_l1 = 0.278852°`, both `< 0.5°`).
  - Physics trees: 44 physics constraints (`hair_back`, `hair_front`, `bottomwear` via `skirt_swing` + 4 transform constraints + 8 split skirt chains) and 6 weighted meshes.
- **Pose sequence (`inputs/pose/sequence.json`):**
  - `224` frames at `30` fps (`t = 0.0` to `7.43333` s; looped duration `7.466667` s = `7` cycles × `32` frames).
  - `travel: "in-place"`, `cleaned.params: { loop: true, legs: 5, rest: 7, hold: ... }`, no `camera` track, no `depth` track (`rig-pose-sequence/1`).
  - Sequence straight leg length `Ls = 426.70` px (95th percentile `hip -> ankle`, mean of sides; `r = 425.8` px, `l = 427.6` px).
  - `FEET` median `hip -> ankle` length: `r = 392.8` px, `l = 405.4` px.
  - Per-segment foreshortening ratios (`picture length ÷ straight length`, read from `FEET` in Entry 3):
    - `leg_r0` (`r_hip -> r_knee`, straight `222.2` px): `min 0.8496 · median 0.9246 · max 0.9794`
    - `leg_r1` (`r_knee -> r_ankle`, straight `221.4` px): `min 0.4511 · median 0.8408 · max 1.0089`
    - `leg_l0` (`l_hip -> l_knee`, straight `222.2` px): `min 0.8816 · median 0.9411 · max 1.0074`
    - `leg_l1` (`l_knee -> l_ankle`, straight `221.4` px): `min 0.7196 · median 0.8548 · max 0.9839`

## 2. Baseline ("Before") diagnosis (`run/before/`)

1. **`Support foot` FAIL (`0.0330 > 0.01` leg lengths at frame 183):** Without `--plant-feet`, `hip` follows `mid_hip` translation while rigid legs swing, moving the lowest ankle across a `29.11`-unit (`0.0600 L`) vertical band around floor `131.988`.
2. **`Two feet` FAIL (`168/168` lifted frames within `0.01 L` of support foot; lowest lift `-0.0097 L` at frame 42; median rig/sequence lift `-0.010` vs `0.85–1.15`):** In a face-on walk, foot lift comes from knee/shin foreshortening (`leg_r1` down to `0.4511`, `leg_l1` down to `0.7196`). Without `--leg-scale`, both shins stay at `1.000` setup length, leaving the swinging ankle hanging at or below the supporting ankle.
3. **`Slide` FAIL (`0.00552 > 0.005` leg lengths/frame on `foot_l`, frame `104 -> 105`):** Without `--plant-feet`, the supporting ankle is not anchored to its scaled in-place ankle track (`feet.closure` absent) and drifts `55.92` units (`0.1153 L`) within a single support span (`l 28–43`).
4. **`SCALE` warning (`outside both bands`):** Shoulder scale (`sleeve_r0 -> sleeve_l0 / r_shoulder -> l_shoulder = 1.05348`) falls between the hip band (`0.98453–1.02835`) and the leg band (`1.13419–1.23535`), matching neither.

## 3. Intermediate finding after enabling leg flags (`SHEAR`)

- Switching `translate.scale` to `r_hip -> l_hip` / `leg_r0 -> leg_l0` (`scale.factor = 1.02835`, inside the hip band) and passing `--plant-feet --leg-scale 0.45,1.02 --stance 0.025` brought all 10 `grade.py` rows to `PASS` in Entry 11 (`0` clamped frames on `LEG-SCALE`).
- However, `SHEAR` and visual inspection (`f0165.png`) exposed severe art distortion:
  - `leg_r1` sheared up to `1.94°` (frame 135) and `leg_l1` up to `2.58°` (frame 83) under `"inherit": "normal"` from scaled thighs.
  - `foot_r` sheared up to `13.35°` and compressed vertically (`world y axis = 0.467` of setup at frame 165), and `foot_l` sheared up to `9.03°` (`world y axis = 0.739` at frame 83), because `"inherit": "noRotationOrReflection"` suppresses parent rotation/reflection while still inheriting parent non-uniform `scalex`.
- Updating `run/after/rig/rig.json` so `leg_r1`/`leg_l1` use `"inherit": "noScale"` and `foot_r`/`foot_l` use `"inherit": "onlyTranslation"`, then re-running `retarget`, `rigc build`, and `rigc render` reduced `SHEAR` to `0.00°` on all six leg/foot bones (`foot_r`/`foot_l` world axes `1.000 … 1.000`) while keeping all 10 `grade.py` rows `PASS`.

## 4. Remaining visual limits not graded by the R1 table

- **Left-swing leg crossing draw order (`f0018.png`):** In setup draw order, `foot_l, shin_l, thigh_l` sit after (in front of) `foot_r, shin_r, thigh_r`. When the right leg lifts behind (e.g. frames `0–10`, `165`), the lifted right leg is drawn behind the supporting left leg as expected; when the left leg lifts behind (e.g. frames `13–23`), the lifted left leg draws in front of the supporting right shin. `retarget --draw-order depth` addresses this only when the input sequence was cleaned with `rig-pose clean --depth walk`, which `inputs/pose/sequence.json` was not (`DRAWORDER_NO_DEPTH`).
- **Forearms behind skirt silhouette:** Setup draw order places `forearm_l/r` and `upperarm_l/r` behind `bottomwear` and `topwear`, and no `layout.json` (`rig-parts-layout/1`) is shipped with `inputs/rig/`.

## 5. Evidence plates (`run/evidence/`)

Each plate stacks `[stick.mp4 | before | after]` at `256` px height:
- `frame_0000.png`: cycle start (`t = 0.000` s), left foot supporting, right foot beginning lift.
- `frame_0005.png`: right swing lift (`t = 0.167` s), foreshortened right leg lifted cleanly in `after`.
- `frame_0011.png`: double-support transition (`t = 0.367` s), both feet planted via `--stance 0.025`.
- `frame_0018.png`: left swing lift (`t = 0.600` s), showing left lift restored and the static setup draw-order overlap.
- `frame_0042.png`: worst `before` lifted-foot failure (`lowest lift -0.0097 L` -> lifted above floor in `after`).
- `frame_0105.png`: worst `before` support-foot slide (`frame 104 -> 105`, `0.00552` -> `0.00002 L/frame`).
- `frame_0165.png`: minimum shin x-scale (`leg_r1 = 0.451`), showing `foot_r` un-squashed at `1.000` scale under `onlyTranslation`.
- `frame_0183.png`: worst `before` support-foot floor error (`0.0330` -> `0.0000 L`).
- `frame_0203.png`: two-foot height-difference frame (`0.0074` -> `0.0000 L`).
