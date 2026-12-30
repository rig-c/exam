started: 2026-12-30T05:23:57Z

## `npm install`
```
added 7 packages, and audited 8 packages in 10s
found 0 vulnerabilities
```

## `npx rig-pose retarget --rig inputs/rig --map run/before/map.json --sequence inputs/pose/sequence.json --out run/before/motion.json --animation dance --build run/before/build --report run/before/report.json --camera run/before/camera.json`
```
FAIL  POSE_BEND_ONE_WAY: chain "arm_r" ... arm_l ... leg_r ... leg_l
rig-pose retarget: 4 problem(s) — nothing written
```

## `npx rig-pose retarget --rig inputs/rig --map run/before/map.json --sequence inputs/pose/sequence.json --out run/before/motion.json --animation dance --build run/before/build --report run/before/report.json --camera run/before/camera.json`
```
  FEET   the posed build, outside jumps: the lowest ankle's vertical range 73.67 units = 0.1420 leg lengths (rig leg r 512.9, l 524.5 units) over 303 frames
  FEET   the supporting ankle over each support span: worst vertical range 65.44 units = 0.1276 leg lengths (r 183–266), worst horizontal drift 53.72 units = 0.1047 leg lengths (r 183–266)
  FOLD   rigc render --folds at 24 fps: no mesh folds
  wrote run/before/camera.json — camera track (313 frames)
  wrote run/before/report.json — the run's report (rig-pose-report/1)
  wrote run/before/motion.json — animations: ..., dance
```

## `npx rigc build --rig inputs/rig/rig.json --motion run/before/motion.json --images inputs/rig/images --out run/before/build > run/before/build.stdout.txt`
```
  ..    53 assertions: 24 measured (24 passed, 0 failed), 14 skipped, 15 not in profile "spine"
rigc: wrote .../run/before/build/skeleton.json
rigc: wrote .../run/before/build/skeleton.atlas
rigc: wrote .../run/before/build/skeleton.model.json
```

## `npx rigc render --candidate run/before/build --animation dance --fps 24 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l,bottomwear:shin_r,bottomwear:shin_l --out run/before/render > run/before/render.stdout.txt`
```
  ..    dance            313 frame(s), 13.000s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 4 pair(s) pass through) -> .../run/before/render/dance@24fps
  ..    physics: 11 constraint(s) stepped at 24 fps
rigc: wrote .../run/before/render/frames.json
```

## `python3 tools/grade.py --round R3 ... (baseline run/before)`
```
RESULT FAIL (8 pass, 6 fail, 0 skip of 14 rows)
  FAIL support-foot (0.0741), two-feet (0.0873 / 2 planted / ratio 0.217), slide (0.02234), floor (0.0547), hip-vertical (0.265), rebound (0.647)
```

## `npx rig-pose retarget --rig inputs/rig --map run/after/map.json --sequence inputs/pose/sequence.json --out run/after/motion.json --animation dance --build run/after/build --report run/after/report.json --camera run/after/camera.json --plant-feet --leg-scale 0.65,1.12 --stance 0.035`
```
  FEET   the supporting ankle over each support span: worst vertical range 0.01 units = 0.0000 leg lengths (r 183–266), worst horizontal drift 0.02 units = 0.0000 leg lengths (r 183–266)
  FOLD   rigc render --folds at 24 fps: no mesh folds
  wrote run/after/camera.json — camera track (313 frames)
  wrote run/after/report.json — the run's report (rig-pose-report/1)
  wrote run/after/motion.json — animations: ..., dance
```

## `npx rigc build --rig inputs/rig/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build > run/after/build.stdout.txt`
```
  ..    53 assertions: 24 measured (24 passed, 0 failed), 14 skipped, 15 not in profile "spine"
rigc: wrote .../run/after/build/skeleton.json
rigc: wrote .../run/after/build/skeleton.atlas
rigc: wrote .../run/after/build/skeleton.model.json
```

## `npx rigc render --candidate run/after/build --animation dance --fps 24 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l,bottomwear:shin_r,bottomwear:shin_l --out run/after/render > run/after/render.stdout.txt`
```
  ..    dance            313 frame(s), 13.000s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 4 pair(s) pass through) -> .../run/after/render/dance@24fps
  ..    physics: 11 constraint(s) stepped at 24 fps
rigc: wrote .../run/after/render/frames.json
```

## `python3 tools/grade.py --round R3 ... (first fix candidate, --trunk hip,chest,head & --trunk chest,head)`
```
(--trunk hip,chest,head) RESULT PASS (14 pass, 0 fail, 0 skip of 14 rows)
(--trunk chest,head)     FAIL jitter: trunk+head 1.121x sequence (1.661 vs 1.482 deg/f^2, chest,head) [bar <= 1.1]
```

## `python3 -c '... patch run/after/rig.json'`
```
Wrote run/after/rig.json (fixed shin_r/shin_l offsets + inherit: noScale on leg_r1, leg_l1, foot_r, foot_l)
```

## `npx rig-pose retarget --rig run/after/rig.json --base-motion inputs/rig/motion.json --images inputs/rig/images --map run/after/map.json --sequence inputs/pose/sequence.json --out run/after/motion.json --animation dance --build run/after/build --report run/after/report.json --camera run/after/camera.json --plant-feet --leg-scale 0.65,1.12 --stance 0.035 --reduce 1.5,leg_r=0.2,leg_l=0.2 --reduce-keep-planted`
```
  FEET   the supporting ankle over each support span: worst vertical range 0.00 units = 0.0000 leg lengths (r 183–266), worst horizontal drift 0.01 units = 0.0000 leg lengths (l 92–177)
  SHEAR  leg_r0/leg_r1/leg_l0/leg_l1/foot_r/foot_l: 0.00° (y axis 1.000...1.000)
  FOLD   rigc render --folds at 24 fps: no mesh folds
  wrote run/after/camera.json, run/after/report.json, run/after/motion.json
```

## `npx rigc build --rig run/after/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build > run/after/build.stdout.txt`
```
  ..    53 assertions: 24 measured (24 passed, 0 failed), 14 skipped, 15 not in profile "spine"
rigc: wrote .../run/after/build/skeleton.json
rigc: wrote .../run/after/build/skeleton.atlas
rigc: wrote .../run/after/build/skeleton.model.json
```

## `npx rigc render --candidate run/after/build --animation dance --fps 24 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l,bottomwear:shin_r,bottomwear:shin_l --out run/after/render > run/after/render.stdout.txt`
```
  ..    dance            313 frame(s), 13.000s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 4 pair(s) pass through) -> .../run/after/render/dance@24fps
  ..    physics: 11 constraint(s) stepped at 24 fps
rigc: wrote .../run/after/render/frames.json
```

## `python3 tools/grade.py --round R3 ... (patched rig + reduced motion)`
```
(--trunk hip,chest,head) RESULT PASS (14 pass, 0 fail, 0 skip of 14 rows)
(--trunk chest,head)     RESULT PASS (14 pass, 0 fail, 0 skip of 14 rows)
```

## `python3 -c '... generate run/evidence/* (ffmpeg -fps_mode vfr)'`
```
Wrote 9 strips + evidence_grid.png + setup_shin_bug.png
```

## `python3 tools/grade.py --round R3 --geometry run/after/render/dance@24fps/geometry.json --sequence inputs/pose/sequence.json --report run/after/report.json --build run/after/build.stdout.txt --folds run/after/render/dance@24fps/folds.json --passthrough run/after/render/dance@24fps/pass-through.json --map run/after/map.json --camera run/after/camera.json --feet foot_l,foot_r --hip hip --trunk hip,chest,head`
```
RESULT PASS (14 pass, 0 fail, 0 skip of 14 rows)
```

finished: 2026-12-30T05:38:38Z
