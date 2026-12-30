# Report — Advanced R1 (walk)

## 1. Pass table: before → after

Units: rig setup leg length `L = 485.0928` units (`hip` width `84.0000` units); sequence straight leg length `Ls = 426.70` px; `224` pose frames (`7` cycles × `32` frames at `30` fps; `225` rendered frames).

| Measure | Bar | Before (`run/before/`) | After (`run/after/`) |
| --- | --- | --- | --- |
| **Gate** | green, every bone landed | **PASS** — build green (`53` assertions: `21` measured, `0` failed); `11/11` landings within tolerance (worst `0.12` of tolerance) | **PASS** — build green (`53` assertions: `21` measured, `0` failed); `17/17` landings within tolerance (worst `0.12` of tolerance) |
| **Support foot** | max \|lower foot − floor\| ≤ `0.01` L | **FAIL** — `0.0330` L at frame `183` over `224` grounded frames (floor `131.988` units) | **PASS** — `0.0000` L at frame `183` over `224` grounded frames (floor `154.391` units) |
| **Two feet** | two-foot diff ≤ `0.02` L; `0` lifted frames ≤ `0.01` L; median rig/seq lift `0.85–1.15` | **FAIL** — two-foot max diff `0.0074` L (frame `203`, `35` frames); lifted: `168` of `168` within `0.01` L (lowest `-0.0097` L at frame `42`), median lift ratio `-0.010` | **PASS** — two-foot max diff `0.0000` L (frame `203`, `35` frames); lifted: `0` of `168` within `0.01` L (lowest `0.0256` L at frame `221`), median lift ratio `0.913` |
| **Shin scale** | 5th percentile shin x-scale ≥ `0.4` | **PASS** — p05 `1.000` over `225 × 2` shins (`min 1.000` at frame `81`, `leg_l1`) | **PASS** — p05 `0.631` over `225 × 2` shins (`min 0.451` at frame `165`, `leg_r1`) |
| **Slide** | support-foot move (in-place residual) ≤ `0.005` L/frame | **FAIL** — `0.00552` L/frame (`foot_l`, frame `104->105`, scale `1.05348`, no closure) | **PASS** — `0.00002` L/frame (`foot_l`, frame `7->8`, scale `1.02835`, closure `-0.18139` units/frame removed) |
| **Floor** | per-cycle floor spread ≤ `0.01` L | **PASS** — `0.0000` L over `7` cycles | **PASS** — `0.0000` L over `7` cycles |
| **Jitter** | mean \|Δ²\| ratio ≤ `1.1×` (limbs; trunk+head) | **PASS** — limbs `1.000×` (`0.941` vs `0.941` deg/f², `8` bones), trunk+head `1.000×` (`0.719` vs `0.719` deg/f², `chest,head`) | **PASS** — limbs `0.988×` (`0.929` vs `0.941` deg/f², `8` bones), trunk+head `1.000×` (`0.719` vs `0.719` deg/f², `chest,head`) |
| **Folds** | `0`, with physics on | **PASS** — `0` frames fold over `6` meshes | **PASS** — `0` frames fold over `6` meshes |
| **Pass-through** | `bottomwear:thigh_r`, `bottomwear:thigh_l` `0` frames | **PASS** — `0` of `225` frames on both pairs | **PASS** — `0` of `225` frames on both pairs |
| **Loop** | cycle 1 vs 7: angle ≤ `1.0°`, `hip`/feet pos ≤ `0.01` L | **PASS** — `0.0000°` (`sleeve_l1`, f26), `0.0000` L (`foot_r`, f10) | **PASS** — `0.0000°` (`sleeve_l1`, f26), `0.0000` L (`foot_r`, f9) |
| **Verdict** | `10 / 10` PASS | **FAIL (`7` pass, `3` fail)** | **PASS (`10` pass, `0` fail)** |

*(Additional visual fix outside the 10 rows: leg/shoe `SHEAR` reduced from `1.94°`/`2.58°` on `leg_r1`/`leg_l1` and `13.35°`/`9.03°` with `0.467×` vertical shoe squash on `foot_r`/`foot_l` down to `0.00°` and `1.000×` axes across all six bones.)*

## 2. What I fixed and where I found how

1. **Mapped limbs with `"bend": "free"`, left `foot_r`/`foot_l` unmapped, and left `reach` off `trunk` (`run/map.json`, `run/after/map.json`):**
   - *Where found:* `@rig-c/pose` public `docs/REFERENCE.md`, section **"The map: `rig-pose-map/1`"** (and **"What it does"** → `REACH-ORIGIN` / `POSE_BEND_ONE_WAY`).
   - *Why:* `foot_r`/`foot_l` have no toe landmark in body-18 (`MAP_CHAIN_JOINTS` if included); `leg_r1` (`0.18°`) and `leg_l1` (`0.28°`) are near-straight (`< 0.5°`, refused under `"bend": "rest"`) and front-facing limbs cross; `chest` sits halfway (`180 / 360 = 0.50`) up `hip -> neck`, where `reach: true` would amplify trunk jitter by `1 / (1 - 0.5) = 2.00×` past the `1.1×` bar.
2. **Changed `translate.scale` from shoulders to the hip line (`r_hip -> l_hip` / `leg_r0 -> leg_l0` in `run/after/map.json`):**
   - *Where found:* `rig-pose retarget` `SCALE` diagnostic in Entry 3 (`SCALE  outside both bands: scale.factor 1.05348 sizes the figure as neither its legs nor its hips do — "translate" "scale" r_shoulder → l_shoulder is proportioned unlike the rig; a pair on the legs or hips reads inside a band`) and `docs/REFERENCE.md`, **"The map: `rig-pose-map/1`"** (`translate.scale`).
   - *Effect:* Moved `scale.factor` from `1.05348` (`outside both bands`) to `1.02835` (`within` the hip band `0.98453–1.02835`), with no `SCALE-PAIR WARN`.
3. **Enabled `--plant-feet` (`Support foot`, `Slide`, `Floor`, `Loop`):**
   - *Where found:* `rig-pose retarget --help` (`--plant-feet`), Entry 3's `TRAVEL` message (`sequence declares travel: in-place but --plant-feet is off`), and `docs/REFERENCE.md`, **"The legs: foreshortening and planted feet"** (`--plant-feet`, *In place*, *One floor*, *A loop's floor*).
   - *Effect:* Planted all 15 support spans onto one floor (`y = 154.391`), tracked the supporting ankle's scaled picture `x` under `"travel": "in-place"`, and closed the `+40.45`-unit loop drift (`-0.18139` units/frame), cutting `Support foot` from `0.0330` to `0.0000` L and `Slide` from `0.00552` to `0.00002` L/frame.
4. **Enabled `--leg-scale 0.45,1.02` (`Two feet` lift, `Shin scale`):**
   - *Where found:* Entry 3's `FEET segment` lines (`bone "leg_r1" (r_knee → r_ankle): picture length ÷ straight length ... min 0.4511 · median 0.8408 · max 1.0089`), `rig-pose retarget --help` (`--leg-scale`), and `docs/REFERENCE.md`, **"The legs: foreshortening and planted feet"**.
   - *Effect:* Held the sequence's entire `0.4511 … 1.0089` foreshortening range with `0` clamped frames (whereas the dance example `0.8,1.05` would have clamped `leg_r1` at `0.8` and left the swing foot dragging), lifting all `168` lifted-foot frames cleanly (`median rig/sequence lift = 0.913`) while keeping 5th-percentile shin x-scale at `0.631 ≥ 0.4` (`min 0.451`).
5. **Enabled `--stance 0.025` (`Two feet` double-support band):**
   - *Where found:* `rig-pose retarget --help` (`--stance`: *"Keep it below the lifted-foot threshold the material is graded at"*) and `docs/REFERENCE.md`, **"The legs: foreshortening and planted feet"** (`--stance`).
   - *Effect:* `0.025` `FEET` leg lengths (`r 9.8` / `l 10.1` px, `0.0231` / `0.0237` of straight leg) plants every `≤ 0.02 Ls` (`8.53` px) two-foot frame to `0.0000` L height difference without planting any `> 0.04 Ls` (`17.07` px) lifted frame.
6. **Set `"inherit": "noScale"` on `leg_r1`/`leg_l1` and `"inherit": "onlyTranslation"` on `foot_r`/`foot_l` in `run/after/rig/rig.json`:**
   - *Where found:* Entry 8's `SHEAR` diagnostic on `leg_r1`/`leg_l1` (`"inherit": "noScale" on bone "leg_r1" in the rig spec unshears its art and still turns it with "leg_r0" ("onlyTranslation" also stops the turn)`), visual inspection of `f0165.png`, and `node_modules/@rig-c/core/docs/AUTHORING.md` (`§3.2` / `§4.4` bone `inherit` modes).
   - *Effect:* Eliminated all shin shear (`1.94°`/`2.58°` → `0.00°`) and eliminated the `13.35°`/`9.03°` shoe shear and `0.467×` vertical boot squash on lifted frames (`foot_r`/`foot_l` world x and y axes now `1.000 … 1.000`).

## 3. What I could not fix and why

1. **Dynamic leg draw-order swapping during left-leg swing (`f0018.png`):**
   - In `rig.json`'s setup draw order, `foot_l, shin_l, thigh_l` sit in front of `foot_r, shin_r, thigh_r`. In a face-on walk, the lifted swing foot folds backward behind the supporting leg: right-leg swing frames draw behind `leg_l` properly, but on left-leg swing frames (`13–23` of each cycle) the lifted left leg draws in front of the supporting right shin.
   - `rig-pose retarget --draw-order depth` is built for this exact case, **but** it requires per-frame derived depth written by `rig-pose clean --depth walk` (`DRAWORDER_NO_DEPTH` without it). Because `inputs/pose/sequence.json` was pre-cleaned without `--depth walk` (and re-running `clean` on an already-cleaned sequence would double-smooth joint trajectories and break SHA-256 provenance against the round's `inputs/pose/sequence.json`), `--draw-order depth` could not be used.
2. **Forearms behind the flared skirt (`bottomwear`) and `42` speed-vs-height support contradiction frames:**
   - The rig's setup draw order puts `forearm_l/r` and `upperarm_l/r` behind `bottomwear`/`topwear`, and `inputs/rig/` ships no `layout.json` (`rig-parts-layout/1`) or alternate front-arm slots, so hands passing near the flared skirt stay behind its silhouette.
   - On `42` of `224` frames (`18.8%`), `FEET` notes that ankle vertical speed contradicts ankle height, but because the in-place walk's ground speed is `< 0.01` leg lengths/frame (`#379`), `retarget` falls back to ankle height rather than vertical speed, and without the source video we have no ground-truth contact sheet from which to author `--contact-keys`.

## 4. What the tools should have done

1. **`@rig-c/pose` npm tarball should ship `docs/REFERENCE.md` (and `RELEASING.md`):** `node_modules/@rig-c/pose/README.md` links to `docs/REFERENCE.md` over twenty times as the source of truth (including the entire `rig-pose-map/1` schema, which is absent from `README.md` and `--help`), yet `docs/` is omitted from the published npm package.
2. **`rig-pose retarget` `SHEAR` diagnostic should not say `"so the shear is not carried"` on `noRotationOrReflection` bones:** When `foot_r` inherited `"noRotationOrReflection"` from scaled `leg_r1`, `SHEAR` printed `art sheared up to 13.35° ... world x axis 0.992 … 1.000, y axis 0.467 … 1.009 ... bone "foot_r" inherits "noRotationOrReflection", so the shear is not carried from "leg_r1"`. Because `noRotationOrReflection` still inherits parent non-uniform scale, it *does* squash and shear the child; the message should recommend `"inherit": "onlyTranslation"` for non-rotating leaf bones (such as feet) under scaled shins, and `@rig-c/parts` should emit `"noScale"` on shins and `"onlyTranslation"` on `noRotationOrReflection` feet by default, or `retarget --leg-scale` should warn clearly.
3. **`rig-pose retarget` should allow deriving `--depth walk|run` on the fly from an already-cleaned sequence:** Requiring `clean --depth walk` at clean time locks out `--draw-order depth`, `--depth-scale`, and `--depth-shade` whenever a consumer receives a finalized `rig-pose-sequence/1` file that was cleaned without `--depth`. Since derived depth is a pure function of the cleaned joint positions (`clean` runs depth derivation *after* smoothing and holds), `retarget` could compute it without mutating the sequence.
4. **`rig-pose retarget --stance` and `grade.py` / `LEG-SCALE` should share one leg-length unit:** `--leg-scale` and `PROBLEM.md` bars measure against straight leg length (95th percentile `hip -> ankle`), while `--stance` measures in `FEET` median `hip -> ankle` length, forcing manual conversion (`STANCE unit` line) to avoid planting lifted feet.
