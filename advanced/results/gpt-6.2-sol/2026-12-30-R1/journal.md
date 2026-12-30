# Journal — gpt-6.2-sol, Advanced R1 walk, 2026-12-30

Clock and problem read preceded this journal. The launch directory supplies the model label.

## Entry 1

1. **Read:** PROBLEM.md, Tools.
2. **Expect:** npm installs the three pinned packages successfully.
3. **Chose / turned down:** Use npm as requested, with the existing lock and a package-local cache.
4. **Happened:** Install exited 0. Read the retarget and authoring contracts next.

## Entry 2

1. **Read:** @rig-c/pose v1.7.0 reference, Requirements. Bun is absent from PATH.
2. **Expect:** Bun 1.4.0 installs into run/runtime and reports its version.
3. **Chose / turned down:** Install the documented minimum into the run instead of changing the host runtime.
4. **Happened:** Bun installed locally. Use the local bin directory on PATH.

## Entry 3

1. **Read:** @rig-c/pose reference, The map; inputs/rig/rig.json, bones; sequence frame 0.
2. **Expect:** A six-chain body map with hip translation, eye-line head and both ankle chains.
3. **Chose / turned down:** Use the frontal hip width for the global scale and map the trunk to neck; leave pelvis rotation and toe articulation unkeyed.
4. **Happened:** Six chains written and JSON parsed. Run the baseline.

## Entry 4

1. **Read:** @rig-c/pose README, retarget.
2. **Expect:** Default retarget succeeds with green gate, motion and report.
3. **Chose / turned down:** Evaluate stock retarget keys before applying leg or physics corrections.
4. **Happened:** WTF?: Retarget exited 1. Inspect the named refusal.

## Entry 5

1. **Read:** Baseline retarget log, MAP_BEND_SIDE and POSE_BEND_ONE_WAY.
2. **Expect:** Four frontal limb chains declare free projected bend; the map still parses.
3. **Chose / turned down:** Apply the CLI's frontal-view fix to both arms and both legs without clamping detector angles to an anatomical side-view rule.
4. **Happened:** All four limb chains now explicitly use free bend. Re-run baseline.

## Entry 6

1. **Read:** @rig-c/pose README, retarget; Entry 5.
2. **Expect:** Green gate and all baseline landings within tolerance.
3. **Chose / turned down:** Change only bend declarations before re-running stock retarget.
4. **Happened:** Retarget wrote baseline motion and report. Build separately for the grader.

## Entry 7

1. **Read:** rigc README, CLI build example; PROBLEM.md, grader inputs.
2. **Expect:** Standalone build exits 0 with a gate line usable by the grader.
3. **Chose / turned down:** Build from the baseline motion and original sources; capture build stdout separately.
4. **Happened:** Standalone baseline build exited 0. Render at the source cadence.

## Entry 8

1. **Read:** rigc AUTHORING §8.2, §8.3, §8.5; PROBLEM.md, Pass table.
2. **Expect:** 224 rendered frames with geometry, folds and two pass-through readings.
3. **Chose / turned down:** Render the complete walk at 30 fps with physics on and max 420 px, sufficient for side-by-side evidence.
4. **Happened:** WTF?: The full render emitted 225 frames, including the 7.467 s endpoint, for 224 sequence poses. Preserve all rows and let the grader align the first 224.

## Entry 9

1. **Read:** PROBLEM.md, Pass table; grader --help.
2. **Expect:** Ten graded rows with no skips, including misses from the unplanted baseline.
3. **Chose / turned down:** Grade the standalone build and all 224 frames using cycle 32 and the original sequence.
4. **Happened:** Ten rows measured, with baseline misses as expected. Use the failures to choose the first candidate.

## Entry 10

1. **Read:** Baseline grader, Support foot, Two feet and Slide; @rig-c/pose reference, The legs.
2. **Expect:** Green retarget with planted support, flexible shin foreshortening and measurable swing lift.
3. **Chose / turned down:** Try 0.4–1.04 because the unbounded source segment ratios span 0.451–1.027; choose stance 0.035 below the lifted-foot threshold and keep dense keys.
4. **Happened:** Candidate gated and wrote motion and report. Standalone build next.

## Entry 11

1. **Read:** rigc README, build; protocol requiring standalone stdout.
2. **Expect:** Green standalone build for the planted candidate.
3. **Chose / turned down:** Keep original art and physics for a controlled comparison with baseline.
4. **Happened:** Standalone candidate build exited 0. Render with physics.

## Entry 12

1. **Read:** rigc AUTHORING §8.2, §8.3, §8.5 and §8.6, common viewport.
2. **Expect:** 225 rendered frames with original physics and both skirt/thigh readings.
3. **Chose / turned down:** Reuse the baseline viewport to keep the comparison at one position and scale.
4. **Happened:** WTF?: Candidate render exited 2. Read render.log.

## Entry 13

1. **Read:** Candidate render refusal, --viewport-from takes no --max; rigc AUTHORING §8.6.
2. **Expect:** 225 frames and diagnostics at 259 × 420 on the exact baseline grid.
3. **Chose / turned down:** Drop redundant --max and preserve the refusal log.
4. **Happened:** Rendered on the fixed viewport with all three diagnostics. Grade next.

## Entry 14

1. **Read:** PROBLEM.md, Pass table; baseline grade; candidate FEET and LIFT lines.
2. **Expect:** Support and floor pass; diagnose whether planted lift, slide and wrap meet the grader's units.
3. **Chose / turned down:** Keep identical grader inputs apart from the candidate artifacts.
4. **Happened:** Support and floor pass as expected. Review other rows before selecting the next correction.

## Entry 15

1. **Read:** PROBLEM.md, Measure; stick.mp4 stream probe; complete before and after grades.
2. **Expect:** Seven 892 × 420 PNGs with the stick video, baseline and candidate at identical frame indices.
3. **Chose / turned down:** Use source video frames at indices 6, 11, 19, 25, 183, 198 and 221 to show both swings, contact, baseline worst floor, cycle repeat and candidate minimum lift.
4. **Happened:** Seven comparison frames created. Check dimensions and read the panels.

## Entry 16

1. **Read:** Both grade outputs, raw retarget logs and render frame ledgers, and the frame 6 and 183 comparison plates.
2. **Expect:** Findings document links the phase evidence, states the source limits, and explains the measured change.
3. **Chose / turned down:** Record ankle evidence from the supplied stick video and geometry; omit detector-to-detector compare because there is no detector output for this render.
4. **Happened:** Findings written with seven indexed links and the ankle-only measurement scope.

## Entry 17

1. **Read:** Complete baseline and candidate grade files and both stdout gate logs.
2. **Expect:** Report includes all ten rows, the correction sources, remaining measurement limits and specific tool changes.
3. **Chose / turned down:** Carry through the grader's reported precision and label baseline and candidate denominators.
4. **Happened:** Report written with all ten rows, two denominators and the runtime and ankle-scope limits.

## Entry 18

1. **Read:** Installed README links, raw baseline render summary, and candidate viewport refusal.
2. **Expect:** Three tooling entries grounded in observed output.
3. **Chose / turned down:** Keep tooling notes about the packages; exclude the optional detector and runtime setup.
4. **Happened:** Three tooling entries written with the original message or document target.

## Entry 19

1. **Read:** PROBLEM.md, Answer when you finish; original candidate grade and evidence dimensions.
2. **Expect:** Rerunning the grader on the frozen candidate exits 0 and prints the same ten passing rows. Transcript receives the UTC finish reading.
3. **Chose / turned down:** Recheck the exact submission operands after preparing the write-up, with the original grade retained for comparison.
4. **Happened:** Final grader exited 0. Its output matches the candidate grade byte for byte. Evidence and report are ready.

## At the end

- **Where I guessed:** I selected 0.035 as a starting stance tolerance from the 0.04 lifted-foot bar and the measured near-level phase, without an authored contact track. I chose 420 pixels for readable evidence, without a prescribed raster size. The sitting's directory supplied the model label.
- **What I could not find:** The original shoot and labelled soles or toe pivots were unavailable. The installed pose package linked to a reference file absent from the tarball. I found the exact-version public reference and grounded the contact result in geometry. I had no session token counter.
- **Record note:** Entry 8 originally logged that the render completed. I corrected its outcome to call out the extra endpoint after reading the output. Its three prediction lines were written before the render.
