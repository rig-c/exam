started: 2026-12-30T05:10:55Z

## npm install
```
npm install
```
```
added 7 packages, and audited 8 packages in 5s

1 package is looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

## Entry 1 — baseline retarget (refused)
```
npx rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --out run/base/motion.json --animation run --build run/base/build --report run/base/report.json
```
```
FAIL  POSE_BEND_ONE_WAY: chain "arm_r" hinge r_elbow ... worst inner angle 110.1° at frame 5
FAIL  POSE_BEND_ONE_WAY: chain "arm_l" hinge l_elbow ... worst inner angle -169.0° at frame 18
rig-pose retarget: 2 problem(s) — nothing written
```

## Entry 2 — baseline retarget (with bend: free on arms)
```
npx rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --out run/base/motion.json --animation run --build run/base/build --report run/base/report.json
```
  JITTER bone "sleeve_l0" (chain "arm_l", l_shoulder → l_elbow): mean |Δ²| of the keyed local rotation as posed 2.8395°/f² against the pair's angle against "chest"'s pair 2.8394°/f² (1.00×), over 198 frame triple(s); a reading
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
  wrote run/base/report.json — the run's report (rig-pose-report/1)
  wrote run/base/motion.json — animations: idle, run
exit=0
  JITTER bone "hip" (chain "pelvis", r_hip → l_hip): mean |Δ²| of the keyed local rotation as posed 1.4060°/f² against the pair's angle 1.4058°/f² (1.00×), over 198 frame triple(s); a reading
  JITTER bone "chest" (chain "trunk", mid_hip → neck): mean |Δ²| of the keyed local rotation as posed 1.5167°/f² against the pair's angle against "hip"'s pair 1.5163°/f² (1.00×), over 198 frame triple(s); a reading
  JITTER bone "head" (chain "head", r_eye → l_eye): mean |Δ²| of the keyed local rotation as posed 2.5751°/f² against the pair's angle against "chest"'s pair 2.5752°/f² (1.00×), over 198 frame triple(s); a reading
  JITTER bone "sleeve_r0" (chain "arm_r", r_shoulder → r_elbow): mean |Δ²| of the keyed local rotation as posed 3.6680°/f² against the pair's angle against "chest"'s pair 3.6678°/f² (1.00×), over 198 frame triple(s); a reading
  JITTER bone "sleeve_r1" (chain "arm_r", r_elbow → r_wrist): mean |Δ²| of the keyed local rotation as posed 11.4243°/f² against the pair's angle against "sleeve_r0"'s pair 11.4244°/f² (1.00×), over 198 frame triple(s); a reading
  JITTER bone "sleeve_l0" (chain "arm_l", l_shoulder → l_elbow): mean |Δ²| of the keyed local rotation as posed 2.8395°/f² against the pair's angle against "chest"'s pair 2.8394°/f² (1.00×), over 198 frame triple(s); a reading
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
  wrote run/base/report.json — the run's report (rig-pose-report/1)
  wrote run/base/motion.json — animations: idle, run
exit=0

## Entry 3 — baseline build, render, grade
```
npx rigc build --rig inputs/rig/rig.json --motion run/base/motion.json --out run/base/build
npx rigc render --candidate run/base/build --animation run --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/base/render
python3 tools/grade.py --round R2 --geometry run/base/render/run@30fps/geometry.json --sequence inputs/pose/sequence.json --report run/base/report.json --build run/base/build.log --folds run/base/render/run@30fps/folds.json --passthrough run/base/render/run@30fps/pass-through.json --map run/map.json --cycle 20 --feet foot_l,foot_r --hip hip --trunk hip,chest,head
```
NOTE  airborne spans: report feet.jumps, 20 span(s)
NOTE  rig leg length 485.0928 units (setup pose, leg_l0->foot_l, leg_r0->foot_r); hip width 84.0000
NOTE  geometry has 201 frames, the pose 200: rows read the first 200
NOTE  sequence leg length 399.28 (95th percentile hip->ankle, mean of sides, the sequence's own units); the sequence carries no camera
PASS  gate            Gate: build green (53 assertions: 21 measured, 0 failed); 12/12 landings within tolerance (worst at 0.13 of its tolerance)
FAIL  support-foot    Support foot: max |lower foot - floor| 0.0368 leg lengths at frame 12 over 60 grounded frames (floor 112.165 units) [bar <= 0.01]
FAIL  two-feet        Two feet: two-foot frames: none in the sequence; lifted frames (sequence ankles > 0.04 apart): 0 of 60 with the lifted foot within 0.01 of the support foot (lowest lift 0.0248 at frame 80) [bar 0]; median rig/sequence lift 1.422 [bar 0.85-1.15]
PASS  shin-scale      Shin scale: 5th percentile shin x-scale 1.000 over 201 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 1.000 at frame 143 (leg_l1) [bar >= 0.4]
FAIL  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.78104| 0.01029 leg lengths/frame (foot_l, frame 91->92) over 40 steps (travel: in-place; feet.closure absent from the report: closure drift taken as 0) [bar <= 0.005]
PASS  floor           Floor: per-cycle floor spread 0.0000 leg lengths over 10 cycles [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 1.000x sequence (11.141 vs 11.142 deg/f^2, 8 bones) [bar <= 1.1], trunk+head 1.000x sequence (1.832 vs 1.832 deg/f^2, hip,chest,head) [bar <= 1.1]; joint pairs from the map
FAIL  folds           Folds: 26 frame(s) with a folded triangle, most in slot 'bottomwear' (26 frames) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 201 frames; bottomwear:thigh_l 0 of 201 frames [bar 0]
PASS  loop            Loop: cycle 1 vs cycle 10: max keyed-bone angle difference 0.0009 deg (leg_r1, cycle frame 9) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 9) [bar <= 0.01]
FAIL  airborne        Airborne: airborne spans per cycle [2, 2, 2, 2, 2, 2, 2, 2, 2, 2] [bar 2 each]; 0 detected span(s) off the printed spans [(4, 9), (14, 19)] +/- 1 [bar 0]; lowest foot on an airborne frame -0.0069 leg lengths above the floor at frame 143 [bar > 0.01: above the support-foot band]
FAIL  hip-vertical    Hip vertical range: rig/sequence 1.466 (rig 0.1398, sequence 0.0954 leg lengths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
FAIL  hip-horizontal  Hip horizontal range: rig/sequence 1.749 (rig 0.5757, sequence 0.3291 hip widths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
FAIL  rebound         Rebound: median rig/sequence peak upward hip acceleration in the stance windows 1.466 over 19 windows [bar 0.7-1.43]
PASS  hip-tilt        Hip tilt: rig tilt range 14.390 deg = 1.000 of the sequence's 14.390 [bar >= 0.85], sign agrees (covariance +3.66e+03)
RESULT FAIL (7 pass, 8 fail, 0 skip of 15 rows)

## Entry 4 — try1 retarget (--plant-feet --leg-scale 0.4,1.05)
```
npx rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --out run/try1/motion.json --animation run --build run/try1/build --report run/try1/report.json --plant-feet --leg-scale 0.4,1.05
```
  FEET   the supporting ankle over each support span: worst vertical range 0.00 units = 0.0000 leg lengths (r 20–22), worst horizontal drift 34.41 units = 0.0910 leg lengths (l 110–112)
  SHEAR  bone "leg_r0": art sheared up to 0.00° (frame 30); world x axis 0.678 … 1.050, y axis 1.000 … 1.000 of setup — a scaled bone, or one under it; a reading
  SHEAR  bone "leg_r1": art sheared up to 12.09° (frame 174); world x axis 0.400 … 1.036, y axis 0.933 … 1.001 of setup — a scaled bone, or one under it; a reading; it inherits "normal" from scaled "leg_r0" — "inherit": "noScale" on bone "leg_r1" in the rig spec unshears its art and still turns it with "leg_r0" ("onlyTranslation" also stops the turn)
  SHEAR  bone "leg_l0": art sheared up to 0.00° (frame 161); world x axis 0.670 … 0.949, y axis 1.000 … 1.000 of setup — a scaled bone, or one under it; a reading
  SHEAR  bone "leg_l1": art sheared up to 13.74° (frame 143); world x axis 0.400 … 0.980, y axis 0.781 … 1.000 of setup — a scaled bone, or one under it; a reading; it inherits "normal" from scaled "leg_l0" — "inherit": "noScale" on bone "leg_l1" in the rig spec unshears its art and still turns it with "leg_l0" ("onlyTranslation" also stops the turn)
  SHEAR  bone "foot_r": art sheared up to 40.80° (frame 173); world x axis 0.613 … 1.000, y axis 0.408 … 1.036 of setup — a scaled bone, or one under it; a reading; bone "foot_r" inherits "noRotationOrReflection", so the shear is not carried from "leg_r1"
  SHEAR  bone "foot_l": art sheared up to 38.49° (frame 143); world x axis 0.427 … 1.000, y axis 0.419 … 0.980 of setup — a scaled bone, or one under it; a reading; bone "foot_l" inherits "noRotationOrReflection", so the shear is not carried from "leg_l1"
  FOLD   mesh "bottomwear" (slot "bottomwear") folds on 16 frame(s) at 30 fps: t=1.400, 1.733, 2.067, 2.400, 2.733, 3.067, 3.400, 3.733, 4.067, 4.400, 4.733, 5.067, 5.400, 5.733, 6.067, 6.400
  SEAM   no neighbour pair declared — a rig spec carries none and no --parts was named; seams: []
  RECORD retarget.json written beside the build (reference: none given)
  wrote run/try1/report.json — the run's report (rig-pose-report/1)
  wrote run/try1/motion.json — animations: idle, run

## Entry 5 — try1 build, render, grade
```
npx rigc build --rig inputs/rig/rig.json --motion run/try1/motion.json --out run/try1/build
npx rigc render --candidate run/try1/build --animation run --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/try1/render
python3 tools/grade.py --round R2 --geometry run/try1/render/run@30fps/geometry.json --sequence inputs/pose/sequence.json --report run/try1/report.json --build run/try1/build.log --folds run/try1/render/run@30fps/folds.json --passthrough run/try1/render/run@30fps/pass-through.json --map run/map.json --cycle 20 --feet foot_l,foot_r --hip hip --trunk hip,chest,head
```
NOTE  airborne spans: report feet.jumps, 20 span(s)
NOTE  rig leg length 485.0928 units (setup pose, leg_l0->foot_l, leg_r0->foot_r); hip width 84.0000
NOTE  geometry has 201 frames, the pose 200: rows read the first 200
NOTE  sequence leg length 399.28 (95th percentile hip->ankle, mean of sides, the sequence's own units); the sequence carries no camera
PASS  gate            Gate: build green (53 assertions: 21 measured, 0 failed); 18/18 landings within tolerance (worst at 0.15 of its tolerance)
PASS  support-foot    Support foot: max |lower foot - floor| 0.0000 leg lengths at frame 110 over 60 grounded frames (floor 143.868 units) [bar <= 0.01]
PASS  two-feet        Two feet: two-foot frames: none in the sequence; lifted frames (sequence ankles > 0.04 apart): 0 of 60 with the lifted foot within 0.01 of the support foot (lowest lift 0.3741 at frame 80) [bar 0]; median rig/sequence lift 1.044 [bar 0.85-1.15]
FAIL  shin-scale      Shin scale: 5th percentile shin x-scale 0.400 (0.3999997511039518) over 201 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 0.400 at frame 173 (leg_r1) [bar >= 0.4]
PASS  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.78104| 0.00003 leg lengths/frame (foot_l, frame 10->11) over 40 steps (travel: in-place; closure +1.05979 units/frame removed (report feet.closure drift -210.90 over 200 frames)) [bar <= 0.005]
PASS  floor           Floor: per-cycle floor spread 0.0000 leg lengths over 10 cycles [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 1.039x sequence (11.575 vs 11.142 deg/f^2, 8 bones) [bar <= 1.1], trunk+head 1.000x sequence (1.832 vs 1.832 deg/f^2, hip,chest,head) [bar <= 1.1]; joint pairs from the map
FAIL  folds           Folds: 16 frame(s) with a folded triangle, most in slot 'bottomwear' (16 frames) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 201 frames; bottomwear:thigh_l 0 of 201 frames [bar 0]
PASS  loop            Loop: cycle 1 vs cycle 10: max keyed-bone angle difference 0.0010 deg (leg_r1, cycle frame 9) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 9) [bar <= 0.01]
PASS  airborne        Airborne: airborne spans per cycle [2, 2, 2, 2, 2, 2, 2, 2, 2, 2] [bar 2 each]; 0 detected span(s) off the printed spans [(4, 9), (14, 19)] +/- 1 [bar 0]; lowest foot on an airborne frame 0.0513 leg lengths above the floor at frame 143 [bar > 0.01: above the support-foot band]
FAIL  hip-vertical    Hip vertical range: rig/sequence 1.460 (rig 0.1393, sequence 0.0954 leg lengths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
FAIL  hip-horizontal  Hip horizontal range: rig/sequence 1.712 (rig 0.5636, sequence 0.3291 hip widths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
FAIL  rebound         Rebound: median rig/sequence peak upward hip acceleration in the stance windows 1.929 over 19 windows [bar 0.7-1.43]
PASS  hip-tilt        Hip tilt: rig tilt range 14.390 deg = 1.000 of the sequence's 14.390 [bar >= 0.85], sign agrees (covariance +3.66e+03)
RESULT FAIL (10 pass, 5 fail, 0 skip of 15 rows)

## Entry 6 — try2 retarget, build, render, grade (shoulder scale, --leg-scale 0.41,1.05)
```
npx rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --out run/try2/motion.json --animation run --build run/try2/build --report run/try2/report.json --plant-feet --leg-scale 0.41,1.05
npx rigc build --rig inputs/rig/rig.json --motion run/try2/motion.json --out run/try2/build
npx rigc render --candidate run/try2/build --animation run --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/try2/render
python3 tools/grade.py --round R2 --geometry run/try2/render/run@30fps/geometry.json --sequence inputs/pose/sequence.json --report run/try2/report.json --build run/try2/build.log --folds run/try2/render/run@30fps/folds.json --passthrough run/try2/render/run@30fps/pass-through.json --map run/map.json --cycle 20 --feet foot_l,foot_r --hip hip --trunk hip,chest,head
```
grade R2
NOTE  airborne spans: report feet.jumps, 20 span(s)
NOTE  rig leg length 485.0928 units (setup pose, leg_l0->foot_l, leg_r0->foot_r); hip width 84.0000
NOTE  geometry has 201 frames, the pose 200: rows read the first 200
NOTE  sequence leg length 399.28 (95th percentile hip->ankle, mean of sides, the sequence's own units); the sequence carries no camera
PASS  gate            Gate: build green (53 assertions: 21 measured, 0 failed); 18/18 landings within tolerance (worst at 0.15 of its tolerance)
PASS  support-foot    Support foot: max |lower foot - floor| 0.0000 leg lengths at frame 110 over 60 grounded frames (floor 143.577 units) [bar <= 0.01]
PASS  two-feet        Two feet: two-foot frames: none in the sequence; lifted frames (sequence ankles > 0.04 apart): 0 of 60 with the lifted foot within 0.01 of the support foot (lowest lift 0.3696 at frame 80) [bar 0]; median rig/sequence lift 1.063 [bar 0.85-1.15]
PASS  shin-scale      Shin scale: 5th percentile shin x-scale 0.410 over 201 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 0.410 at frame 173 (leg_r1) [bar >= 0.4]
PASS  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.07585| 0.00003 leg lengths/frame (foot_l, frame 171->172) over 40 steps (travel: in-place; closure -0.08227 units/frame removed (report feet.closure drift 16.37 over 200 frames)) [bar <= 0.005]
PASS  floor           Floor: per-cycle floor spread 0.0000 leg lengths over 10 cycles [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 1.039x sequence (11.574 vs 11.142 deg/f^2, 8 bones) [bar <= 1.1], trunk+head 1.000x sequence (1.832 vs 1.832 deg/f^2, hip,chest,head) [bar <= 1.1]; joint pairs from the map
PASS  folds           Folds: 0 frames fold over 6 mesh(es) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 201 frames; bottomwear:thigh_l 0 of 201 frames [bar 0]
PASS  loop            Loop: cycle 1 vs cycle 10: max keyed-bone angle difference 0.0010 deg (leg_r1, cycle frame 9) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 9) [bar <= 0.01]
PASS  airborne        Airborne: airborne spans per cycle [2, 2, 2, 2, 2, 2, 2, 2, 2, 2] [bar 2 each]; 0 detected span(s) off the printed spans [(4, 9), (14, 19)] +/- 1 [bar 0]; lowest foot on an airborne frame 0.0456 leg lengths above the floor at frame 199 [bar > 0.01: above the support-foot band]
PASS  hip-vertical    Hip vertical range: rig/sequence 0.928 (rig 0.0885, sequence 0.0954 leg lengths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
PASS  hip-horizontal  Hip horizontal range: rig/sequence 1.059 (rig 0.3485, sequence 0.3291 hip widths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
PASS  rebound         Rebound: median rig/sequence peak upward hip acceleration in the stance windows 1.257 over 19 windows [bar 0.7-1.43]
PASS  hip-tilt        Hip tilt: rig tilt range 14.390 deg = 1.000 of the sequence's 14.390 [bar >= 0.85], sign agrees (covariance +3.66e+03)
RESULT PASS (15 pass, 0 fail, 0 skip of 15 rows)

## Entry 7 — final run/after retarget, build, render, grade
```
npx rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --out run/after/motion.json --animation run --build run/after/build --report run/after/report.json --plant-feet --leg-scale 0.41,1.05
npx rigc build --rig inputs/rig/rig.json --motion run/after/motion.json --out run/after/build
npx rigc render --candidate run/after/build --animation run --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/after/render
python3 tools/grade.py --round R2 --geometry run/after/render/run@30fps/geometry.json --sequence inputs/pose/sequence.json --report run/after/report.json --build run/after/build.log --folds run/after/render/run@30fps/folds.json --passthrough run/after/render/run@30fps/pass-through.json --map run/map.json --cycle 20 --feet foot_l,foot_r --hip hip --trunk hip,chest,head
```
grade R2
NOTE  airborne spans: report feet.jumps, 20 span(s)
NOTE  rig leg length 485.0928 units (setup pose, leg_l0->foot_l, leg_r0->foot_r); hip width 84.0000
NOTE  geometry has 201 frames, the pose 200: rows read the first 200
NOTE  sequence leg length 399.28 (95th percentile hip->ankle, mean of sides, the sequence's own units); the sequence carries no camera
PASS  gate            Gate: build green (53 assertions: 21 measured, 0 failed); 18/18 landings within tolerance (worst at 0.15 of its tolerance)
PASS  support-foot    Support foot: max |lower foot - floor| 0.0000 leg lengths at frame 110 over 60 grounded frames (floor 143.577 units) [bar <= 0.01]
PASS  two-feet        Two feet: two-foot frames: none in the sequence; lifted frames (sequence ankles > 0.04 apart): 0 of 60 with the lifted foot within 0.01 of the support foot (lowest lift 0.3696 at frame 80) [bar 0]; median rig/sequence lift 1.063 [bar 0.85-1.15]
PASS  shin-scale      Shin scale: 5th percentile shin x-scale 0.410 over 201 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 0.410 at frame 173 (leg_r1) [bar >= 0.4]
PASS  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.07585| 0.00003 leg lengths/frame (foot_l, frame 171->172) over 40 steps (travel: in-place; closure -0.08227 units/frame removed (report feet.closure drift 16.37 over 200 frames)) [bar <= 0.005]
PASS  floor           Floor: per-cycle floor spread 0.0000 leg lengths over 10 cycles [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 1.039x sequence (11.574 vs 11.142 deg/f^2, 8 bones) [bar <= 1.1], trunk+head 1.000x sequence (1.832 vs 1.832 deg/f^2, hip,chest,head) [bar <= 1.1]; joint pairs from the map
PASS  folds           Folds: 0 frames fold over 6 mesh(es) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 201 frames; bottomwear:thigh_l 0 of 201 frames [bar 0]
PASS  loop            Loop: cycle 1 vs cycle 10: max keyed-bone angle difference 0.0010 deg (leg_r1, cycle frame 9) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 9) [bar <= 0.01]
PASS  airborne        Airborne: airborne spans per cycle [2, 2, 2, 2, 2, 2, 2, 2, 2, 2] [bar 2 each]; 0 detected span(s) off the printed spans [(4, 9), (14, 19)] +/- 1 [bar 0]; lowest foot on an airborne frame 0.0456 leg lengths above the floor at frame 199 [bar > 0.01: above the support-foot band]
PASS  hip-vertical    Hip vertical range: rig/sequence 0.928 (rig 0.0885, sequence 0.0954 leg lengths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
PASS  hip-horizontal  Hip horizontal range: rig/sequence 1.059 (rig 0.3485, sequence 0.3291 hip widths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
PASS  rebound         Rebound: median rig/sequence peak upward hip acceleration in the stance windows 1.257 over 19 windows [bar 0.7-1.43]
PASS  hip-tilt        Hip tilt: rig tilt range 14.390 deg = 1.000 of the sequence's 14.390 [bar >= 0.85], sign agrees (covariance +3.66e+03)
RESULT PASS (15 pass, 0 fail, 0 skip of 15 rows)

## Entry 8 — extract stick.mp4 frames and generate run/evidence/ sheets
```
ffmpeg -y -loglevel error -i inputs/pose/stick.mp4 -fps_mode passthrough run/evidence/stick_tmp/s%04d.png
python3 <PIL side-by-side script>
rm -rf run/evidence/stick_tmp
```
Wrote: cycle0_sheet.png, f0000_r_stance.png, f0007_air_r_to_l.png, f0010_l_stance.png, f0017_air_l_to_r.png, f0031_base_vs_after_fold.png, f0143_shin_min.png, f0199_air_lowest.png

finished: 2026-12-30T05:18:24Z
