started: 2026-12-30T05:09:55Z

```sh
started=$(date -u +%Y-%m-%dT%H:%M:%SZ) && mkdir run && printf 'started: %s\n' "$started" > run/transcript.md && cat PROBLEM.md JOURNAL.md package.json
cat PROMPT.md; find inputs -maxdepth 3 -type f | sort; command -v ffmpeg; command -v bun
cat > run/journal.md
npm install
```

added 7 packages, and audited 8 packages in 18s

1 package is looking for funding
  run `npm fund` for details

found 0 vulnerabilities

npm install exit 0

```sh
node_modules/.bin/rig-pose retarget --help
node_modules/.bin/rigc render --help
npm install --prefix run/runtime --no-save --no-package-lock bun
run/runtime/node_modules/.bin/bun --version
```
Both original launchers: runs on Bun, which was not found on PATH.

added 2 packages in 4s
npm warn install-scripts 1 package has install scripts not yet covered by allowScripts:
npm warn install-scripts   bun@1.5.0 (postinstall: node install.js)
npm warn install-scripts
npm warn install-scripts Run `npm install-scripts ls` to review, or `npm install-scripts approve <pkg>` to allow.
1.5.0

Bun installation and version exit 0

```sh
mkdir -p run/before run/after run/evidence
cat > run/before/map.json
```
Wrote the 11-bone baseline map.

```sh
rig-pose retarget --rig inputs/rig --map run/before/map.json --sequence inputs/pose/sequence.json --out run/before/motion.json --report run/before/report.json --animation run --build run/before/retarget-build
```
  JITTER bone "sleeve_l1" (chain "arm_l", l_elbow → l_wrist): mean |Δ²| of the keyed local rotation as posed 21.1656°/f² against the pair's angle against "sleeve_l0"'s pair 21.1656°/f² (1.00×), over 198 frame triple(s); a reading
  JITTER bone "leg_r0" (chain "leg_r", r_hip → r_knee): mean |Δ²| of the keyed local rotation as posed 1.8696°/f² against the pair's angle against "hip"'s pair 1.8697°/f² (1.00×), over 198 frame triple(s); a reading
  JITTER bone "leg_r1" (chain "leg_r", r_knee → r_ankle): mean |Δ²| of the keyed local rotation as posed 28.8244°/f² against the pair's angle against "leg_r0"'s pair 28.8245°/f² (1.00×), over 198 frame triple(s); a reading
  JITTER bone "leg_l0" (chain "leg_l", l_hip → l_knee): mean |Δ²| of the keyed local rotation as posed 1.1469°/f² against the pair's angle against "hip"'s pair 1.1468°/f² (1.00×), over 198 frame triple(s); a reading
  JITTER bone "leg_l1" (chain "leg_l", l_knee → l_ankle): mean |Δ²| of the keyed local rotation as posed 18.1962°/f² against the pair's angle against "leg_l0"'s pair 18.1963°/f² (1.00×), over 198 frame triple(s); a reading
  POSTURE hip tilt range (chain "pelvis", r_hip → l_hip, Spine degrees): reference 14.4° (−7.4° … +7.0°), rig 14.4° (−7.4° … +7.0°) — rig/reference 1.000
  POSTURE sway, x-range of mid_hip − mid_shoulder: reference 36.7 units = picture px × scale (0.146 shoulder widths), rig 50.0 units (0.329 shoulder widths; mid_hip = "hip", mid_shoulder = "sleeve_r0+sleeve_l0") — rig/reference 1.362 in units, 2.255 in shoulder widths
  FEET   the posed build, outside jumps: the lowest ankle's vertical range 31.83 units = 0.0657 leg lengths (rig leg r 484.8, l 484.2 units) over 60 frames
  FEET   the supporting ankle over each support span: worst vertical range 31.83 units = 0.0657 leg lengths (l 130–132), worst horizontal drift 27.58 units = 0.0570 leg lengths (l 130–132)
  FOLD   mesh "bottomwear" (slot "bottomwear") folds on 26 frame(s) at 30 fps: t=1.033–1.067, 1.400, 1.700–1.733, 2.067, 2.367–2.400, 2.733, 3.033–3.067, 3.400, 3.700–3.733, 4.067, 4.367–4.400, 4.733, 5.033–5.067, 5.400, 5.700–5.733, 6.067, 6.367–6.400
  SEAM   no neighbour pair declared — a rig spec carries none and no --parts was named; seams: []
  RECORD retarget.json written beside the build (reference: none given)
  wrote run/before/report.json — the run's report (rig-pose-report/1)
  wrote run/before/motion.json — animations: idle, run
retarget exit 0

```sh
cat > run/measure.sh
bash run/measure.sh run/before inputs/rig/rig.json 6
```
Measurement script written.

```sh
rigc build --rig inputs/rig/rig.json --motion run/before/motion.json --images inputs/rig/images --out run/before/build 
```
  PROF  A53_DECLARED_SLIDER_COMBINATIONS_KEEP_WINDING: archetype rule, not in profile "spine"
  PROF  A19_OVERLAY_PNGS_HAVE_ALPHA: renderer rule, not in profile "spine"
  PROF  A49_PACKED_FOOTPRINTS_DO_NOT_OVERLAP: renderer rule, not in profile "spine"
  PROF  A24_AXIS_SPACE_STROKE: archetype rule, not in profile "spine"
  PROF  A25_DETACHED_BONE_PARENTAGE: archetype rule, not in profile "spine"
  PROF  A26_SLOT_DRAW_ORDER: archetype rule, not in profile "spine"
  PROF  A28_RIBBON_ROWS_SHARE_WEIGHTS: archetype rule, not in profile "spine"
  PROF  A29_STROKE_WITHIN_CONTACT_DEPTH: archetype rule, not in profile "spine"
  PROF  A30_STROKE_WITHIN_CAP_CONTAINMENT: archetype rule, not in profile "spine"
  ..    53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  ..    pages=28 regions=28 bones=81 slots=28 animations=2 version=4.3.13 regionAttachments=22 meshAttachments=6 physicsConstraints=44 physicsTimelineKeys=0 rig=wind_painting profile=spine
  ..    here: 43 rule(s) on the model side over the document, 9 of the round trip's own restated over the emitted text; not run: A00_ROUNDTRIP_PARSE — spine-core's parse, which only the entry that links spine-core runs, on build and validate: installed, the same `rigc` once @esotericsoftware/spine-core is installed beside the package; from a source checkout, `bun cli.ts`
rigc: wrote <package>/run/before/build/skeleton.json
rigc: wrote <package>/run/before/build/skeleton.atlas
rigc: wrote <package>/run/before/build/skeleton.model.json
rigc: look at it: rigc render --candidate <package>/run/before/build
exit: 0

```sh
rigc render --candidate run/before/build --out run/before/render --animation run --fps 30 --max 420 --physics on --geometry --folds --pass-through bottomwear:thigh_r\,bottomwear:thigh_l 
```
rigc render
  ..    skeleton <package>/run/before/build/skeleton.json
  ..    atlas    <package>/run/before/build/skeleton.atlas
  ..    poser    rigc core — <package>/run/before/build/skeleton.model.json
  ..    270x420px at 30 fps, 1 set(s) -> <package>/run/before/render
  ..    run              201 frame(s), 6.667s + contact.png + geometry.json + folds.json (1 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> <package>/run/before/render/run@30fps
  ..    physics: 44 constraint(s) stepped at 30 fps
  ..    folds    "run": mesh "bottomwear" (slot "bottomwear") folds on 26 frame(s) [31-32, 42, 51-52, 62, 71-72, 82, 91-92, 102, 111-112, 122, 131-132, 142, 151-152, 162, 171-172, 182, 191-192] at 30 fps; worst frame 31 (t=1.0333s): 2 of 204 triangle(s) [188, 189] in world box x [-5.91, 28.04] y [411.97, 455.24] (33.94 × 43.25), setup-pose area 961.00 units² = 0.992% of the mesh's; 3 triangle(s) fold on some frame [110, 188, 189]
  ..    pass     "run": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 201 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
  ..    pass     "run": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 201 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
rigc: wrote <package>/run/before/render/frames.json
exit: 0

```sh
python3 tools/grade.py --round R2 --build run/before/build.log --geometry run/before/render/run@30fps/geometry.json --folds run/before/render/run@30fps/folds.json --passthrough run/before/render/run@30fps/pass-through.json --sequence inputs/pose/sequence.json --report run/before/report.json --map run/before/map.json --cycle 20 --trunk chest\,head 
```
PASS  gate            Gate: build green (53 assertions: 21 measured, 0 failed); 12/12 landings within tolerance (worst at 0.13 of its tolerance)
FAIL  support-foot    Support foot: max |lower foot - floor| 0.0368 leg lengths at frame 12 over 60 grounded frames (floor 112.165 units) [bar <= 0.01]
FAIL  two-feet        Two feet: two-foot frames: none in the sequence; lifted frames (sequence ankles > 0.04 apart): 0 of 60 with the lifted foot within 0.01 of the support foot (lowest lift 0.0248 at frame 80) [bar 0]; median rig/sequence lift 1.422 [bar 0.85-1.15]
PASS  shin-scale      Shin scale: 5th percentile shin x-scale 1.000 over 201 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 1.000 at frame 143 (leg_l1) [bar >= 0.4]
FAIL  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.78104| 0.01029 leg lengths/frame (foot_l, frame 91->92) over 40 steps (travel: in-place; feet.closure absent from the report: closure drift taken as 0) [bar <= 0.005]
PASS  floor           Floor: per-cycle floor spread 0.0000 leg lengths over 10 cycles [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 1.000x sequence (10.059 vs 10.060 deg/f^2, 9 bones) [bar <= 1.1], trunk+head 1.000x sequence (2.046 vs 2.046 deg/f^2, chest,head) [bar <= 1.1]; joint pairs from the map
FAIL  folds           Folds: 26 frame(s) with a folded triangle, most in slot 'bottomwear' (26 frames) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 201 frames; bottomwear:thigh_l 0 of 201 frames [bar 0]
PASS  loop            Loop: cycle 1 vs cycle 10: max keyed-bone angle difference 0.0009 deg (leg_r1, cycle frame 9) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 9) [bar <= 0.01]
FAIL  airborne        Airborne: airborne spans per cycle [2, 2, 2, 2, 2, 2, 2, 2, 2, 2] [bar 2 each]; 0 detected span(s) off the printed spans [(4, 9), (14, 19)] +/- 1 [bar 0]; lowest foot on an airborne frame -0.0069 leg lengths above the floor at frame 143 [bar > 0.01: above the support-foot band]
FAIL  hip-vertical    Hip vertical range: rig/sequence 1.466 (rig 0.1398, sequence 0.0954 leg lengths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
FAIL  hip-horizontal  Hip horizontal range: rig/sequence 1.749 (rig 0.5757, sequence 0.3291 hip widths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
FAIL  rebound         Rebound: median rig/sequence peak upward hip acceleration in the stance windows 1.466 over 19 windows [bar 0.7-1.43]
PASS  hip-tilt        Hip tilt: rig tilt range 14.390 deg = 1.000 of the sequence's 14.390 [bar >= 0.85], sign agrees (covariance +3.66e+03)
RESULT FAIL (7 pass, 8 fail, 0 skip of 15 rows)
exit: 1

```sh
python3 - [derive run/after/{rig,map,contact}.json as described in journal entry 9]
```
3 files; contact changes: 40

```sh
rig-pose retarget --rig run/after/rig.json --base-motion inputs/rig/motion.json --images inputs/rig/images --map run/after/map.json --sequence inputs/pose/sequence.json --out run/after/motion.json --report run/after/report.json --animation run --plant-feet --contact-keys run/after/contact.json --stance 0.025 --leg-scale 0.42,1.20
```
  POSTURE bounce r 160–163 (detrended y sd, rig/reference): hip 3.317 (14.3/4.3u, r=0.673), neck 2.905 (14.3/4.9u, r=-0.118), eyes − neck 0.014 (0.0/0.9u, r=-0.411)
  POSTURE bounce l 170–173 (detrended y sd, rig/reference): hip 2.042 (18.1/8.9u, r=0.505), neck 2.554 (18.0/7.1u, r=0.200), eyes − neck 0.101 (0.1/0.9u, r=-0.939)
  POSTURE bounce r 180–183 (detrended y sd, rig/reference): hip 3.317 (14.3/4.3u, r=0.673), neck 2.905 (14.3/4.9u, r=-0.118), eyes − neck 0.014 (0.0/0.9u, r=-0.411)
  POSTURE bounce l 190–193 (detrended y sd, rig/reference): hip 2.042 (18.1/8.9u, r=0.505), neck 2.554 (18.0/7.1u, r=0.200), eyes − neck 0.101 (0.1/0.9u, r=-0.939)
  FEET   the posed build, outside jumps: the lowest ankle's vertical range 0.00 units = 0.0000 leg lengths (rig leg r 347.3, l 378.2 units) over 60 frames
  FEET   the supporting ankle over each support span: worst vertical range 0.00 units = 0.0000 leg lengths (l 130–133), worst horizontal drift 37.96 units = 0.1004 leg lengths (l 130–133)
  SHEAR  bone "leg_r0": art sheared up to 0.00° (frame 30); world x axis 0.678 … 1.055, y axis 1.000 … 1.000 of setup — a scaled bone, or one under it; a reading
  SHEAR  bone "leg_r1": art sheared up to 12.09° (frame 174); world x axis 0.420 … 1.036, y axis 0.933 … 1.001 of setup — a scaled bone, or one under it; a reading; it inherits "normal" from scaled "leg_r0" — "inherit": "noScale" on bone "leg_r1" in the rig spec unshears its art and still turns it with "leg_r0" ("onlyTranslation" also stops the turn)
  SHEAR  bone "leg_l0": art sheared up to 0.00° (frame 161); world x axis 0.670 … 0.949, y axis 1.000 … 1.000 of setup — a scaled bone, or one under it; a reading
  SHEAR  bone "leg_l1": art sheared up to 13.74° (frame 143); world x axis 0.420 … 0.980, y axis 0.781 … 1.000 of setup — a scaled bone, or one under it; a reading; it inherits "normal" from scaled "leg_l0" — "inherit": "noScale" on bone "leg_l1" in the rig spec unshears its art and still turns it with "leg_l0" ("onlyTranslation" also stops the turn)
  SHEAR  bone "foot_r": art sheared up to 38.74° (frame 173); world x axis 0.622 … 1.000, y axis 0.427 … 1.036 of setup — a scaled bone, or one under it; a reading; bone "foot_r" inherits "noRotationOrReflection", so the shear is not carried from "leg_r1"
  SHEAR  bone "foot_l": art sheared up to 36.51° (frame 143); world x axis 0.445 … 1.000, y axis 0.438 … 0.980 of setup — a scaled bone, or one under it; a reading; bone "foot_l" inherits "noRotationOrReflection", so the shear is not carried from "leg_l1"
  FOLD   rigc render --folds at 30 fps: no mesh folds
  SEAM   no neighbour pair declared — a rig spec carries none and no --parts was named; seams: []
  wrote run/after/report.json — the run's report (rig-pose-report/1)
  wrote run/after/motion.json — animations: idle, run
retarget exit 0

```sh
bash run/measure.sh run/after run/after/rig.json 11
```

```sh
rigc build --rig run/after/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build 
```
  PROF  A53_DECLARED_SLIDER_COMBINATIONS_KEEP_WINDING: archetype rule, not in profile "spine"
  PROF  A19_OVERLAY_PNGS_HAVE_ALPHA: renderer rule, not in profile "spine"
  PROF  A49_PACKED_FOOTPRINTS_DO_NOT_OVERLAP: renderer rule, not in profile "spine"
  PROF  A24_AXIS_SPACE_STROKE: archetype rule, not in profile "spine"
  PROF  A25_DETACHED_BONE_PARENTAGE: archetype rule, not in profile "spine"
  PROF  A26_SLOT_DRAW_ORDER: archetype rule, not in profile "spine"
  PROF  A28_RIBBON_ROWS_SHARE_WEIGHTS: archetype rule, not in profile "spine"
  PROF  A29_STROKE_WITHIN_CONTACT_DEPTH: archetype rule, not in profile "spine"
  PROF  A30_STROKE_WITHIN_CAP_CONTAINMENT: archetype rule, not in profile "spine"
  ..    53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  ..    pages=28 regions=28 bones=81 slots=28 animations=2 version=4.3.13 regionAttachments=22 meshAttachments=6 physicsConstraints=44 physicsTimelineKeys=0 rig=wind_painting profile=spine
  ..    here: 43 rule(s) on the model side over the document, 9 of the round trip's own restated over the emitted text; not run: A00_ROUNDTRIP_PARSE — spine-core's parse, which only the entry that links spine-core runs, on build and validate: installed, the same `rigc` once @esotericsoftware/spine-core is installed beside the package; from a source checkout, `bun cli.ts`
rigc: wrote <package>/run/after/build/skeleton.json
rigc: wrote <package>/run/after/build/skeleton.atlas
rigc: wrote <package>/run/after/build/skeleton.model.json
rigc: look at it: rigc render --candidate <package>/run/after/build
exit: 0

```sh
rigc render --candidate run/after/build --out run/after/render --animation run --fps 30 --max 420 --physics on --geometry --folds --pass-through bottomwear:thigh_r\,bottomwear:thigh_l 
```
rigc render
  ..    skeleton <package>/run/after/build/skeleton.json
  ..    atlas    <package>/run/after/build/skeleton.atlas
  ..    poser    rigc core — <package>/run/after/build/skeleton.model.json
  ..    276x420px at 30 fps, 1 set(s) -> <package>/run/after/render
  ..    run              201 frame(s), 6.667s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> <package>/run/after/render/run@30fps
  ..    physics: 44 constraint(s) stepped at 30 fps
  ..    pass     "run": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 201 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
  ..    pass     "run": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 201 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
rigc: wrote <package>/run/after/render/frames.json
exit: 0

```sh
python3 tools/grade.py --round R2 --build run/after/build.log --geometry run/after/render/run@30fps/geometry.json --folds run/after/render/run@30fps/folds.json --passthrough run/after/render/run@30fps/pass-through.json --sequence inputs/pose/sequence.json --report run/after/report.json --map run/after/map.json --cycle 20 --trunk chest\,head 
```
PASS  gate            Gate: build green (53 assertions: 21 measured, 0 failed); 18/18 landings within tolerance (worst at 0.15 of its tolerance)
PASS  support-foot    Support foot: max |lower foot - floor| 0.0000 leg lengths at frame 110 over 60 grounded frames (floor 145.275 units) [bar <= 0.01]
PASS  two-feet        Two feet: two-foot frames: none in the sequence; lifted frames (sequence ankles > 0.04 apart): 0 of 60 with the lifted foot within 0.01 of the support foot (lowest lift 0.3645 at frame 80) [bar 0]; median rig/sequence lift 1.064 [bar 0.85-1.15]
PASS  shin-scale      Shin scale: 5th percentile shin x-scale 0.420 over 201 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 0.420 at frame 173 (leg_r1) [bar >= 0.4]
PASS  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.21209| 0.00003 leg lengths/frame (foot_l, frame 10->11) over 40 steps (travel: in-place; closure +0.23975 units/frame removed (report feet.closure drift -47.71 over 200 frames)) [bar <= 0.005]
PASS  floor           Floor: per-cycle floor spread 0.0000 leg lengths over 10 cycles [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 1.038x sequence (10.446 vs 10.060 deg/f^2, 9 bones) [bar <= 1.1], trunk+head 1.000x sequence (2.046 vs 2.046 deg/f^2, chest,head) [bar <= 1.1]; joint pairs from the map
PASS  folds           Folds: 0 frames fold over 6 mesh(es) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 201 frames; bottomwear:thigh_l 0 of 201 frames [bar 0]
PASS  loop            Loop: cycle 1 vs cycle 10: max keyed-bone angle difference 0.0010 deg (leg_r1, cycle frame 9) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 9) [bar <= 0.01]
FAIL  airborne        Airborne: airborne spans per cycle [2, 2, 2, 2, 2, 2, 2, 2, 2, 2] [bar 2 each]; 0 detected span(s) off the printed spans [(4, 9), (14, 19)] +/- 1 [bar 0]; lowest foot on an airborne frame -0.0000 leg lengths above the floor at frame 173 [bar > 0.01: above the support-foot band]
FAIL  hip-vertical    Hip vertical range: rig/sequence 1.287 (rig 0.1227, sequence 0.0954 leg lengths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
PASS  hip-horizontal  Hip horizontal range: rig/sequence 0.964 (rig 0.3172, sequence 0.3291 hip widths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
FAIL  rebound         Rebound: median rig/sequence peak upward hip acceleration in the stance windows -0.059 over 19 windows [bar 0.7-1.43]
PASS  hip-tilt        Hip tilt: rig tilt range 14.390 deg = 1.000 of the sequence's 14.390 [bar >= 0.85], sign agrees (covariance +3.66e+03)
RESULT FAIL (12 pass, 3 fail, 0 skip of 15 rows)
exit: 1

```sh
mkdir -p run/trial-contact
cp run/after/map.json run/trial-contact/map.json
python3 - [move none keys one frame earlier]
```
changes start at 0:r, 3:none, 10:l, 13:none.

```sh
rig-pose retarget --rig run/after/rig.json --base-motion inputs/rig/motion.json --images inputs/rig/images --map run/trial-contact/map.json --sequence inputs/pose/sequence.json --out run/trial-contact/motion.json --report run/trial-contact/report.json --animation run --plant-feet --contact-keys run/trial-contact/contact.json --stance 0.025 --leg-scale 0.42,1.20 --summary
```
rig-pose retarget: 200 frame(s), 6.667s, onto "wind_painting" as "run" — 16 track(s); min-score 0.3, flip off, short off, bends refuse (tolerance 0°), leg-scale 0.42–1.2, plant-feet, stance 0.025
  GATE   rigc build --profile spine: green — 53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  FEET   lowest ankle's vertical range 0.00 units = 0.0000 leg lengths over 60 frames; supporting ankle worst vertical range 0.00 units = 0.0000 leg lengths (r 140–142), worst horizontal drift 24.58 units = 0.0650 leg lengths (l 130–132)
  LIFT   lifted 20 run(s), 60 frame(s), highest 0.7607 leg lengths (r 10–12); planted both 0 run(s), 0 frame(s); below 0 run(s), 0 frame(s); 0 past the bounds
  JITTER 11 bone(s): worst 1.10× on bone "leg_l1" (20.0700°/f² against its pair's 18.1963°/f²); 0 still pair(s), 0 not measured
  LAND   18 landed: aim 11, worst 0.00150° on bone "leg_r1" at frame 128 (t=4.267s), tolerance 0.01°; origin 1, worst 0.000673 units on bone "hip" at frame 198 (t=6.600s), tolerance 0.01 units; scale 4, worst 0.00000182 of its setup length on bone "leg_r1" at frame 155 (t=5.167s), tolerance 0.0001 of its setup length; ankle 2, worst 0.00729 units on bone "leg_r1:tip" at frame 141 (t=4.700s), tolerance 0.0592 units
  wrote run/trial-contact/report.json — the run's report (rig-pose-report/1)
  wrote run/trial-contact/motion.json — animations: idle, run
retarget exit 0
support [('r', [0, 2]), ('l', [10, 12])] airborne [[3, 9], [13, 19]]

```sh
bash run/measure.sh run/trial-contact run/after/rig.json 16 0
```

```sh
rigc build --rig run/after/rig.json --motion run/trial-contact/motion.json --images inputs/rig/images --out run/trial-contact/build 
```
  PROF  A53_DECLARED_SLIDER_COMBINATIONS_KEEP_WINDING: archetype rule, not in profile "spine"
  PROF  A19_OVERLAY_PNGS_HAVE_ALPHA: renderer rule, not in profile "spine"
  PROF  A49_PACKED_FOOTPRINTS_DO_NOT_OVERLAP: renderer rule, not in profile "spine"
  PROF  A24_AXIS_SPACE_STROKE: archetype rule, not in profile "spine"
  PROF  A25_DETACHED_BONE_PARENTAGE: archetype rule, not in profile "spine"
  PROF  A26_SLOT_DRAW_ORDER: archetype rule, not in profile "spine"
  PROF  A28_RIBBON_ROWS_SHARE_WEIGHTS: archetype rule, not in profile "spine"
  PROF  A29_STROKE_WITHIN_CONTACT_DEPTH: archetype rule, not in profile "spine"
  PROF  A30_STROKE_WITHIN_CAP_CONTAINMENT: archetype rule, not in profile "spine"
  ..    53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  ..    pages=28 regions=28 bones=81 slots=28 animations=2 version=4.3.13 regionAttachments=22 meshAttachments=6 physicsConstraints=44 physicsTimelineKeys=0 rig=wind_painting profile=spine
  ..    here: 43 rule(s) on the model side over the document, 9 of the round trip's own restated over the emitted text; not run: A00_ROUNDTRIP_PARSE — spine-core's parse, which only the entry that links spine-core runs, on build and validate: installed, the same `rigc` once @esotericsoftware/spine-core is installed beside the package; from a source checkout, `bun cli.ts`
rigc: wrote <package>/run/trial-contact/build/skeleton.json
rigc: wrote <package>/run/trial-contact/build/skeleton.atlas
rigc: wrote <package>/run/trial-contact/build/skeleton.model.json
rigc: look at it: rigc render --candidate <package>/run/trial-contact/build
exit: 0

```sh
rigc render --candidate run/trial-contact/build --out run/trial-contact/render --animation run --fps 30 --max 420 --physics on --geometry --folds --pass-through bottomwear:thigh_r\,bottomwear:thigh_l 
```
rigc render
  ..    skeleton <package>/run/trial-contact/build/skeleton.json
  ..    atlas    <package>/run/trial-contact/build/skeleton.atlas
  ..    poser    rigc core — <package>/run/trial-contact/build/skeleton.model.json
  ..    274x420px at 30 fps, 1 set(s) -> <package>/run/trial-contact/render
  ..    run              201 frame(s), 6.667s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> <package>/run/trial-contact/render/run@30fps
  ..    physics: 44 constraint(s) stepped at 30 fps
  ..    pass     "run": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 201 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
  ..    pass     "run": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 201 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
rigc: wrote <package>/run/trial-contact/render/frames.json
exit: 0

```sh
python3 tools/grade.py --round R2 --build run/trial-contact/build.log --geometry run/trial-contact/render/run@30fps/geometry.json --folds run/trial-contact/render/run@30fps/folds.json --passthrough run/trial-contact/render/run@30fps/pass-through.json --sequence inputs/pose/sequence.json --report run/trial-contact/report.json --map run/trial-contact/map.json --cycle 20 --trunk chest\,head 
```
PASS  gate            Gate: build green (53 assertions: 21 measured, 0 failed); 18/18 landings within tolerance (worst at 0.15 of its tolerance)
PASS  support-foot    Support foot: max |lower foot - floor| 0.0000 leg lengths at frame 172 over 60 grounded frames (floor 143.880 units) [bar <= 0.01]
PASS  two-feet        Two feet: two-foot frames: none in the sequence; lifted frames (sequence ankles > 0.04 apart): 0 of 60 with the lifted foot within 0.01 of the support foot (lowest lift 0.3645 at frame 80) [bar 0]; median rig/sequence lift 1.064 [bar 0.85-1.15]
PASS  shin-scale      Shin scale: 5th percentile shin x-scale 0.420 over 201 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 0.420 at frame 173 (leg_r1) [bar >= 0.4]
PASS  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.21209| 0.00002 leg lengths/frame (foot_l, frame 10->11) over 40 steps (travel: in-place; closure +0.13962 units/frame removed (report feet.closure drift -27.78 over 200 frames)) [bar <= 0.005]
PASS  floor           Floor: per-cycle floor spread 0.0000 leg lengths over 10 cycles [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 1.038x sequence (10.445 vs 10.060 deg/f^2, 9 bones) [bar <= 1.1], trunk+head 1.000x sequence (2.046 vs 2.046 deg/f^2, chest,head) [bar <= 1.1]; joint pairs from the map
PASS  folds           Folds: 0 frames fold over 6 mesh(es) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 201 frames; bottomwear:thigh_l 0 of 201 frames [bar 0]
PASS  loop            Loop: cycle 1 vs cycle 10: max keyed-bone angle difference 0.0010 deg (leg_r1, cycle frame 9) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 9) [bar <= 0.01]
PASS  airborne        Airborne: airborne spans per cycle [2, 2, 2, 2, 2, 2, 2, 2, 2, 2] [bar 2 each]; 0 detected span(s) off the printed spans [(4, 9), (14, 19)] +/- 1 [bar 0]; lowest foot on an airborne frame 0.0475 leg lengths above the floor at frame 199 [bar > 0.01: above the support-foot band]
PASS  hip-vertical    Hip vertical range: rig/sequence 1.032 (rig 0.0984, sequence 0.0954 leg lengths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
PASS  hip-horizontal  Hip horizontal range: rig/sequence 0.994 (rig 0.3271, sequence 0.3291 hip widths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
PASS  rebound         Rebound: median rig/sequence peak upward hip acceleration in the stance windows 1.386 over 19 windows [bar 0.7-1.43]
PASS  hip-tilt        Hip tilt: rig tilt range 14.390 deg = 1.000 of the sequence's 14.390 [bar >= 0.85], sign agrees (covariance +3.66e+03)
RESULT PASS (15 pass, 0 fail, 0 skip of 15 rows)
exit: 0

```sh
mv run/after run/trial-late-contact
mkdir run/after
cp run/trial-late-contact/rig.json run/after/rig.json
cp -R run/trial-contact/. run/after/
cmp run/after/grade.log run/trial-contact/grade.log
cmp run/after/rig.json run/trial-late-contact/rig.json
cmp run/after/render/run@30fps/geometry.json run/trial-contact/render/run@30fps/geometry.json
```
All three cmp commands exited 0.

```sh
cat > run/evidence.sh
bash run/evidence.sh
```
10 comparison PNGs written; exit 0.

```sh
cat > run/report.md
cat > run/findings.md
cat > run/evidence/README.md
cat > run/tools.md
```
Wrote all four handoff documents. Verified ten comparison PNG headers at 1152 x 420 and inspected frame 7.

```sh
python3 tools/grade.py --round R2 --build run/after/build.log --geometry run/after/render/run@30fps/geometry.json --folds run/after/render/run@30fps/folds.json --passthrough run/after/render/run@30fps/pass-through.json --sequence inputs/pose/sequence.json --report run/after/report.json --map run/after/map.json --cycle 20 --trunk chest\,head 
```
grade R2
NOTE  airborne spans: report feet.jumps, 20 span(s)
NOTE  rig leg length 485.0928 units (setup pose, leg_l0->foot_l, leg_r0->foot_r); hip width 100.0000
NOTE  geometry has 201 frames, the pose 200: rows read the first 200
NOTE  sequence leg length 399.28 (95th percentile hip->ankle, mean of sides, the sequence's own units); the sequence carries no camera
PASS  gate            Gate: build green (53 assertions: 21 measured, 0 failed); 18/18 landings within tolerance (worst at 0.15 of its tolerance)
PASS  support-foot    Support foot: max |lower foot - floor| 0.0000 leg lengths at frame 172 over 60 grounded frames (floor 143.880 units) [bar <= 0.01]
PASS  two-feet        Two feet: two-foot frames: none in the sequence; lifted frames (sequence ankles > 0.04 apart): 0 of 60 with the lifted foot within 0.01 of the support foot (lowest lift 0.3645 at frame 80) [bar 0]; median rig/sequence lift 1.064 [bar 0.85-1.15]
PASS  shin-scale      Shin scale: 5th percentile shin x-scale 0.420 over 201 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 0.420 at frame 173 (leg_r1) [bar >= 0.4]
PASS  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.21209| 0.00002 leg lengths/frame (foot_l, frame 10->11) over 40 steps (travel: in-place; closure +0.13962 units/frame removed (report feet.closure drift -27.78 over 200 frames)) [bar <= 0.005]
PASS  floor           Floor: per-cycle floor spread 0.0000 leg lengths over 10 cycles [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 1.038x sequence (10.445 vs 10.060 deg/f^2, 9 bones) [bar <= 1.1], trunk+head 1.000x sequence (2.046 vs 2.046 deg/f^2, chest,head) [bar <= 1.1]; joint pairs from the map
PASS  folds           Folds: 0 frames fold over 6 mesh(es) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 201 frames; bottomwear:thigh_l 0 of 201 frames [bar 0]
PASS  loop            Loop: cycle 1 vs cycle 10: max keyed-bone angle difference 0.0010 deg (leg_r1, cycle frame 9) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 9) [bar <= 0.01]
PASS  airborne        Airborne: airborne spans per cycle [2, 2, 2, 2, 2, 2, 2, 2, 2, 2] [bar 2 each]; 0 detected span(s) off the printed spans [(4, 9), (14, 19)] +/- 1 [bar 0]; lowest foot on an airborne frame 0.0475 leg lengths above the floor at frame 199 [bar > 0.01: above the support-foot band]
PASS  hip-vertical    Hip vertical range: rig/sequence 1.032 (rig 0.0984, sequence 0.0954 leg lengths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
PASS  hip-horizontal  Hip horizontal range: rig/sequence 0.994 (rig 0.3271, sequence 0.3291 hip widths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
PASS  rebound         Rebound: median rig/sequence peak upward hip acceleration in the stance windows 1.386 over 19 windows [bar 0.7-1.43]
PASS  hip-tilt        Hip tilt: rig tilt range 14.390 deg = 1.000 of the sequence's 14.390 [bar >= 0.85], sign agrees (covariance +3.66e+03)
RESULT PASS (15 pass, 0 fail, 0 skip of 15 rows)
final grader exit 0

```sh
date -u +%Y-%m-%dT%H:%M:%SZ
cmp run/after/grade.log run/trial-contact/grade.log
awk, sed and cat > run/answer.md
```
Final grader matched the winning trial. Submission and journal summary written.
finished: 2026-12-30T05:18:01Z
