# Report — Advanced R3 (dance)

## 1. Pass table: before → after

Graded with `tools/grade.py --round R3 --feet foot_l,foot_r --hip hip --trunk hip,chest,head` (plus cross-checked with `--trunk chest,head`).

| Measure | Bar | Before (`run/before/`) | After (`run/after/`) |
| --- | --- | --- | --- |
| Gate | green, every bone landed | PASS — 24/24 assertions, 14/14 landings (worst 0.15× tol) | PASS — 24/24 assertions, 22/22 landings (worst 0.99× tol) |
| Support foot | ≤ 0.01 L | FAIL — `0.0741` L (f137, 299 grounded) | PASS — `0.0003` L (f262, 299 grounded) |
| Two feet | two-foot ≤ 0.02 L; lifted 0 planted, ratio 0.85–1.15 | FAIL — two-foot `0.0873` L (f153); 2/35 planted (min `0.0097`); ratio `0.217` | PASS — two-foot `0.0003` L (f262); 0/35 planted (min `0.0390`); ratio `0.933` |
| Shin scale | 5th pct ≥ 0.4 | PASS — `1.000` (min `1.000`) | PASS — `0.757` (min `0.694` at f96) |
| Slide | ≤ 0.005 L/frame | FAIL — `0.02234` L/f (`foot_r` f216→217) | PASS — `0.00002` L/f (`foot_l` f133→134) |
| Floor | ≤ 0.01 L spread | FAIL — `0.0547` L over 5 spans | PASS — `0.0000` L over 5 spans |
| Jitter | limbs ≤ 1.1×, trunk+head ≤ 1.1× | PASS (`hip,chest,head`) — limbs `1.000×`, trunk+head `1.060×` (NOTE: `chest,head` before reduce was FAIL `1.121×`) | PASS — limbs `0.941×`, trunk+head `0.926×` (`hip,chest,head`); limbs `0.948×`, trunk+head `0.875×` (`chest,head`) |
| Folds | 0, physics on | PASS — `0` over 6 meshes | PASS — `0` over 6 meshes |
| Pass-through | 0 frames (4 pairs) | PASS — `0/313` on all 4 pairs | PASS — `0/313` on all 4 pairs |
| Airborne | 3 spans, 0 grounded, peak > 0.01 L | PASS — 3 spans (`88-91, 179-181, 267-269`), 0/10 grounded, min peak `0.0835` L | PASS — 3 spans (`88-91, 179-181, 267-269`), 0/10 grounded, min peak `0.0506` L |
| Hip vertical range | 0.85–1.15 | FAIL — `0.265` (rig `0.0242` vs seq `0.0997` L) | PASS — `1.049` (rig `0.1150` vs seq `0.0997` L) |
| Hip horizontal range | 0.85–1.15 | PASS — `1.094` (rig `0.5355` vs seq `0.4338` hw) | PASS — `1.040` (rig `0.5239` vs seq `0.4338` hw) |
| Rebound | 0.7–1.43 | FAIL — `0.647` over 2 windows | PASS — `1.303` over 2 windows |
| Hip tilt | ≥ 0.85, cov > 0 | PASS — `1.000` (54.769°/54.769°, cov `+4.36e+04`) | PASS — `1.000` (54.769°/54.769°, cov `+4.36e+04`) |
| **Result** | 14/14 PASS | **FAIL (8 pass, 6 fail, 0 skip)** | **PASS (14 pass, 0 fail, 0 skip)** |

Camera submission check: `NOTE  camera submission: present, rig-pose-camera/1, 313 entries, t = report frameTimes (max difference 0.000000 s)` (`run/after/camera.json`).

## 2. What was fixed and where found

1. **Front-facing hinge bends (`"bend": "free"` on `arm_r`, `arm_l`, `leg_r`, `leg_l`):**
   - *Where found:* `FAIL  POSE_BEND_ONE_WAY` diagnostic output from initial `rig-pose retarget` (`seen from the front, the side a hinge's picture falls on is not its limit, so for front-facing material state "bend": "free" on chain ...`) and `@rig-c/pose` `docs/REFERENCE.md` ("The map: `rig-pose-map/1`").
2. **Map translation scale (`r_hip -> l_hip` / `leg_r0 -> leg_l0`, `0.66299`):**
   - *Where found:* Baseline `SCALE` diagnostic (`SCALE outside both bands: scale.factor 0.46463 sizes the figure as neither its legs nor its hips do — "translate" "scale" mid_hip → neck is proportioned unlike the rig; a pair on the legs or hips reads inside a band`) and `docs/REFERENCE.md` ("The map: `rig-pose-map/1`").
3. **Ground pinning, floor alignment, leg foreshortening, and calibrated stance (`--plant-feet --leg-scale 0.65,1.12 --stance 0.035`):**
   - *Where found:* `npx rig-pose --help` (`--plant-feet`, `--leg-scale`, `--stance`), `@rig-c/pose` `docs/REFERENCE.md` ("The legs: foreshortening and planted feet"), and baseline `FEET segment` readout (`min 0.6834 .. max 1.0976`, `FEET` median leg `608.6/613.1 px` vs `Ls = 722.45 px`). Choosing `0.65,1.12` avoided clamping the shin fold at `0.6834`; choosing `--stance 0.035` (~21.4 px) sat cleanly between the grader's two-foot band (`0.02 Ls` ≈ 14.5 px) and lifted-foot band (`0.04 Ls` ≈ 28.9 px), whereas the README default `0.07` (~42.8 px) would have planted lifted frames.
   - *Fixed:* `support-foot` (`0.0741` → `0.0003`), `two-feet` (`0.0873` / `0.217` → `0.0003` / `0.933`), `slide` (`0.02234` → `0.00002`), `floor` (`0.0547` → `0.0000`), `hip-vertical` (`0.265` → `1.049`), and `rebound` (`0.647` → `1.303`).
4. **Trunk + head jitter smoothing (`--reduce 1.5,leg_r=0.2,leg_l=0.2 --reduce-keep-planted`):**
   - *Where found:* `@rig-c/pose` `docs/REFERENCE.md` ("Few keys: `--reduce`", `#116` trunk smoothing, `#251` `--reduce-keep-planted`, `#320` parent held to tightest child) after checking `--trunk chest,head` revealed `1.121×` jitter caused by `NOD` coupling on `head` (`1.28×`).
   - *Fixed:* `trunk+head` jitter dropped to `0.926×` (`hip,chest,head`) and `0.875×` (`chest,head`) while preserving planted support accuracy (`0.00002` slide).
5. **Detached shins in `inputs/rig/rig.json` (`shin_r`, `shin_l` attachment offsets in `run/after/rig.json`):**
   - *Where found:* Visual inspection of rendered frames (`f0220.png`) and `rigc inspect --show art,bones,names --zoom leg_r1:80` (`run/evidence/setup_shin_bug.png`), which showed both shins stacked at setup world `x = 0.00` instead of on `leg_r1` (`-44.4`) / `leg_l1` (`+45.9`). Exact offsets (`shin_r: 115.681703, -5.653007`; `shin_l: 115.658478, 5.383175`) were recovered by matching unoccluded sock pixels against `inputs/rig/painting.png` (mean RGB diff `1.98` / `2.03`).
   - *Fixed:* Both shins reattach seamlessly to knees and shoes on every frame (see `run/evidence/f0220_wide_shin_fix.png`, `f0180_jump2.png`, `f0268_jump3.png`).
6. **Leg and shoe shear under `--leg-scale` (`"inherit": "noScale"` on `leg_r1`, `leg_l1`, `foot_r`, `foot_l` in `run/after/rig.json`):**
   - *Where found:* `rig-pose retarget` `SHEAR` diagnostic (`"inherit": "noScale" on bone "leg_r1" ... unshears its art and still turns it with "leg_r0"`).
   - *Fixed:* Eliminated up to `5.15°` shin shear and `0.69–1.07` shoe vertical squashing (`0.00°` shear, `1.000..1.000` shoe scale across all 313 frames).

## 3. What could not be fixed and why

- **Overhead right-arm shoulder seam (`f0278_lifted_foot.png`):** Rotating the arms-down `upperarm_r` region ~180° overhead leaves a slight jacket-stripe seam at the shoulder. Although `rig.json` includes `K0..K4` attachments and `set_K0..K4` poses, `inputs/rig/` does not ship a `sets.json` (`rig-parts-sets/1`) or key-skeleton coordinate specification for `alternates`; inventing key angles by hand would be ungrounded and risked switch pops.
- **Detector-based `rig-pose compare`:** The pose detector is not part of the installed packages (`PROBLEM.md`), so keypoint comparison on the rendered frames could not be executed.

## 4. What the tools should have done

1. **Ship `docs/REFERENCE.md` inside the `@rig-c/pose` npm package:** Both `README.md` and `skills/rig-pose/SKILL.md` point to `docs/REFERENCE.md` as the sole specification for `rig-pose-map/1` (including `face`, `chains`, `aim`, `translate.scale`, and `--reduce`), yet `docs/` is omitted from the published npm tarball (`node_modules/@rig-c/pose/`). Packing `docs/REFERENCE.md` (just as `rig-c` and `@rig-c/parts` pack `docs/AUTHORING.md`) removes an unnecessary offline/discovery failure.
2. **Warn on setup-pose region attachment detachment (`rigc build` / `rig-pose retarget`):** `inputs/rig/rig.json` placed `shin_r` and `shin_l` 47–48 units laterally off their bones (`leg_r1`, `leg_l1`), stacking both shins at `worldX = 0` so the legs broke apart whenever the stance widened. Yet `rigc build`, `rig-pose retarget`, `folds`, and `pass-through` all passed cleanly without a single warning. A setup-pose attachment-to-bone offset sanity check (flagging any limb region whose centre sits far off its bone axis, e.g., `|y| > 0.5 × image width` or overlapping a sibling limb) would catch this immediately.
3. **Harmonise or cross-report `--stance` units against straight leg length (`Ls`):** `--stance` takes `FEET`'s median hip→ankle length (`610.9 px`), whereas `--leg-scale` and the pass-table bars use the 95th-percentile straight leg length (`722.5 px`, a 1.18× difference). Printing the `--stance` threshold alongside the sequence's ankle-height distribution (or reporting both median-leg and 95th-percentile straight-leg fractions even before `--stance` is supplied) would prevent accidentally copying the README's `0.07` and planting lifted feet.
4. **Report combined `trunk+head` jitter and `NOD` jitter impact:** `rig-pose retarget` printed per-bone `JITTER` lines (`head: 1.28×`) without highlighting that `NOD`'s clamped-y rotation coupling (`+1.6°/unit`) pushes combined `chest,head` jitter over `1.1×` (`1.121×`) unless `--reduce` is enabled. A concise `JITTER` note suggesting `--reduce` whenever a `NOD`-coupled head exceeds `1.1×` would save a full rebuild-and-grade iteration.
5. **Make `rigc inspect --out` consistent or clarify in top-level usage:** `rigc build --out` and `rigc render --out` take a directory, while `rigc inspect --out` requires a `.png` file path and fails with exit 2 on a directory path. Supporting either a directory (writing `<dir>/inspect.png`) or stating `--out <file.png>` in `rigc --help` avoids the mismatch.
