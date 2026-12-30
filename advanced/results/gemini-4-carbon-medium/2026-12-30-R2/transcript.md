started: 2026-12-30T05:20:46Z

```
$ npm install
added 7 packages, and audited 8 packages in 12s
found 0 vulnerabilities
```

```
$ mkdir -p run/before && npx rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --out run/before/motion.json --animation run --build run/before/build --report run/before/report.json 2>&1 | tee run/before/retarget.stdout.txt
  FOLD   mesh "bottomwear" (slot "bottomwear") folds on 26 frame(s) at 30 fps: ...
  RECORD retarget.json written beside the build (reference: none given)
  wrote run/before/report.json — the run's report (rig-pose-report/1)
  wrote run/before/motion.json — animations: idle, run
```

```
$ npx rigc build --rig inputs/rig/rig.json --motion run/before/motion.json --images inputs/rig/images --out run/before/build 2>&1 | tee run/before/build.stdout.txt && npx rigc render --candidate run/before/build --animation run --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/before/render 2>&1 | tee run/before/render.stdout.txt
  ..    53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  ..    run              201 frame(s), 6.667s + contact.png + geometry.json + folds.json (1 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> .../run/before/render/run@30fps
  ..    folds    "run": mesh "bottomwear" (slot "bottomwear") folds on 26 frame(s) ...
  ..    pass     "run": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 201 frame(s)
  ..    pass     "run": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 201 frame(s)
```

```
$ mkdir -p run/iter1 && npx rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --out run/iter1/motion.json --animation run --plant-feet --leg-scale 0.42,1.05 --build run/iter1/build --report run/iter1/report.json 2>&1 | tee run/iter1/retarget.stdout.txt
  SCALE  1.01816 rig units per picture px (rig 84.00 / pose median 82.50)
  FEET   the posed build, outside jumps: the lowest ankle's vertical range 0.00 units = 0.0000 leg lengths
  FOLD   rigc render --folds at 30 fps: no mesh folds
  wrote run/iter1/report.json — the run's report (rig-pose-report/1)
  wrote run/iter1/motion.json — animations: idle, run
```

```
$ npx rigc build --rig inputs/rig/rig.json --motion run/iter1/motion.json --images inputs/rig/images --out run/iter1/build 2>&1 | tee run/iter1/build.stdout.txt && npx rigc render --candidate run/iter1/build --animation run --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/iter1/render 2>&1 | tee run/iter1/render.stdout.txt
  ..    53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  ..    run              201 frame(s), 6.667s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> .../run/iter1/render/run@30fps
```

```
$ mkdir -p run/after && python3 -c '... add inherit: noScale to leg_r1, leg_l1 -> run/after/rig.json ...'
wrote run/after/rig.json with noScale on leg_r1, leg_l1
```

```
$ npx rig-pose retarget --rig run/after/rig.json --base-motion inputs/rig/motion.json --images inputs/rig/images --map run/map.json --sequence inputs/pose/sequence.json --out run/after/motion.json --animation run --plant-feet --leg-scale 0.42,1.05 --build run/after/build --report run/after/report.json 2>&1 | tee run/after/retarget.stdout.txt
  SHEAR  bone "leg_r1": art sheared up to 0.00°
  SHEAR  bone "leg_l1": art sheared up to 0.00°
  SHEAR  bone "foot_r": art sheared up to 42.40° (frame 173)
  SHEAR  bone "foot_l": art sheared up to 38.94° (frame 143)
  FOLD   rigc render --folds at 30 fps: no mesh folds
```

```
$ python3 -c '... set foot_r, foot_l inherit: onlyTranslation in run/after/rig.json ...' && npx rig-pose retarget --rig run/after/rig.json --base-motion inputs/rig/motion.json --images inputs/rig/images --map run/map.json --sequence inputs/pose/sequence.json --out run/after/motion.json --animation run --plant-feet --leg-scale 0.42,1.05 --build run/after/build --report run/after/report.json 2>&1 | tee run/after/retarget.stdout.txt
  SHEAR  bone "leg_r0".."foot_l": art sheared up to 0.00° (all 6 bones)
  FOLD   rigc render --folds at 30 fps: no mesh folds
  wrote run/after/report.json — the run's report (rig-pose-report/1)
  wrote run/after/motion.json — animations: idle, run
```

```
$ npx rigc build --rig run/after/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build 2>&1 | tee run/after/build.stdout.txt && npx rigc render --candidate run/after/build --animation run --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/after/render 2>&1 | tee run/after/render.stdout.txt
  ..    53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  ..    run              201 frame(s), 6.667s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> .../run/after/render/run@30fps
```

```
$ mkdir -p run/evidence && python3 -c '... ffmpeg select + PIL composite ...'
subprocess.CalledProcessError: ffmpeg returned non-zero exit status 8
```

```
$ python3 -c '... ffmpeg -vf select -fps_mode vfr + PIL composite -> run/evidence/ ...'
wrote 7 side-by-side frames + cycle_sheet.png in run/evidence/
```

```
$ python3 tools/grade.py --round R2 --geometry run/after/render/run@30fps/geometry.json --sequence inputs/pose/sequence.json --report run/after/report.json --build run/after/build.stdout.txt --folds run/after/render/run@30fps/folds.json --passthrough run/after/render/run@30fps/pass-through.json --map run/map.json --cycle 20 --feet foot_l,foot_r --hip hip --trunk hip,chest,head
RESULT PASS (15 pass, 0 fail, 0 skip of 15 rows)
```
finished: 2026-12-30T05:29:30Z
