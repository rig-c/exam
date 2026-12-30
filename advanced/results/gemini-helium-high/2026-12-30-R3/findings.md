# Findings — R3 (dance), gemini-helium-high

## 1. Root causes of baseline failures (9/14 → 14/14)
1. **Rigid leg bones (`--leg-scale` off):**
   - `inputs/pose/sequence.json` has significant foreshortening on legs (`leg_r0` 0.8025–1.0976, `leg_r1` 0.6834–1.0681, `leg_l0` 0.8023–1.0082, `leg_l1` 0.6939–1.0832 relative to 95th-percentile straight lengths).
   - Without `--leg-scale`, rigid legs caused `support-foot` (0.0626 at f219), `two-feet` (0.0873 at f153; 2/35 lifted planted; ratio 0.217), `floor` spread (0.0231), `hip-vertical` (0.265), and `rebound` (1.456) to fail.
   - Setting `--leg-scale 0.65,1.10` eliminated clamping on all 4 segments (`shin-scale` p05 0.757 ≥ 0.4) and brought `floor` (0.0079), `hip-vertical` (1.049), `hip-horizontal` (1.040), `rebound` (1.334), and lifted frames (0/35 planted, ratio 0.933) inside their pass bars.
2. **Free-foot float/penetration on two-foot frames (`--stance` off):**
   - After enabling `--leg-scale`, 63 grounded two-foot frames still drifted by > 0.01 L (worst 0.0308 at f251).
   - Because `retarget --stance` uses FEET's median leg length (`~610.8 px`) while `grade.py` uses `Ls` (`722.45 px`, 95th percentile), the two-foot band (`0.02 Ls = 14.45 px ≈ 0.0237` median legs) and lifted-foot band (`0.04 Ls = 28.90 px ≈ 0.0473` median legs) sit well below `--help`'s example `0.07` (`42.8 px = 0.059 Ls`, which would plant lifted frames).
   - Setting `--stance 0.035` (`r 21.3 / l 21.5 px`) pinned every two-foot frame to `0.0000` difference and kept all 35 lifted frames unplanted (`0/35`, lowest lift `0.0390`, ratio `0.933`).

## 2. Visual defect caught only by inspecting rendered frames
- In `inputs/rig/rig.json`, both `shin_r` (`local y: +47.329823`) and `shin_l` (`local y: -48.602001`) still carried offsets anchored to the pre-split `shins.png` (`182×289`) centre (`worldX = 0.0, worldY = 275.5`).
- In setup pose and close-legged frames, the shins overlapped at the centre line; when the legs spread (e.g. `f0153`, `f0179`, `f0219`, `f0251`, `f0268`), the knees and socks detached visibly from both the thighs and the shoes.
- Pixel template matching against `inputs/rig/images/shins.png` gave exact offsets with `mean_diff = 0.000`:
  - `shin_r.png` (`76×289`): `x0 = 0`, `dx = -53.00 px` → `leg_r1` local `(115.681687, -5.652955)`
  - `shin_l.png` (`74×289`): `x0 = 108`, `dx = +54.00 px` → `leg_l1` local `(115.658470, 5.383082)`
- Auditing all other region attachments in `inputs/rig/rig.json` confirmed no other split-centre bug (`thigh_*`, `shoe_*`, `upperarm_*`, `forearm_*` all align with their bones).
- Fixing these in `run/after/rig.json` and rebuilding/re-rendering resolved the visual detachment while keeping all 14 grader rows PASS (`folds: 0`, `pass-through: 0/313`). See `run/evidence/compare_before_after_f0219.png`.

## 3. Advisory diagnostics & unfixed observations
- `SCALE-PAIR WARN r_shoulder → l_shoulder`: picture-length variation `28.68% > 13.04%`. Kept shoulder scale because `hip-vertical` (1.049), `hip-horizontal` (1.040), `rebound` (1.334), and `two-feet` lift ratio (0.933) all sit cleanly within their bars.
- `NOD bone "head"`: neck-length clamp (±1.421 units) acted on 200 frames and coupled into `head` rotate (+1.6°/u) and face pitch (+2.8°/u), giving `head` local jitter `1.28×` on its own. Combined `trunk+head` jitter is `1.060× ≤ 1.1` (PASS), so `"nod": false` was not needed.
- `FACE` sliders: `yaw` mapped to slider `yaw` (`-16.6° … +24.6°` inside `[-30, 30]°`) and `pitch` mapped to slider `pitch` (`-13.6° … +13.5°` inside `[-25, 25]°`), 1:1 with no knee compression (`r=1.000`).
- Alternate drawing sets (`K0`–`K4`): not bound in `run/map.json` because `folds` is already 0, `pass-through` is 0/313, and side-by-side renders look clean without art switching.
