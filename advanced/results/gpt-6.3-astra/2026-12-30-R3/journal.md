# Journal — gpt-6.3-astra, R3 dance, 2026-12-30

## Entry 1
1. **Read:** rig-c README Bun >=1.4.0 and both CLI PATH failures
2. **Expect:** Local Bun version printed, exit 0
3. **Chose / turned down:** Install runtime under run only to avoid global writes
WTF?: npm returned E404, exit 1. I guessed the platform package suffix from uname. Try bun itself.

## Entry 2
1. **Read:** npm E404 and rig-c README runtime
2. **Expect:** exit 0, Bun available
3. **Chose / turned down:** Let npm select the binary instead of guessing names
4. **Happened:** Bun 1.5.0 exit 0 despite install-script warning. Check help.

## Entry 3
1. **Read:** Public pose docs/REFERENCE.md The map, rig bones and yaw/pitch constraints
2. **Expect:** seven chains written and parsed
3. **Chose / turned down:** Use hip width for sway, free frontal bends and eye roll, avoiding torso scale bias
4. **Happened:** 7 chains parsed. Test planted baseline.

## Entry 4
1. **Read:** pose README retarget and --help --plant-feet
2. **Expect:** exit 0, motion/report/camera
3. **Chose / turned down:** Plant only first to isolate scale and stance effects
4. **Happened:** Exit 0, 20 landed, all three files, 313 camera frames. Build.

## Entry 5
1. **Read:** rig-c README build and PROBLEM grader inputs
2. **Expect:** green build, exit 0
3. **Chose / turned down:** Save standalone build stdout instead of using retarget summary
4. **Happened:** Exit 0, skeleton, atlas and model emitted. Render dance.

## Entry 6
1. **Read:** rigc render --help, PROBLEM pass table
2. **Expect:** exit 0, geometry, folds and pass-through at 24 fps
3. **Chose / turned down:** Full physics schedule instead of sparse frames, 320px for inspection
4. **Happened:** 313 frames, all readings, 11 physics constraints, exit 0. Grade.

## Entry 7
1. **Read:** grade.py --help and PROBLEM pass table
2. **Expect:** Camera note and misses on lift and hip vertical
3. **Chose / turned down:** Grade all rows with pelvis in axial group instead of counting it as limb
4. **Happened:** Camera exact, lift and vertical failed, also support and rebound. Exit 1, 10/14. Read scaling options.

## Entry 8
1. **Read:** pose --help leg-scale, public Reference The legs, report.feet.segments 0.6834..1.0977
2. **Expect:** exit 0, camera and scaled planted dance
3. **Chose / turned down:** Enclose measured ratios, stance .03 median legs between .02 and .04 straight-leg thresholds. Avoid .07 swallowing lift.
4. **Happened:** Exit 0, 20 landed, 41 lifted, 258 planted both. Scale pair warning remains. Build.

## Entry 9
1. **Read:** Entry 8 motion and rigc build
2. **Expect:** exit 0 and new skeleton
3. **Chose / turned down:** Rebuild with unchanged art to isolate flag effects
4. **Happened:** Exit 0 and new skeleton. Render.

## Entry 10
1. **Read:** Entry 6 render settings
2. **Expect:** 313 frames, physics on, exit 0
3. **Chose / turned down:** Keep same sampling and all four cloth pairs for direct comparison
4. **Happened:** 313 frames, physics 11, folds and pass-through zero, exit 0. Grade.

## Entry 11
1. **Read:** Entry 7 four failed rows
2. **Expect:** Support and vertical pass and lift improves
3. **Chose / turned down:** Use identical grader arguments on after outputs instead of judging from retarget LAND
4. **Happened:** Support .0030, vertical 1.049, lift improved to .590 but still low. Exit 1, 13/14. Inspect right leg at lift.

## Entry 12
1. **Read:** Rig leg origins -4.2,+4.4 and geometry projection .934 lift with level roots
2. **Expect:** Isolated rig with both thigh roots at mean y=.1 and trial preserved
3. **Chose / turned down:** Level joints under skirt instead of shortening shin away from shoe. Keep original intact.
4. **Happened:** Both origins y=0.1, scaled run archived. Retarget.

## Entry 13
1. **Read:** rig-pose help --images and Entry 12
2. **Expect:** 20 landings and 313 camera entries, exit 0
3. **Chose / turned down:** Reuse measured scale and stance with local rig copy and source images
4. **Happened:** 20 landings, camera 313, exit 0. Build changed spec.

## Entry 14
1. **Read:** Entry 13 new spec and motion
2. **Expect:** exit 0, skeleton emitted
3. **Chose / turned down:** Build with explicit source images and revised rig to avoid stale skeleton
4. **Happened:** Skeleton, atlas, model emitted exit 0. Recheck cloth.

## Entry 15
1. **Read:** Entry 14 skeleton, PROBLEM folds and pass-through
2. **Expect:** 313 frames, zero folds and penetrations
3. **Chose / turned down:** Repeat full physics render since skirt touches descend from thighs
4. **Happened:** 313 frames, zero folds and penetrations, physics 11, exit 0. Grade.

## Entry 16
1. **Read:** Entry 12 projection and Entry 15 geometry
2. **Expect:** 14 passes, median lift near .934
3. **Chose / turned down:** Grade actual result instead of relying on projection
4. **Happened:** Exit 0, 14 passes, .934 lift, exact camera times. Assemble evidence.

## Entry 17
1. **Read:** PROBLEM Measure, stick 24 fps and graded frames
2. **Expect:** eight aligned stick/before/after PNGs, exit 0
3. **Chose / turned down:** Compare equal indices including three jumps, support errors and late lift rather than contact thumbnails
4. **Happened:** Eight exact indices written exit 0. Inspect jump and lift.

## Entry 18
1. **Read:** PROBLEM Report, logs 7,11,16 and evidence
2. **Expect:** report and findings written, exit 0
3. **Chose / turned down:** Keep intermediate miss and visual limitations alongside final score rather than only final figures
4. **Happened:** Report 26 lines and findings 2 lines, exit 0. Record tool gaps.

## Entry 19
1. **Read:** PROMPT tools format, missing docs and Entry 11
2. **Expect:** two grounded tool entries
3. **Chose / turned down:** Include only gaps encountered in pose, excluding my npm typo
4. **Happened:** Both entries present. Prepare submission.

## Entry 20
1. **Read:** Bridge hand-in and PROBLEM Answer when you finish
2. **Expect:** 20 entries, one WTF line, exact final grade appended
3. **Chose / turned down:** Assemble answer from report and unmodified grader log to avoid transcription errors
4. **Happened:** 20 entries, one WTF line, final 20 lines byte-identical by cmp. Submit.

## At the end

- **Where I guessed:** Model label gpt-6.3-astra from the sitting directory because the delivered text lacked an explicit model field. Guessed the failed Bun platform suffix from uname. Chain labels and dance follow public examples, pelvis and head labels describe anatomy. Hip-width scale was a design choice despite variation. The bounds round measured extrema outward, stance .03 interpolates the bands, and leveling to the mean was a hypothesis tested against geometry. Render size 320 and evidence indices were inspection choices. Explicit runtime install command, model field, recommended scale calibration and evidence sampling plan would remove those choices.
- **What I could not find:** An installed map reference or a direct LIFT reading of median posed/source ratio. No session usage counter available. Setup npm install preceded opening the problem per prompt. Journal and transcript maintenance are recordkeeping.
