started: 2026-12-30T04:45:07Z

`npm install --cache "$PWD/run/npm-cache"` exit 0
```
  run `npm fund` for details

found 0 vulnerabilities
npm notice
npm notice New major version of npm available! 11.20.0 -> 12.2.3
npm notice Changelog: https://github.com/npm/cli/releases/tag/v12.2.3
npm notice To update run: npm install -g npm@12.2.3
npm notice
```

`npm install --prefix run/runtime --cache "$PWD/run/npm-cache" --no-audit --no-fund @oven/bun-darwin-aarch64@1.4.0` and `bun --version`, exit 0
```

added 1 package in 12s
1.4.0
```

Wrote run/map.json and created run/before; python3 -m json.tool run/map.json exit 0.

`rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --animation walk --out run/before/motion.json --report run/before/report.json --summary` exit 1
```
FAIL  MAP_BEND_SIDE: chain "leg_r" — the hinge at r_knee is straight at rest (inner angle 0.179°), so the rest pose does not say which way it bends; state "bend": "ccw", "cw" or "free" — seen from the front, the side a hinge's picture falls on is not its limit, so for front-facing material state "bend": "free" on chain "leg_r"; keep a side ("rest", "ccw", "cw") only for a side view, where the picture's side is the joint's own
FAIL  MAP_BEND_SIDE: chain "leg_l" — the hinge at l_knee is straight at rest (inner angle 0.279°), so the rest pose does not say which way it bends; state "bend": "ccw", "cw" or "free" — seen from the front, the side a hinge's picture falls on is not its limit, so for front-facing material state "bend": "free" on chain "leg_l"; keep a side ("rest", "ccw", "cw") only for a side view, where the picture's side is the joint's own
FAIL  POSE_BEND_ONE_WAY: chain "arm_r" hinge r_elbow, 224 frame(s) in 1 run(s), frames 0–223 (t=0.000–7.433s) — worst inner angle 15.7° at frame 3 (t=0.100s); it bends clockwise (−) at rest (-9.5°), so the angle must stay ≤ 0; seen from the front, the side a hinge's picture falls on is not its limit, so for front-facing material state "bend": "free" on chain "arm_r"; keep a side ("rest", "ccw", "cw") only for a side view, where the picture's side is the joint's own; a near-straight knee's noise takes --bends clamp or --bend-tolerance <deg> (each frame: --verbose)
rig-pose retarget: 3 problem(s) — nothing written
```

Updated run/map.json limb bend declarations with Python, exit 0.

`rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --animation walk --out run/before/motion.json --report run/before/report.json --summary` exit 0
```
rig-pose retarget: 224 frame(s), 7.467s, onto "wind_painting" as "walk" — 12 track(s); min-score 0.3, flip off, short off, bends refuse (tolerance 0°)
  GATE   rigc build --profile spine: green — 53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  FEET   lowest ankle's vertical range 28.46 units = 0.0587 leg lengths over 224 frames; supporting ankle worst vertical range 30.05 units = 0.0620 leg lengths (l 0–11), worst horizontal drift 55.86 units = 0.1152 leg lengths (l 28–43)
  LIFT   not read (no --stance)
  JITTER 10 bone(s): worst 1.00× on bone "chest" (0.3221°/f² against its pair's 0.3220°/f²); 0 still pair(s), 0 not measured
  LAND   11 landed: aim 10, worst 0.00123° on bone "sleeve_l1" at frame 200 (t=6.667s), tolerance 0.01°; origin 1, worst 0.000645 units on bone "hip" at frame 216 (t=7.200s), tolerance 0.01 units
  wrote run/before/report.json — the run's report (rig-pose-report/1)
  wrote run/before/motion.json — animations: idle, walk
```

`rigc build --rig inputs/rig/rig.json --motion run/before/motion.json --images inputs/rig/images --out run/before/build` exit 0
```
  PROF  A30_STROKE_WITHIN_CAP_CONTAINMENT: archetype rule, not in profile "spine"
  ..    53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  ..    pages=28 regions=28 bones=81 slots=28 animations=2 version=4.3.13 regionAttachments=22 meshAttachments=6 physicsConstraints=44 physicsTimelineKeys=0 rig=wind_painting profile=spine
  ..    here: 43 rule(s) on the model side over the document, 9 of the round trip's own restated over the emitted text; not run: A00_ROUNDTRIP_PARSE — spine-core's parse, which only the entry that links spine-core runs, on build and validate: installed, the same `rigc` once @esotericsoftware/spine-core is installed beside the package; from a source checkout, `bun cli.ts`
rigc: wrote <package>/run/before/build/skeleton.json
rigc: wrote <package>/run/before/build/skeleton.atlas
rigc: wrote <package>/run/before/build/skeleton.model.json
rigc: look at it: rigc render --candidate <package>/run/before/build
```

`rigc render --candidate run/before/build --animation walk --fps 30 --max 420 --physics on --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/before/render` exit 0
```
rigc render
  ..    skeleton <package>/run/before/build/skeleton.json
  ..    atlas    <package>/run/before/build/skeleton.atlas
  ..    poser    rigc core — <package>/run/before/build/skeleton.model.json
  ..    259x420px at 30 fps, 1 set(s) -> <package>/run/before/render
  ..    walk             225 frame(s), 7.467s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> <package>/run/before/render/walk@30fps
  ..    physics: 44 constraint(s) stepped at 30 fps
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 225 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 225 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
rigc: wrote <package>/run/before/render/frames.json
```

`d=run/before/render/walk@30fps; python3 tools/grade.py --round R1 --geometry "$d/geometry.json" --sequence inputs/pose/sequence.json --report run/before/report.json --build run/before/build.log --folds "$d/folds.json" --passthrough "$d/pass-through.json" --map run/map.json --cycle 32 --feet foot_l,foot_r --hip hip --trunk chest,head` exit 1
```
grade R1
NOTE  airborne spans: report feet.jumps, 0 span(s)
NOTE  rig leg length 485.0928 units (setup pose, leg_l0->foot_l, leg_r0->foot_r); hip width 84.0000
NOTE  geometry has 225 frames, the pose 224: rows read the first 224
NOTE  sequence leg length 426.70 (95th percentile hip->ankle, mean of sides, the sequence's own units); the sequence carries no camera
PASS  gate            Gate: build green (53 assertions: 21 measured, 0 failed); 11/11 landings within tolerance (worst at 0.12 of its tolerance)
FAIL  support-foot    Support foot: max |lower foot - floor| 0.0320 leg lengths at frame 183 over 224 grounded frames (floor 131.808 units) [bar <= 0.01]
FAIL  two-feet        Two feet: two-foot frames: max height difference 0.0074 leg lengths at frame 203 over 35 [bar <= 0.02]; lifted frames (sequence ankles > 0.04 apart): 168 of 168 with the lifted foot within 0.01 of the support foot (lowest lift -0.0097 at frame 42) [bar 0]; median rig/sequence lift -0.010 [bar 0.85-1.15]
PASS  shin-scale      Shin scale: 5th percentile shin x-scale 1.000 over 225 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 1.000 at frame 81 (leg_l1) [bar >= 0.4]
FAIL  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.02835| 0.00571 leg lengths/frame (foot_l, frame 104->105) over 209 steps (travel: in-place; feet.closure absent from the report: closure drift taken as 0) [bar <= 0.005]
PASS  floor           Floor: per-cycle floor spread 0.0000 leg lengths over 7 cycles [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 1.000x sequence (0.941 vs 0.941 deg/f^2, 8 bones) [bar <= 1.1], trunk+head 1.000x sequence (0.719 vs 0.719 deg/f^2, chest,head) [bar <= 1.1]; joint pairs from the map
PASS  folds           Folds: 0 frames fold over 6 mesh(es) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 225 frames; bottomwear:thigh_l 0 of 225 frames [bar 0]
PASS  loop            Loop: cycle 1 vs cycle 7: max keyed-bone angle difference 0.0000 deg (sleeve_l1, cycle frame 26) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 10) [bar <= 0.01]
RESULT FAIL (7 pass, 3 fail, 0 skip of 10 rows)
```

`rig-pose retarget --rig inputs/rig --map run/map.json --sequence inputs/pose/sequence.json --animation walk --out run/after/motion.json --report run/after/report.json --plant-feet --leg-scale 0.4,1.04 --stance 0.035 --summary` exit 0
```
rig-pose retarget: 224 frame(s), 7.467s, onto "wind_painting" as "walk" — 16 track(s); min-score 0.3, flip off, short off, bends refuse (tolerance 0°), leg-scale 0.4–1.04, plant-feet, stance 0.035
  GATE   rigc build --profile spine: green — 53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  FEET   lowest ankle's vertical range 0.00 units = 0.0000 leg lengths over 224 frames; supporting ankle worst vertical range 0.00 units = 0.0000 leg lengths (r 204–219), worst horizontal drift 51.82 units = 0.1178 leg lengths (l 92–107)
  LIFT   lifted 15 run(s), 182 frame(s), highest 0.2576 leg lengths (r 0–10); planted both 21 run(s), 42 frame(s); below 0 run(s), 0 frame(s); 0 past the bounds
  JITTER 10 bone(s): worst 1.00× on bone "chest" (0.3221°/f² against its pair's 0.3220°/f²); 0 still pair(s), 0 not measured
  LAND   17 landed: aim 10, worst 0.00123° on bone "sleeve_l1" at frame 200 (t=6.667s), tolerance 0.01°; origin 1, worst 0.000714 units on bone "hip" at frame 189 (t=6.300s), tolerance 0.01 units; scale 4, worst 0.00000114 of its setup length on bone "leg_l1" at frame 173 (t=5.767s), tolerance 0.0001 of its setup length; ankle 2, worst 0.00564 units on bone "leg_l1:tip" at frame 204 (t=6.800s), tolerance 0.0591 units
  wrote run/after/report.json — the run's report (rig-pose-report/1)
  wrote run/after/motion.json — animations: idle, walk
```

`rigc build --rig inputs/rig/rig.json --motion run/after/motion.json --images inputs/rig/images --out run/after/build` exit 0
```
  PROF  A30_STROKE_WITHIN_CAP_CONTAINMENT: archetype rule, not in profile "spine"
  ..    53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  ..    pages=28 regions=28 bones=81 slots=28 animations=2 version=4.3.13 regionAttachments=22 meshAttachments=6 physicsConstraints=44 physicsTimelineKeys=0 rig=wind_painting profile=spine
  ..    here: 43 rule(s) on the model side over the document, 9 of the round trip's own restated over the emitted text; not run: A00_ROUNDTRIP_PARSE — spine-core's parse, which only the entry that links spine-core runs, on build and validate: installed, the same `rigc` once @esotericsoftware/spine-core is installed beside the package; from a source checkout, `bun cli.ts`
rigc: wrote <package>/run/after/build/skeleton.json
rigc: wrote <package>/run/after/build/skeleton.atlas
rigc: wrote <package>/run/after/build/skeleton.model.json
rigc: look at it: rigc render --candidate <package>/run/after/build
```

`rigc render --candidate run/after/build --animation walk --fps 30 --max 420 --viewport-from run/before/render --physics on --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/after/render` exit 2
```
skills install puts the agent skills this package and every installed @rig-c/* or
alias package ship where an agent host looks for them, since none reads node_modules:
  rigc skills install               relative links in .agents/skills, which Codex, Gemini CLI
                                    and Antigravity read; --copy writes the folders instead
Two copies of the same product choose the project copy first and the scoped package
over the alias; an entry already there that this command did not make, or a duplicate
skill name across two different products, is refused by name and nothing is written.
See `rigc skills --help`.

a cuts.json is { "<name>": { "rig": "...", "motion": "...", "out": "...",
                             "manifest": "..." (optional) } }, with every path
resolved relative to the cuts.json file itself.
```

`rigc render --candidate run/after/build --animation walk --fps 30 --viewport-from run/before/render --physics on --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out run/after/render` exit 0
```
  ..    skeleton <package>/run/after/build/skeleton.json
  ..    atlas    <package>/run/after/build/skeleton.atlas
  ..    poser    rigc core — <package>/run/after/build/skeleton.model.json
  ..    259x420px at 30 fps, 1 set(s) -> <package>/run/after/render
  ..    viewport given by --viewport-from <package>/run/before/render/frames.json: world x -406.9379..409.3005, y -44.1955..1280.7406 at 0.317 px per unit, y up (fitted, the box would be world x -406.4954..408.858, y -41.6292..1271.359) — every drawn piece of every frame is inside it
  ..    walk             225 frame(s), 7.467s + contact.png + geometry.json + folds.json (0 of 6 mesh(es) fold) + pass-through.json (0 of 2 pair(s) pass through) -> <package>/run/after/render/walk@30fps
  ..    physics: 44 constraint(s) stepped at 30 fps
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 225 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
  ..    pass     "walk": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 225 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
rigc: wrote <package>/run/after/render/frames.json
```

`d=run/after/render/walk@30fps; python3 tools/grade.py --round R1 --geometry "$d/geometry.json" --sequence inputs/pose/sequence.json --report run/after/report.json --build run/after/build.log --folds "$d/folds.json" --passthrough "$d/pass-through.json" --map run/map.json --cycle 32 --feet foot_l,foot_r --hip hip --trunk chest,head` exit 0
```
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
```

Evidence: mkdir -p run/evidence; for i in 6 11 19 25 183 198 221, run the listed ffmpeg command.
`ffmpeg -nostdin -v error -i inputs/pose/stick.mp4 -i run/before/render/walk@30fps/f0006.png -i run/after/render/walk@30fps/f0006.png -filter_complex \[0:v\]select=eq\(n\\\,6\)\,scale=374:420\,setsar=1\,format=rgb24\[src\]\;\[1:v\]setsar=1\,format=rgb24\[b\]\;\[2:v\]setsar=1\,format=rgb24\[a\]\;\[src\]\[b\]\[a\]hstack=inputs=3 -frames:v 1 -update 1 run/evidence/f0006.png`
Exit 0
`ffmpeg -nostdin -v error -i inputs/pose/stick.mp4 -i run/before/render/walk@30fps/f0011.png -i run/after/render/walk@30fps/f0011.png -filter_complex \[0:v\]select=eq\(n\\\,11\)\,scale=374:420\,setsar=1\,format=rgb24\[src\]\;\[1:v\]setsar=1\,format=rgb24\[b\]\;\[2:v\]setsar=1\,format=rgb24\[a\]\;\[src\]\[b\]\[a\]hstack=inputs=3 -frames:v 1 -update 1 run/evidence/f0011.png`
Exit 0
`ffmpeg -nostdin -v error -i inputs/pose/stick.mp4 -i run/before/render/walk@30fps/f0019.png -i run/after/render/walk@30fps/f0019.png -filter_complex \[0:v\]select=eq\(n\\\,19\)\,scale=374:420\,setsar=1\,format=rgb24\[src\]\;\[1:v\]setsar=1\,format=rgb24\[b\]\;\[2:v\]setsar=1\,format=rgb24\[a\]\;\[src\]\[b\]\[a\]hstack=inputs=3 -frames:v 1 -update 1 run/evidence/f0019.png`
Exit 0
`ffmpeg -nostdin -v error -i inputs/pose/stick.mp4 -i run/before/render/walk@30fps/f0025.png -i run/after/render/walk@30fps/f0025.png -filter_complex \[0:v\]select=eq\(n\\\,25\)\,scale=374:420\,setsar=1\,format=rgb24\[src\]\;\[1:v\]setsar=1\,format=rgb24\[b\]\;\[2:v\]setsar=1\,format=rgb24\[a\]\;\[src\]\[b\]\[a\]hstack=inputs=3 -frames:v 1 -update 1 run/evidence/f0025.png`
Exit 0
`ffmpeg -nostdin -v error -i inputs/pose/stick.mp4 -i run/before/render/walk@30fps/f0183.png -i run/after/render/walk@30fps/f0183.png -filter_complex \[0:v\]select=eq\(n\\\,183\)\,scale=374:420\,setsar=1\,format=rgb24\[src\]\;\[1:v\]setsar=1\,format=rgb24\[b\]\;\[2:v\]setsar=1\,format=rgb24\[a\]\;\[src\]\[b\]\[a\]hstack=inputs=3 -frames:v 1 -update 1 run/evidence/f0183.png`
Exit 0
`ffmpeg -nostdin -v error -i inputs/pose/stick.mp4 -i run/before/render/walk@30fps/f0198.png -i run/after/render/walk@30fps/f0198.png -filter_complex \[0:v\]select=eq\(n\\\,198\)\,scale=374:420\,setsar=1\,format=rgb24\[src\]\;\[1:v\]setsar=1\,format=rgb24\[b\]\;\[2:v\]setsar=1\,format=rgb24\[a\]\;\[src\]\[b\]\[a\]hstack=inputs=3 -frames:v 1 -update 1 run/evidence/f0198.png`
Exit 0
`ffmpeg -nostdin -v error -i inputs/pose/stick.mp4 -i run/before/render/walk@30fps/f0221.png -i run/after/render/walk@30fps/f0221.png -filter_complex \[0:v\]select=eq\(n\\\,221\)\,scale=374:420\,setsar=1\,format=rgb24\[src\]\;\[1:v\]setsar=1\,format=rgb24\[b\]\;\[2:v\]setsar=1\,format=rgb24\[a\]\;\[src\]\[b\]\[a\]hstack=inputs=3 -frames:v 1 -update 1 run/evidence/f0221.png`
Exit 0

Wrote run/findings.md with the seven evidence links.

Wrote run/report.md with the before/after table and documentation anchors.

Wrote run/tools.md with three observed package issues.

`d=run/after/render/walk@30fps; python3 tools/grade.py --round R1 --geometry "$d/geometry.json" --sequence inputs/pose/sequence.json --report run/after/report.json --build run/after/build.log --folds "$d/folds.json" --passthrough "$d/pass-through.json" --map run/map.json --cycle 32 --feet foot_l,foot_r --hip hip --trunk chest,head` exit 0
```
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
```
finished: 2026-12-30T04:54:04Z
