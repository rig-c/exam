# Findings — Advanced R3 (dance), gemini-4-carbon-medium

## 1. Baseline ("Put it on") diagnostic readings

Running `rig-pose retarget` with a baseline 7-chain map (`run/before/map.json`, `"bend": "free"` on the four limbs, `translate.scale` on `mid_hip -> neck` vs `hip -> neck`, `face` sliders `yaw` and `pitch`, and no `--plant-feet` / `--stance` / `--leg-scale` / `alternates`) passed the build and landing gate (`14/14` landings) and detected the three canonical jump spans (`88–91`, `179–181`, `267–269`), but failed 6 of 14 rows under `--trunk hip,chest,head` (7 of 14 under `--trunk chest,head`):

1. **Unplanted feet and rigid 2D legs (`Support foot`, `Two feet`, `Slide`, `Floor`, `Hip vertical range`):**
   - Without `--plant-feet`, `hip` translated directly by `mid_hip × 0.46463`, leaving the lower foot up to `0.0741 L` off the floor (frame 137), sliding horizontally up to `0.02234 L/frame` (`foot_r`, frame `216 -> 217`), and spreading per-span floor medians across `0.0547 L`.
   - Without `--stance` and `--leg-scale`, hip tilt and limb angles separated the feet by up to `0.0873 L` on two-foot frames (frame 153), while frontal knee bends could not shorten the 2D legs: median rig/sequence lift on lifted frames was only `0.217` (2 of 35 lifted frames fell inside `0.01 L` of the support foot), and per-span hip vertical range was only `0.265` of the sequence's (`0.0242 L` vs `0.0997 Ls`).
2. **Mismatched trunk-to-leg figure scale (`Rebound`):**
   - `SCALE` reported `0.46463` rig units/px (`rig 201.00 / pose median 432.60`) and warned `outside both bands` against the rig's leg band (`0.71774–0.85571`) and hip band (`0.51590–0.66299`). Because the character is drawn with anime proportions (long legs, short torso), scaling `hip` travel by `0.46463` while `L / Ls = 518.8746 / 722.45 = 0.7182` compressed pelvis upward acceleration to `0.46463 / 0.7182 = 0.647`, below the `0.7` rebound floor.
3. **Head-nod coupling into `head` rotation (`Jitter`):**
   - `NOD` clamped vertical eye-to-neck travel (`±1.421` units) on 199/313 frames and coupled `+1.6°/unit` into `head`'s `rotate` track, raising `head` local-rotation jitter to `1.28×` (`1.3546` vs `1.0561 deg/f^2`). When `grade.py` evaluated `--trunk chest,head`, combined trunk+head jitter read `1.101×` (`> 1.1` FAIL).

## 2. Visual inspection findings (`run/evidence/before_sheet.png`)

Inspecting the side-by-side renders against `inputs/pose/stick.mp4` exposed two major visual defects that none of the numeric pass-table checks flagged:

1. **Broken `shin_r` and `shin_l` attachment offsets in `inputs/rig/rig.json`:**
   - On wide-stance frames (`f0153`, `f0217`), both shins detached laterally from the knees and ankles by ~50 rig units, leaving empty gaps above the socks and above the shoes.
   - Comparing `rig.json` setup transforms against `inputs/rig/images/shins.png` (`182×289`), `shin_r.png` (`76×289`), and `shin_l.png` (`74×289`) showed that both split shin attachments still had world setup centres at `(0.00, 275.50)` — the centre of the unsplit `shins.png` layer (`local y = +47.329823` on `leg_r1`, `local y = -48.602001` on `leg_l1`).
   - Pixel-exact sub-image matching against `shins.png` gave `max_diff = 0` at `dx = 0..76` for `shin_r.png` (`worldX = -53.0, worldY = 275.5`) and `dx = 108..182` for `shin_l.png` (`worldX = +54.0, worldY = 275.5`). Inverting `leg_r1` and `leg_l1` setup world matrices yielded exact local attachment offsets `(115.681703, -5.653007)` and `(115.658478, 5.383175)`, reducing opaque-pixel MAE against `painting.png` from `38.74 / 38.33` to `9.26 / 10.15`.
2. **Front-drawn base arms over behind-body / raised-hand gestures, and behind-torso gap bridging across jump 1:**
   - `inputs/rig/motion.json` ships five alternate key-pose animations (`set_K0` hands behind back, `set_K1` hands behind head, `set_K2` hands low in front, `set_K3` V-sign, `set_K4` left hand up).
   - `K0` and `K2` share near-identical 2D arm directions (`2–21°` apart), but `inputs/pose/sequence.json`'s `cleaned.params.hipsInferred` record separates them cleanly: the waistband reader succeeded unobstructed on `frames 0–49` and `64–74` (hands behind back → `K0`), whereas it declined `frames 50–51, 61, 182–242, 244–266` with `"covered: a wrist in front of the waist"` (hands low in front → `K2`).
   - After enabling `K0`…`K4`, `retarget`'s `#136` behind-torso hold bridged `K0` (`frames 63–80`) directly into `K1` (`frames 94–176`), keeping bent `K0_forearm_*` attachments visible across the wide-open T-arm jump (`frames 82–92`, visible on `f0089`). Adding a bound base-art set (`"base_open"` with `"bind": [[82, 92]]`) restored straight front/open arms across jump 1.

## 3. Unit calibration for `--leg-scale` and `--stance`

- `FEET segment` reported picture-length ÷ straight-length across all four leg bones spanning `0.6834 … 1.0976`. Setting `--leg-scale 0.68,1.10` enclosed the entire sequence spread with **0 clamped frames**, preserving lifted-foot ankle heights (`median rig/sequence lift = 0.933`) while keeping 5th-percentile shin x-scale at `0.757` (`min 0.694`, well above the `0.4` bar). Setting `"inherit": "noScale"` on `leg_r1`, `leg_l1`, `foot_r`, and `foot_l` kept `SHEAR` at `0.00°` and preserved unit shoe size (`1.000`).
- Sequence two-foot frames (`≤ 0.02 Ls = 14.45 px`) reach `0.0230` in `FEET` median-leg units (`~610.8 px`), whereas lifted frames (`> 0.04 Ls = 28.90 px`) start at `0.0490` `FEET` leg lengths (frame 278). Choosing `--stance 0.038` (`23.2 px`, hysteresis re-entry `0.8 × 0.038 = 0.0304 > 0.0230`) planted every two-foot frame (`max height difference = 0.0000 L`) without planting a single lifted frame (`0 of 35` within `0.01 L`, `lowest lift = 0.0390 L`).
