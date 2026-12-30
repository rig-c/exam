# Report — walk (Advanced R1)

- **Model:** `gemini-4-neon-high`
- **Round:** Advanced R1 (`walk`)
- **Final Result:** `RESULT PASS (10 pass, 0 fail, 0 skip of 10 rows)`

## 1. Pass Table — Before vs. After

| Measure | Bar | Before (`run/before/`) | After (`run/after/`) |
| --- | --- | --- | --- |
| Gate | green, every bone landed | **PASS** — build green (53 assertions: 21 measured, 0 failed); 11/11 landings (worst `0.12` of tolerance) | **PASS** — build green (53 assertions: 21 measured, 0 failed); 17/17 landings (worst `0.12` of tolerance) |
| Support foot | lower foot = floor ± `0.01` L | **FAIL** — max `0.0330` L at frame 183 (floor `131.988`) | **PASS** — max `0.0000` L at frame 183 (floor `154.391`) |
| Two feet | two-foot ≤ `0.02` L; lifted > `0.01` L (0 planted); median lift `0.85–1.15` | **FAIL** — two-foot max `0.0074` L (f203); lifted `168/168` within `0.01` (lowest `-0.0097` f42); median ratio `-0.010` | **PASS** — two-foot max `0.0000` L (f203); lifted `0/168` within `0.01` (lowest `0.0256` f221); median ratio `0.913` |
| Shin scale | 5th percentile `leg_r1`/`leg_l1` x-scale ≥ `0.4` | **PASS** — p05 `1.000` (min `1.000` at f81) | **PASS** — p05 `0.631` (min `0.451` at f165, `leg_r1`) |
| Slide | support foot move residual ≤ `0.005` L/frame | **FAIL** — `0.00552` L/f (`foot_l`, f104→105, scale `1.05348`, closure `0`) | **PASS** — `0.00002` L/f (`foot_l`, f7→8, scale `1.02835`, closure `-0.18139` u/f) |
| Floor | per-cycle floor spread ≤ `0.01` L | **PASS** — `0.0000` L over 7 cycles | **PASS** — `0.0000` L over 7 cycles |
| Jitter | limbs ≤ `1.1×`, trunk+head ≤ `1.1×` sequence | **PASS** — limbs `1.000×` (`0.941/0.941`), trunk+head `1.000×` (`0.719/0.719`) | **PASS** — limbs `0.988×` (`0.929/0.941`), trunk+head `1.000×` (`0.719/0.719`) |
| Folds | `0`, with physics on | **PASS** — `0` frames fold over 6 meshes | **PASS** — `0` frames fold over 6 meshes |
| Pass-through | `bottomwear:thigh_r,bottomwear:thigh_l` `0` frames | **PASS** — `0` of 225 frames (both pairs) | **PASS** — `0` of 225 frames (both pairs) |
| Loop | cycle 1 vs 7: angle ≤ `1°`, pos ≤ `0.01` L | **PASS** — `0.0000°` (`sleeve_l1` f26), `0.0000` L (`foot_r` f10) | **PASS** — `0.0000°` (`sleeve_l1` f26), `0.0000` L (`foot_r` f9) |

## 2. What Was Fixed and Where I Found How

1. **Foot planting & in-place loop-closed slide (`--plant-feet`)**
   - **Fix:** Enabled `--plant-feet` on `rig-pose retarget`.
   - **Effect:** Support foot error dropped `0.0330` → `0.0000` L; in-place Slide residual dropped `0.00552` → `0.00002` L/frame with `feet.closure` drift (`40.45` over 224 frames) removed; Loop stayed `0.0000` L.
   - **Source:** `rig-pose --help` (`--plant-feet`, documenting `travel: "in-place"` ankle tracking and loop closure) and baseline `retarget` `TRAVEL` diagnostic (`"sequence declares travel: in-place but --plant-feet is off ... the loop closure is --plant-feet's"`).
2. **Face-on leg foreshortening and lifted-foot height (`--leg-scale 0.45,1.05`)**
   - **Fix:** Enabled `--leg-scale 0.45,1.05`, chosen directly from baseline `FEET segment` ratios (`leg_r1` min `0.4511`, max `1.0089`), avoiding both lower clamping (which would drop lifted feet) and breaching the `0.4` shin-scale bar.
   - **Effect:** Lifted frames improved from `168/168` planted (median lift `-0.010`) to `0/168` planted (median lift `0.913`, lowest lift `0.0256` L), while shin-scale 5th percentile stayed `0.631` (min `0.451 >= 0.4`).
   - **Source:** `@rig-c/pose` public `docs/REFERENCE.md` ("The legs: foreshortening and planted feet"), `rig-pose --help` (`--leg-scale`: `"FEET prints every segment's picture length ÷ straight (min · median · max) ... read the minimum before choosing min"`), and baseline `retarget` `FEET segment` lines.
3. **Two-foot double-support alignment without over-planting lifts (`--stance 0.025`)**
   - **Fix:** Added `--stance 0.025` after the first fix pass left two-foot frame 203 at `0.0209 > 0.02` L. Converted the grader's `0.02 Ls` (`8.53 px`) and `0.04 Ls` (`17.07 px`) bands into `FEET`'s median leg-length unit (`~399.1 px` → `0.0214` and `0.0428`) and chose `0.025` strictly between them.
   - **Effect:** Two-foot max height difference dropped `0.0209` → `0.0000` L; lifted frames remained `0/168` planted with median ratio `0.913`.
   - **Source:** `rig-pose --help` (`--stance`: `"The unit is FEET's leg length ... Keep it below the lifted-foot threshold the material is graded at: a lifted foot under it is planted too"`) and `PROBLEM.md` ("Pass table": Two feet).
4. **Scale band alignment (`run/after/map.json`)**
   - **Fix:** Changed `translate.scale` from shoulders (`r_shoulder → l_shoulder` to `sleeve_r0 → sleeve_l0`, `1.05348`) to hips (`r_hip → l_hip` to `leg_r0 → leg_l0`, `1.02835`).
   - **Effect:** Moved `scale.factor` inside the hip band (`0.98453–1.02835`) and eliminated the `SCALE outside both bands` warning.
   - **Source:** Baseline `rig-pose retarget` stdout (`SCALE outside both bands: ... a pair on the legs or hips reads inside a band`) and `@rig-c/pose` public `docs/REFERENCE.md` ("The map: `rig-pose-map/1`").
5. **Eliminating shin shear and squashed boots (`run/after/rig.json`)**
   - **Fix:** Set `"inherit": "noScale"` on `leg_r1` and `leg_l1` and `"inherit": "onlyTranslation"` on `foot_r` and `foot_l` in `run/after/rig.json`.
   - **Effect:** Reduced `SHEAR` from `1.94°`/`2.58°` (shins) and `13.35°`/`9.03°` (feet, with `foot_r` y-axis squashed to `0.467×`) down to `0.00°` on all six leg/foot bones (`foot_r`/`foot_l` world axes `1.000 … 1.000`), visually restoring boot proportions in `run/evidence/f0005_stick_before_after.png`.
   - **Source:** Entry 7 `rig-pose retarget` `SHEAR` lines (`"inherit": "noScale" on bone "leg_r1" in the rig spec unshears its art ... ("onlyTranslation" also stops the turn)`) and visual inspection of `f0005.png`.

## 3. What Could Not Be Fixed and Why

All 10 rows of the R1 pass table pass with wide margins (`RESULT PASS`, 10/10). Two visual limitations inherent to the rig and input sequence remain:

1. **Leg front/back draw order on crossing swing frames (e.g., `f0020`):** In the rig's setup slot order, `leg_l` (`foot_l`, `shin_l`, `thigh_l`) always draws in front of `leg_r`. When the left foot swings behind the supporting right leg (`f0020`), `foot_l` draws in front of `shin_r`. `rig-pose retarget --draw-order depth` refuses sequences that lack a `clean --depth walk` track (`DRAWORDER_NO_DEPTH`), and `inputs/pose/sequence.json` was pre-cleaned without `--depth`. Re-cleaning an already-cleaned sequence is not possible without the raw scan, so draw order stays fixed at setup order.
2. **Ankle/toe roll:** As `PROBLEM.md` notes, the rig has a single ankle bone per foot (`foot_r`, `foot_l`) with no toe bone, and body-18 carries no toe keypoint. Feet stay upright (`onlyTranslation`) throughout the stride rather than rolling through heel-strike and toe-off.

## 4. What the Tools Should Have Done

1. **Ship `docs/REFERENCE.md` inside `@rig-c/pose`:** `@rig-c/pose/README.md` links to `docs/REFERENCE.md` for `rig-pose-map/1` and flag details, yet `docs/` is omitted from the published npm package. Shipping `docs/REFERENCE.md` locally (as `rig-c` and `@rig-c/parts` ship `docs/AUTHORING.md`) would prevent broken relative links and offline setup dead-ends.
2. **Scope `rig-pose <subcommand> --help` to that subcommand:** `rig-pose retarget --help` dumps the entire 36 KB global help across all 7 subcommands, making terminal output truncate right over `--plant-feet`, `--stance`, and `--reduce`.
3. **Give an actionable `onlyTranslation` fix on `SHEAR` for `noRotationOrReflection` feet:** On `foot_r`/`foot_l`, `SHEAR` says `"bone 'foot_r' inherits 'noRotationOrReflection', so the shear is not carried from 'leg_r1'"` while reporting `13.35°` shear and `0.467` y-axis squash. It should explicitly state that `noRotationOrReflection` still inherits parent scale and suggest `"inherit": "onlyTranslation"`.
4. **Unify leg-length units (or print a recommended `--stance` ceiling):** Having `--stance` in median hip→ankle units while `--leg-scale` and grading use 95th-percentile hip→ankle units forces error-prone hand conversion; `FEET` could report free-ankle height percentiles in both units (or adopt 95th-percentile leg length consistently).
5. **Document `N + 1` endpoint-inclusive sampling in `rigc help render`:** Explicitly stating that `rigc render --fps` samples `[0, duration]` inclusively (225 frames for a 224-frame 30 fps clip) would avoid confusion when aligning renders to pose sequences.
