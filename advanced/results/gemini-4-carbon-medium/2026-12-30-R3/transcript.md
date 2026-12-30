started: 2026-12-30T05:30:48Z

```
$ npm install
added 7 packages, and audited 8 packages in 739ms
1 package is looking for funding
  run `npm fund` for details
found 0 vulnerabilities
```

```
$ ./node_modules/.bin/rig-pose retarget --rig inputs/rig --map run/before/map.json --sequence inputs/pose/sequence.json --out run/before/motion.json --animation dance --build run/before/build --report run/before/report.json --camera run/before/camera.json | tee run/before/retarget.stdout.txt
...
  FEET   the posed build, outside jumps: the lowest ankle's vertical range 73.67 units = 0.1420 leg lengths (rig leg r 512.9, l 524.5 units) over 303 frames
  FEET   the supporting ankle over each support span: worst vertical range 65.44 units = 0.1276 leg lengths (r 183–266), worst horizontal drift 53.72 units = 0.1047 leg lengths (r 183–266)
  FOLD   rigc render --folds at 24 fps: no mesh folds
  SEAM   no neighbour pair declared — a rig spec carries none and no --parts was named; seams: []
  RECORD retarget.json written beside the build (reference: none given)
  wrote run/before/camera.json — camera track (313 frames)
  wrote run/before/report.json — the run's report (rig-pose-report/1)
  wrote run/before/motion.json — animations: idle, pose_arms_up, pose_hands_behind_head, pose_hand_on_hip, pose_arms_crossed, pose_legs_apart, pose_hip_tilt_pos, pose_hip_tilt_neg, sweep_elbow_r_pos, sweep_elbow_r_neg, sweep_knee_r_pos, sweep_knee_r_neg, sweep_shoulder_r_out, sweep_shoulder_r_in, sweep_hip_tilt_pos, sweep_hip_tilt_neg, sweep_thigh_r_out, sweep_thigh_r_in, sway, set_K1, range_K1, set_K2, range_K2, set_K3, range_K3, set_K4, range_K4, set_K0, range_K0, turn, tilt, dance
```

```
$ ./node_modules/.bin/rigc build --rig inputs/rig/rig.json --motion run/before/motion.json --images inputs/rig/images --out run/before/build | tee run/before/build.stdout.txt
...
  ..    53 assertions: 24 measured (24 passed, 0 failed), 14 skipped, 15 not in profile "spine"
  ..    pages=55 regions=55 bones=96 slots=39 animations=32 version=4.3.13 regionAttachments=44 meshAttachments=11 physicsConstraints=11 physicsTimelineKeys=0 sliderConstraints=2 sliderSharedTargets=0 rig=figure_painting profile=spine
rigc: wrote <package>/run/before/build/skeleton.json
rigc: wrote <package>/run/before/build/skeleton.atlas
rigc: wrote <package>/run/before/build/skeleton.model.json
rigc: look at it: rigc render --candidate <package>/run/before/build
```

```
$ ./node_modules/.bin/rigc render --candidate run/before/build --animation dance --fps 24 --max 512 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l,bottomwear:shin_r,bottomwear:shin_l --out run/before/render | tee run/before/render.stdout.txt
...
  ..    dance            313 frame(s), 13.000s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 4 pair(s) pass through) -> <package>/run/before/render/dance@24fps
  ..    physics: 11 constraint(s) stepped at 24 fps
  ..    pass     "dance": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 313 frame(s) read at 24 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0489) on its left side
  ..    pass     "dance": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 313 frame(s) read at 24 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0489) on its left side
  ..    pass     "dance": cloth "bottomwear" over leg "shin_r" passes through on 0 of 313 frame(s) read at 24 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0489) on its left side
  ..    pass     "dance": cloth "bottomwear" over leg "shin_l" passes through on 0 of 313 frame(s) read at 24 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0489) on its left side
rigc: wrote <package>/run/before/render/frames.json
```

```
$ mkdir -p run/evidence && python3 - << 'EOF'
... (extract stick.mp4 frames 0,32,89,100,137,153,217,279 and pair with run/before/render/dance@24fps/f####.png)
EOF
wrote run/evidence/before_f0000.png (693, 512)
wrote run/evidence/before_f0032.png (693, 512)
wrote run/evidence/before_f0089.png (693, 512)
wrote run/evidence/before_f0100.png (693, 512)
wrote run/evidence/before_f0137.png (693, 512)
wrote run/evidence/before_f0153.png (693, 512)
wrote run/evidence/before_f0217.png (693, 512)
wrote run/evidence/before_f0279.png (693, 512)
wrote run/evidence/before_sheet.png (2772, 1024)
```

```
$ mkdir -p run/after/rig && cp inputs/rig/motion.json run/after/rig/motion.json && python3 - << 'EOF'
... (set inherit="noScale" on leg_r1, leg_l1, foot_r, foot_l; fix shin_r to (115.681703, -5.653007) and shin_l to (115.658478, 5.383175) in run/after/rig/rig.json)
EOF
wrote run/after/rig/rig.json and run/after/rig/motion.json
```

```
$ ./node_modules/.bin/rig-pose retarget --rig run/after/rig --images inputs/rig/images --map run/after/map.json --sequence inputs/pose/sequence.json --out run/after/motion.json --animation dance --plant-feet --stance 0.038 --leg-scale 0.68,1.10 --build run/after/build --report run/after/report.json --camera run/after/camera.json | tee run/after/retarget.stdout.txt
...
  FEET   the supporting ankle over each support span: worst vertical range 0.01 units = 0.0000 leg lengths (r 183–266), worst horizontal drift 0.02 units = 0.0000 leg lengths (r 183–266)
  SHEAR  bone "foot_r": art sheared up to 0.00° (frame 0); world x axis 1.000 … 1.000, y axis 1.000 … 1.000 of setup — a scaled bone, or one under it; a reading
  SHEAR  bone "foot_l": art sheared up to 0.00° (frame 0); world x axis 1.000 … 1.000, y axis 1.000 … 1.000 of setup — a scaled bone, or one under it; a reading
  FOLD   rigc render --folds at 24 fps: no mesh folds
  RECORD retarget.json written beside the build (reference: none given)
  wrote run/after/camera.json — camera track (313 frames)
  wrote run/after/report.json — the run's report (rig-pose-report/1)
  wrote run/after/motion.json — animations: idle, ..., turn, tilt, dance
```

```
$ ./node_modules/.bin/rigc build --rig run/after/rig/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build | tee run/after/build.stdout.txt
...
  ..    53 assertions: 24 measured (24 passed, 0 failed), 14 skipped, 15 not in profile "spine"
  ..    pages=55 regions=55 bones=96 slots=39 animations=32 version=4.3.13 regionAttachments=44 meshAttachments=11 physicsConstraints=11 physicsTimelineKeys=0 sliderConstraints=2 sliderSharedTargets=0 rig=figure_painting profile=spine
rigc: wrote <package>/run/after/build/skeleton.json
rigc: wrote <package>/run/after/build/skeleton.atlas
rigc: wrote <package>/run/after/build/skeleton.model.json
rigc: look at it: rigc render --candidate <package>/run/after/build
```

```
$ ./node_modules/.bin/rigc render --candidate run/after/build --animation dance --fps 24 --max 512 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l,bottomwear:shin_r,bottomwear:shin_l --out run/after/render | tee run/after/render.stdout.txt
...
  ..    dance            313 frame(s), 13.000s + contact.png + geometry.json + folds.json (0 of 11 mesh(es) fold) + pass-through.json (0 of 4 pair(s) pass through) -> <package>/run/after/render/dance@24fps
  ..    physics: 11 constraint(s) stepped at 24 fps
  ..    pass     "dance": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 313 frame(s) read at 24 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0489) on its left side
  ..    pass     "dance": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 313 frame(s) read at 24 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0489) on its left side
  ..    pass     "dance": cloth "bottomwear" over leg "shin_r" passes through on 0 of 313 frame(s) read at 24 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0489) on its left side
  ..    pass     "dance": cloth "bottomwear" over leg "shin_l" passes through on 0 of 313 frame(s) read at 24 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0489) on its left side
rigc: wrote <package>/run/after/render/frames.json
```

```
$ python3 - << 'EOF'
... (generate after_f####.png, compare_f####.png, and after_sheet.png for frames 0,32,89,100,137,153,217,279)
EOF
wrote after_f*.png, compare_f*.png, and run/evidence/after_sheet.png (2768, 1024)
```

```
$ ./node_modules/.bin/rig-pose retarget --rig run/after/rig --images inputs/rig/images --map run/after/map.json --sequence inputs/pose/sequence.json --out run/after/motion.json --animation dance --plant-feet --stance 0.038 --leg-scale 0.68,1.10 --build run/after/build --report run/after/report.json --camera run/after/camera.json | tee run/after/retarget.stdout.txt
...
  SWITCH set "base_open" — shows "forearm_r" = "forearm_r", "upperarm_r" = "upperarm_r", "forearm_l" = "forearm_l", "upperarm_l" = "upperarm_l", "topwear" = "topwear", "sleevefront_l" = "sleevefront_l"; chains arm_r, arm_l; frames 82–92 (t=3.417s until 3.875s) — bound (its key not used); moved on frame 82 stays (11.0°/frame; window frame 82), off frame 93 stays (26.8°/frame; window frame 93)
...
  FOLD   rigc render --folds at 24 fps: no mesh folds
  wrote run/after/camera.json — camera track (313 frames)
  wrote run/after/report.json — the run's report (rig-pose-report/1); it replaced the report there last written 2026-12-30T05:52:05.892Z
  wrote run/after/motion.json — animations: idle, ..., turn, tilt, dance
```

```
$ ./node_modules/.bin/rigc build --rig run/after/rig/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build | tee run/after/build.stdout.txt
...
  ..    53 assertions: 24 measured (24 passed, 0 failed), 14 skipped, 15 not in profile "spine"
  ..    pages=55 regions=55 bones=96 slots=39 animations=32 version=4.3.13 regionAttachments=44 meshAttachments=11 physicsConstraints=11 physicsTimelineKeys=0 sliderConstraints=2 sliderSharedTargets=0 rig=figure_painting profile=spine
rigc: wrote <package>/run/after/build/skeleton.json
rigc: wrote <package>/run/after/build/skeleton.atlas
rigc: wrote <package>/run/after/build/skeleton.model.json
rigc: look at it: rigc render --candidate <package>/run/after/build
```

```
$ ./node_modules/.bin/rigc render --candidate run/after/build --animation dance --fps 24 --max 512 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l,bottomwear:shin_r,bottomwear:shin_l --out run/after/render | tee run/after/render.stdout.txt && python3 - << 'EOF'
... (regenerate after_f####.png, compare_f####.png, and after_sheet.png)
EOF
  ..    dance            313 frame(s), 13.000s + contact.png + geometry.json + folds.json (0 of 11 mesh(es) fold) + pass-through.json (0 of 4 pair(s) pass through) -> <package>/run/after/render/dance@24fps
  ..    physics: 11 constraint(s) stepped at 24 fps
rigc: wrote <package>/run/after/render/frames.json
refreshed evidence frames and after_sheet.png (2792, 1024)
```

```
$ python3 tools/grade.py --round R3 --geometry run/after/render/dance@24fps/geometry.json --sequence inputs/pose/sequence.json --report run/after/report.json --build run/after/build.stdout.txt --folds run/after/render/dance@24fps/folds.json --passthrough run/after/render/dance@24fps/pass-through.json --map run/after/map.json --camera run/after/camera.json --trunk chest,head
grade R3
NOTE  camera submission: present, rig-pose-camera/1, 313 entries, t = report frameTimes (max difference 0.000000 s)
NOTE  airborne spans: report feet.jumps, 3 span(s)
NOTE  rig leg length 518.8746 units (setup pose, leg_l0->foot_l, leg_r0->foot_r); hip width 92.2020
NOTE  sequence leg length 722.45 (95th percentile hip->ankle, mean of sides, the sequence's own units); the sequence's joints are camera-normalised, not divided by camera.s again
PASS  gate            Gate: build green (53 assertions: 24 measured, 0 failed); 20/20 landings within tolerance (worst at 0.16 of its tolerance)
PASS  support-foot    Support foot: max |lower foot - floor| 0.0000 leg lengths at frame 266 over 299 grounded frames (floor 219.558 units) [bar <= 0.01]
PASS  two-feet        Two feet: two-foot frames: max height difference 0.0000 leg lengths at frame 234 over 235 [bar <= 0.02]; lifted frames (sequence ankles > 0.04 apart): 0 of 35 with the lifted foot within 0.01 of the support foot (lowest lift 0.0390 at frame 278) [bar 0]; median rig/sequence lift 0.933 [bar 0.85-1.15]
PASS  shin-scale      Shin scale: 5th percentile shin x-scale 0.757 over 313 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 0.694 at frame 96 (leg_l1) [bar >= 0.4]
PASS  slide           Slide: max support-foot move 0.00003 leg lengths/frame (foot_l, frame 277->278) over 294 steps [bar <= 0.005]
PASS  floor           Floor: per-support-span floor spread 0.0000 leg lengths over 5 spans [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 1.022x sequence (1.811 vs 1.772 deg/f^2, 9 bones) [bar <= 1.1], trunk+head 1.000x sequence (1.482 vs 1.482 deg/f^2, chest,head) [bar <= 1.1]; joint pairs from the map
PASS  folds           Folds: 0 frames fold over 11 mesh(es) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 313 frames; bottomwear:thigh_l 0 of 313 frames; bottomwear:shin_r 0 of 313 frames; bottomwear:shin_l 0 of 313 frames [bar 0]
PASS  airborne        Airborne: airborne spans 3 (88-91, 179-181, 267-269) [bar 3]; 0 of 10 span frame(s) with a foot not above the floor [bar 0]; min peak airborne foot height 0.0506 leg lengths above the floor at frame 90 (span 88-91) [bar > 0.01: above the support-foot band]
PASS  hip-vertical    Hip vertical range: rig/sequence 1.049 (rig 0.1150, sequence 0.0997 leg lengths, median per-span width over 5 spans) [bar 0.85-1.15]
PASS  hip-horizontal  Hip horizontal range: rig/sequence 1.040 (rig 0.5239, sequence 0.4338 hip widths, median per-span width over 5 spans) [bar 0.85-1.15]
PASS  rebound         Rebound: median rig/sequence peak upward hip acceleration in the stance windows 1.303 over 2 windows [bar 0.7-1.43]
PASS  hip-tilt        Hip tilt: rig tilt range 54.769 deg = 1.000 of the sequence's 54.769 [bar >= 0.85], sign agrees (covariance +4.36e+04)
RESULT PASS (14 pass, 0 fail, 0 skip of 14 rows)
```
finished: 2026-12-30T06:03:15Z
