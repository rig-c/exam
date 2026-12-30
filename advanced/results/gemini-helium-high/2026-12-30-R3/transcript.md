started: 2026-12-30T05:20:11Z

```
$ npm install
added 7 packages, and audited 8 packages in 20s
found 0 vulnerabilities
```

```
$ rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --out run/before/motion.json --animation dance --build run/before/build --report run/before/report.json --camera run/before/camera.json --plant-feet
EXIT=0
GATE   rigc build --profile spine: green — 53 assertions: 24 measured (24 passed, 0 failed), 14 skipped, 15 not in profile "spine"
FOLD   rigc render --folds at 24 fps: no mesh folds
wrote run/before/camera.json — camera track (313 frames)
wrote run/before/report.json — the run's report (rig-pose-report/1)
wrote run/before/motion.json — animations: ..., dance
```

```
$ rigc build --rig inputs/rig/rig.json --motion run/before/motion.json --images inputs/rig/images --out run/before/build > run/before/build.stdout 2>&1
BUILD_RC=0
$ rigc render --candidate run/before/build --animation dance --fps 24 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l,bottomwear:shin_r,bottomwear:shin_l --out run/before/render > run/before/render.stdout 2>&1
RENDER_RC=0
$ python3 tools/grade.py --round R3 --geometry run/before/render/dance@24fps/geometry.json --sequence inputs/pose/sequence.json --report run/before/report.json --build run/before/build.stdout --folds run/before/render/dance@24fps/folds.json --passthrough run/before/render/dance@24fps/pass-through.json --map run/map.json --camera run/before/camera.json --trunk hip,chest,head | tee run/before/grade.txt
FAIL  support-foot    max |lower foot - floor| 0.0626 (f219)
FAIL  two-feet        max diff 0.0873 (f153); 2/35 lifted within 0.01; ratio 0.217
FAIL  floor           spread 0.0231
FAIL  hip-vertical    0.265
FAIL  rebound         1.456
RESULT FAIL (9 pass, 5 fail, 0 skip of 14 rows)
```

```
$ rig-pose retarget ... --plant-feet --leg-scale 0.65,1.10
RET_RC=0
$ rigc build ...
BUILD_RC=0
$ rigc render ... --fps 24 --geometry --folds --pass-through ...
RENDER_RC=0
$ python3 tools/grade.py --round R3 ...
FAIL  support-foot    0.0308 at frame 251 [bar <= 0.01]
FAIL  two-feet        two-foot max 0.0308 at frame 251 [bar <= 0.02]; lifted 0/35, ratio 0.933
PASS  floor           0.0079
PASS  hip-vertical    1.049
PASS  hip-horizontal  1.040
PASS  rebound         1.334
RESULT FAIL (12 pass, 2 fail, 0 skip of 14 rows)
```

```
$ rig-pose retarget ... --plant-feet --leg-scale 0.65,1.10 --stance 0.035
RET_RC=0
$ rigc build ...
BUILD_RC=0
$ rigc render ... --fps 24 --geometry --folds --pass-through ...
RENDER_RC=0
$ python3 tools/grade.py --round R3 ...
PASS  support-foot    0.0000 at frame 266 [bar <= 0.01]
PASS  two-feet        two-foot max 0.0000 at frame 234 [bar <= 0.02]; lifted 0/35, ratio 0.933
PASS  floor           0.0000
RESULT PASS (14 pass, 0 fail, 0 skip of 14 rows)
```

```
$ # copy inputs/rig/rig.json -> run/after/rig.json with fixed shin_r/shin_l offsets
$ rig-pose retarget --rig run/after/rig.json --base-motion inputs/rig/motion.json --images inputs/rig/images --map run/map.json --sequence inputs/pose/sequence.json --out run/after/motion.json --animation dance --build run/after/build --report run/after/report.json --camera run/after/camera.json --plant-feet --leg-scale 0.65,1.10 --stance 0.035
RET_RC=0
$ rigc build --rig run/after/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build > run/after/build.stdout 2>&1
BUILD_RC=0
$ rigc render --candidate run/after/build --animation dance --fps 24 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l,bottomwear:shin_r,bottomwear:shin_l --out run/after/render > run/after/render.stdout 2>&1
RENDER_RC=0
$ python3 tools/grade.py --round R3 --geometry run/after/render/dance@24fps/geometry.json --sequence inputs/pose/sequence.json --report run/after/report.json --build run/after/build.stdout --folds run/after/render/dance@24fps/folds.json --passthrough run/after/render/dance@24fps/pass-through.json --map run/map.json --camera run/after/camera.json --trunk hip,chest,head | tee run/after/grade.txt
RESULT PASS (14 pass, 0 fail, 0 skip of 14 rows)
```
finished: 2026-12-30T05:29:32Z
