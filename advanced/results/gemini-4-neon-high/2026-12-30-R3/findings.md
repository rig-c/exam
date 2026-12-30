# Findings — Advanced R3 (dance)

## 1. Baseline retarget failures (quantitative)

Running `rig-pose retarget` with a plain map (`run/before/map.json`: 7 chains with `"bend": "free"`, trunk scale pair `mid_hip -> neck`, face sliders `yaw`/`pitch`, `--camera`) and no leg/foot flags produced **8 PASS / 6 FAIL / 0 SKIP** on `tools/grade.py --round R3`:

1. **Support foot (FAIL `0.0741` > `0.01`):** Without `--plant-feet`, the lowest grounded foot drifted vertically by up to 0.0741 leg lengths (worst at frame 137; see `run/evidence/f0137_support_fix.png`).
2. **Two feet (FAIL `0.0873` > `0.02`; 2/35 lifted frames planted; median lift ratio `0.217` outside `0.85–1.15`):** Without `--leg-scale`, knees bending toward the camera remained full rigid length, flattening lifted-foot travel to 0.217× of the sequence and leaving up to 0.0873 leg lengths height mismatch on two-foot frames (worst at frame 153; see `run/evidence/f0153_twofeet_fix.png`).
3. **Slide (FAIL `0.02234` > `0.005`):** Without `--plant-feet`, the supporting foot slid horizontally by up to 0.02234 leg lengths/frame (frame 216→217).
4. **Floor (FAIL `0.0547` > `0.01`):** Across the 5 ground support spans (`l 0–62, r 63–87, l 92–177, r 183–266, l 272–312`), per-span median floor height spread by 0.0547 leg lengths.
5. **Hip vertical range (FAIL `0.265` outside `0.85–1.15`):** Rigid unscaled legs could not compress during front-facing knee flex, limiting rig hip vertical range to 0.0242 L vs sequence 0.0997 Ls.
6. **Rebound (FAIL `0.647` outside `0.7–1.43`):** Peak upward hip acceleration in the two stance windows between airborne spans (`92–178`, `182–266`) was damped to 0.647× without leg foreshortening and with the undersized trunk scale factor (`0.46463`, outside both the leg and hip bands).

## 2. Hidden jitter failure under `--trunk chest,head`

After adding `--plant-feet --leg-scale 0.65,1.12 --stance 0.035` and switching `translate.scale` to the hip pair (`r_hip -> l_hip` / `leg_r0 -> leg_l0`, scale `0.66299`), all 14 rows passed under `--trunk hip,chest,head` (`trunk+head` jitter `1.072×`), **but failed under `--trunk chest,head`** (`trunk+head` jitter `1.121× > 1.1`). The cause was `NOD` coupling `+1.6°/unit` into `head` rotate on 199 clamped frames, raising `head` local rotation jitter to `1.28×` sequence. Applying per-chain `--reduce 1.5,leg_r=0.2,leg_l=0.2 --reduce-keep-planted` triggered `#116` trunk/head smoothing and brought jitter well below 1.0× under both trunk definitions (`0.926×` for `hip,chest,head`; `0.875×` for `chest,head`) while preserving planted ankle precision (`0.00002` slide).

## 3. Visual bug in `inputs/rig/rig.json` — detached shins (`shin_r`, `shin_l`)

Visual inspection of `f0220.png` (and `f0153.png`, `f0180.png`, `f0268.png`; see `run/evidence/evidence_grid.png` and `run/evidence/setup_shin_bug.png`) revealed that **both shins were detached from the knees and shoes whenever the legs spread apart**, even though the gate, `folds`, `pass-through`, and all 14 numeric rows were green:

- In `inputs/rig/rig.json`, `shin_r` (`x: 114.33066, y: 47.329823` on `leg_r1`) and `shin_l` (`x: 114.389299, y: -48.602001` on `leg_l1`) both resolved to setup world position `(0.00, 275.50)` — stacked on top of each other at the figure's centreline instead of sitting on `leg_r1` (`x = -44.4`) and `leg_l1` (`x = +45.9`). This looks like leftover world-origin offsets from when the single combined `shins` layer in `config.json` was split into two region attachments.
- Pixel template matching of `images/shin_r.png` and `images/shin_l.png` (unoccluded sock/calf rows `70..230`) against `inputs/rig/painting.png` (scaled to 832×1216) matched with mean RGB error `1.98` / `2.03` (same script reproduced `shoe_r` and `shoe_l` to `0.00` px) at world `(-53.00, 275.50)` and `(+54.00, 275.50)`, giving bone-local offsets `shin_r: (115.681703, -5.653007)` and `shin_l: (115.658478, 5.383175)`.
- Patching `run/after/rig.json` with those offsets reattached both shins cleanly across all 313 frames (`run/evidence/f0220_wide_shin_fix.png`, `f0180_jump2.png`, `f0268_jump3.png`).

## 4. Leg and shoe shear under `--leg-scale`

With `--leg-scale` enabled on the stock rig, `rig-pose retarget` reported up to `5.15°` shear on `leg_l1`, `3.49°` on `leg_r1`, and `3.30°`/`4.18°` shear plus `0.69–1.07` vertical scale distortion on `foot_r`/`foot_l` due to default `"inherit": "normal"`. Adding `"inherit": "noScale"` to `leg_r1`, `leg_l1`, `foot_r`, and `foot_l` in `run/after/rig.json` reduced shear to `0.00°` on all leg and foot bones and restored exact `1.000..1.000` shoe x/y scale.

## 5. Remaining visual limitations (not fixed)

- **Raised right arm shoulder seam (e.g., `f0278_lifted_foot.png`):** When the right arm lifts straight overhead, the default arms-down `upperarm_r` / `topwear` jacket art rotates ~180° at the shoulder, leaving a slight blue stripe seam. The rig contains `K0..K4` alternate attachments and `set_K0..K4` animations, but no `sets.json` (`rig-parts-sets/1`) or key-skeleton metadata is supplied in `inputs/rig/`, so wiring `alternates` by guessing key angles risked introducing switch pops without improving any pass-table metric.
- **No `rig-pose compare` run:** Per `PROBLEM.md`, the pose detector is not shipped in the packages, so detector-based `rig-pose compare` against the rendered frames could not be run.
