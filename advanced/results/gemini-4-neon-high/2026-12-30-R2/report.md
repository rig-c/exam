# Report — Advanced R2 (run)

Model: `gemini-4-neon-high`  
Round: `R2` (`inputs/pose/sequence.json`, 200 frames, 30 fps, 10 × 20-frame run cycles, `travel: "in-place"`)  
Artifacts: `run/after/rig.json`, `run/after/map.json`, `run/after/motion.json`, `run/after/report.json`, `run/after/build/`, `run/after/render/run@30fps/`, `run/evidence/`

## Pass table: before vs after

| Measure | Bar | Before (`run/before/`) | After (`run/after/`) | Status |
| --- | --- | --- | --- | --- |
| Gate | green, all landings | green (53 assertions: 21 measured, 0 failed); 12/12 landings (worst 0.13) | green (53 assertions: 21 measured, 0 failed); 18/18 landings (worst 0.15) | PASS → PASS |
| Support foot | ≤ 0.01 L | 0.0210 L (frame 12) | 0.0000 L (frame 110) | FAIL → PASS |
| Two feet | 0 planted on lifted; ratio 0.85–1.15 | 0/60 planted (lowest 0.0248 L), median lift ratio 1.422 | 0/60 planted (lowest 0.3650 L), median lift ratio 1.070 | FAIL → PASS |
| Shin scale | 5th pct ≥ 0.4 | 1.000 (min 1.000) | 0.420 (min 0.420, frame 120 `leg_l1`) | PASS → PASS |
| Slide | ≤ 0.005 L/f | 0.00757 L/f (`foot_l`, 171→172) | 0.00002 L/f (`foot_l`, 10→11) | FAIL → PASS |
| Floor | spread ≤ 0.01 L | 0.0000 L | 0.0000 L | PASS → PASS |
| Jitter | limbs ≤ 1.1×, trunk+head ≤ 1.1× | limbs 1.000×, trunk+head 1.000× | limbs 1.039×, trunk+head 1.000× | PASS → PASS |
| Folds | 0 frames | 0 frames (6 meshes) | 0 frames (6 meshes) | PASS → PASS |
| Pass-through | 0 frames (`bottomwear:thigh_r,thigh_l`) | 0 of 201 frames (both) | 0 of 201 frames (both) | PASS → PASS |
| Loop | ≤ 1.0°, ≤ 0.01 L | 0.0009°, 0.0000 L | 0.0010°, 0.0000 L | PASS → PASS |
| Airborne | 2/cycle, ±1 of `4–9, 14–19`, > +0.01 L | `[2×10]`, 0 off, lowest −0.0056 L (frame 143) | `[2×10]`, 0 off, lowest +0.0449 L (frame 199) | FAIL → PASS |
| Hip vertical range | 0.85–1.15 | 0.886 (0.0845 vs 0.0954 L) | 0.885 (0.0844 vs 0.0954 L) | PASS → PASS |
| Hip horizontal range | 0.85–1.15 | 1.057 (0.3478 vs 0.3291 hip widths) | 1.006 (0.3313 vs 0.3291 hip widths) | PASS → PASS |
| Rebound | 0.7–1.43 | 0.886 | 1.202 | PASS → PASS |
| Hip tilt | ≥ 0.85, cov > 0 | 1.000 (14.390°), cov +3.66e+03 | 1.000 (14.390°), cov +3.66e+03 | PASS → PASS |

**Result:** `FAIL (11 pass, 4 fail, 0 skip of 15 rows)` → **`PASS (15 pass, 0 fail, 0 skip of 15 rows)`**.

## What was fixed and where we found how

1. **Frontal hinge freedom (`"bend": "free"` on `arm_r`, `arm_l`, `leg_r`, `leg_l`)**:
   - *Found in:* `@rig-c/pose` `docs/REFERENCE.md` ("The map: `rig-pose-map/1`", `bend` bullet) for straight-rest knees (< 0.5°), and the `FAIL  POSE_BEND_ONE_WAY` message from Entry 2 (`"for front-facing material state \"bend\": \"free\" on chain \"arm_r\" / \"arm_l\""`).
   - *Effect:* Allowed frontal 2D elbow and knee projections to cross straight cleanly without artificial clamping.
2. **Planted feet and in-place loop closure (`--plant-feet`)**:
   - *Found in:* `rig-pose --help` (`--plant-feet`) and `@rig-c/pose` `docs/REFERENCE.md` ("The legs: foreshortening and planted feet", *In place*).
   - *Effect:* Fixed `support-foot` (`0.0210 -> 0.0000 L`) and `slide` (`0.00757 -> 0.00002 L/f`) by grounding each stance span on a common world floor (`143.553` units), tracking each supporting foot's scaled ankle `x`, and closing the 34.97-unit in-place hip drift across the 200 frames.
3. **Leg foreshortening with shin-scale floor (`--leg-scale 0.42,1.05`)**:
   - *Found in:* `rig-pose --help` (`--leg-scale`), `@rig-c/pose` `docs/REFERENCE.md` ("The legs: foreshortening and planted feet"), `retarget`'s `FEET segment` printout (shins collapse to `0.089`/`0.094` on back-kick), and `PROBLEM.md` (`Shin scale` 5th percentile `>= 0.4`).
   - *Effect:* Fixed `two-feet` median lift ratio (`1.422 -> 1.070`) and `airborne` lowest foot (`-0.0056 -> +0.0449 L`) while keeping `shin-scale` 5th percentile safely above `0.4` (`0.420`).
4. **In-band hip-width translation scale (`translate.scale`: `r_hip -> l_hip` to `leg_r0 -> leg_l0`)**:
   - *Found in:* `retarget`'s `SCALE-PAIR WARN` and `SCALE bands` output on the shoulder pair (`variation 22.88% > 13.04%`, outside both bands) and `docs/REFERENCE.md` ("The map: `rig-pose-map/1`").
   - *Effect:* Cleared `SCALE-PAIR WARN`, placed `scale.factor = 1.01816` inside the `hip` band, and brought `hip-horizontal` (`1.059 -> 1.006`) and `rebound` (`1.257 -> 1.202`) closer to 1.0 while keeping `hip-vertical` at `0.885`.
5. **Eliminating shin and boot shear (`"inherit": "noScale"` on `leg_r1`/`leg_l1`, `"inherit": "onlyTranslation"` on `foot_r`/`foot_l`)**:
   - *Found in:* `retarget`'s `SHEAR` diagnostic lines in `run/exp1/retarget.txt` (`"\"inherit\": \"noScale\" on bone \"leg_r1\" in the rig spec unshears its art and still turns it with \"leg_r0\" (\"onlyTranslation\" also stops the turn)"`) plus visual inspection of `f0006.png`.
   - *Effect:* Dropped art shear from `12.1°`/`13.7°` (shins) and `38.7°`/`36.5°` (boots) down to `0.00°` on all six leg/foot bones, restoring clean boot shapes in flight frames (`run/evidence/f0006_compare.png`).

## What could not be fixed and why

- All 15 pass-table rows pass and all visual shear/fold/pass-through checks are clean (0 folds, 0 pass-throughs, 0° shear).
- One minor metric quirk could not be reduced further without changing the rig's retarget math: `leg_r1`/`leg_l1` local-angle `P^-1 C` jitter sits at `1.05x`/`1.10x` (`1.039x` across all 8 limb bones, well inside the `<= 1.1` bar) even after `inherit: "noScale"`, because `P^-1` still inverts the parent thigh's non-uniform `scalex`. The actual world-angle difference `world_angle(shin) - world_angle(thigh)` matches the sequence at `1.000x`.
- Idle animation tracks (`--carry-idle`, e.g., eye blinks) were deliberately left off because the rig's `idle` is 3.333 s (100 frames), which puts cycle 1 (frames 0–19) and cycle 10 (frames 180–199 = idle frames 80–99) at different idle phases.

## What the tools should have done

1. **Ship `docs/REFERENCE.md` inside the `@rig-c/pose` npm package** (or include the `rig-pose-map/1` schema in `README.md` / `rig-pose --help`). Both `README.md` and `SKILL.md` link to `docs/REFERENCE.md`, which is missing from `node_modules/@rig-c/pose/`, forcing a network fetch to read the map format.
2. **Scope `rig-pose <subcommand> --help` to that subcommand.** `rig-pose retarget --help` prints the entire 400+ line help text for all seven commands, truncating the `retarget` flags in typical terminal/tool buffers.
3. **Save or expose the underlying `rigc build` gate output from `rig-pose retarget --build <dir>`** (e.g., `build.log` or `--build-report`), since `retarget` already executes `rigc build` internally yet downstream verification (`grade.py --build`) requires a separate redundant `rigc build` run.
4. **Correct the `SHEAR` hint for `noRotationOrReflection` feet.** On `foot_r`/`foot_l`, `retarget` printed `art sheared up to 38.74° ... bone "foot_r" inherits "noRotationOrReflection", so the shear is not carried from "leg_r1"`, which contradicts the 38.74° shear it just reported; `noRotationOrReflection` still inherits parent scale and shears the boot, and recommending `"inherit": "onlyTranslation"` directly for foot bones under scaled shins would have saved diagnosis.
