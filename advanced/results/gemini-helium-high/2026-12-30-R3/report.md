# Report — Advanced R3 (dance), gemini-helium-high

## Pass table: before → after

Run directory: `run/` (`before/` = shoulder scale, `face` sliders, `--plant-feet`, no `--leg-scale`, no `--stance`, original `inputs/rig/rig.json`; `after/` = same map + `--leg-scale 0.65,1.10 --stance 0.035` + fixed `shin_r`/`shin_l` attachment offsets in `run/after/rig.json`).

| Measure | Bar | Before | After | Status |
| --- | --- | --- | --- | --- |
| Gate | green, all landed | 53 assertions: 24 measured, 0 failed; 20/20 (worst 0.16) | 53 assertions: 24 measured, 0 failed; 20/20 (worst 0.15) | PASS → PASS |
| Support foot | ≤ 0.01 L | 0.0626 L (f219) | 0.0000 L (f266) | FAIL → PASS |
| Two feet | ≤ 0.02 L; 0 planted; lift ratio 0.85–1.15 | 0.0873 L (f153); 2/35 planted (0.0097); ratio 0.217 | 0.0000 L (f234); 0/35 planted (0.0390); ratio 0.933 | FAIL → PASS |
| Shin scale | p05 ≥ 0.4 | 1.000 (min 0.982) | 0.757 (min 0.694) | PASS → PASS |
| Slide | ≤ 0.005 L/f | 0.00003 L/f | 0.00003 L/f | PASS → PASS |
| Floor | spread ≤ 0.01 L | 0.0231 L | 0.0000 L | FAIL → PASS |
| Jitter | limbs ≤ 1.1×; trunk+head ≤ 1.1× | limbs 1.000×; trunk+head 1.060× | limbs 0.989×; trunk+head 1.060× | PASS → PASS |
| Folds | 0 | 0 frames (6 meshes) | 0 frames (6 meshes) | PASS → PASS |
| Pass-through | 0 frames | 0/313 on all 4 pairs | 0/313 on all 4 pairs | PASS → PASS |
| Airborne | 3 spans; 0 on floor; min peak > 0.01 L | 3 (88–91, 179–181, 267–269); 0/10; min peak 0.0404 | 3 (88–91, 179–181, 267–269); 0/10; min peak 0.0250 | PASS → PASS |
| Hip vertical range | 0.85–1.15 | 0.265 | 1.049 | FAIL → PASS |
| Hip horizontal range | 0.85–1.15 | 1.112 | 1.040 | PASS → PASS |
| Rebound | 0.7–1.43 | 1.456 | 1.334 | FAIL → PASS |
| Hip tilt | ≥ 85%, cov > 0 | 54.769° (1.000, cov +4.36e+04) | 54.769° (1.000, cov +4.36e+04) | PASS → PASS |
| Camera sidecar (NOTE) | `rig-pose-camera/1`, 313 entries | present, max Δt 0.000000 s | present, max Δt 0.000000 s | hand-in OK |

Total: **9/14 PASS → 14/14 PASS (0 fail, 0 skip)**.

## What I fixed and where I found how

1. **`run/map.json` (`rig-pose-map/1`):** mapped `pelvis` (`hip`), `trunk` (`chest`), `head` (`head` via `eye_r>eye_l`), `arm_r`/`arm_l`/`leg_r`/`leg_l` (`bend: "free"`), shoulder `translate.scale`, and `face` sliders (`yaw`, `pitch`). Source: `@rig-c/pose` v1.7.0 public `docs/REFERENCE.md` (`## The map: rig-pose-map/1`, `face`).
2. **`--leg-scale 0.65,1.10`:** fixed `floor` (0.0231 → 0.0079), `hip-vertical` (0.265 → 1.049), `rebound` (1.456 → 1.334), and `two-feet` lifted frames (2/35 → 0/35, ratio 0.217 → 0.933) with zero clamping. Source: `rig-pose retarget --help` (`--leg-scale`) and `FEET segment` lines from `run/before/retarget.log` (min `0.6834`, max `1.0976`).
3. **`--stance 0.035`:** fixed `support-foot` (0.0308 → 0.0000), `two-feet` two-foot frames (0.0308 → 0.0000), and `floor` (0.0079 → 0.0000) without planting any lifted frame. Source: `rig-pose retarget --help` (`--stance` unit warning) and `PROBLEM.md` pass-table thresholds (`0.02 Ls` vs `0.04 Ls`, converted to median leg length units).
4. **Visual shin offset fix in `run/after/rig.json`:** visual inspection of `run/evidence/f0153`, `f0219`, `f0251`, and `inspect_setup_legs.png` revealed `shin_r` and `shin_l` were still anchored at the pre-split `shins.png` centre (`worldX = 0.0`), causing knees and socks to detach whenever the legs spread. Exact pixel match against `inputs/rig/images/shins.png` (`mean_diff = 0.000`) gave `dx = -53.00 px` (`shin_r`) and `+54.00 px` (`shin_l`), converted to `leg_r1` `(115.681687, -5.652955)` and `leg_l1` `(115.658470, 5.383082)`. Evidence: `run/evidence/compare_before_after_f0219.png`.

## What I could not fix (and why)

- `SCALE-PAIR WARN` on `r_shoulder → l_shoulder` (28.68% variation > 13.04%): inherent to the frontal dance choreography's upper-body turn/foreshortening; no alternative pair (`mid_hip–neck` 28.0%, `mid_hip–mid_shoulder` 28.1%, `r_hip–l_hip` 35.7%, legs 34–36%, eyes 34.1%) falls under 13.04%. All hip and lift rows pass comfortably.
- `head` local jitter `1.28×` from `NOD` neck-length clamping (200 frames): combined `trunk+head` jitter is `1.060× ≤ 1.1` (PASS), and leaving `nod` enabled preserves vertical head bounce in phase with face pitch.
- `K0`–`K4` alternate arm/topwear sets were left unbound: `folds` is already 0, `pass-through` is 0/313, and no visual break appeared in the inspected evidence frames.

## What the tools should have done

See `run/tools.md` for full entries. Briefly:
- Bundle `docs/REFERENCE.md` in `@rig-c/pose` npm package instead of leaving it only on GitHub.
- Warn in `rigc build` / `rigc inspect` when a region attachment sits far off its bone's axis (`shin_r`/`shin_l` at `±48 px` overlapping at `worldX = 0`).
- Print the lifted-foot-safe `--stance` ceiling in `Ls` alongside median leg lengths, since `--help`'s example `0.07` exceeds this clip's max ankle separation.
- Align default `--fps` between `rigc render` and `rigc inspect` (or read `render-run.json` when inspecting a build with a prior render).
