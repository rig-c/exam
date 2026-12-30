# Journal — gpt-6.3-astra, R2, started: 2026-12-30T05:10:28Z

## Entry 1

1. **Read:** Public pose docs/REFERENCE.md The map and rig.json
2. **Expect:** Seven chains in run/map.json
3. **Chose / turned down:** Use trunk calibration as a baseline and explicit eye and hip aims. Defer width calibration until measured.
4. **Happened:** Wrote seven chains. Next prepare repeatable diagnostics.

## Entry 2

1. **Read:** PROBLEM pass table, CLI help for retarget, build, render and grade
2. **Expect:** Shell syntax OK
3. **Chose / turned down:** Script the full 30 fps pipeline to preserve stdout and physics diagnostics across trials.
4. **Happened:** bash -n returned OK. Run baseline.

## Entry 3

1. **Read:** Pose README retarget and help --plant-feet
2. **Expect:** Green gate and baseline figures with lift loss from 0.8 minimum
3. **Chose / turned down:** Start with documented scale example and plant to measure jump recognition before tuning.
WTF?: 4. **Happened:** Four refusals, nothing written. I missed that frontal hinges require explicit freedom even on the sleeves.

## Entry 4

1. **Read:** MAP_BEND_SIDE and POSE_BEND_ONE_WAY
2. **Expect:** 4 free hinges
3. **Chose / turned down:** Follow frontal advice on all four limbs. Clamping would remove observed turns.
4. **Happened:** Count was 4. Retest in a fresh directory.

## Entry 5

1. **Read:** Entry 4 and baseline plan
2. **Expect:** Green gate, 15 readings, low lift
3. **Chose / turned down:** Keep flags fixed to isolate hinge repair.
WTF?: 4. **Happened:** Green with 18 landed but build refused the directory. I assumed --rig took the same input in both CLIs.

## Entry 6

1. **Read:** rigc guide CE_COMPILE_JSON_READ_FAILED
2. **Expect:** Build line names rig.json
3. **Chose / turned down:** Correct only the build path. Preserve retarget directory.
4. **Happened:** Verified rig.json on build line. Resume baseline.

## Entry 7

1. **Read:** Entry 5 landed motion
2. **Expect:** 15 rows and lift outside band
3. **Chose / turned down:** Resume after retarget to reuse the green motion.
4. **Happened:** Baseline 10/15. Lift high at 1.281, 16 folds and excess hip ranges and rebound. Inspect scale and physics.

## Entry 8

1. **Read:** Pose reference scale pairs, measured hip width 82.69 vs 84, AUTHORING physics inertia lines 5105–6
2. **Expect:** Width map and positive reduced skirt inertia on all skirt constraints
3. **Chose / turned down:** Use corresponding hips for travel and 0.25 inertia to reduce landing shocks while keeping physics. Shoulders vary more.
WTF?: 4. **Happened:** TypeError on startsWith. I treated every constraint as a single-bone physics constraint. Directory and image link created.

## Entry 9

1. **Read:** Entry 8 TypeError and rig.json physics records
2. **Expect:** Positive number of adjusted physics constraints and both JSON files
3. **Chose / turned down:** Filter by type first and preserve other constraints.
4. **Happened:** 25 constraints matched. Both files written.

## Entry 10

1. **Read:** Baseline lift 1.281 and hip excursions, entry 9
2. **Expect:** Reduced lift, horizontal ratio near 1 and fewer folds
3. **Chose / turned down:** Raise minimum to 0.95 to lengthen the folded leg. Test width calibration and skirt together on separate diagnostics.
WTF?: 4. **Happened:** 13/15, folds cleared and horizontal 1.006 but lift rose to 1.315 and air clearance went negative. Lengthening a turned-back shin can increase lift.

## Entry 11

1. **Read:** Width trial, shin bar and pose --leg-scale
2. **Expect:** Lower lift ratio and positive air clearance
3. **Chose / turned down:** Allow foreshortening down to the shin bar, holding width and physics fixed.
WTF?: 4. **Happened:** Lift 1.058 and clearance 0.0449, but 14/15 because the rendered p5 was 0.3999997511039518. I did not allow for matrix rounding.

## Entry 12

1. **Read:** Low trial shin-scale exact value
2. **Expect:** 15/15 with p5 near 0.41
3. **Chose / turned down:** Give the scale floor 0.01 of headroom without returning to high lift.
4. **Happened:** 15/15 with p5 0.410 and lift 1.064. Prepare synchronized evidence.

## Entry 13

1. **Read:** PROBLEM Measure and ffprobe 200 frames at 30 fps
2. **Expect:** 50 sheets, four triplets each
3. **Chose / turned down:** Stack stick, baseline, after at identical indices. Keep all ten cycles for physics inspection.
4. **Happened:** 50 sheets written. Check a flight and landing transition.

## Entry 14

1. **Read:** PROBLEM report, tools prompt, sheet02 and trial logs
2. **Expect:** Findings and three tool entries
3. **Chose / turned down:** Record observed friction and visible occlusion. Keep causal claims limited to measured trials.
4. **Happened:** Wrote findings and three tool entries. Confirmed the summary wording.

## Entry 15

1. **Read:** PROBLEM Answer when you finish and grade.txt files
2. **Expect:** 15 measure rows plus header and separator, answer ends with PASS
3. **Chose / turned down:** Assemble the five answers and append raw grader output directly to avoid transcription errors.
4. **Happened:** 17 table lines including headings. Answer ends with the final PASS.

## Where I guessed
Trial minima 0.95 and 0.41 and skirt inertia 0.25 were empirical choices. A predicted clearance and fold response would have helped. The hip width pair was measured and the chain names follow the public example and rig. I inferred the model label from the package directory and address. The prompt lacked a separate model field.

## What I could not find
No local pose reference or guarantee connecting key precision to rendered shin percentiles. No available session token counter.
