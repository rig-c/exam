started: 2026-12-30T05:10:01Z

### npm install
```
npm install
```
```
added 7 packages, and audited 8 packages in 20s
found 0 vulnerabilities
```

### Baseline retarget (attempt 1 — refused)
```
npx rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --out run/before/motion.json --animation run --build run/before/build --report run/before/report.json
```
```
FAIL  POSE_BEND_ONE_WAY: chain "arm_r" hinge r_elbow, 130 frame(s) in 10 run(s) ...
FAIL  POSE_BEND_ONE_WAY: chain "arm_l" hinge l_elbow, 40 frame(s) in 11 run(s) ...
rig-pose retarget: 2 problem(s) — nothing written
```

### Baseline retarget (attempt 2 — green)
```
npx rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --out run/before/motion.json --animation run --build run/before/build --report run/before/report.json
```
```
  FOLD   rigc render --folds at 30 fps: no mesh folds
  RECORD retarget.json written beside the build (reference: none given)
  wrote run/before/report.json — the run's report (rig-pose-report/1)
  wrote run/before/motion.json — animations: idle, run
```

### Baseline build and render (30 fps)
```
npx rigc build --rig inputs/rig/rig.json --motion run/before/motion.json --images inputs/rig/images --out run/before/build > run/before/build.txt && npx rigc render --candidate run/before/build --animation run --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/before/render
```
```
  ..    run              201 frame(s), 6.667s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> .../run/before/render/run@30fps
  ..    physics: 44 constraint(s) stepped at 30 fps
  ..    pass     "run": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 201 frame(s) read at 30 fps
  ..    pass     "run": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 201 frame(s) read at 30 fps
rigc: wrote .../run/before/render/frames.json
```

### exp1 retarget, build, and render (--plant-feet --leg-scale 0.42,1.05)
```
mkdir -p run/exp1 && npx rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --out run/exp1/motion.json --animation run --build run/exp1/build --report run/exp1/report.json --plant-feet --leg-scale 0.42,1.05 > run/exp1/retarget.txt && npx rigc build --rig inputs/rig/rig.json --motion run/exp1/motion.json --images inputs/rig/images --out run/exp1/build > run/exp1/build.txt && npx rigc render --candidate run/exp1/build --animation run --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/exp1/render
```
```
  ..    run              201 frame(s), 6.667s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> .../run/exp1/render/run@30fps
  ..    physics: 44 constraint(s) stepped at 30 fps
  ..    pass     "run": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 201 frame(s) read at 30 fps
  ..    pass     "run": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 201 frame(s) read at 30 fps
rigc: wrote .../run/exp1/render/frames.json
```

### Create run/after/rig.json (noScale on shins, onlyTranslation on feet) and run/after/map.json
```
mkdir -p run/after && python3 -c '... update leg_r1/leg_l1 inherit=noScale, foot_r/foot_l inherit=onlyTranslation ...'
```
```
Wrote run/after/rig.json
  leg_r1 inherit= noScale
  leg_l1 inherit= noScale
  foot_r inherit= onlyTranslation
  foot_l inherit= onlyTranslation
```

### run/after retarget, build, and render (hip-width scale, noScale shins, onlyTranslation feet)
```
npx rig-pose retarget --rig run/after/rig.json --base-motion inputs/rig/motion.json --images inputs/rig/images --map run/after/map.json --sequence inputs/pose/sequence.json --out run/after/motion.json --animation run --build run/after/build --report run/after/report.json --plant-feet --leg-scale 0.42,1.05 > run/after/retarget.txt && npx rigc build --rig run/after/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build > run/after/build.txt && npx rigc render --candidate run/after/build --animation run --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/after/render
```
```
  ..    run              201 frame(s), 6.667s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> .../run/after/render/run@30fps
  ..    physics: 44 constraint(s) stepped at 30 fps
  ..    pass     "run": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 201 frame(s) read at 30 fps
  ..    pass     "run": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 201 frame(s) read at 30 fps
rigc: wrote .../run/after/render/frames.json
```

### Generate side-by-side evidence frames (attempt 1 — failed)
```
mkdir -p run/evidence && python3 -c '... ffmpeg -vf select=lt(n,20) -vsync 0 ...'
```
```
Unrecognized option 'vsync'.
subprocess.CalledProcessError: ... returned non-zero exit status 8.
```

### Generate side-by-side evidence frames (attempt 2 — succeeded)
```
mkdir -p run/evidence && python3 -c '... ffmpeg -frames:v 20 -start_number 0 ...'
```
```
Wrote 8 comparison PNGs and run/evidence/cycle0_sheet.png (2318x2224)
```

### Final grader run
```
python3 tools/grade.py --round R2 --geometry run/after/render/run@30fps/geometry.json --sequence inputs/pose/sequence.json --report run/after/report.json --build run/after/build.txt --folds run/after/render/run@30fps/folds.json --passthrough run/after/render/run@30fps/pass-through.json --map run/after/map.json --cycle 20 --feet foot_l,foot_r --hip hip --trunk hip,chest,head
```
```
RESULT PASS (15 pass, 0 fail, 0 skip of 15 rows)
```
finished: 2026-12-30T05:22:14Z
