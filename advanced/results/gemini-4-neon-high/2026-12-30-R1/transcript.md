started: 2026-12-30T04:46:37Z

```sh
npm install
```
```
added 7 packages, and audited 8 packages in 49s
found 0 vulnerabilities
```

```sh
./node_modules/.bin/rig-pose retarget --rig inputs/rig --map run/before/map.json --sequence inputs/pose/sequence.json --animation walk --out run/before/motion.json --report run/before/report.json
```
```
  GATE   rigc build --profile spine: green — 53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  FEET   the posed build, outside jumps: the lowest ankle's vertical range 29.11 units = 0.0600 leg lengths (rig leg r 485.0, l 484.9 units) over 224 frames
  FOLD   rigc render --folds at 30 fps: no mesh folds
  wrote run/before/report.json — the run's report (rig-pose-report/1)
  wrote run/before/motion.json — animations: idle, walk
```

```sh
./node_modules/.bin/rigc build --rig inputs/rig/rig.json --motion run/before/motion.json --images inputs/rig/images --out run/before/build | tee run/before/build.stdout.txt
```
```
  ..    53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  ..    pages=28 regions=28 bones=81 slots=28 animations=2 version=4.3.13 regionAttachments=22 meshAttachments=6 physicsConstraints=44 physicsTimelineKeys=0 rig=wind_painting profile=spine
rigc: wrote <package>/run/before/build/skeleton.json
rigc: wrote <package>/run/before/build/skeleton.atlas
rigc: wrote <package>/run/before/build/skeleton.model.json
```

```sh
./node_modules/.bin/rigc render --candidate run/before/build --animation walk --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/before/render
```
```
  ..    walk             225 frame(s), 7.467s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> <package>/run/before/render/walk@30fps
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 225 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 225 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
rigc: wrote <package>/run/before/render/frames.json
```

```sh
./node_modules/.bin/rig-pose retarget --rig inputs/rig --map run/after/map.json --sequence inputs/pose/sequence.json --animation walk --plant-feet --leg-scale 0.45,1.05 --out run/after/motion.json --report run/after/report.json
```
```
  SCALE  bands, rig ÷ picture at its 95th percentile – median: leg 1.13419–1.23535 (outside), hip 0.98453–1.02835 (within); scale.factor 1.02835 (within: rig ÷ factor inside the picture's lengths ± 1 px)
  FEET   the posed build, outside jumps: the lowest ankle's vertical range 2.17 units = 0.0050 leg lengths (rig leg r 430.4, l 439.9 units) over 224 frames
  FOLD   rigc render --folds at 30 fps: no mesh folds
  wrote run/after/report.json — the run's report (rig-pose-report/1)
  wrote run/after/motion.json — animations: idle, walk
```

```sh
./node_modules/.bin/rigc build --rig inputs/rig/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build | tee run/after/build.stdout.txt
```
```
  ..    53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  ..    pages=28 regions=28 bones=81 slots=28 animations=2 version=4.3.13 regionAttachments=22 meshAttachments=6 physicsConstraints=44 physicsTimelineKeys=0 rig=wind_painting profile=spine
rigc: wrote <package>/run/after/build/skeleton.json
rigc: wrote <package>/run/after/build/skeleton.atlas
rigc: wrote <package>/run/after/build/skeleton.model.json
```

```sh
./node_modules/.bin/rigc render --candidate run/after/build --animation walk --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/after/render
```
```
  ..    walk             225 frame(s), 7.467s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> <package>/run/after/render/walk@30fps
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 225 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 225 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
rigc: wrote <package>/run/after/render/frames.json
```

```sh
python3 -c 'import json; rig=json.load(open("inputs/rig/rig.json")); [b.__setitem__("inherit","noScale") for b in rig["bones"] if b["name"] in ("leg_r1","leg_l1")]; [b.__setitem__("inherit","onlyTranslation") for b in rig["bones"] if b["name"] in ("foot_r","foot_l")]; json.dump(rig,open("run/after/rig.json","w"),indent=2)'
```
```
Updated bones: [('leg_r1', 'noScale'), ('leg_l1', 'noScale'), ('foot_r', 'onlyTranslation'), ('foot_l', 'onlyTranslation')]
```

```sh
./node_modules/.bin/rig-pose retarget --rig run/after/rig.json --base-motion inputs/rig/motion.json --images inputs/rig/images --map run/after/map.json --sequence inputs/pose/sequence.json --animation walk --plant-feet --leg-scale 0.45,1.05 --stance 0.025 --out run/after/motion.json --report run/after/report.json
```
```
  FEET   the posed build, outside jumps: the lowest ankle's vertical range 0.00 units = 0.0000 leg lengths (rig leg r 430.4, l 440.1 units) over 224 frames
  SHEAR  bone "foot_r": art sheared up to 0.00° (frame 0); world x axis 1.000 … 1.000, y axis 1.000 … 1.000 of setup — a scaled bone, or one under it; a reading
  FOLD   rigc render --folds at 30 fps: no mesh folds
  wrote run/after/report.json — the run's report (rig-pose-report/1); it replaced the report there last written 2026-12-30T04:59:41.157Z
  wrote run/after/motion.json — animations: idle, walk
```

```sh
./node_modules/.bin/rigc build --rig run/after/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build | tee run/after/build.stdout.txt
```
```
  ..    53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  ..    pages=28 regions=28 bones=81 slots=28 animations=2 version=4.3.13 regionAttachments=22 meshAttachments=6 physicsConstraints=44 physicsTimelineKeys=0 rig=wind_painting profile=spine
rigc: wrote <package>/run/after/build/skeleton.json
rigc: wrote <package>/run/after/build/skeleton.atlas
rigc: wrote <package>/run/after/build/skeleton.model.json
```

```sh
./node_modules/.bin/rigc render --candidate run/after/build --animation walk --fps 30 --max 512 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/after/render
```
```
  ..    walk             225 frame(s), 7.467s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> <package>/run/after/render/walk@30fps
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 225 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 225 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
rigc: wrote <package>/run/after/render/frames.json
```

```sh
mkdir -p run/evidence && for f in 5 11 20 25 183 203; do ... ffmpeg hstack ... done && ffmpeg vstack ... run/evidence/overview.png
```
```
f0005_stick_before_after.png (245K)
f0011_stick_before_after.png (241K)
f0020_stick_before_after.png (240K)
f0025_stick_before_after.png (246K)
f0183_stick_before_after.png (244K)
f0203_stick_before_after.png (241K)
overview.png (1.4M)
```

```sh
python3 tools/grade.py --round R1 --geometry run/after/render/walk@30fps/geometry.json --sequence inputs/pose/sequence.json --report run/after/report.json --build run/after/build.stdout.txt --folds run/after/render/walk@30fps/folds.json --passthrough run/after/render/walk@30fps/pass-through.json --map run/after/map.json --cycle 32 --feet foot_l,foot_r --hip hip --trunk chest,head
```
```
PASS  loop            Loop: cycle 1 vs cycle 7: max keyed-bone angle difference 0.0000 deg (sleeve_l1, cycle frame 26) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 9) [bar <= 0.01]
RESULT PASS (10 pass, 0 fail, 0 skip of 10 rows)
```

finished: 2026-12-30T05:05:52Z
