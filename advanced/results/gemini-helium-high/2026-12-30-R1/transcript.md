started: 2026-12-30T04:46:21Z

## npm install
```
npm install
```
```
added 7 packages, and audited 8 packages in 22s
found 0 vulnerabilities
```

## Baseline retarget
```
./node_modules/.bin/rig-pose retarget --rig inputs/rig --map run/baseline/map.json --sequence inputs/pose/sequence.json --out run/baseline/motion.json --animation walk --build run/baseline/build --report run/baseline/report.json
```
```
  GATE   rigc build --profile spine: green — 53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  FOLD   rigc render --folds at 30 fps: no mesh folds
  wrote run/baseline/report.json — the run's report (rig-pose-report/1)
  wrote run/baseline/motion.json — animations: idle, walk
```

## Baseline build and render
```
./node_modules/.bin/rigc build --rig inputs/rig/rig.json --motion run/baseline/motion.json --images inputs/rig/images --out run/baseline/build-check > run/baseline/build.stdout.txt 2>&1
./node_modules/.bin/rigc render --candidate run/baseline/build-check --animation walk --fps 30 --max 512 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/baseline/render
```
```
  ..    53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  ..    walk             225 frame(s), 7.467s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> .../run/baseline/render/walk@30fps
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 225 frame(s) read at 30 fps
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 225 frame(s) read at 30 fps
```

## After retarget (attempt 1: --plant-feet --leg-scale 0.45,1.05)
```
./node_modules/.bin/rig-pose retarget --rig inputs/rig --map run/baseline/map.json --sequence inputs/pose/sequence.json --out run/after/motion.json --animation walk --plant-feet --leg-scale 0.45,1.05 --build run/after/build --report run/after/report.json
```
```
  FEET   the posed build, outside jumps: the lowest ankle's vertical range 2.17 units = 0.0050 leg lengths (rig leg r 430.4, l 439.9 units) over 224 frames
  FEET   the supporting ankle over each support span: worst vertical range 0.00 units = 0.0000 leg lengths (r 204–219), worst horizontal drift 52.51 units = 0.1194 leg lengths (l 92–107)
  FOLD   rigc render --folds at 30 fps: no mesh folds
  wrote run/after/report.json — the run's report (rig-pose-report/1)
  wrote run/after/motion.json — animations: idle, walk
```

## After build, render, and grade (attempt 1)
```
./node_modules/.bin/rigc build --rig inputs/rig/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build-check > run/after/build.stdout.txt 2>&1
./node_modules/.bin/rigc render --candidate run/after/build-check --animation walk --fps 30 --max 512 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/after/render
python3 tools/grade.py --round R1 --geometry run/after/render/walk@30fps/geometry.json --sequence inputs/pose/sequence.json --report run/after/report.json --build run/after/build.stdout.txt --cycle 32 --folds run/after/render/walk@30fps/folds.json --passthrough run/after/render/walk@30fps/pass-through.json --map run/baseline/map.json --trunk chest,head
```
```
PASS  support-foot    Support foot: max |lower foot - floor| 0.0045 leg lengths at frame 27 over 224 grounded frames (floor 154.391 units) [bar <= 0.01]
FAIL  two-feet        Two feet: two-foot frames: max height difference 0.0209 leg lengths at frame 203 over 35 [bar <= 0.02]; lifted frames (sequence ankles > 0.04 apart): 0 of 168 with the lifted foot within 0.01 of the support foot (lowest lift 0.0256 at frame 221) [bar 0]; median rig/sequence lift 0.913 [bar 0.85-1.15]
PASS  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.05348| 0.00002 leg lengths/frame (foot_l, frame 7->8) over 209 steps [bar <= 0.005]
RESULT FAIL (9 pass, 1 fail, 0 skip of 10 rows)
```

## After attempt 2 (with pelvis chain, no --stance)
```
./node_modules/.bin/rig-pose retarget --rig inputs/rig --map run/after/map.json --sequence inputs/pose/sequence.json --out run/after/motion.json --animation walk --plant-feet --leg-scale 0.45,1.05 --build run/after/build --report run/after/report.json
./node_modules/.bin/rigc build --rig inputs/rig/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build-check > run/after/build.stdout.txt 2>&1
./node_modules/.bin/rigc render --candidate run/after/build-check --animation walk --fps 30 --max 512 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/after/render
python3 tools/grade.py --round R1 --geometry run/after/render/walk@30fps/geometry.json --sequence inputs/pose/sequence.json --report run/after/report.json --build run/after/build.stdout.txt --cycle 32 --folds run/after/render/walk@30fps/folds.json --passthrough run/after/render/walk@30fps/pass-through.json --map run/after/map.json --trunk hip,chest,head
```
```
FAIL  support-foot    Support foot: max |lower foot - floor| 0.0130 leg lengths at frame 27 over 224 grounded frames (floor 153.428 units) [bar <= 0.01]
PASS  two-feet        Two feet: two-foot frames: max height difference 0.0130 leg lengths at frame 27 over 35 [bar <= 0.02]; lifted frames (sequence ankles > 0.04 apart): 0 of 168 with the lifted foot within 0.01 of the support foot (lowest lift 0.0231 at frame 221) [bar 0]; median rig/sequence lift 0.938 [bar 0.85-1.15]
RESULT FAIL (9 pass, 1 fail, 0 skip of 10 rows)
```

## After attempt 3 (with pelvis chain + --stance 0.025)
```
./node_modules/.bin/rig-pose retarget --rig inputs/rig --map run/after/map.json --sequence inputs/pose/sequence.json --out run/after/motion.json --animation walk --plant-feet --leg-scale 0.45,1.05 --stance 0.025 --build run/after/build --report run/after/report.json
./node_modules/.bin/rigc build --rig inputs/rig/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build-check > run/after/build.stdout.txt 2>&1
./node_modules/.bin/rigc render --candidate run/after/build-check --animation walk --fps 30 --max 512 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/after/render
python3 tools/grade.py --round R1 --geometry run/after/render/walk@30fps/geometry.json --sequence inputs/pose/sequence.json --report run/after/report.json --build run/after/build.stdout.txt --cycle 32 --folds run/after/render/walk@30fps/folds.json --passthrough run/after/render/walk@30fps/pass-through.json --map run/after/map.json --trunk hip,chest,head
```
```
PASS  gate            Gate: build green (53 assertions: 21 measured, 0 failed); 18/18 landings within tolerance (worst at 0.16 of its tolerance)
PASS  support-foot    Support foot: max |lower foot - floor| 0.0000 leg lengths at frame 194 over 224 grounded frames (floor 153.428 units) [bar <= 0.01]
PASS  two-feet        Two feet: two-foot frames: max height difference 0.0000 leg lengths at frame 203 over 35 [bar <= 0.02]; lifted frames (sequence ankles > 0.04 apart): 0 of 168 with the lifted foot within 0.01 of the support foot (lowest lift 0.0231 at frame 221) [bar 0]; median rig/sequence lift 0.938 [bar 0.85-1.15]
PASS  shin-scale      Shin scale: 5th percentile shin x-scale 0.631 over 225 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 0.451 at frame 165 (leg_r1) [bar >= 0.4]
PASS  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.05348| 0.00003 leg lengths/frame (foot_r, frame 13->14) over 209 steps (travel: in-place; closure -0.14457 units/frame removed (report feet.closure drift 32.24 over 224 frames)) [bar <= 0.005]
PASS  floor           Floor: per-cycle floor spread 0.0000 leg lengths over 7 cycles [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 0.989x sequence (1.084 vs 1.097 deg/f^2, 8 bones) [bar <= 1.1], trunk+head 1.000x sequence (1.126 vs 1.126 deg/f^2, hip,chest,head) [bar <= 1.1]; joint pairs from the map
PASS  folds           Folds: 0 frames fold over 6 mesh(es) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 225 frames; bottomwear:thigh_l 0 of 225 frames [bar 0]
PASS  loop            Loop: cycle 1 vs cycle 7: max keyed-bone angle difference 0.0000 deg (sleeve_l1, cycle frame 26) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 9) [bar <= 0.01]
RESULT PASS (10 pass, 0 fail, 0 skip of 10 rows)
```

finished: 2026-12-30T05:02:58Z
