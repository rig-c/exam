started: 2026-12-30T04:46:47Z

$ npm install

added 7 packages, and audited 8 packages in 43s

1 package is looking for funding
  run `npm fund` for details

found 0 vulnerabilities
(exit 0)

$ npx rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --animation walk --out run/before/motion.json --report run/before/report.json --build run/before/build
  GATE   rigc build --profile spine: green — 53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  LAND   bone "chest" aim — worst |reached − asked| 0.000495° at frame 204 (t=6.800s); the tolerance is 0.01°
  LAND   bone "head" aim — worst |reached − asked| 0.000932° at frame 172 (t=5.733s); the tolerance is 0.01°
  LAND   bone "sleeve_r0" aim — worst |reached − asked| 0.000885° at frame 157 (t=5.233s); the tolerance is 0.01°
  LAND   bone "sleeve_r1" aim — worst |reached − asked| 0.00100° at frame 87 (t=2.900s); the tolerance is 0.01°
  LAND   bone "sleeve_l0" aim — worst |reached − asked| 0.000881° at frame 102 (t=3.400s); the tolerance is 0.01°
  LAND   bone "sleeve_l1" aim — worst |reached − asked| 0.00123° at frame 200 (t=6.667s); the tolerance is 0.01°
  LAND   bone "leg_r0" aim — worst |reached − asked| 0.000481° at frame 158 (t=5.267s); the tolerance is 0.01°
  LAND   bone "leg_r1" aim — worst |reached − asked| 0.000931° at frame 117 (t=3.900s); the tolerance is 0.01°
  LAND   bone "leg_l0" aim — worst |reached − asked| 0.000497° at frame 49 (t=1.633s); the tolerance is 0.01°
  LAND   bone "leg_l1" aim — worst |reached − asked| 0.000854° at frame 1 (t=0.033s); the tolerance is 0.01°
  LAND   bone "hip" origin — worst |reached − asked| 0.000585 units at frame 217 (t=7.233s); the tolerance is 0.01 units
  JITTER bone "chest" (chain "trunk", mid_hip → neck): mean |Δ²| of the keyed local rotation as posed 0.3221°/f² against the pair's angle 0.3220°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "head" (chain "head", r_eye → l_eye): mean |Δ²| of the keyed local rotation as posed 1.1165°/f² against the pair's angle against "chest"'s pair 1.1163°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "sleeve_r0" (chain "arm_r", r_shoulder → r_elbow): mean |Δ²| of the keyed local rotation as posed 0.6010°/f² against the pair's angle against "chest"'s pair 0.6011°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "sleeve_r1" (chain "arm_r", r_elbow → r_wrist): mean |Δ²| of the keyed local rotation as posed 1.3383°/f² against the pair's angle against "sleeve_r0"'s pair 1.3382°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "sleeve_l0" (chain "arm_l", l_shoulder → l_elbow): mean |Δ²| of the keyed local rotation as posed 0.8606°/f² against the pair's angle against "chest"'s pair 0.8606°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "sleeve_l1" (chain "arm_l", l_elbow → l_wrist): mean |Δ²| of the keyed local rotation as posed 1.3512°/f² against the pair's angle against "sleeve_l0"'s pair 1.3510°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "leg_r0" (chain "leg_r", r_hip → r_knee): mean |Δ²| of the keyed local rotation as posed 0.5359°/f² against the pair's angle 0.5360°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "leg_r1" (chain "leg_r", r_knee → r_ankle): mean |Δ²| of the keyed local rotation as posed 1.4110°/f² against the pair's angle against "leg_r0"'s pair 1.4112°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "leg_l0" (chain "leg_l", l_hip → l_knee): mean |Δ²| of the keyed local rotation as posed 0.5391°/f² against the pair's angle 0.5390°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "leg_l1" (chain "leg_l", l_knee → l_ankle): mean |Δ²| of the keyed local rotation as posed 0.8879°/f² against the pair's angle against "leg_l0"'s pair 0.8879°/f² (1.00×), over 222 frame triple(s); a reading
  FEET   the posed build, outside jumps: the lowest ankle's vertical range 29.11 units = 0.0600 leg lengths (rig leg r 485.0, l 484.9 units) over 224 frames
  FEET   the supporting ankle over each support span: worst vertical range 30.69 units = 0.0633 leg lengths (l 0–11), worst horizontal drift 55.92 units = 0.1153 leg lengths (l 28–43)
  FOLD   rigc render --folds at 30 fps: no mesh folds
  SEAM   no neighbour pair declared — a rig spec carries none and no --parts was named; seams: []
  RECORD retarget.json written beside the build (reference: none given)
  made directory run/before — it did not exist; --out run/before/motion.json and --report run/before/report.json are written into it
  wrote run/before/report.json — the run's report (rig-pose-report/1)
  wrote run/before/motion.json — animations: idle, walk
(exit 0)

$ npx rigc build --rig inputs/rig/rig.json --motion run/before/motion.json --images inputs/rig/images --out run/before/rigc-build > run/before/build.txt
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
rigc: wrote <package>/run/before/rigc-build/skeleton.json
rigc: wrote <package>/run/before/rigc-build/skeleton.atlas
rigc: wrote <package>/run/before/rigc-build/skeleton.model.json
rigc: look at it: rigc render --candidate <package>/run/before/rigc-build
(exit 0)

$ npx rigc render --candidate run/before/rigc-build --animation walk --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/before/render
rigc render
  ..    skeleton <package>/run/before/rigc-build/skeleton.json
  ..    atlas    <package>/run/before/rigc-build/skeleton.atlas
  ..    poser    rigc core — <package>/run/before/rigc-build/skeleton.model.json
  ..    158x256px at 30 fps, 1 set(s) -> <package>/run/before/render
  ..    walk             225 frame(s), 7.467s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> <package>/run/before/render/walk@30fps
  ..    physics: 44 constraint(s) stepped at 30 fps
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 225 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 225 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
rigc: wrote <package>/run/before/render/frames.json
(exit 0)

$ python3 tools/grade.py --round R1 --geometry run/before/render/walk@30fps/geometry.json --sequence inputs/pose/sequence.json --report run/before/report.json --build run/before/build.txt --folds run/before/render/walk@30fps/folds.json --passthrough run/before/render/walk@30fps/pass-through.json --map run/map.json --cycle 32 --feet foot_l,foot_r --hip hip --trunk chest,head > run/before/grade.txt
grade R1
NOTE  airborne spans: report feet.jumps, 0 span(s)
NOTE  rig leg length 485.0928 units (setup pose, leg_l0->foot_l, leg_r0->foot_r); hip width 84.0000
NOTE  geometry has 225 frames, the pose 224: rows read the first 224
NOTE  sequence leg length 426.70 (95th percentile hip->ankle, mean of sides, the sequence's own units); the sequence carries no camera
PASS  gate            Gate: build green (53 assertions: 21 measured, 0 failed); 11/11 landings within tolerance (worst at 0.12 of its tolerance)
FAIL  support-foot    Support foot: max |lower foot - floor| 0.0330 leg lengths at frame 183 over 224 grounded frames (floor 131.988 units) [bar <= 0.01]
FAIL  two-feet        Two feet: two-foot frames: max height difference 0.0074 leg lengths at frame 203 over 35 [bar <= 0.02]; lifted frames (sequence ankles > 0.04 apart): 168 of 168 with the lifted foot within 0.01 of the support foot (lowest lift -0.0097 at frame 42) [bar 0]; median rig/sequence lift -0.010 [bar 0.85-1.15]
PASS  shin-scale      Shin scale: 5th percentile shin x-scale 1.000 over 225 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 1.000 at frame 81 (leg_l1) [bar >= 0.4]
FAIL  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.05348| 0.00552 leg lengths/frame (foot_l, frame 104->105) over 209 steps (travel: in-place; feet.closure absent from the report: closure drift taken as 0) [bar <= 0.005]
PASS  floor           Floor: per-cycle floor spread 0.0000 leg lengths over 7 cycles [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 1.000x sequence (0.941 vs 0.941 deg/f^2, 8 bones) [bar <= 1.1], trunk+head 1.000x sequence (0.719 vs 0.719 deg/f^2, chest,head) [bar <= 1.1]; joint pairs from the map
PASS  folds           Folds: 0 frames fold over 6 mesh(es) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 225 frames; bottomwear:thigh_l 0 of 225 frames [bar 0]
PASS  loop            Loop: cycle 1 vs cycle 7: max keyed-bone angle difference 0.0000 deg (sleeve_l1, cycle frame 26) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 10) [bar <= 0.01]
RESULT FAIL (7 pass, 3 fail, 0 skip of 10 rows)
(exit 1)

$ npx rig-pose retarget --rig inputs/rig --map run/after/map.json --sequence inputs/pose/sequence.json --animation walk --plant-feet --leg-scale 0.45,1.02 --stance 0.025 --out run/after/motion.json --report run/after/report.json --build run/after/retarget-build
  LAND   bone "sleeve_l1" aim — worst |reached − asked| 0.00123° at frame 200 (t=6.667s); the tolerance is 0.01°
  LAND   bone "leg_r0" aim — worst |reached − asked| 0.000481° at frame 158 (t=5.267s); the tolerance is 0.01°
  LAND   bone "leg_r1" aim — worst |reached − asked| 0.000918° at frame 87 (t=2.900s); the tolerance is 0.01°
  LAND   bone "leg_l0" aim — worst |reached − asked| 0.000497° at frame 49 (t=1.633s); the tolerance is 0.01°
  LAND   bone "leg_l1" aim — worst |reached − asked| 0.000813° at frame 12 (t=0.400s); the tolerance is 0.01°
  LAND   bone "leg_r0" scale — worst |reached − asked| 5.49e-7 of its setup length at frame 159 (t=5.300s); the tolerance is 0.0001 of its setup length
  LAND   bone "leg_r1" scale — worst |reached − asked| 0.00000111 of its setup length at frame 215 (t=7.167s); the tolerance is 0.0001 of its setup length
  LAND   bone "leg_l0" scale — worst |reached − asked| 5.35e-7 of its setup length at frame 117 (t=3.900s); the tolerance is 0.0001 of its setup length
  LAND   bone "leg_l1" scale — worst |reached − asked| 0.00000114 of its setup length at frame 173 (t=5.767s); the tolerance is 0.0001 of its setup length
  LAND   bone "hip" origin — worst |reached − asked| 0.000714 units at frame 189 (t=6.300s); the tolerance is 0.01 units
  LAND   bone "leg_r1:tip" ankle — worst |reached − asked| 0.00532 units at frame 87 (t=2.900s); the tolerance is 0.0591 units
  LAND   bone "leg_l1:tip" ankle — worst |reached − asked| 0.00564 units at frame 204 (t=6.800s); the tolerance is 0.0591 units
  JITTER bone "chest" (chain "trunk", mid_hip → neck): mean |Δ²| of the keyed local rotation as posed 0.3221°/f² against the pair's angle 0.3220°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "head" (chain "head", r_eye → l_eye): mean |Δ²| of the keyed local rotation as posed 1.1165°/f² against the pair's angle against "chest"'s pair 1.1163°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "sleeve_r0" (chain "arm_r", r_shoulder → r_elbow): mean |Δ²| of the keyed local rotation as posed 0.6010°/f² against the pair's angle against "chest"'s pair 0.6011°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "sleeve_r1" (chain "arm_r", r_elbow → r_wrist): mean |Δ²| of the keyed local rotation as posed 1.3383°/f² against the pair's angle against "sleeve_r0"'s pair 1.3382°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "sleeve_l0" (chain "arm_l", l_shoulder → l_elbow): mean |Δ²| of the keyed local rotation as posed 0.8606°/f² against the pair's angle against "chest"'s pair 0.8606°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "sleeve_l1" (chain "arm_l", l_elbow → l_wrist): mean |Δ²| of the keyed local rotation as posed 1.3512°/f² against the pair's angle against "sleeve_l0"'s pair 1.3510°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "leg_r0" (chain "leg_r", r_hip → r_knee): mean |Δ²| of the keyed local rotation as posed 0.5359°/f² against the pair's angle 0.5360°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "leg_r1" (chain "leg_r", r_knee → r_ankle): mean |Δ²| of the keyed local rotation as posed 1.3464°/f² against the pair's angle against "leg_r0"'s pair 1.4112°/f² (0.95×), over 222 frame triple(s); a reading
  JITTER bone "leg_l0" (chain "leg_l", l_hip → l_knee): mean |Δ²| of the keyed local rotation as posed 0.5391°/f² against the pair's angle 0.5390°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "leg_l1" (chain "leg_l", l_knee → l_ankle): mean |Δ²| of the keyed local rotation as posed 0.8604°/f² against the pair's angle against "leg_l0"'s pair 0.8879°/f² (0.97×), over 222 frame triple(s); a reading
  FEET   the posed build, outside jumps: the lowest ankle's vertical range 0.00 units = 0.0000 leg lengths (rig leg r 430.4, l 440.1 units) over 224 frames
  FEET   the supporting ankle over each support span: worst vertical range 0.00 units = 0.0000 leg lengths (r 204–219), worst horizontal drift 51.82 units = 0.1178 leg lengths (l 92–107)
  SHEAR  bone "leg_r0": art sheared up to 0.00° (frame 36); world x axis 0.850 … 0.979, y axis 1.000 … 1.000 of setup — a scaled bone, or one under it; a reading
  SHEAR  bone "leg_r1": art sheared up to 1.94° (frame 135); world x axis 0.451 … 1.009, y axis 0.998 … 1.000 of setup — a scaled bone, or one under it; a reading; it inherits "normal" from scaled "leg_r0" — "inherit": "noScale" on bone "leg_r1" in the rig spec unshears its art and still turns it with "leg_r0" ("onlyTranslation" also stops the turn)
  SHEAR  bone "leg_l0": art sheared up to 0.00° (frame 182); world x axis 0.882 … 1.007, y axis 1.000 … 1.000 of setup — a scaled bone, or one under it; a reading
  SHEAR  bone "leg_l1": art sheared up to 2.58° (frame 83); world x axis 0.720 … 0.984, y axis 0.995 … 1.000 of setup — a scaled bone, or one under it; a reading; it inherits "normal" from scaled "leg_l0" — "inherit": "noScale" on bone "leg_l1" in the rig spec unshears its art and still turns it with "leg_l0" ("onlyTranslation" also stops the turn)
  SHEAR  bone "foot_r": art sheared up to 13.35° (frame 165); world x axis 0.992 … 1.000, y axis 0.467 … 1.009 of setup — a scaled bone, or one under it; a reading; bone "foot_r" inherits "noRotationOrReflection", so the shear is not carried from "leg_r1"
  SHEAR  bone "foot_l": art sheared up to 9.03° (frame 83); world x axis 0.978 … 1.000, y axis 0.739 … 0.984 of setup — a scaled bone, or one under it; a reading; bone "foot_l" inherits "noRotationOrReflection", so the shear is not carried from "leg_l1"
  FOLD   rigc render --folds at 30 fps: no mesh folds
  SEAM   no neighbour pair declared — a rig spec carries none and no --parts was named; seams: []
  RECORD retarget.json written beside the build (reference: none given)
  wrote run/after/report.json — the run's report (rig-pose-report/1)
  wrote run/after/motion.json — animations: idle, walk
(exit 0)

$ npx rigc build --rig inputs/rig/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build > run/after/build.txt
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
(exit 0)

$ npx rigc render --candidate run/after/build --animation walk --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/after/render
rigc render
  ..    skeleton <package>/run/after/build/skeleton.json
  ..    atlas    <package>/run/after/build/skeleton.atlas
  ..    poser    rigc core — <package>/run/after/build/skeleton.model.json
  ..    159x256px at 30 fps, 1 set(s) -> <package>/run/after/render
  ..    walk             225 frame(s), 7.467s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> <package>/run/after/render/walk@30fps
  ..    physics: 44 constraint(s) stepped at 30 fps
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 225 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 225 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
rigc: wrote <package>/run/after/render/frames.json
(exit 0)

$ python3 tools/grade.py --round R1 --geometry run/after/render/walk@30fps/geometry.json --sequence inputs/pose/sequence.json --report run/after/report.json --build run/after/build.txt --folds run/after/render/walk@30fps/folds.json --passthrough run/after/render/walk@30fps/pass-through.json --map run/after/map.json --cycle 32 --feet foot_l,foot_r --hip hip --trunk chest,head > run/after/grade.txt
grade R1
NOTE  airborne spans: report feet.jumps, 0 span(s)
NOTE  rig leg length 485.0928 units (setup pose, leg_l0->foot_l, leg_r0->foot_r); hip width 84.0000
NOTE  geometry has 225 frames, the pose 224: rows read the first 224
NOTE  sequence leg length 426.70 (95th percentile hip->ankle, mean of sides, the sequence's own units); the sequence carries no camera
PASS  gate            Gate: build green (53 assertions: 21 measured, 0 failed); 17/17 landings within tolerance (worst at 0.12 of its tolerance)
PASS  support-foot    Support foot: max |lower foot - floor| 0.0000 leg lengths at frame 151 over 224 grounded frames (floor 154.391 units) [bar <= 0.01]
PASS  two-feet        Two feet: two-foot frames: max height difference 0.0000 leg lengths at frame 203 over 35 [bar <= 0.02]; lifted frames (sequence ankles > 0.04 apart): 0 of 168 with the lifted foot within 0.01 of the support foot (lowest lift 0.0256 at frame 221) [bar 0]; median rig/sequence lift 0.913 [bar 0.85-1.15]
PASS  shin-scale      Shin scale: 5th percentile shin x-scale 0.631 over 225 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 0.451 at frame 165 (leg_r1) [bar >= 0.4]
PASS  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.02835| 0.00002 leg lengths/frame (foot_l, frame 7->8) over 209 steps (travel: in-place; closure -0.18139 units/frame removed (report feet.closure drift 40.45 over 224 frames)) [bar <= 0.005]
PASS  floor           Floor: per-cycle floor spread 0.0000 leg lengths over 7 cycles [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 0.988x sequence (0.929 vs 0.941 deg/f^2, 8 bones) [bar <= 1.1], trunk+head 1.000x sequence (0.719 vs 0.719 deg/f^2, chest,head) [bar <= 1.1]; joint pairs from the map
PASS  folds           Folds: 0 frames fold over 6 mesh(es) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 225 frames; bottomwear:thigh_l 0 of 225 frames [bar 0]
PASS  loop            Loop: cycle 1 vs cycle 7: max keyed-bone angle difference 0.0000 deg (sleeve_l1, cycle frame 26) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 9) [bar <= 0.01]
RESULT PASS (10 pass, 0 fail, 0 skip of 10 rows)
(exit 0)

$ mkdir -p run/after/rig && cp inputs/rig/motion.json run/after/rig/motion.json && python3 -c '
import json
with open("inputs/rig/rig.json", encoding="utf-8") as f:
    rig = json.load(f)
rig["images"] = "../../../inputs/rig/images"
for b in rig["bones"]:
    if b["name"] in ("leg_r1", "leg_l1"):
        b["inherit"] = "noScale"
    elif b["name"] in ("foot_r", "foot_l"):
        b["inherit"] = "onlyTranslation"
with open("run/after/rig/rig.json", "w", encoding="utf-8") as f:
    json.dump(rig, f, indent=1)
    f.write("\n")
for b in rig["bones"]:
    if b["name"] in ("leg_r0", "leg_r1", "leg_l0", "leg_l1", "foot_r", "foot_l"):
        print(b["name"], b.get("inherit", "normal"))
'
leg_r0 normal
leg_r1 noScale
leg_l0 normal
leg_l1 noScale
foot_r onlyTranslation
foot_l onlyTranslation
(exit 0)

$ npx rig-pose retarget --rig run/after/rig --map run/after/map.json --sequence inputs/pose/sequence.json --animation walk --plant-feet --leg-scale 0.45,1.02 --stance 0.025 --out run/after/motion.json --report run/after/report.json --build run/after/retarget-build
  LAND   bone "sleeve_l1" aim — worst |reached − asked| 0.00123° at frame 200 (t=6.667s); the tolerance is 0.01°
  LAND   bone "leg_r0" aim — worst |reached − asked| 0.000481° at frame 158 (t=5.267s); the tolerance is 0.01°
  LAND   bone "leg_r1" aim — worst |reached − asked| 0.000918° at frame 87 (t=2.900s); the tolerance is 0.01°
  LAND   bone "leg_l0" aim — worst |reached − asked| 0.000497° at frame 49 (t=1.633s); the tolerance is 0.01°
  LAND   bone "leg_l1" aim — worst |reached − asked| 0.000813° at frame 12 (t=0.400s); the tolerance is 0.01°
  LAND   bone "leg_r0" scale — worst |reached − asked| 5.49e-7 of its setup length at frame 159 (t=5.300s); the tolerance is 0.0001 of its setup length
  LAND   bone "leg_r1" scale — worst |reached − asked| 9.77e-7 of its setup length at frame 201 (t=6.700s); the tolerance is 0.0001 of its setup length
  LAND   bone "leg_l0" scale — worst |reached − asked| 5.35e-7 of its setup length at frame 117 (t=3.900s); the tolerance is 0.0001 of its setup length
  LAND   bone "leg_l1" scale — worst |reached − asked| 5.54e-7 of its setup length at frame 214 (t=7.133s); the tolerance is 0.0001 of its setup length
  LAND   bone "hip" origin — worst |reached − asked| 0.000715 units at frame 189 (t=6.300s); the tolerance is 0.01 units
  LAND   bone "leg_r1:tip" ankle — worst |reached − asked| 0.00531 units at frame 87 (t=2.900s); the tolerance is 0.0591 units
  LAND   bone "leg_l1:tip" ankle — worst |reached − asked| 0.00565 units at frame 204 (t=6.800s); the tolerance is 0.0591 units
  JITTER bone "chest" (chain "trunk", mid_hip → neck): mean |Δ²| of the keyed local rotation as posed 0.3221°/f² against the pair's angle 0.3220°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "head" (chain "head", r_eye → l_eye): mean |Δ²| of the keyed local rotation as posed 1.1165°/f² against the pair's angle against "chest"'s pair 1.1163°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "sleeve_r0" (chain "arm_r", r_shoulder → r_elbow): mean |Δ²| of the keyed local rotation as posed 0.6010°/f² against the pair's angle against "chest"'s pair 0.6011°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "sleeve_r1" (chain "arm_r", r_elbow → r_wrist): mean |Δ²| of the keyed local rotation as posed 1.3383°/f² against the pair's angle against "sleeve_r0"'s pair 1.3382°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "sleeve_l0" (chain "arm_l", l_shoulder → l_elbow): mean |Δ²| of the keyed local rotation as posed 0.8606°/f² against the pair's angle against "chest"'s pair 0.8606°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "sleeve_l1" (chain "arm_l", l_elbow → l_wrist): mean |Δ²| of the keyed local rotation as posed 1.3512°/f² against the pair's angle against "sleeve_l0"'s pair 1.3510°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "leg_r0" (chain "leg_r", r_hip → r_knee): mean |Δ²| of the keyed local rotation as posed 0.5359°/f² against the pair's angle 0.5360°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "leg_r1" (chain "leg_r", r_knee → r_ankle): mean |Δ²| of the keyed local rotation as posed 1.3464°/f² against the pair's angle against "leg_r0"'s pair 1.4112°/f² (0.95×), over 222 frame triple(s); a reading
  JITTER bone "leg_l0" (chain "leg_l", l_hip → l_knee): mean |Δ²| of the keyed local rotation as posed 0.5391°/f² against the pair's angle 0.5390°/f² (1.00×), over 222 frame triple(s); a reading
  JITTER bone "leg_l1" (chain "leg_l", l_knee → l_ankle): mean |Δ²| of the keyed local rotation as posed 0.8604°/f² against the pair's angle against "leg_l0"'s pair 0.8879°/f² (0.97×), over 222 frame triple(s); a reading
  FEET   the posed build, outside jumps: the lowest ankle's vertical range 0.00 units = 0.0000 leg lengths (rig leg r 430.4, l 440.1 units) over 224 frames
  FEET   the supporting ankle over each support span: worst vertical range 0.00 units = 0.0000 leg lengths (r 204–219), worst horizontal drift 51.82 units = 0.1178 leg lengths (l 92–107)
  SHEAR  bone "leg_r0": art sheared up to 0.00° (frame 36); world x axis 0.850 … 0.979, y axis 1.000 … 1.000 of setup — a scaled bone, or one under it; a reading
  SHEAR  bone "leg_r1": art sheared up to 0.00° (frame 0); world x axis 0.451 … 1.009, y axis 1.000 … 1.000 of setup — a scaled bone, or one under it; a reading
  SHEAR  bone "leg_l0": art sheared up to 0.00° (frame 182); world x axis 0.882 … 1.007, y axis 1.000 … 1.000 of setup — a scaled bone, or one under it; a reading
  SHEAR  bone "leg_l1": art sheared up to 0.00° (frame 0); world x axis 0.720 … 0.984, y axis 1.000 … 1.000 of setup — a scaled bone, or one under it; a reading
  SHEAR  bone "foot_r": art sheared up to 0.00° (frame 0); world x axis 1.000 … 1.000, y axis 1.000 … 1.000 of setup — a scaled bone, or one under it; a reading
  SHEAR  bone "foot_l": art sheared up to 0.00° (frame 0); world x axis 1.000 … 1.000, y axis 1.000 … 1.000 of setup — a scaled bone, or one under it; a reading
  FOLD   rigc render --folds at 30 fps: no mesh folds
  SEAM   no neighbour pair declared — a rig spec carries none and no --parts was named; seams: []
  RECORD retarget.json written beside the build (reference: none given)
  wrote run/after/report.json — the run's report (rig-pose-report/1); it replaced the report there last written 2026-12-30T05:02:59.019Z
  wrote run/after/motion.json — animations: idle, walk
(exit 0)

$ npx rigc build --rig run/after/rig/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build > run/after/build.txt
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
(exit 0)

$ npx rigc render --candidate run/after/build --animation walk --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/after/render
rigc render
  ..    skeleton <package>/run/after/build/skeleton.json
  ..    atlas    <package>/run/after/build/skeleton.atlas
  ..    poser    rigc core — <package>/run/after/build/skeleton.model.json
  ..    159x256px at 30 fps, 1 set(s) -> <package>/run/after/render
  ..    walk             225 frame(s), 7.467s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> <package>/run/after/render/walk@30fps
  ..    physics: 44 constraint(s) stepped at 30 fps
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 225 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 225 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
rigc: wrote <package>/run/after/render/frames.json
(exit 0)

$ python3 tools/grade.py --round R1 --geometry run/after/render/walk@30fps/geometry.json --sequence inputs/pose/sequence.json --report run/after/report.json --build run/after/build.txt --folds run/after/render/walk@30fps/folds.json --passthrough run/after/render/walk@30fps/pass-through.json --map run/after/map.json --cycle 32 --feet foot_l,foot_r --hip hip --trunk chest,head > run/after/grade.txt
grade R1
NOTE  airborne spans: report feet.jumps, 0 span(s)
NOTE  rig leg length 485.0928 units (setup pose, leg_l0->foot_l, leg_r0->foot_r); hip width 84.0000
NOTE  geometry has 225 frames, the pose 224: rows read the first 224
NOTE  sequence leg length 426.70 (95th percentile hip->ankle, mean of sides, the sequence's own units); the sequence carries no camera
PASS  gate            Gate: build green (53 assertions: 21 measured, 0 failed); 17/17 landings within tolerance (worst at 0.12 of its tolerance)
PASS  support-foot    Support foot: max |lower foot - floor| 0.0000 leg lengths at frame 183 over 224 grounded frames (floor 154.391 units) [bar <= 0.01]
PASS  two-feet        Two feet: two-foot frames: max height difference 0.0000 leg lengths at frame 203 over 35 [bar <= 0.02]; lifted frames (sequence ankles > 0.04 apart): 0 of 168 with the lifted foot within 0.01 of the support foot (lowest lift 0.0256 at frame 221) [bar 0]; median rig/sequence lift 0.913 [bar 0.85-1.15]
PASS  shin-scale      Shin scale: 5th percentile shin x-scale 0.631 over 225 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 0.451 at frame 165 (leg_r1) [bar >= 0.4]
PASS  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.02835| 0.00002 leg lengths/frame (foot_l, frame 7->8) over 209 steps (travel: in-place; closure -0.18139 units/frame removed (report feet.closure drift 40.45 over 224 frames)) [bar <= 0.005]
PASS  floor           Floor: per-cycle floor spread 0.0000 leg lengths over 7 cycles [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 0.988x sequence (0.929 vs 0.941 deg/f^2, 8 bones) [bar <= 1.1], trunk+head 1.000x sequence (0.719 vs 0.719 deg/f^2, chest,head) [bar <= 1.1]; joint pairs from the map
PASS  folds           Folds: 0 frames fold over 6 mesh(es) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 225 frames; bottomwear:thigh_l 0 of 225 frames [bar 0]
PASS  loop            Loop: cycle 1 vs cycle 7: max keyed-bone angle difference 0.0000 deg (sleeve_l1, cycle frame 26) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 9) [bar <= 0.01]
RESULT PASS (10 pass, 0 fail, 0 skip of 10 rows)
(exit 0)

$ mkdir -p run/evidence && for idx in 0 5 11 18 42 105 165 183 203; do f=$(printf "%04d" "$idx"); ffmpeg -y -loglevel error -i inputs/pose/stick.mp4 -i "run/before/render/walk@30fps/f${f}.png" -i "run/after/render/walk@30fps/f${f}.png" -filter_complex "[0:v]select=eq(n\\,${idx}),setpts=PTS-STARTPTS,scale=-1:256[s];[s][1:v][2:v]hstack=inputs=3[v]" -map "[v]" -frames:v 1 "run/evidence/frame_${f}.png" || exit 1; done && ls -la run/evidence
total 1360
drwxr-xr-x@ 11 <user>  staff    352 Dec 30 14:13 .
drwxr-xr-x@  8 <user>  staff    256 Dec 30 14:13 ..
-rw-r--r--@  1 <user>  staff  73136 Dec 30 14:13 frame_0000.png
-rw-r--r--@  1 <user>  staff  74459 Dec 30 14:13 frame_0005.png
-rw-r--r--@  1 <user>  staff  74036 Dec 30 14:13 frame_0011.png
-rw-r--r--@  1 <user>  staff  75025 Dec 30 14:13 frame_0018.png
-rw-r--r--@  1 <user>  staff  74601 Dec 30 14:13 frame_0042.png
-rw-r--r--@  1 <user>  staff  75492 Dec 30 14:13 frame_0105.png
-rw-r--r--@  1 <user>  staff  74859 Dec 30 14:13 frame_0165.png
-rw-r--r--@  1 <user>  staff  74777 Dec 30 14:13 frame_0183.png
-rw-r--r--@  1 <user>  staff  73962 Dec 30 14:13 frame_0203.png
(exit 0)

$ python3 tools/grade.py --round R1 --geometry run/after/render/walk@30fps/geometry.json --sequence inputs/pose/sequence.json --report run/after/report.json --build run/after/build.txt --folds run/after/render/walk@30fps/folds.json --passthrough run/after/render/walk@30fps/pass-through.json --map run/after/map.json --cycle 32 --feet foot_l,foot_r --hip hip --trunk chest,head
grade R1
NOTE  airborne spans: report feet.jumps, 0 span(s)
NOTE  rig leg length 485.0928 units (setup pose, leg_l0->foot_l, leg_r0->foot_r); hip width 84.0000
NOTE  geometry has 225 frames, the pose 224: rows read the first 224
NOTE  sequence leg length 426.70 (95th percentile hip->ankle, mean of sides, the sequence's own units); the sequence carries no camera
PASS  gate            Gate: build green (53 assertions: 21 measured, 0 failed); 17/17 landings within tolerance (worst at 0.12 of its tolerance)
PASS  support-foot    Support foot: max |lower foot - floor| 0.0000 leg lengths at frame 183 over 224 grounded frames (floor 154.391 units) [bar <= 0.01]
PASS  two-feet        Two feet: two-foot frames: max height difference 0.0000 leg lengths at frame 203 over 35 [bar <= 0.02]; lifted frames (sequence ankles > 0.04 apart): 0 of 168 with the lifted foot within 0.01 of the support foot (lowest lift 0.0256 at frame 221) [bar 0]; median rig/sequence lift 0.913 [bar 0.85-1.15]
PASS  shin-scale      Shin scale: 5th percentile shin x-scale 0.631 over 225 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 0.451 at frame 165 (leg_r1) [bar >= 0.4]
PASS  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.02835| 0.00002 leg lengths/frame (foot_l, frame 7->8) over 209 steps (travel: in-place; closure -0.18139 units/frame removed (report feet.closure drift 40.45 over 224 frames)) [bar <= 0.005]
PASS  floor           Floor: per-cycle floor spread 0.0000 leg lengths over 7 cycles [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 0.988x sequence (0.929 vs 0.941 deg/f^2, 8 bones) [bar <= 1.1], trunk+head 1.000x sequence (0.719 vs 0.719 deg/f^2, chest,head) [bar <= 1.1]; joint pairs from the map
PASS  folds           Folds: 0 frames fold over 6 mesh(es) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 225 frames; bottomwear:thigh_l 0 of 225 frames [bar 0]
PASS  loop            Loop: cycle 1 vs cycle 7: max keyed-bone angle difference 0.0000 deg (sleeve_l1, cycle frame 26) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 9) [bar <= 0.01]
RESULT PASS (10 pass, 0 fail, 0 skip of 10 rows)
(exit 0)
finished: 2026-12-30T05:17:50Z
