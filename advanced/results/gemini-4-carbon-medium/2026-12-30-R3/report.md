# Report — Advanced R3 (dance), gemini-4-carbon-medium

## 1. Pass table: before → after

Graded with `python3 tools/grade.py --round R3` on the 313-frame, 24 fps dance render (`L = 518.8746` rig units, `hip_width = 92.2020` rig units; `Ls = 722.45` sequence px). `camera.json` (`rig-pose-camera/1`, 313 entries, `max |t - frameTimes| = 0.000000 s`) is present in `run/after/camera.json`.

| Measure | Bar | Before (`run/before/`) | After (`run/after/`) |
| --- | --- | --- | --- |
| Gate | green, every bone landed | **PASS** — 53 assertions: 24 measured, 0 failed; 14/14 landings (worst 0.15× tol) | **PASS** — 53 assertions: 24 measured, 0 failed; 20/20 landings (worst 0.16× tol) |
| Support foot | max \|lower foot − floor\| ≤ 0.01 L | **FAIL** — `0.0741` L at frame 137 (floor 139.444 u) | **PASS** — `0.0000` L at frame 266 (floor 219.558 u) |
| Two feet | two-foot ≤ 0.02 L; lifted 0 ≤ 0.01 L & median ratio 0.85–1.15 | **FAIL** — two-foot max `0.0873` L (f153); lifted `2/35` ≤ 0.01 L (min `0.0097` at f279), median lift ratio `0.217` | **PASS** — two-foot max `0.0000` L (f234); lifted `0/35` ≤ 0.01 L (min `0.0390` at f278), median lift ratio `0.933` |
| Shin scale | 5th-pct x-scale of `leg_r1`, `leg_l1` ≥ 0.4 | **PASS** — 5th pct `1.000` (min `1.000` at f189) | **PASS** — 5th pct `0.757` (min `0.694` at f96, `leg_l1`) |
| Slide | support-foot horizontal move ≤ 0.005 L/frame | **FAIL** — `0.02234` L/frame (`foot_r`, f216→217) | **PASS** — `0.00003` L/frame (`foot_l`, f277→278) |
| Floor | per-support-span floor spread ≤ 0.01 L | **FAIL** — `0.0547` L over 5 spans | **PASS** — `0.0000` L over 5 spans |
| Jitter (`--trunk chest,head`) | limbs ≤ 1.1×, trunk+head ≤ 1.1× | **FAIL** — limbs `1.000×` (9 bones), trunk+head `1.101×` (`1.631` vs `1.482` deg/f²) | **PASS** — limbs `1.022×` (9 bones), trunk+head `1.000×` (`1.482` vs `1.482` deg/f²) |
| Jitter (`--trunk hip,chest,head`) | limbs ≤ 1.1×, trunk+head ≤ 1.1× | **PASS** — limbs `1.000×` (8 bones), trunk+head `1.060×` (`1.761` vs `1.662` deg/f²) | **PASS** — limbs `1.025×` (8 bones), trunk+head `1.000×` (`1.662` vs `1.662` deg/f²) |
| Folds | 0, with physics on | **PASS** — `0` frames fold over 6 meshes | **PASS** — `0` frames fold over 11 meshes |
| Pass-through | `bottomwear:{thigh_r,thigh_l,shin_r,shin_l}` 0 frames | **PASS** — `0` of 313 frames on all 4 pairs | **PASS** — `0` of 313 frames on all 4 pairs |
| Airborne | 3 spans, 0 span frames ≤ floor, min peak > 0.01 L | **PASS** — `3` spans (`88–91, 179–181, 267–269`), `0/10` ≤ floor, min peak `0.0835` L (f89) | **PASS** — `3` spans (`88–91, 179–181, 267–269`), `0/10` ≤ floor, min peak `0.0506` L (f90) |
| Hip vertical range | median per-span width 0.85–1.15 of sequence (L vs Ls) | **FAIL** — `0.265` (rig `0.0242`, seq `0.0997` L over 5 spans) | **PASS** — `1.049` (rig `0.1150`, seq `0.0997` L over 5 spans) |
| Hip horizontal range | median per-span width 0.85–1.15 of sequence (hip widths) | **PASS** — `1.094` (rig `0.5355`, seq `0.4338` hip widths over 5 spans) | **PASS** — `1.040` (rig `0.5239`, seq `0.4338` hip widths over 5 spans) |
| Rebound | median peak upward hip accel ratio 0.7–1.43 | **FAIL** — `0.647` over 2 windows | **PASS** — `1.303` over 2 windows |
| Hip tilt | range ≥ 0.85 of sequence & covariance > 0 | **PASS** — `54.769°` = `1.000` of `54.769°` (cov `+4.36e+04`) | **PASS** — `54.769°` = `1.000` of `54.769°` (cov `+4.36e+04`) |

**Verdict:** Before `8 pass, 6 fail` (`7 pass, 7 fail` under `--trunk chest,head`) → After **`14 pass, 0 fail, 0 skip`** under both trunk groupings.

## 2. What was fixed and where we found how

1. **Planted support spans onto a single floor (`--plant-feet`)** — Fixed `Support foot` (`0.0741` → `0.0000 L`), `Slide` (`0.02234` → `0.00003 L/frame`), and `Floor` (`0.0547` → `0.0000 L`).
   - *Source:* `rig-pose retarget --help` (`--plant-feet`) and `@rig-c/pose` `docs/REFERENCE.md` ("### The legs: foreshortening and planted feet — One floor (#85)").
2. **Unclamped frontal leg foreshortening (`--leg-scale 0.68,1.10`) + `"inherit": "noScale"` on shins and feet** — Fixed `Hip vertical range` (`0.265` → `1.049`), lifted-foot lift ratio (`0.217` → `0.933`), and `Rebound` (`0.647` → `1.303`), while keeping `Shin scale` 5th percentile at `0.757 ≥ 0.4` and `SHEAR` at `0.00°` with unsquashed `1.000×` shoes.
   - *Source:* Baseline `retarget` `FEET segment` lines (`min 0.6834 … max 1.0976`), `rig-pose retarget --help` (`--leg-scale`: "FEET prints every segment's picture length ÷ straight ... read the minimum before choosing min"), and `@rig-c/pose` `docs/REFERENCE.md` ("`SHEAR` — `\"inherit\": \"noScale\"` on that bone in the rig spec is the fix").
3. **Calibrated two-foot stance band (`--stance 0.038`)** — Fixed `Two feet` (`0.0873` → `0.0000 L` on two-foot frames, `0/35` lifted frames planted).
   - *Source:* `rig-pose retarget --help` (`--stance`: "The unit is FEET's leg length ... Keep it below the lifted-foot threshold the material is graded at") and `@rig-c/pose` `docs/REFERENCE.md` (`0.8 × tolerance` hysteresis). In `FEET` median-leg units (`~610.8 px` vs `Ls = 722.45 px`), two-foot frames (`≤ 0.02 Ls`) reach `0.0230` and lifted frames (`> 0.04 Ls`) start at `0.0490`; `0.038` (re-entry `0.0304`) separates the two bands cleanly.
4. **Disabled head-nod rotational coupling (`"nod": false` on `head`)** — Fixed `Jitter` under `--trunk chest,head` (`1.101×` → `1.000×`; `head` bone `1.28×` → `1.00×`).
   - *Source:* Baseline `retarget` `NOD` and `JITTER` diagnostic lines, and `@rig-c/pose` `docs/REFERENCE.md` ("## The map: `rig-pose-map/1` — `nod: false`").
5. **Replaced torso scale pair with hip-width scale pair (`r_hip -> l_hip` vs `leg_r0 -> leg_l0`)** — Moved `scale.factor` from `0.46463` (`outside both bands`) into the hip band (`0.66299`).
   - *Source:* Baseline `retarget` `SCALE` message (`"translate" "scale" mid_hip → neck is proportioned unlike the rig; a pair on the legs or hips reads inside a band`).
6. **Restored detached `shin_r` and `shin_l` attachment coordinates in `rig.json`** — Fixed severe visual leg separation where both split shin regions were still centred at `world = (0.00, 275.50)` (the unsplit `shins.png` centre). Exact 0-diff pixel matching of `shin_r.png` (`dx = 0..76` → `worldX = -53.0`) and `shin_l.png` (`dx = 108..182` → `worldX = +54.0`) inside `inputs/rig/images/shins.png` gave local `leg_r1` `(115.681703, -5.653007)` and `leg_l1` `(115.658478, 5.383175)`.
   - *Source:* Visual inspection of `run/evidence/before_sheet.png` (`f0153`, `f0217`) and pixel comparison against `inputs/rig/images/shins.png` and `inputs/rig/painting.png`.
7. **Wired alternate arm/torso sets (`K0`…`K4`) plus `"base_open"` bound across jump 1 (`[[82, 92]]`)** — Swapped behind-back (`K0`), behind-head (`K1`), low-front (`K2`), V-sign (`K3`), and raised-left-hand (`K4`) drawings from `inputs/rig/motion.json`'s `set_K0`…`set_K4`, separating `K0` (`[[0, 23], [63, 81]]`) from `K2` (`[[53, 62], [182, 266]]`) via `sequence.json`'s `cleaned.params.hipsInferred` waistband occlusion record, and prevented `#136`'s behind-torso hold from keeping bent `K0` forearms over the open-arm jump (`f0089`).
   - *Source:* `@rig-c/pose` `docs/REFERENCE.md` ("### Alternate drawings: `alternates`", "A stopgap window: `frames`", "Bound frames: `bind`").

## 3. What could not be fixed and why

Every row of the R3 pass table passed (14/14). Two minor visual/diagnostic limitations remain inherent to 2D single-view retargeting without the source video:
- **`SCALE-PAIR WARN` advisory (`35.68% > 13.04%`):** Because the dancer turns her hips up to ~30° in yaw and leans her torso, every body-18 span (`mid_hip -> neck` 28.0%, `r_shoulder -> l_shoulder` 28.7%, `r_hip -> l_hip` 35.7%) varies by more than 13.04% across the 313 frames. With `--plant-feet` and `--leg-scale`, grounded pelvis motion is driven by the legs rather than `scale.factor`, so the advisory causes no error.
- **Unbound transition frames (`frames 36–52` after `K4`, and `frames 107–117` inside `K1`'s gesture):** Without the source video, we did not force `bind` overrides on `frames 36–52` where `K4`'s left elbow bends past the 25° unaided `artTurn` gate, nor did we clamp arm angles with `turn` (which would introduce step second-differences at switch boundaries).

## 4. What the tools should have done

1. **`@rig-c/pose` should ship `docs/REFERENCE.md` inside its npm tarball.** `README.md` delegates every `rig-pose-map/1` schema rule to `docs/REFERENCE.md`, yet `node_modules/@rig-c/pose/` omits `docs/`.
2. **`rigc` / `rig-parts` should detect split-region attachment offset bugs without requiring `parts.json`.** When `shins.png` was split into `shin_r.png` and `shin_l.png` at the unsplit `(0, 275.5)` centre, `rigc build`, `rig-pose retarget`, `folds`, and `pass-through` all reported green while the rendered legs were visibly severed by 53 units. Flagging two distinct limb slots whose setup bounding boxes overlap >80% at `worldX = 0` (or auto-checking setup composite against `painting.png` when present) would catch this immediately.
3. **`rig-pose retarget`'s behind-torso gap hold (`#136`) should check pose distance before holding behind-torso art across a gap.** Bridging `K0` (`63–80`) into `K1` (`94–176`) held bent behind-back forearms across a wide-open T-arm jump (`81–93`, >90° from both sets), requiring a manual `"bind": [[82, 92]]` base-art override, and added joint-space bridge jitter (`1.22×` on `sleeve_r1`) inside `K1` gaps.
4. **`rig-pose retarget --stance` should accept or print thresholds in straight-leg (`Ls`, 95th-percentile) units alongside `FEET` median-leg units.** Mixing median-leg units in `--stance` with 95th-percentile straight-leg units in `--leg-scale` and grading bars creates an ~18% unit trap (`0.038` FEET legs = `0.032` straight legs).
