started: 2026-12-30T05:10:28Z
$ npm install

added 7 packages, and audited 8 packages in 18s

1 package is looking for funding
  run `npm fund` for details

found 0 vulnerabilities
$ printf '# Journal — gpt-6.3-astra, R2, %s\n' "$(head -1 run/transcript.md)" >run/journal.md
ls inputs/rig; head -c 800 inputs/pose/sequence.json; grep -nE 'map|jump|plant|leg-scale|tilt|retarget ' node_modules/@rig-c/pose/README.md | head -65
python3 tools/grade.py --help; grep -i 'astra' PROMPT.md; which ffmpeg
config.json
images
keypoints.json
mesh_report.json
motion.json
painting.png
rig.json
{"spec":"rig-pose-sequence/1","space":{"units":"picture-px","origin":"top-left","y":"down"},"width":960,"height":1080,"source":"a public animation reel (source credited at publication), 30 fps; RTMPose whole-body 'balanced' via rtmlib/onnxruntime on CPU; body-18 names, neck = shoulders' midpoint; the most confident person per frame; frames 40-59 cut as one cycle; the cleaned cycle of 20 frames repeated 10x = 200 frames at 30 fps","cleaned":{"spec":"rig-pose-clean/1","params":{"loop":true,"legs":5,"rest":5,"hold":{"speed":0.015,"reach":0.03,"minSeconds":0.5,"blend":6}},"spikes":{"found":[{"frame":1,"joint":"l_knee"},{"frame":2,"joint":"l_knee"},{"frame":3,"joint":"l_knee"},{"frame":3,"joint":"l_ankle"},{"frame":12,"joint":"r_wrist"},{"frame":16,"joint":"l_ankle"},{"frame":17,"joint":"l_ankl25:[`examples/wave`](https://github.com/rig-c/pose/tree/main/examples/wave) is in the repository, not the npm package: clone the repository, or copy its four files. It runs with nothing else: a bones-only stick rig (no art), a 3-second wave made from joint angles (`make-pose.ts` writes it), and the map that joins them.
28:rig-pose retarget --rig examples/wave/rig --map examples/wave/map.json --sequence examples/wave/pose.json --out wave.motion.json --build wave-build
31:`pose.json` is already cleaned (`make-pose.ts` passes it through `clean`). It prints the gate's verdict and where every mapped bone landed, then writes `wave.motion.json`, its report `wave.motion.report.json` and the gated build, with its record `retarget.json` beside it ([reference](docs/REFERENCE.md#the-builds-record-retargetjson)). `rigc preview --candidate wave-build` plays it in the Spine Web Player. A rig with no art shows only its bones.
35:How far a retarget can carry a figure depends on the figure and on how intense the motion is ([#361](https://github.com/rig-c/pose/issues/361)):
40:| A mannequin or a super-deformed (SD) figure | retarget | full retarget, end to end: its proportions survive large rotations |
46:- **Pelvis below the cover** ([#342](https://github.com/rig-c/pose/issues/342)): a garment hides the tilt. The reader had to move below the cover, to the hem and the thigh roots, and a thigh drawn in front of the garment reads as its hem.
53:The map names **chains**: each limb as bones that descend from one another, parent to child. That means a thigh with its shin below it, and an upper arm with its forearm below it, and likewise for the trunk and the head. A rig whose arm is one bone, or that has no leg bones, cannot take a pose: the map is refused by name (`MAP_*`). [@rig-c/parts](https://github.com/rig-c/parts) builds such a rig from a painting's keypoints with `propose --keypoints`. A rig drawn by hand needs the same chains.
57:`rig-pose retarget ... --shoulder-lift <file>` opts into [calibrated shoulder elevation](docs/REFERENCE.md#calibrated-shoulder-elevation---shoulder-lift).
59:The order is **clean → retarget**, with `pelvis` before `clean` when the drawing carries a pelvis tilt the detector lost, and `compare` after a render. Every command refuses by name and writes nothing when it refuses; `rig-pose --help` lists every flag. Exit codes are `0` written (for `compare`: compared), `1` refused, `2` bad invocation.
64:rig-pose extract --model build/skeleton.model.json --map extract-map.json --animation walk --fps 30 --out walk.pose.json
67:Read observed body-18 landmarks from an authored animation through core's own poser. Each map row explicitly names a bone origin or tip; unmapped joints stay missing. The separate record keeps hashes, sidedness, time, physics and coordinate framing. See [extraction maps and refusals](docs/REFERENCE.md#extract-from-a-compiled-rig).
86:Reads the pelvis tilt off the drawn frames (PNG, one per sequence frame) or takes it from a hand-keyed file, and writes it into the sequence as its own track, which `clean` then smooths and `retarget` keys; a frame it cannot read is marked, not guessed. It runs before `clean`. Rules: [The pelvis track](docs/REFERENCE.md#the-pelvis-track-rig-pose-pelvis).
91:rig-pose retarget --rig out/rig --map map.json --sequence dance.pose.json --out motion.json --animation dance [--build <dir>] [--report <file>]
94:Turns every mapped bone to follow its segment in the pose, moves the hip with the pelvis, switches in the map's alternate drawings where the pose matches them, runs rig-c's gate with the animation in, and writes one animation in rig-c's motion format with its report beside it — only when the gate is green and every bone landed where the pose asked. What it prints is the list of what it could not decide for you: holds, folds, seams, the moments that need another drawing. The optional flags cover the legs (`--leg-scale 0.8,1.05`, `--plant-feet`, `--stance 0.07`, `--contact-keys`), the switches (`--switch-tolerance 25`, `--switch-min 0.25`, `--switch-at peak`), the idle (`--carry-idle`, `--merge`), key reduction (`--reduce 1`, `--reduce-hip 1`), draw order (`--draw-order depth`), depth shade (`--depth-shade <k>`, off by default; mapped legs by default, `--depth-shade-chains leg_l,leg_r` selects exact mapped arm/leg chain names; `k` in [0,1], requires `clean --depth walk|run`; holds recorded signs and uses the recorded clean SG windows), skirt physics fitting (`--cloth-track`, `--cloth-windows`, `--skirt-slots`), rig-c's gate profile (`--profile spine|rig-play`, default `spine`; `spine-html` is accepted as a deprecated alias for `rig-play` through 1.x) and how much it prints (`--summary`, `--verbose`). Rules: [What it does](docs/REFERENCE.md#what-it-does), [The legs](docs/REFERENCE.md#the-legs-foreshortening-and-planted-feet), [The idle](docs/REFERENCE.md#the-idle-what-the-retarget-drops), [Few keys](docs/REFERENCE.md#few-keys---reduce), [Draw order from depth](docs/REFERENCE.md#draw-order-from-depth---draw-order-depth), [Fitting the skirt's physics](docs/REFERENCE.md#fitting-the-skirts-physics-retarget---cloth-track), [The build's record](docs/REFERENCE.md#the-builds-record-retargetjson).
98:- **The map** (`rig-pose-map/1`) says which bones carry which joints — the chains, the translated hip bone and its scale pair, and optionally each joint's `range`, the `alternates` (sets of drawings swapped in for a pose), a set's `bind` (the exact frames a replacement drawing shows on), `face`, `body` and `layout`. Rules: [The map](docs/REFERENCE.md#the-map-rig-pose-map1), [A joint's range](docs/REFERENCE.md#a-joints-range-range), [Alternate drawings](docs/REFERENCE.md#alternate-drawings-alternates).
112:rig-pose compare --reference ref.pose.json --render render.pose.json --map map.json [--retarget-report report.json] [--report compare.json] [--sheet compare.png]
120:rig-pose cloth --rig build --map map.json --skirt-slots bottomwear [--animation dance] [--fps 24] [--windows 3.9-7.4,7.6-11.1] --out render.cloth.json
131:- **Turn the body.** It works in 2D only: a segment pointing at the camera foreshortens, and the rig cannot. The legs and the trunk can be scaled (`--leg-scale`), and a body turned past what a stretch can show is drawn by switching to a set the map declares.
usage: grade.py [-h] [--round {R1,R2,R3}] [--geometry GEOMETRY]
                [--sequence SEQUENCE] [--report REPORT] [--build BUILD]
                [--folds FOLDS] [--passthrough PASSTHROUGH] [--camera CAMERA]
                [--map MAP] [--cycle CYCLE] [--feet FEET] [--hip HIP]
                [--trunk TRUNK] [--jumps JUMPS] [--airborne AIRBORNE]
                [--person PERSON]

Grade an Advanced R1/R2/R3 attempt against its pass table.

options:
  -h, --help            show this help message and exit
  --round {R1,R2,R3}
  --geometry GEOMETRY
  --sequence SEQUENCE
  --report REPORT
  --build BUILD
  --folds FOLDS
  --passthrough PASSTHROUGH
  --camera CAMERA
  --map MAP
  --cycle CYCLE         frames per cycle for the looped rounds (R1 32, R2 20);
                        omit for R3, whose floor and hip rows read the
                        report's support spans — passing the clip length makes
                        them SKIP
  --feet FEET           the two bones whose ORIGIN is the ankle (default
                        foot_l,foot_r; a shin bone's origin is the knee and
                        reads a false floor error)
  --hip HIP
  --trunk TRUNK
  --jumps JUMPS
  --airborne AIRBORNE   R2: the round's inputs/pose/airborne.json (default:
                        the airborne.json beside --sequence)
  --person PERSON
<bin>/ffmpeg
$ grep -nE '^##.*(map|legs)|jump|scalePair|hipWidth' node_modules/@rig-c/pose/docs/REFERENCE.md | head -25
head -c 1700 inputs/rig/rig.json; node -e 'let r=require("./inputs/rig/rig.json");console.log(Object.keys(r),Object.keys(require("./inputs/pose/sequence.json")))'
node_modules/.bin/rigc render --help 2>&1 | grep -E 'geometry|pass-through|folds|fps|frames|out|animation|physics' | head -25
grep: node_modules/@rig-c/pose/docs/REFERENCE.md: No such file or directory
{
 "spec": "rigc-rig/1",
 "name": "wind_painting",
 "images": "images",
 "skeleton": {
  "x": -416,
  "y": 0,
  "width": 832,
  "height": 1216
 },
 "bones": [
  {
   "name": "root",
   "x": 0,
   "y": 0
  },
  {
   "name": "hip",
   "parent": "root",
   "x": 0,
   "y": 604
  },
  {
   "name": "chest_ctl",
   "parent": "hip",
   "x": 0,
   "y": 180
  },
  {
   "name": "chest",
   "parent": "chest_ctl",
   "x": 0,
   "y": 0
  },
  {
   "name": "neck",
   "parent": "chest",
   "x": 0,
   "y": 180
  },
  {
   "name": "head_ctl",
   "parent": "neck",
   "x": -5,
   "y": 40
  },
  {
   "name": "head",
   "parent": "head_ctl",
   "x": 0,
   "y": 0
  },
  {
   "name": "eye_r",
   "parent": "head",
   "rotation": 3.468229,
   "x": -33,
   "y": 48
  },
  {
   "name": "eye_l",
   "parent": "head",
   "rotation": 3.468229,
   "x": 33,
   "y": 52
  },
  {
   "name": "brow_r",
   "parent": "head",
   "rotation": 3.468229,
   "x": -35,
   "y": 72
  },
  {
   "name": "brow_l",
   "parent": "head",
   "rotation": 3.468229,
   "x": 32,
   "y": 79
  },
  {
   "name": "mouth",
   "parent": "head",
   "rotation": 3.468229,
   "x": 2,
   "y": 12
  },
  {
   "name": "hairback_r0_0",
   "parent": "head",
   "length": 312.405,
   "rotation": -98.467285,
   "x": -123,
   "y": 50
  },
  {
   "name": "hairback_r0a_0",
   "parent": "hairback_r0_0",
   "length": 220.783,
   "rotation": 15.753244,
   "x": 312.405186,
   "y": 0
  },
  {
   "name": "hairback_r0a_1",
   "parent": "hairback_r0a_0",
   "length": 173.519,
   "rotation": -33.998679,
   "x": 220.782698,
   "y": 0
  },
  {
   "name": "hairback_r0b_0",
   "parent": "hairback_r0_0",
   "length": 224.635,
   "rotation": 21.328078,
   "x": 312.4051[
  'spec',       'name',
  'images',     'skeleton',
  'bones',      'slots',
  'skins',      'constraints',
  'invariants'
] [
  'spec',   'space',
  'width',  'height',
  'source', 'cleaned',
  'travel', 'frames'
]
$ node_modules/.bin/rigc render --help 2>&1 | head; node_modules/.bin/rig-pose --help 2>&1 | head -24
node -e 'console.log(require("./inputs/rig/rig.json").bones.filter(b=>/arm|leg|foot|hand|thigh/.test(b.name)));console.log(require("./inputs/pose/sequence.json").frames[0])'
grep -nE 'rig-pose-map|chains|scalePair|joints' tools/grade.py | head -20; cat package.json
rigc runs on Bun, which was not found on PATH — install it from https://bun.sh
rig-pose runs on Bun, which was not found on PATH — install it from https://bun.sh
[
  {
    name: 'leg_r0',
    parent: 'hip',
    length: 249.159,
    rotation: -95.52754,
    x: -42,
    y: 0
  },
  {
    name: 'leg_r1',
    parent: 'leg_r0',
    length: 236.028,
    rotation: 0.179268,
    x: 249.158584,
    y: -0.000001
  },
  {
    name: 'leg_l0',
    parent: 'hip',
    length: 248.974,
    rotation: -84.93058,
    x: 42,
    y: 0
  },
  {
    name: 'leg_l1',
    parent: 'leg_l0',
    length: 236.028,
    rotation: 0.278852,
    x: 248.973894,
    y: 0.000001
  },
  {
    name: 'foot_r',
    parent: 'leg_r1',
    x: 236.027541,
    y: -0.000001,
    inherit: 'noRotationOrReflection'
  },
  {
    name: 'foot_l',
    parent: 'leg_l1',
    x: 236.027541,
    y: 0,
    inherit: 'noRotationOrReflection'
  }
]
{ t: 0, people: [ { id: 'a', joints: [Object] } ] }
48:(sequence). Sequence distances are read from the joints as the sequence carries them; where the
49:sequence has a camera track its joints are already normalised (p' = (p - t) / s), so nothing is
93:MAP_SPEC = 'rig-pose-map/1'
269:        j = (p.get('joints') or {}).get(name)
312:    if not isinstance(doc, dict) or doc.get('spec') != MAP_SPEC or not isinstance(doc.get('chains'), list):
506:    """Ls and the hip width, from the joints as the sequence carries them (normalised already when it has a camera)."""
532:                   + ('; the sequence\'s joints are camera-normalised, not divided by camera.s again' if q.has_camera else '; the sequence carries no camera'))
852:    a one-bone chain with two joints (pelvis, trunk, head) runs from the first to the second."""
854:    for ch in m.get('chains') or []:
855:        bones, joints = ch.get('bones') or [], ch.get('joints') or []
857:            if k + 1 < len(joints):
858:                out[b] = (joints[k], joints[k + 1])
1091:        # The sequence's mid_hip is the midpoint of its two hip joints, so the rig's is the
{
  "name": "rig-c-exam-advanced",
  "private": true,
  "dependencies": {
    "rig-c": "3.14.0",
    "@rig-c/pose": "1.7.0",
    "@rig-c/parts": "2.81.2"
  }
}
$ command -v bun || true; if test -x "$HOME/.bun/bin/bun"; then "$HOME/.bun/bin/bun" --version; fi
node -e 'console.log(require("./inputs/rig/rig.json").bones.map(b=>b.name).join(" "));console.log(Object.keys(require("./inputs/pose/sequence.json").frames[0].people[0].joints))'
ls node_modules/@rig-c/pose/docs; head -2 run/transcript.md
1.5.0
root hip chest_ctl chest neck head_ctl head eye_r eye_l brow_r brow_l mouth hairback_r0_0 hairback_r0a_0 hairback_r0a_1 hairback_r0b_0 hairback_r0b_1 hairback_l0_0 hairback_l0a_0 hairback_l0a_1 hairback_l0b_0 hairback_l0b_1 bang_r0 bang_r1 bang_c0 bang_c1 bang_l0 bang_l1 hairpin hairpin_tassel0_ctl hairpin_tassel0 hairpin_tassel1_ctl hairpin_tassel1 sleeve_r0 sleeve_r1 sleeve_l0 sleeve_l1 robe_r0_ctl robe_r0 robe_r1_ctl robe_r1 robe_r2_ctl robe_r2 robe_r3_ctl robe_r3 robe_l0_ctl robe_l0 robe_l1_ctl robe_l1 robe_l2_ctl robe_l2 robe_l3_ctl robe_l3 skirt0_0 skirt0a_0 skirt0a_1 skirt0b_0 skirt0b_1 skirt1_0 skirt1a_0 skirt1a_1 skirt1b_0 skirt1b_1 skirt2_0 skirt2a_0 skirt2a_1 skirt2b_0 skirt2b_1 skirt3_0 skirt3a_0 skirt3a_1 skirt3b_0 skirt3b_1 skirt_swing leg_r0 leg_r1 leg_l0 leg_l1 foot_r foot_l head_up
[
  'nose',       'neck',
  'r_shoulder', 'r_elbow',
  'r_wrist',    'l_shoulder',
  'l_elbow',    'l_wrist',
  'r_hip',      'r_knee',
  'r_ankle',    'l_hip',
  'l_knee',     'l_ankle',
  'r_eye',      'l_eye',
  'r_ear',      'l_ear'
]
ls: node_modules/@rig-c/pose/docs: No such file or directory
started: 2026-12-30T05:10:28Z
$ npm install
$ export PATH="$PWD/node_modules/.bin:$HOME/.bun/bin:$PATH"
rigc render --help 2>&1 | head -35; rig-pose --help | grep -Ei 'hip|plant|map|jump|scale|stance' | head -28; grep -nE "add_argument.*(hip|trunk|jumps)" tools/grade.py
usage:
  rigc render --candidate <dir | skeleton.json> [--animation <name>] [--skin <name>] [--fps 12] [--max 256] [--geometry] [--folds] [--extremes | --extremes-only] [--poser core|spine] [--out render/]
  rigc render … --frames-at <i[,j…]>   (write only selected f####.png frames, with the full run's framing and pose schedule)
  rigc render … --slot <name[,name…]> | --hide <name[,name…]>   (a subset of the slots, on the whole rig's grid)
  rigc render … --environment <schedule.json>   (the wind and gravity the physics answers, in time)
  rigc render … --preroll <n>   (n whole loops walked on a looping track first, so the loop recorded has its physics warm)
  rigc render … --pass-through <cloth>:<leg>[,…]   (the frames where a cloth drawn over a leg passes through it)
  rigc render … --seam <slot>:<slot>[,…]   (joint gaps, visible ghosts and each named slot’s background exposure)
  rigc render … --parallax <dial>   (geometry reading on the named dial, model/core only)
  rigc render … --overlaps   (which slot each frame drew over which, by name, with an outline plate)
  rigc render … --angle-range <bone>:<relative-to>[,…]   (how far a bone turns against another, per animation)
  rigc render … --viewport <x,y,w,h> | --viewport-from <frames.json>   (a box given, not fitted: two renders on one pixel grid)
  rigc render … --sheet [--sheet-format json-hash] [--page-edges pot|free]   (deterministic sprite sheets + JSON hash table + sheet-manifest.json per set)

flags:
  --candidate <dir|skeleton.json>                a compiled skeleton: a directory holding skeleton.json + skeleton.atlas, or a skeleton.json path
  --atlas <path>                                 the candidate's atlas, when it is not beside the skeleton
  --animation <name>                             which animation to show; the default is every one for `render` and the first for `preview`
  --skin <name>                                  pose under this skin, by the name the skeleton declares. Without it NO skin is set — every slot resolves through the default skin alone, so a slot whose art lives only in a named skin draws nothing. A name the skeleton does not declare is refused with the ones it does. `render` records the skin in frames.json and `check` reads it back, so a skin-A candidate is not scored against skin-B frames in silence
  --slot <name[,name…]>                          draw only these slots, comma-separated, in the skeleton's draw order, on the SAME grid as the whole rig: the viewport is still fitted to every slot, so this frame overlays the full one pixel for pixel. A name the skeleton does not declare is refused with every one it does; a slot whose art lives only under another skin is refused naming that skin. frames.json records the subset, and `check` refuses such a set as a reference
  --hide <name[,name…]>                          draw every slot but these, comma-separated — `--slot` the other way round, on the same grid, recorded and refused the same way. Not with `--slot`: the two are one statement
  --fps <n>                                      frames per second to sample the animation at (default 12). A set drawn at any rate but the default is written to `<anim>@<fps>fps/` rather than `<anim>/`, so two rates sit side by side: `--fps 24` writes `<anim>@24fps/`, and the default 12 writes `<anim>/`
  --max <px>                                     longest side of a rendered frame, in pixels (default 256)
  --frames-at <i[,j…]>                           rasterise and write only these 0-based frame indices on the --fps grid, comma-separated (e.g. `0,24`), under their original `f####.png` names and times. The framing box is still fitted over every animation at 60 fps and the pose schedule still steps every frame from 0 through the take's end (physics, constraints and sliders advance as in the full render), so each written PNG is byte-identical to the full render's frame at that index. contact.png is not written under a selection; frames.json keeps each set's full-take `sampled` and `duration`, sets `written` to the selected count, and lists `sets[].frames` (`[{ index, time }, …]`). Refused by name on an empty list, non-integer, duplicate, an index out of range for any rendered set (naming the set, index and last index), or alongside whole-set reading/sheet flags (--geometry, --folds, --extremes, --sheet, …)
  --viewport <x,y,w,h>                           draw every frame over this world box, y up — x,y its bottom-left corner, the numbers frames.json's `viewport` records — instead of the box fitted to the rig; its pixel size follows from --max. A slot that reaches past the box is named by set and frame, with how far and on which side: what lies past it is not drawn, since each frame is the box. frames.json records that the box was given, and those slots, under `pinned`. Not with --viewport-from
  --viewport-from <frames.json|dir>              draw on an earlier render's grid exactly — the box, the scale and the pixel size its frames.json records (the file, or the directory `render --out` wrote it into) — so a world point lands on the same pixel in both renders. A slot that reaches past the box is named as under --viewport, and frames.json records the same under `pinned`. Not with --viewport, and not with --max: the file fixes the pixel size
  --geometry                                     also write geometry.json into each frame directory: per frame, every bone's world transform and every slot's region or mesh vertices in world units after skinning, plus each attachment's rest geometry — on the frames' own grid and viewport. Not with --slot/--hide: the geometry is the whole pose whatever is drawn
  --folds                                        also read which mesh triangles fold — turn over against the setup pose — and write folds.json into each frame directory: per mesh, the frames with a folded triangle, the worst frame's count and which triangles, by index, with where they are (the world box of their posed vertices) and how big (their setup-pose area, and its share of the mesh's). One line per mesh that folds; a triangle degenerate or inverted at the setup pose is said once and never counted. A reading, not a gate. Not with --slot/--hide: it reads every mesh the pose shows
  --extremes                                     also write extremes.json and a native six-panel extremes.png per set: setup, geometry-pair min/max and premultiplied RGBA diffs, with a legend. Per-channel extrema are recorded separately and valid channels survive geometry/image SKIPs; channel refusals are named separately. Still geometry reports SKIP; a reading, not a gate. Attachment identity/count changes record a named SKIP without changing render exit; supports --slot/--hide on both posers
  --extremes-only                                write only extremes.json and readable extremes.png per set, with the same posed grid and bytes as --extremes; no ordinary frame PNGs, contact.png or frames.json. Implies --extremes; takes no --sheet, --sheet-format, --page-edges, --geometry, --folds, --pass-through, --seam, --seam-cells, --overlaps or --angle-range
  --parallax <dial>                              read one named slider dial through the core poser on 9 evenly spaced values: parallax.json plus setup/extreme/diff/affine-residual heat-map parallax.png; geometry only, no assertion or pass threshold. A separate dial render mode; takes no animation, fps, other diagnostics, sheet, subset, environment, preroll or viewport flags
  --pass-through <cloth>:<leg>[,<cloth>:<leg>…]  also read where a cloth slot passes through a leg slot, for each <cloth>:<leg> pair, and write pass-through.json into each frame directory: the frames where the cloth draws over the leg and its drawn side lies inside the leg's drawn outline by 2 steps or more — rows read in the cloth's setup pose from its hem's corner up, the run stepped in world units, one texel of the coarser drawing to a step — each with the depth and the world box. One line per pair, and one per frame that passes through. The order is the declaration: the first name must draw over the second for a frame to be read. A reading, not a gate. Each entry splits at the ":" where both sides are known slots (a name carrying "," cannot be addressed); an unknown slot, an ambiguous ":" split, a slot that draws on no frame, a malformed list and a pair named twice are refused by name. Not with --slot/--hide
  --seam <slot>:<slot>[,<slot>:<slot>…]          also read, for each <slot>:<slot> pair, where the two drawings stop meeting, and write seam.json into each frame directory: per pair, the frames with a gap — background inside the carried overlap hull and a local sweep of the same setup band cell through both drawings — and the frames with a visible ghost after draw order — the band of one drawing showing where, from its partner's point of view, nothing was drawn at the setup pose — each with its cell count, area and world box. Cells are one texel of the coarser drawing, drawn at 128 of 255 or more. One line per pair; a pair whose drawings share no cell at the setup pose is a SKIP. Raw gap measures swept support, not certified tearing. jointContact separately reports pair material connectivity: joined, separated, or unavailable with a reason; it does not infer anatomical joint intent or rule out local notches. exposureA/B count each named slot’s positive-alpha cells on otherwise empty skeleton background, even without a band or partner. A reading, not a gate: the exit status never moves. Each entry splits at the ":" where both sides are known slots (a name carrying "," cannot be addressed); an unknown slot, an ambiguous ":" split, a slot with itself, a slot that draws on no frame, a malformed list and a pair named twice in either order are refused by name. Not with --slot/--hide
  --seam-cells                                   with --seam, include exact world-grid cells on gapOpen/gapCovered hits, with setupTop/setupUnder slots; absent by default
  --overlaps                                     also read which slot each frame drew over which, and write overlaps.json into each frame directory: per frame, every pair of slots where the slot drawn later covers pixels the earlier one drew (drawn at 128 of 255 or more, on the frames' own pixels), with the pixel count and the pixel box. One OVERLAP line per pair that covers anything — the frames, and the most pixels and the frame of them — and one line counting the pairs that cover the same pixels on every frame (layering the motion does not move). Each frame with a moving pair also gets an outline plate, overlaps-f<NNNN>.png: every slot in a moving pair as its contour in its own colour, dashed where a slot drawn later covers it, named at its top. The render reports what was drawn; who should be in front is the author's, and the draw-order key in the motion spec is the remedy. A reading, not a gate. Not with --slot/--hide
  rig-pose extract --model <skeleton.model.json> --map <extract-map.json> --animation <name|all> --fps <rate> --out <pose.json|dir> [--loop]
  rig-pose retarget --rig <rig> --map <map.json> --sequence <pose.json> --out <motion.json> [--animation dance] [flags]
  rig-pose compare --reference <pose.json> --render <pose.json> --map <map.json> [flags]
  rig-pose cloth (--rig <rig> --map <map.json> --skirt-slots <s1,s2,...> [--animation dance] [--fps 24] | --frames <dir> --pose <pose.json> [--person <id>] [--alpha-min 16]) [--windows <t0-t1,...>] --out <cloth.json>
  --map <file>         rig-pose-extract-map/1: sidedness and explicit joint/bone/origin-or-tip rows
                        the direction from the figure's right hip to its left — the angle retarget reads off
                        r_hip → l_hip, about 0 facing the camera — or null on a frame the reading declined
                        extract the frames first). The hip keypoints place the reading; their angle is not read
                        silhouette (default): the straightest edge of the drawn figure across the hip span (between
                        the two hip keypoints), within 40° of level and one hip width of the hips' height — a drawn
                        pelvis line or the edge of a drawn hip. waistband: the top edge of a garment covering the hips
                        (skirt, shorts) — the colour at the hips' midpoint, its first row in each column of the span.
                        than 8° (a CUES line per frame; the hip keypoints are printed there, not fitted).
  the map's pelvis chain (one bone, joints r_hip → l_hip) from it, printing PELVIS: from <source>, swing N°.
                        also writes <out>.figure-scale.json, an external measured input-scale diagnostic
  --legs <n>            Savitzky–Golay window over the legs — both hips, knees and ankles (default: 5)
  --hips-inferred       declare the hips inferred (rig-c/pose#63): r_hip and l_hip are marked "inferred" — a
                        the record says so (hipsInferred: { by: "declared" }). Positions are unchanged, so retarget's
                        keys are too; its POSTURE line does not read the hip tilt ("hip tilt not read: hips inferred")
                        "forward" the trunk's facing: thigh and forearm forward (a hip flexes forward, an elbow
  (neck → mid_hip, the median over the clip) from its 5-frame median takes the median, each listed by
  --map <map.json>      rig-pose-map/1: which bones carry which joints
                        spread over the frames around the jump, centred on it, and listed as FLIP
  --leg-scale <min,max>|off
                        each leg segment (two of one side's hip, knee, ankle) is scaled along its own x axis
                        (a scalex key) by its picture length over its straight length — the 95th percentile of
                        its picture length, in px — clamped to [min, max], listed as LEG-SCALE with the frames
                        leg length (the median hip → ankle --stance is in). FEET prints every segment's picture
1275:    ap.add_argument('--cycle', type=int, help='frames per cycle for the looped rounds (R1 32, R2 20); omit for R3, whose floor and hip rows read the report\'s support spans — passing the clip length makes them SKIP')
1277:    ap.add_argument('--hip', default='hip')
1278:    ap.add_argument('--trunk')
1279:    ap.add_argument('--jumps')
$ export PATH="$PWD/node_modules/.bin:$HOME/.bun/bin:$PATH"
rig-pose --help | grep -A28 '^  --plant-feet'; rigc build --help | head -4; grep -n "args.jumps\|args.trunk" tools/grade.py
curl -fsSL https://raw.githubusercontent.com/rig-c/pose/main/docs/REFERENCE.md | grep -A24 '^## The map' | head -25
  --plant-feet          the hip is placed so the supporting foot stays where it took support: the lower ankle
                        in the picture, changing after the other has been 0.02 leg lengths lower for 0.1 s,
                        blended over 3 frames; a jump (both ankles and mid_hip 0.05 leg lengths above their
                        rolling floor — the 95th-percentile y over ±1 s — for ≥ 2 frames) follows the pose's
                        travel and re-plants on landing; a supporting ankle moving > 0.03 leg lengths a frame
                        releases its plant to the other foot, or to the pose's travel, until it is still
                        (< 0.01 for 2 frames) (FEET lines). Every support span is planted on one floor: its
                        supporting ankle moved in y onto the median of the spans' planted heights (world y on
                        the rig, posed by rig-c), the hip and everything above with it; FEET lists each span's
                        shift. On the 3 blend frames the supporting leg's scalex is stretched (k within
                        [0.92, 1.08], past it listed) so its ankle stays on the floor (rig-c/pose#85).
                        On a sequence with "travel": "in-place" (rig-c/pose#92) each supporting foot follows its
                        own ankle's picture x, scaled, instead of being held, no step releases it, and the hip's x
                        drift from the first frame to the last is spread back over the frames, closing the loop
  --floor <y>           with --plant-feet: the floor's world y (rig units, y up) instead of the median
  --stance <leg lengths> with --plant-feet: on a frame outside the jumps, a free ankle within this many
                        leg lengths of the supporting one in the picture, above or below, is planted. The unit
                        is FEET's leg length — each side's median picture length hip → ankle, in px on the FEET
                        line — not LEG-SCALE's straight length (a 95th percentile); STANCE prints the tolerance
                        in px and as a share of the straight leg. Keep it below the lifted-foot threshold the
                        material is graded at: a lifted foot under it is planted
                        too — its leg's scalex keys stretched by k = (root y − floor y) / (root y − ankle y) until
                        the foot reaches the floor, raised or lowered, k within [min(0.92, the leg's own fold on
                        the frame), 1.08] (#95; past it, reported, not forced); above the tolerance the foot is
                        lifted and keeps the pose's height; below it, it is reported (past the tolerance below,
                        #114) and not planted; "the pose's height kept" is printed only on frames no
                        --leg-scale clamp moved the free ankle (STANCE lines; default: off; 0.07 is the card's,
                        rig-c/pose#60, measured on a dance's flat-footed span — not a walk's)
  --raised-by-head      while a set whose arm is drawn raised shows (its "drawn" upper arm within 30° of straight
usage:
  rigc build --rig <path> --motion <path> --out <dir> [--manifest <path>] [--images <dir>] [--profile spine|rig-play] [--copy-images] [--report <file>]   (the same files the round-tripped build writes; gated without spine-core — see build --help)
  rigc build … --pack [--page-size 2048] [--padding 2] [--page-edges pot|free] [--pack-shape rect|polygon]   (parts onto shared pages, written into --out)
  rigc build … --atlas-in <skeleton.atlas>                    (resolve the parts against a pack somebody already made)
563:    if c.round == 'R3' and c.args.jumps is None and c.rep is not None:
## The map: `rig-pose-map/1`

Which bones carry which joints. You write it for your rig:

```json
{ "spec": "rig-pose-map/1",
  "chains": [
    { "name": "trunk", "bones": ["chest"], "joints": ["mid_hip", "neck"], "aim": ["neck"] },
    { "name": "arm_r", "bones": ["sleeve_r0", "sleeve_r1"], "joints": ["r_shoulder", "r_elbow", "r_wrist"] },
    { "name": "leg_l", "bones": ["leg_l0", "leg_l1"], "joints": ["l_hip", "l_knee", "l_ankle"] } ],
  "translate": { "bone": "hip", "joint": "mid_hip",
                 "scale": { "pose": ["mid_hip", "neck"], "rig": ["hip", "neck"] } } }
```

**This example's trunk scale pair is safe only when its picture length stays steady
and the trunk is not foreshortened.** A lean toward or away from the camera can
shorten it, as in a run; a lean entirely in the picture plane does not change
its length. For a mostly frontal clip, the shoulders are often suitable instead:
`"scale": { "pose": ["r_shoulder", "l_shoulder"], "rig": ["sleeve_r0", "sleeve_l0"] }`
when those rig origins are the corresponding shoulders. Shoulders also
foreshorten when the body turns sideways; measure the whole clip before choosing.

- A chain's bone *k* carries the segment from joint *k* to joint *k*+1, so it lists one joint more than bones; each bone descends from the one before (a control bone between them is fine). body-18 has no toe and no hand point, so a leg ends at the ankle and an arm at the wrist: a rig's foot (or hand) bone below them stays out of `bones`, unkeyed, turning with its parent. A chain one joint short whose last joint is an ankle or a wrist is refused (`MAP_CHAIN_JOINTS`) naming that case and the bone to leave out ([#240](https://github.com/rig-c/pose/issues/240)).
- `aim`, one entry per bone: `"x"` (default) — the bone's own x axis is the segment; right for a limb link @rig-c/parts turned along its limb. A point — the direction from this bone's origin to that point; right for a trunk bone, whose own axis parts leaves at 0°. `"a>b"` — the direction from point a to point b; right for a head, turned by its eye line: `{ "bones": ["head"], "joints": ["r_eye", "l_eye"], "aim": ["eye_r>eye_l"] }`, or for a pelvis, turned by its hip line: `{ "name": "pelvis", "bones": ["hip"], "joints": ["r_hip", "l_hip"], "aim": ["leg_r0>leg_l0"] }`.
- A **point** of the rig is a bone's origin (`name`), the end of its x axis (`name:tip`), or the midpoint of two of those (`"a+b"`: `"sleeve_r0+sleeve_l0"` is the shoulders' midpoint). An aim's points must be the bone itself or descend from it.
$ cat >>run/journal.md <<'J'

## Entry 1

1. **Read:** Public pose docs/REFERENCE.md The map and rig.json
2. **Expect:** Seven chains in run/map.json
3. **Chose / turned down:** Use trunk calibration as a baseline and explicit eye and hip aims. Defer width calibration until measured.
J
python3 - <<'PY'
import json
chains=[dict(name=n,bones=[b],joints=j.split(),aim=[a]) for n,b,j,a in [('pelvis','hip','r_hip l_hip','leg_r0>leg_l0'),('trunk','chest','mid_hip neck','neck'),('head','head','r_eye l_eye','eye_r>eye_l')]]
for s in 'rl':
 for n,b,j in [('leg','leg','hip knee ankle'),('arm','sleeve','shoulder elbow wrist')]:
  chains.append(dict(name=n+'_'+s,bones=[b+'_'+s+i for i in '01'],joints=[s+'_'+k for k in j.split()]))
json.dump(dict(spec='rig-pose-map/1',chains=chains,translate=dict(bone='hip',joint='mid_hip',scale=dict(pose=['mid_hip','neck'],rig=['hip','neck']))),open('run/map.json','w'),indent=2)
print(len(chains))
PY
grep -n 'trunk\|--build' tools/grade.py | tail -12
7
663:    need(summaries, f'--build {c.args.build}: no gate summary line ("N assertions: M measured (P passed, F failed)")')
852:    a one-bone chain with two joints (pelvis, trunk, head) runs from the first to the second."""
867:    need(c.trunk is not None, '--trunk not given: name the trunk and head bones')
871:    trunk = [b for b in keyed if b in c.trunk]
872:    limbs = [b for b in keyed if b not in c.trunk]
873:    need(trunk, f'--trunk {",".join(c.trunk)}: none of them is keyed (keyed: {",".join(keyed)})')
874:    need(limbs, 'every keyed bone is in --trunk: no limb')
899:    jt = mean_second_diff([l_rig[b] for b in trunk])
900:    jt_seq = mean_second_diff([l_seq[b] for b in trunk])
906:                f'trunk+head {shown(rt, ".3f", (BAR_JITTER_RATIO,))}x sequence ({jt:.3f} vs {jt_seq:.3f} deg/f^2, {",".join(trunk)}) [bar <= {BAR_JITTER_RATIO}]; '
1270:    ap.add_argument('--build')
1278:    ap.add_argument('--trunk')
$ cat >>run/journal.md <<'J'
4. **Happened:** Wrote seven chains. Next prepare repeatable diagnostics.

## Entry 2

1. **Read:** PROBLEM pass table, CLI help for retarget, build, render and grade
2. **Expect:** Shell syntax OK
3. **Chose / turned down:** Script the full 30 fps pipeline to preserve stdout and physics diagnostics across trials.
J
cat >run/test.sh <<'SH'
set -eo pipefail
export PATH="$PWD/node_modules/.bin:$HOME/.bun/bin:$PATH"
d=run/$1
shift
mkdir -p "$d"
rig-pose retarget --rig inputs/rig --sequence inputs/pose/sequence.json --map run/map.json --animation run --out "$d/motion.json" --report "$d/report.json" --summary "$@" 2>&1 | tee "$d/pose.log" | tail -8
rigc build --rig inputs/rig --motion "$d/motion.json" --out "$d/build" --copy-images | tee "$d/build.log" | tail -4
rigc render --candidate "$d/build" --animation run --fps 30 --geometry --folds --pass-through bottomwear:thigh_r,bottomwear:thigh_l --out "$d/render" | tee "$d/render.log" | tail -4
r="$d/render/run@30fps"
python3 tools/grade.py --round R2 --geometry "$r/geometry.json" --sequence inputs/pose/sequence.json --report "$d/report.json" --map run/map.json --build "$d/build.log" --folds "$r/folds.json" --passthrough "$r/pass-through.json" --cycle 20 --hip hip --trunk chest,head | tee "$d/grade.txt"
SH
bash -n run/test.sh && echo OK
OK
$ cat >>run/journal.md <<'J'
4. **Happened:** bash -n returned OK. Run baseline.

## Entry 3

1. **Read:** Pose README retarget and help --plant-feet
2. **Expect:** Green gate and baseline figures with lift loss from 0.8 minimum
3. **Chose / turned down:** Start with documented scale example and plant to measure jump recognition before tuning.
J
bash run/test.sh before --plant-feet --leg-scale 0.8,1.05
FAIL  MAP_BEND_SIDE: chain "leg_r" — the hinge at r_knee is straight at rest (inner angle 0.179°), so the rest pose does not say which way it bends; state "bend": "ccw", "cw" or "free" — seen from the front, the side a hinge's picture falls on is not its limit, so for front-facing material state "bend": "free" on chain "leg_r"; keep a side ("rest", "ccw", "cw") only for a side view, where the picture's side is the joint's own
FAIL  MAP_BEND_SIDE: chain "leg_l" — the hinge at l_knee is straight at rest (inner angle 0.279°), so the rest pose does not say which way it bends; state "bend": "ccw", "cw" or "free" — seen from the front, the side a hinge's picture falls on is not its limit, so for front-facing material state "bend": "free" on chain "leg_l"; keep a side ("rest", "ccw", "cw") only for a side view, where the picture's side is the joint's own
FAIL  POSE_BEND_ONE_WAY: chain "arm_r" hinge r_elbow, 130 frame(s) in 10 run(s), frames 1–193 (t=0.033–6.433s) — worst inner angle 110.1° at frame 5 (t=0.167s); it bends clockwise (−) at rest (-9.5°), so the angle must stay ≤ 0; seen from the front, the side a hinge's picture falls on is not its limit, so for front-facing material state "bend": "free" on chain "arm_r"; keep a side ("rest", "ccw", "cw") only for a side view, where the picture's side is the joint's own; a near-straight knee's noise takes --bends clamp or --bend-tolerance <deg> (each frame: --verbose)
FAIL  POSE_BEND_ONE_WAY: chain "arm_l" hinge l_elbow, 40 frame(s) in 11 run(s), frames 0–199 (t=0.000–6.633s) — worst inner angle -169.0° at frame 18 (t=0.600s); it bends counter-clockwise (+) at rest (7.4°), so the angle must stay ≥ 0; seen from the front, the side a hinge's picture falls on is not its limit, so for front-facing material state "bend": "free" on chain "arm_l"; keep a side ("rest", "ccw", "cw") only for a side view, where the picture's side is the joint's own; a near-straight knee's noise takes --bends clamp or --bend-tolerance <deg> (each frame: --verbose)
rig-pose retarget: 4 problem(s) — nothing written
$ cat >>run/journal.md <<'J'
WTF?: 4. **Happened:** Four refusals, nothing written. I missed that frontal hinges require explicit freedom even on the sleeves.

## Entry 4

1. **Read:** MAP_BEND_SIDE and POSE_BEND_ONE_WAY
2. **Expect:** 4 free hinges
3. **Chose / turned down:** Follow frontal advice on all four limbs. Clamping would remove observed turns.
J
node -e 'let m=require("./run/map.json");for(let c of m.chains)if(c.bones.length===2)c.bend="free";require("fs").writeFileSync("run/map.json",JSON.stringify(m,null,2));console.log(m.chains.filter(c=>c.bend).length)'
4
$ cat >>run/journal.md <<'J'
4. **Happened:** Count was 4. Retest in a fresh directory.

## Entry 5

1. **Read:** Entry 4 and baseline plan
2. **Expect:** Green gate, 15 readings, low lift
3. **Chose / turned down:** Keep flags fixed to isolate hinge repair.
J
bash run/test.sh baseline --plant-feet --leg-scale 0.8,1.05
rig-pose retarget: 200 frame(s), 6.667s, onto "wind_painting" as "run" — 17 track(s); min-score 0.3, flip off, short off, bends refuse (tolerance 0°), leg-scale 0.8–1.05, plant-feet
  GATE   rigc build --profile spine: green — 53 assertions: 21 measured (21 passed, 0 failed), 17 skipped, 15 not in profile "spine"
  FEET   lowest ankle's vertical range 0.00 units = 0.0000 leg lengths over 60 frames; supporting ankle worst vertical range 0.00 units = 0.0000 leg lengths (r 20–22), worst horizontal drift 34.41 units = 0.0878 leg lengths (l 110–112)
  LIFT   not read (no --stance)
  JITTER 11 bone(s): worst 1.08× on bone "leg_l1" (19.5906°/f² against its pair's 18.1963°/f²); 0 still pair(s), 0 not measured
  LAND   18 landed: aim 11, worst 0.00155° on bone "leg_r1" at frame 128 (t=4.267s), tolerance 0.01°; origin 1, worst 0.000605 units on bone "hip" at frame 147 (t=4.900s), tolerance 0.01 units; scale 4, worst 0.00000240 of its setup length on bone "leg_r1" at frame 174 (t=5.800s), tolerance 0.0001 of its setup length; ankle 2, worst 0.00866 units on bone "leg_r1:tip" at frame 128 (t=4.267s), tolerance 0.0591 units
  wrote run/baseline/report.json — the run's report (rig-pose-report/1)
  wrote run/baseline/motion.json — animations: idle, run
rigc compile error: --rig names a directory; it wants the rig spec file — <package>/inputs/rig/rig.json exists there (see rigc guide CE_COMPILE_JSON_READ_FAILED)
rigc build inputs/rig
  ..    rig    <package>/inputs/rig
  ..    motion <package>/run/baseline/motion.json
$ cat >>run/journal.md <<'J'
WTF?: 4. **Happened:** Green with 18 landed but build refused the directory. I assumed --rig took the same input in both CLIs.
J
export PATH="$PWD/node_modules/.bin:$HOME/.bun/bin:$PATH"
rigc guide CE_COMPILE_JSON_READ_FAILED | head -6; node -e 'let r=require("./run/baseline/report.json"); console.log(r.scale,r.feet.jumps.slice(0,2))'
docs/AUTHORING.md §5.1.2, line 7445 — under "5.1.2 Input files and editor ordering"
| <a id="CE_COMPILE_JSON_READ_FAILED"></a>`CE_COMPILE_JSON_READ_FAILED` | “cannot read &lt;value&gt;: &lt;value&gt;”<br>Also: “&lt;value&gt; (line &lt;value&gt;, column &lt;value&gt;)”<br>Also, when `--rig`, `--motion` or `--manifest` names a directory: “&lt;value&gt; names a directory; it wants &lt;value&gt; — &lt;value&gt; exists there” · “… — &lt;value&gt; holds no .json file” · “… — &lt;value&gt; holds &lt;value&gt; .json file(s) and none reads as one: &lt;value&gt;” · “… — &lt;value&gt; .json files in &lt;value&gt; read as one, so name it: &lt;value&gt;”, a list cut at eight names with “, … &lt;value&gt; in all” | Fix the named JSON file's path, permissions or JSON syntax. For a directory, name the file the line names — the one `.json` there that reads as that input (a rig spec through the rig spec's parser, a motion spec through the motion spec's; for `--manifest`, any `.json`) — or pick one of the files it lists. A directory is never read as its file: rigc compiles what it was given. |
{
  factor: 1.781042008794223,
  pose: 202.12886513761845,
  rig: 360.0000000000005
} [ [ 3, 9 ], [ 13, 19 ] ]
$ cat >>run/journal.md <<'J'

## Entry 6

1. **Read:** rigc guide CE_COMPILE_JSON_READ_FAILED
2. **Expect:** Build line names rig.json
3. **Chose / turned down:** Correct only the build path. Preserve retarget directory.
J
sed -i '' 's|rigc build --rig inputs/rig |rigc build --rig inputs/rig/rig.json |' run/test.sh; grep '^rigc build' run/test.sh
rigc build --rig inputs/rig/rig.json --motion "$d/motion.json" --out "$d/build" --copy-images | tee "$d/build.log" | tail -4
$ cat >>run/journal.md <<'J'
4. **Happened:** Verified rig.json on build line. Resume baseline.

## Entry 7

1. **Read:** Entry 5 landed motion
2. **Expect:** 15 rows and lift outside band
3. **Chose / turned down:** Resume after retarget to reuse the green motion.
J
sed '/^rig-pose /d' run/test.sh | bash -s baseline
rigc: wrote <package>/run/baseline/build/skeleton.json
rigc: wrote <package>/run/baseline/build/skeleton.atlas
rigc: wrote <package>/run/baseline/build/skeleton.model.json
rigc: look at it: rigc render --candidate <package>/run/baseline/build
  ..    folds    "run": mesh "bottomwear" (slot "bottomwear") folds on 16 frame(s) [42, 52, 62, 72, 82, 92, 102, 112, 122, 132, 142, 152, 162, 172, 182, 192] at 30 fps; worst frame 52 (t=1.7333s): 2 of 204 triangle(s) [188, 189] in world box x [-4.12, 29.49] y [408.85, 450.29] (33.60 × 41.42), setup-pose area 961.00 units² = 0.992% of the mesh's; 3 triangle(s) fold on some frame [110, 188, 189]
  ..    pass     "run": cloth "bottomwear" over leg "thigh_r" passes through on 0 of 201 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
  ..    pass     "run": cloth "bottomwear" over leg "thigh_l" passes through on 0 of 201 frame(s) read at 30 fps; deepest frame 0 (t=0.0000s): 0.00 units (0 step(s) of 1.0000) on its left side
rigc: wrote <package>/run/baseline/render/frames.json
grade R2
NOTE  airborne spans: report feet.jumps, 20 span(s)
NOTE  rig leg length 485.0928 units (setup pose, leg_l0->foot_l, leg_r0->foot_r); hip width 84.0000
NOTE  geometry has 201 frames, the pose 200: rows read the first 200
NOTE  sequence leg length 399.28 (95th percentile hip->ankle, mean of sides, the sequence's own units); the sequence carries no camera
PASS  gate            Gate: build green (53 assertions: 21 measured, 0 failed); 18/18 landings within tolerance (worst at 0.16 of its tolerance)
PASS  support-foot    Support foot: max |lower foot - floor| 0.0000 leg lengths at frame 110 over 60 grounded frames (floor 143.868 units) [bar <= 0.01]
FAIL  two-feet        Two feet: two-foot frames: none in the sequence; lifted frames (sequence ankles > 0.04 apart): 0 of 60 with the lifted foot within 0.01 of the support foot (lowest lift 0.1740 at frame 80) [bar 0]; median rig/sequence lift 1.281 [bar 0.85-1.15]
PASS  shin-scale      Shin scale: 5th percentile shin x-scale 0.800 over 201 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 0.800 at frame 173 (leg_r1) [bar >= 0.4]
PASS  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.78104| 0.00003 leg lengths/frame (foot_l, frame 10->11) over 40 steps (travel: in-place; closure +1.05979 units/frame removed (report feet.closure drift -210.90 over 200 frames)) [bar <= 0.005]
PASS  floor           Floor: per-cycle floor spread 0.0000 leg lengths over 10 cycles [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 1.032x sequence (10.378 vs 10.060 deg/f^2, 9 bones) [bar <= 1.1], trunk+head 1.000x sequence (2.046 vs 2.046 deg/f^2, chest,head) [bar <= 1.1]; joint pairs from the map
FAIL  folds           Folds: 16 frame(s) with a folded triangle, most in slot 'bottomwear' (16 frames) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 201 frames; bottomwear:thigh_l 0 of 201 frames [bar 0]
PASS  loop            Loop: cycle 1 vs cycle 10: max keyed-bone angle difference 0.0010 deg (leg_r1, cycle frame 9) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 9) [bar <= 0.01]
PASS  airborne        Airborne: airborne spans per cycle [2, 2, 2, 2, 2, 2, 2, 2, 2, 2] [bar 2 each]; 0 detected span(s) off the printed spans [(4, 9), (14, 19)] +/- 1 [bar 0]; lowest foot on an airborne frame 0.0513 leg lengths above the floor at frame 143 [bar > 0.01: above the support-foot band]
FAIL  hip-vertical    Hip vertical range: rig/sequence 1.460 (rig 0.1393, sequence 0.0954 leg lengths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
FAIL  hip-horizontal  Hip horizontal range: rig/sequence 1.712 (rig 0.5636, sequence 0.3291 hip widths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
FAIL  rebound         Rebound: median rig/sequence peak upward hip acceleration in the stance windows 1.929 over 19 windows [bar 0.7-1.43]
PASS  hip-tilt        Hip tilt: rig tilt range 14.390 deg = 1.000 of the sequence's 14.390 [bar >= 0.85], sign agrees (covariance +3.66e+03)
RESULT FAIL (10 pass, 5 fail, 0 skip of 15 rows)
$ cat >>run/journal.md <<'J'
4. **Happened:** Baseline 10/15. Lift high at 1.281, 16 folds and excess hip ranges and rebound. Inspect scale and physics.
J
node - <<'JS'
let r=require('./inputs/rig/rig.json');console.log(Object.keys(r.constraints),JSON.stringify(r.constraints).slice(-950));let m=require('./run/baseline/motion.json');console.log(Object.keys(m),JSON.stringify(m).slice(-400));console.log(require('./inputs/pose/sequence.json').frames[0].people[0].joints.r_hip)
JS
grep -nE 'rebound|accel|windows' tools/grade.py | tail -16
grep -n 'skirt' inputs/rig/motion.json | head
[
  '0',  '1',  '2',  '3',  '4',  '5',  '6',
  '7',  '8',  '9',  '10', '11', '12', '13',
  '14', '15', '16', '17', '18', '19', '20',
  '21', '22', '23', '24', '25', '26', '27',
  '28', '29', '30', '31', '32', '33', '34',
  '35', '36', '37', '38', '39', '40', '41',
  '42', '43', '44', '45', '46', '47'
] kirt2b_1_physics","bone":"skirt2b_1","rotate":1,"strength":100,"damping":0.85,"wind":10,"gravity":30},{"type":"physics","name":"skirt2b_1_translate","bone":"skirt2b_1","x":0.2,"y":0.2,"strength":100,"damping":0.85},{"type":"physics","name":"skirt3a_0_physics","bone":"skirt3a_0","rotate":1,"strength":100,"damping":0.7,"wind":6,"gravity":17.5},{"type":"physics","name":"skirt3a_1_physics","bone":"skirt3a_1","rotate":1,"strength":100,"damping":0.7,"wind":10,"gravity":30},{"type":"physics","name":"skirt3a_1_translate","bone":"skirt3a_1","x":0.2,"y":0.2,"strength":100,"damping":0.7},{"type":"physics","name":"skirt3b_0_physics","bone":"skirt3b_0","rotate":1,"strength":50,"damping":0.7,"wind":6,"gravity":17.5},{"type":"physics","name":"skirt3b_1_physics","bone":"skirt3b_1","rotate":1,"strength":50,"damping":0.7,"wind":10,"gravity":30},{"type":"physics","name":"skirt3b_1_translate","bone":"skirt3b_1","x":0.2,"y":0.2,"strength":50,"damping":0.7}]
[ 'spec', 'archetype', 'cut', 'easings', 'groups', 'animations' ] 26667,"v":[0.042,-7.044]},{"t":6.3,"v":[0.063,-4.755]},{"t":6.33333,"v":[0.078,-3.811]},{"t":6.36667,"v":[0.026,-1.398]},{"t":6.4,"v":[0.015,2.235]},{"t":6.43333,"v":[0.099,4.443]},{"t":6.46667,"v":[0.078,4.265]},{"t":6.5,"v":[-0.016,0.997]},{"t":6.53333,"v":[-0.054,2.431]},{"t":6.56667,"v":[-0.137,4.165]},{"t":6.6,"v":[-0.334,6.403]},{"t":6.63333,"v":[-0.533,8.167]},{"t":6.666663,"v":[0,0]}]}]}}}
{ state: 'observed', at: [ 436.8, 507.28 ], score: 0.814 }
76:BAR_REBOUND = (0.7, 1 / 0.7)  # rebound ratio, two-sided: 0.7 .. 1/0.7 (about 1.43)
1164:def row_rebound(c):
1170:    windows = [(a[1] + 1, b[0] - 1) for a, b in zip(spans, spans[1:]) if b[0] - 1 >= a[1] + 1]
1171:    need(windows, 'no stance window between two airborne spans')
1173:    for a, b in windows:
1181:    need(ratios, 'no stance window where the sequence\'s hip accelerates upward')
1184:    return meets(v, 'in', (lo, hi)), (f'median rig/sequence peak upward hip acceleration in the stance windows {shown(v, ".3f", (lo, hi))} '
1185:                           f'over {len(ratios)} windows [bar {lo}-{hi:.2f}]')
1235:    ('rebound', 'Rebound', row_rebound),
1242:    ('rebound', 'Rebound', row_rebound),
$ node - <<'JS'
let f=require('./inputs/pose/sequence.json').frames;for(let [a,b] of [['r_hip','l_hip'],['r_shoulder','l_shoulder'],['r_hip','r_ankle'],['l_hip','l_ankle']]){let x=f.map(({people:[{joints:j}]})=>Math.hypot(...j[a].at.map((v,i)=>v-j[b].at[i]))).sort((a,b)=>a-b);console.log(a,x[0],x[100],x[190])}
console.log(require('./inputs/rig/rig.json').bones.filter(b=>b.name.startsWith('sleeve')))
let m=require('./run/baseline/motion.json').animations.run;console.log(Object.keys(m),JSON.stringify(m).slice(0,320))
JS
sed -n '1172,1181p' tools/grade.py; grep -n 'inertia\|damping' node_modules/rig-c/docs/AUTHORING.md | cut -c1-190 | head
r_hip 76.99520829246454 82.6870110718727 85.99913778637553
r_shoulder 118.60119434474511 141.76836212639262 153.78098354478036
r_hip 163.629337222883 303.5384306805317 404.23576350936594
l_hip 162.67135765093985 345.5692105787204 408.04317332850945
[
  {
    name: 'sleeve_r0',
    parent: 'chest',
    length: 167.451,
    rotation: -119.320476,
    x: -76,
    y: 160
  },
  {
    name: 'sleeve_r1',
    parent: 'sleeve_r0',
    length: 156.486,
    rotation: -9.453695,
    x: 167.451486,
    y: 0
  },
  {
    name: 'sleeve_l0',
    parent: 'chest',
    length: 167.451,
    rotation: -60.679524,
    x: 76,
    y: 160
  },
  {
    name: 'sleeve_l1',
    parent: 'sleeve_l0',
    length: 152.201,
    rotation: 7.398842,
    x: 167.451486,
    y: 0
  }
]
[ 'duration', 'tracks' ] {"duration":6.666663,"tracks":[{"bone":"hip","property":"rotate","keys":[{"t":0,"v":[-0.885]},{"t":0.03333,"v":[-2.103]},{"t":0.06667,"v":[-3.761]},{"t":0.1,"v":[-2.128]},{"t":0.13333,"v":[1.414]},{"t":0.16667,"v":[3.503]},{"t":0.2,"v":[5.255]},{"t":0.23333,"v":[7.006]},{"t":0.26667,"v":[6.234]},{"t":0.3,"v":[4.967]},{
    ratios = []
    for a, b in windows:
        js = [j for j in range(max(a, 1), min(b, c.N - 2) + 1)]
        if not js:
            continue
        acc_s = max(hs[j - 1] - 2 * hs[j] + hs[j + 1] for j in js)
        acc_r = max(hr[j - 1] - 2 * hr[j] + hr[j + 1] for j in js)
        if acc_s > 0:
            ratios.append(acc_r / acc_s)
    need(ratios, 'no stance window where the sequence\'s hip accelerates upward')
414:| `--lever-fold` | `explain` only: a fraction above 0 and at most 1. Also read, on the turn lines' walk, the steps where a physics constraint that drives `scaleX` has its inertia lever d
1320:the physics constraints omitting `inertia`/`damping`, whose default is not the same
1373:  inertia lever divides by a collapsed length (**§4.6.2**). It takes no
4031:  `inertiaGlobal`, `strengthGlobal`, `dampingGlobal`, `massGlobal`, `windGlobal`,
5008:| `physics` | `inertia`, `strength`, `damping`, `mass`, `wind`, `gravity` | `[value]` — the constraint's own tuning, keyed over time |
5029:  **constraint** property written on a bone track (`mix`, `inertia`, `position`,
5105:is a wind that rises and falls; `damping` is how fast the jiggle settles,
5106:`strength` how hard it is pulled back, `inertia` how much of the bone's motion it
5113:  `mix` reassigns it, so a key that omits its number reads 0 for `damping`, not
5116:  or when you read an export by hand: a `damping` key with no `value` in
$ cat >>run/journal.md <<'J'

## Entry 8

1. **Read:** Pose reference scale pairs, measured hip width 82.69 vs 84, AUTHORING physics inertia lines 5105–6
2. **Expect:** Width map and positive reduced skirt inertia on all skirt constraints
3. **Chose / turned down:** Use corresponding hips for travel and 0.25 inertia to reduce landing shocks while keeping physics. Shoulders vary more.
J
mkdir run/rig; cp inputs/rig/{motion,config}.json run/rig/; ln -s ../../inputs/rig/images run/rig/images
node - <<'JS'
const fs=require('fs'),r=require('./inputs/rig/rig.json'),m=require('./run/map.json')
m.translate.scale={pose:['r_hip','l_hip'],rig:['leg_r0','leg_l0']}
for(let c of r.constraints)if(c.bone.startsWith('skirt'))c.inertia=0.25
for(let [p,v] of [['rig/rig',r],['width',m]])fs.writeFileSync('run/'+p+'.json',JSON.stringify(v,null,2))
console.log(r.constraints.filter(c=>c.inertia===0.25).length)
JS
[stdin]:3
for(let c of r.constraints)if(c.bone.startsWith('skirt'))c.inertia=0.25
                                     ^

TypeError: Cannot read properties of undefined (reading 'startsWith')
    at [stdin]:3:38
    at runScriptInThisContext (node:internal/vm:219:10)
    at node:internal/process/execution:485:12
    at [stdin]-wrapper:6:24
    at runScriptInContext (node:internal/process/execution:483:60)
    at evalFunction (node:internal/process/execution:317:30)
    at evalTypeScript (node:internal/process/execution:329:3)
    at node:internal/main/eval_stdin:51:5
    at ReadStream.<anonymous> (node:internal/process/execution:239:5)
    at ReadStream.emit (node:events:514:20)

Node.js v26.12.1
$ cat >>run/journal.md <<'J'
WTF?: 4. **Happened:** TypeError on startsWith. I treated every constraint as a single-bone physics constraint. Directory and image link created.

## Entry 9

1. **Read:** Entry 8 TypeError and rig.json physics records
2. **Expect:** Positive number of adjusted physics constraints and both JSON files
3. **Chose / turned down:** Filter by type first and preserve other constraints.
J
node - <<'JS'
const fs=require('fs'),r=require('./inputs/rig/rig.json'),m=require('./run/map.json')
m.translate.scale={pose:['r_hip','l_hip'],rig:['leg_r0','leg_l0']}
for(let c of r.constraints)if(c.type==='physics'&&c.bone?.startsWith('skirt'))c.inertia=0.25
for(let [p,v] of [['rig/rig',r],['width',m]])fs.writeFileSync('run/'+p+'.json',JSON.stringify(v,null,2))
console.log(r.constraints.filter(c=>c.inertia===0.25).length)
JS
25
$ cat >>run/journal.md <<'J'
4. **Happened:** 25 constraints matched. Both files written.

## Entry 10

1. **Read:** Baseline lift 1.281 and hip excursions, entry 9
2. **Expect:** Reduced lift, horizontal ratio near 1 and fewer folds
3. **Chose / turned down:** Raise minimum to 0.95 to lengthen the folded leg. Test width calibration and skirt together on separate diagnostics.
J
sed 's|inputs/rig|run/rig|g;s|run/map.json|run/width.json|g' run/test.sh | bash -s widthtest --plant-feet --leg-scale 0.95,1.05 | tail -21
grade R2
NOTE  airborne spans: report feet.jumps, 20 span(s)
NOTE  rig leg length 485.0928 units (setup pose, leg_l0->foot_l, leg_r0->foot_r); hip width 84.0000
NOTE  geometry has 201 frames, the pose 200: rows read the first 200
NOTE  sequence leg length 399.28 (95th percentile hip->ankle, mean of sides, the sequence's own units); the sequence carries no camera
PASS  gate            Gate: build green (53 assertions: 21 measured, 0 failed); 18/18 landings within tolerance (worst at 0.14 of its tolerance)
PASS  support-foot    Support foot: max |lower foot - floor| 0.0000 leg lengths at frame 110 over 60 grounded frames (floor 143.554 units) [bar <= 0.01]
FAIL  two-feet        Two feet: two-foot frames: none in the sequence; lifted frames (sequence ankles > 0.04 apart): 0 of 60 with the lifted foot within 0.01 of the support foot (lowest lift 0.0291 at frame 80) [bar 0]; median rig/sequence lift 1.315 [bar 0.85-1.15]
PASS  shin-scale      Shin scale: 5th percentile shin x-scale 0.924 over 201 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 0.865 at frame 42 (leg_r1) [bar >= 0.4]
PASS  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.01816| 0.00002 leg lengths/frame (foot_l, frame 10->11) over 40 steps (travel: in-place; closure -0.17571 units/frame removed (report feet.closure drift 34.97 over 200 frames)) [bar <= 0.005]
PASS  floor           Floor: per-cycle floor spread 0.0000 leg lengths over 10 cycles [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 1.008x sequence (10.144 vs 10.060 deg/f^2, 9 bones) [bar <= 1.1], trunk+head 1.000x sequence (2.046 vs 2.046 deg/f^2, chest,head) [bar <= 1.1]; joint pairs from the map
PASS  folds           Folds: 0 frames fold over 6 mesh(es) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 201 frames; bottomwear:thigh_l 0 of 201 frames [bar 0]
PASS  loop            Loop: cycle 1 vs cycle 10: max keyed-bone angle difference 0.0009 deg (leg_r1, cycle frame 9) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 9) [bar <= 0.01]
FAIL  airborne        Airborne: airborne spans per cycle [2, 2, 2, 2, 2, 2, 2, 2, 2, 2] [bar 2 each]; 0 detected span(s) off the printed spans [(4, 9), (14, 19)] +/- 1 [bar 0]; lowest foot on an airborne frame -0.0136 leg lengths above the floor at frame 3 [bar > 0.01: above the support-foot band]
PASS  hip-vertical    Hip vertical range: rig/sequence 0.885 (rig 0.0844, sequence 0.0954 leg lengths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
PASS  hip-horizontal  Hip horizontal range: rig/sequence 1.006 (rig 0.3313, sequence 0.3291 hip widths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
PASS  rebound         Rebound: median rig/sequence peak upward hip acceleration in the stance windows 1.202 over 19 windows [bar 0.7-1.43]
PASS  hip-tilt        Hip tilt: rig tilt range 14.390 deg = 1.000 of the sequence's 14.390 [bar >= 0.85], sign agrees (covariance +3.66e+03)
RESULT FAIL (13 pass, 2 fail, 0 skip of 15 rows)
$ cat >>run/journal.md <<'J'
WTF?: 4. **Happened:** 13/15, folds cleared and horizontal 1.006 but lift rose to 1.315 and air clearance went negative. Lengthening a turned-back shin can increase lift.

## Entry 11

1. **Read:** Width trial, shin bar and pose --leg-scale
2. **Expect:** Lower lift ratio and positive air clearance
3. **Chose / turned down:** Allow foreshortening down to the shin bar, holding width and physics fixed.
J
sed 's|inputs/rig|run/rig|g;s|run/map.json|run/width.json|g' run/test.sh | bash -s low --plant-feet --leg-scale 0.4,1.05 | grep -E 'FAIL|RESULT|two-feet|airborne|shin-scale|rebound|hip-horizontal|hip-vertical'
NOTE  airborne spans: report feet.jumps, 20 span(s)
PASS  two-feet        Two feet: two-foot frames: none in the sequence; lifted frames (sequence ankles > 0.04 apart): 0 of 60 with the lifted foot within 0.01 of the support foot (lowest lift 0.3741 at frame 80) [bar 0]; median rig/sequence lift 1.058 [bar 0.85-1.15]
FAIL  shin-scale      Shin scale: 5th percentile shin x-scale 0.400 (0.3999997511039518) over 201 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 0.400 at frame 173 (leg_r1) [bar >= 0.4]
PASS  airborne        Airborne: airborne spans per cycle [2, 2, 2, 2, 2, 2, 2, 2, 2, 2] [bar 2 each]; 0 detected span(s) off the printed spans [(4, 9), (14, 19)] +/- 1 [bar 0]; lowest foot on an airborne frame 0.0449 leg lengths above the floor at frame 199 [bar > 0.01: above the support-foot band]
PASS  hip-vertical    Hip vertical range: rig/sequence 0.885 (rig 0.0844, sequence 0.0954 leg lengths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
PASS  hip-horizontal  Hip horizontal range: rig/sequence 1.006 (rig 0.3313, sequence 0.3291 hip widths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
PASS  rebound         Rebound: median rig/sequence peak upward hip acceleration in the stance windows 1.202 over 19 windows [bar 0.7-1.43]
RESULT FAIL (14 pass, 1 fail, 0 skip of 15 rows)
$ cat >>run/journal.md <<'J'
WTF?: 4. **Happened:** Lift 1.058 and clearance 0.0449, but 14/15 because the rendered p5 was 0.3999997511039518. I did not allow for matrix rounding.

## Entry 12

1. **Read:** Low trial shin-scale exact value
2. **Expect:** 15/15 with p5 near 0.41
3. **Chose / turned down:** Give the scale floor 0.01 of headroom without returning to high lift.
J
sed 's|inputs/rig|run/rig|g;s|run/map.json|run/width.json|g' run/test.sh | bash -s after --plant-feet --leg-scale 0.41,1.05 | tail -21
grade R2
NOTE  airborne spans: report feet.jumps, 20 span(s)
NOTE  rig leg length 485.0928 units (setup pose, leg_l0->foot_l, leg_r0->foot_r); hip width 84.0000
NOTE  geometry has 201 frames, the pose 200: rows read the first 200
NOTE  sequence leg length 399.28 (95th percentile hip->ankle, mean of sides, the sequence's own units); the sequence carries no camera
PASS  gate            Gate: build green (53 assertions: 21 measured, 0 failed); 18/18 landings within tolerance (worst at 0.15 of its tolerance)
PASS  support-foot    Support foot: max |lower foot - floor| 0.0000 leg lengths at frame 110 over 60 grounded frames (floor 143.554 units) [bar <= 0.01]
PASS  two-feet        Two feet: two-foot frames: none in the sequence; lifted frames (sequence ankles > 0.04 apart): 0 of 60 with the lifted foot within 0.01 of the support foot (lowest lift 0.3696 at frame 80) [bar 0]; median rig/sequence lift 1.064 [bar 0.85-1.15]
PASS  shin-scale      Shin scale: 5th percentile shin x-scale 0.410 over 201 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 0.410 at frame 173 (leg_r1) [bar >= 0.4]
PASS  slide           Slide: max |support-foot move - closure - sequence ankle move x report scale 1.01816| 0.00002 leg lengths/frame (foot_l, frame 10->11) over 40 steps (travel: in-place; closure -0.17571 units/frame removed (report feet.closure drift 34.97 over 200 frames)) [bar <= 0.005]
PASS  floor           Floor: per-cycle floor spread 0.0000 leg lengths over 10 cycles [bar <= 0.01, the support-foot band: the table gives this row no number of its own]
PASS  jitter          Jitter: limbs 1.038x sequence (10.444 vs 10.060 deg/f^2, 9 bones) [bar <= 1.1], trunk+head 1.000x sequence (2.046 vs 2.046 deg/f^2, chest,head) [bar <= 1.1]; joint pairs from the map
PASS  folds           Folds: 0 frames fold over 6 mesh(es) [bar 0]
PASS  pass-through    Pass-through: bottomwear:thigh_r 0 of 201 frames; bottomwear:thigh_l 0 of 201 frames [bar 0]
PASS  loop            Loop: cycle 1 vs cycle 10: max keyed-bone angle difference 0.0010 deg (leg_r1, cycle frame 9) [bar <= 1.0], max hip/foot_l/foot_r world position difference 0.0000 leg lengths (foot_r, cycle frame 9) [bar <= 0.01]
PASS  airborne        Airborne: airborne spans per cycle [2, 2, 2, 2, 2, 2, 2, 2, 2, 2] [bar 2 each]; 0 detected span(s) off the printed spans [(4, 9), (14, 19)] +/- 1 [bar 0]; lowest foot on an airborne frame 0.0449 leg lengths above the floor at frame 199 [bar > 0.01: above the support-foot band]
PASS  hip-vertical    Hip vertical range: rig/sequence 0.885 (rig 0.0844, sequence 0.0954 leg lengths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
PASS  hip-horizontal  Hip horizontal range: rig/sequence 1.006 (rig 0.3313, sequence 0.3291 hip widths, median per-cycle width over 10 cycles) [bar 0.85-1.15]
PASS  rebound         Rebound: median rig/sequence peak upward hip acceleration in the stance windows 1.202 over 19 windows [bar 0.7-1.43]
PASS  hip-tilt        Hip tilt: rig tilt range 14.390 deg = 1.000 of the sequence's 14.390 [bar >= 0.85], sign agrees (covariance +3.66e+03)
RESULT PASS (15 pass, 0 fail, 0 skip of 15 rows)
$ cat >>run/journal.md <<'J'
4. **Happened:** 15/15 with p5 0.410 and lift 1.064. Prepare synchronized evidence.
J
ffprobe -v error -select_streams v:0 -show_entries stream=width,height,r_frame_rate,nb_frames inputs/pose/stick.mp4; grep -c '^WTF?' run/journal.md; grep -c '^## Entry' run/journal.md; ls run/after/render/run@30fps | head
[STREAM]
width=960
height=1080
r_frame_rate=30/1
nb_frames=200
[/STREAM]
5
12
contact.png
f0000.png
f0001.png
f0002.png
f0003.png
f0004.png
f0005.png
f0006.png
f0007.png
f0008.png
$ cat >>run/journal.md <<'J'

## Entry 13

1. **Read:** PROBLEM Measure and ffprobe 200 frames at 30 fps
2. **Expect:** 50 sheets, four triplets each
3. **Chose / turned down:** Stack stick, baseline, after at identical indices. Keep all ten cycles for physics inspection.
J
mkdir run/evidence
ffmpeg -v error -i inputs/pose/stick.mp4 -framerate 30 -i run/baseline/render/run@30fps/f%04d.png -framerate 30 -i run/after/render/run@30fps/f%04d.png -filter_complex "[0:v]scale=-2:256,format=rgb24[a];[1:v]format=rgb24[b];[2:v]format=rgb24[c];[a][b][c]hstack=inputs=3:shortest=1,tile=2x2:padding=3" -fps_mode passthrough -start_number 0 run/evidence/sheet%02d.png
ls run/evidence | wc -l
      50
$ cat >>run/journal.md <<'J'
4. **Happened:** 50 sheets written. Check a flight and landing transition.
J
grep -nE '^WTF|^## Entry' run/journal.md
3:## Entry 1
10:## Entry 2
17:## Entry 3
22:WTF?: 4. **Happened:** Four refusals, nothing written. I missed that frontal hinges require explicit freedom even on the sleeves.
24:## Entry 4
31:## Entry 5
36:WTF?: 4. **Happened:** Green with 18 landed but build refused the directory. I assumed --rig took the same input in both CLIs.
38:## Entry 6
45:## Entry 7
52:## Entry 8
57:WTF?: 4. **Happened:** TypeError on startsWith. I treated every constraint as a single-bone physics constraint. Directory and image link created.
59:## Entry 9
66:## Entry 10
71:WTF?: 4. **Happened:** 13/15, folds cleared and horizontal 1.006 but lift rose to 1.315 and air clearance went negative. Lengthening a turned-back shin can increase lift.
73:## Entry 11
78:WTF?: 4. **Happened:** Lift 1.058 and clearance 0.0449, but 14/15 because the rendered p5 was 0.3999997511039518. I did not allow for matrix rounding.
80:## Entry 12
87:## Entry 13
$ cat >>run/journal.md <<'J'

## Entry 14

1. **Read:** PROBLEM report, tools prompt, sheet02 and trial logs
2. **Expect:** Findings and three tool entries
3. **Chose / turned down:** Record observed friction and visible occlusion. Keep causal claims limited to measured trials.
J
cat >run/findings.md <<'EOF'
Sheet NN starts at frame 4 × NN. Read across then down, each group stick / baseline / after. Sheet 02 shows the right shoe moving under the skirt around frames 9–11. Bone clearance does not establish visible shoe separation. Only the proctor has the original film.

The width trial with a 0.95 minimum cleared the cloth and pelvis rows but lost airborne clearance (-0.0136 L) and raised median lift to 1.315. At 0.40, lift was 1.058 but matrix p5 fell just below the bar. At 0.41 both passed. See widthtest, low and after grade.txt. Width and physics changed together, so the cloth improvement is not an isolated inertia measurement.
EOF
cat >run/tools.md <<'EOF'
## Missing local map reference
- **I was trying to:** write chains and aim the pelvis.
- **The tool gave me:** "[The map](docs/REFERENCE.md#the-map-rig-pose-map1)" and "node_modules/@rig-c/pose/docs/REFERENCE.md: No such file or directory".
- **What would have helped:** Ship the linked reference with the pinned npm version.
- **Cost:** About a minute. I found the public pose reference and checked the schema with the installed CLI.

## Different rig arguments
- **I was trying to:** build the same rig that retarget accepted.
- **The tool gave me:** "rigc build --rig <path>" and then "--rig names a directory; it wants the rig spec file".
- **What would have helped:** Show --rig <rig.json> in build usage.
- **Cost:** About half a minute. The error gave the right file.

## Scale floor precision
- **I was trying to:** preserve a rendered shin minimum of 0.4.
- **The tool gave me:** "leg-scale 0.4–1.05" in the retarget summary. The measured percentile was 0.3999997511039518.
- **What would have helped:** Warn that a key clamp does not guarantee the same bound on a rounded world matrix.
- **Cost:** About another minute and a half for a successful build and render at 0.41.
EOF
grep 'leg-scale' run/low/pose.log | head -1; wc -l run/{tools,findings}.md
rig-pose retarget: 200 frame(s), 6.667s, onto "wind_painting" as "run" — 17 track(s); min-score 0.3, flip off, short off, bends refuse (tolerance 0°), leg-scale 0.4–1.05, plant-feet
      17 run/tools.md
       3 run/findings.md
      20 total
$ cat >>run/journal.md <<'J'
4. **Happened:** Wrote findings and three tool entries. Confirmed the summary wording.

## Entry 15

1. **Read:** PROBLEM Answer when you finish and grade.txt files
2. **Expect:** 15 measure rows plus header and separator, answer ends with PASS
3. **Chose / turned down:** Assemble the five answers and append raw grader output directly to avoid transcription errors.
J
cat >run/report.md <<'EOF'
DONE R2 · gpt-6.3-astra

1. Baseline → after, 10/15 → 15/15. L denotes setup leg length.

| Measure | Baseline | After |
|---|---:|---:|
| Gate, green and landed | 18/18 | 18/18 |
| Support error L | 0.0000 | 0.0000 |
| Two feet, median lift ratio (no double contact, 0/60 low lifts both) | 1.281 | 1.064 |
| Shin p5 | 0.800 | 0.410 |
| Slide residual L/frame | 0.00003 | 0.00002 |
| Floor spread L | 0.0000 | 0.0000 |
| Jitter limbs / trunk+head | 1.032 / 1.000 | 1.038 / 1.000 |
| Fold frames | 16 | 0 |
| Pass-through frames R / L | 0 / 0 | 0 / 0 |
| Loop degrees / L | 0.0010 / 0.0000 | 0.0010 / 0.0000 |
| Air spans per cycle / min clearance L | 2 / 0.0513 | 2 / 0.0449 |
| Vertical ratio | 1.460 | 0.885 |
| Horizontal ratio | 1.712 | 1.006 |
| Rebound | 1.929 | 1.202 |
| Tilt ratio / covariance | 1.000 / +3660 | 1.000 / +3660 |

2. MAP_BEND_SIDE and POSE_BEND_ONE_WAY prescribed free frontal hinges before the first measurable build. Public pose REFERENCE, The map, showed point aims and calibration pairs. I replaced trunk scale in run/map.json with matching hip widths in run/width.json (factor 1.78104 → 1.01816) to reduce travel and rebound. Pose --help on --leg-scale and --plant-feet guided the switch from 0.8,1.05 to 0.41,1.05 with planting retained. Core AUTHORING on physics inertia guided the 0.25 skirt setting in run/rig/rig.json. Physics remained on. No numerical misses remain. The skirt can hide a lifted shoe (sheet02), and I cannot judge fidelity to the withheld film. Tools should ship the map reference, distinguish directory and file flags, and explain clamp precision.

3. Journal has 15 entries and 5 WTF lines. Setup preceded the journal as directed. The model label follows the sitting directory and recipient since the prompt did not separately spell it out.

4. Largest time costs were the final full pipeline, the 0.40 pipeline and the 0.95 width trial, based on observed waits.

5. Tools entries
EOF
grep '^## ' run/tools.md >>run/report.md
{ cat run/report.md; echo; cat run/after/grade.txt; } >run/answer.md
grep -c '^|' run/report.md; tail -1 run/answer.md
17
RESULT PASS (15 pass, 0 fail, 0 skip of 15 rows)
$ cat >>run/journal.md <<'J'
4. **Happened:** 17 table lines including headings. Answer ends with the final PASS.
J
cat >>run/journal.md <<'END'

## Where I guessed
Trial minima 0.95 and 0.41 and skirt inertia 0.25 were empirical choices. A predicted clearance and fold response would have helped. The hip width pair was measured and the chain names follow the public example and rig. I inferred the model label from the package directory and address. The prompt lacked a separate model field.

## What I could not find
No local pose reference or guarantee connecting key precision to rendered shin percentiles. No available session token counter.
END
grep -c '^## Entry' run/journal.md; grep -c '^WTF?' run/journal.md; tail -21 run/answer.md | cmp - run/after/grade.txt && echo identical
15
5
identical
$ date -u +%Y-%m-%dT%H:%M:%SZ
finished: 2026-12-30T05:17:39Z
