# Journal — gpt-6.2-sol, R3 dance, 2026-12-30

## Entry 1

1. **Read:** PROBLEM.md, Tools, and the proctor's setup message.
2. **Expect:** npm exits 0 and installs the pinned packages with local CLI entry points.
3. **Chose / turned down:** Run npm install as requested. Use the pinned local binaries throughout.
4. **Happened:** npm exited 0. Read the installed tools to build a baseline.

## Entry 2

1. **Read:** The installed CLI launchers reported Bun was missing from PATH.
2. **Expect:** A package-local Bun install exits 0 and both pinned CLIs become runnable.
3. **Chose / turned down:** Install Bun under run/runtime to keep the system and package dependency manifest untouched.
4. **Happened:** Bun installed with exit 0. CLI version checks are in transcript.md.

## Entry 3

1. **Read:** rig-pose 1.7.0 REFERENCE.md, The map. Rig and sequence bone origins and joint distances.
2. **Expect:** Write a valid six-chain baseline map.
3. **Chose / turned down:** Use corresponding thigh-root and hip-landmark pairs to measure hip translation, free bends for front-view limbs and slider metadata for face dials.
4. **Happened:** The map contains seven chains, counting pelvis, trunk and head separately. Retarget will validate the schema.

## Entry 4

1. **Read:** rig-pose retarget --help and PROBLEM.md, Put it on.
2. **Expect:** Green retarget with report, motion and 313 camera samples.
3. **Chose / turned down:** Start with standard retarget to expose the unplanted baseline.
4. **Happened:** WTF?: exit 2. Read the named refusal in the retarget log.

## Entry 5

1. **Read:** Entry 4 retarget refused --sequence and named --pose.
2. **Expect:** Green retarget, camera and report.
3. **Chose / turned down:** Use runtime parser's named --pose spelling.
4. **Happened:** WTF?: exit 1. Inspect the retarget refusal.

## Entry 6

1. **Read:** MAP_KEYS refusals and inputs/rig/rig.json yaw and pitch slider ranges.
2. **Expect:** Map uses the parser's accepted bone/range form.
3. **Chose / turned down:** Use the dial bones and their declared limits, and let head use the available default.
4. **Happened:** Map now addresses the two dial bones directly.

## Entry 7

1. **Read:** Entry 5 parser refusals and entry 6 corrected map.
2. **Expect:** Green retarget, camera and report.
3. **Chose / turned down:** Run the baseline with the accepted map and --pose.
4. **Happened:** Emitted baseline motion and records.

## Entry 8

1. **Read:** rigc build --help and PROBLEM.md, pass table.
2. **Expect:** Exit 0 with a green gate receipt.
3. **Chose / turned down:** Build from the original rig and baseline motion.
4. **Happened:** WTF?: exit 127. Inspect build receipt.

## Entry 9

1. **Read:** Entry 8 exit 127 and command -v with the pinned executable directory on PATH.
2. **Expect:** Retarget with the installed CLI and save its receipt separately from the preliminary run.
3. **Chose / turned down:** Reset the baseline provenance. Use both package-local bin directories and a temporary directory inside run.
4. **Happened:** Pinned retarget emitted baseline motion and records.

## Entry 10

1. **Read:** rigc build --help and entry 9 pinned motion.
2. **Expect:** Exit 0 with a green gate receipt.
3. **Chose / turned down:** Build the pinned baseline with the documented local CLI.
4. **Happened:** Pinned build emitted the compiled model and receipt.

## Entry 11

1. **Read:** rigc AUTHORING render command and render --help.
2. **Expect:** Render 313 frames with physics, geometry, folds and four pass-through pairs.
3. **Chose / turned down:** Sample on the original 24 fps grid.
4. **Happened:** Physics-on render and diagnostics are on disk.

## Entry 12

1. **Read:** PROBLEM.md, Pass table and tools/grade.py --help.
2. **Expect:** Obtain all 14 rows plus the camera note.
3. **Chose / turned down:** Run the supplied grader and retain its verbatim output, with a nonzero grade status expected for the unplanted baseline.
4. **Happened:** Saved the complete baseline grade.

## Entry 13

1. **Read:** Baseline grade and rig-pose --help, --plant-feet, --stance and --leg-scale (FEET segment ranges 0.6834 to 1.0976).
2. **Expect:** Keep the green gate and recover contact and lift without clamping ordinary photographed segment lengths.
3. **Chose / turned down:** Use a 0.4–1.18 segment scale interval and stance 0.025. Baseline FEET's median leg unit is 610.85 px, so 0.025 covers the grader's 14.45 px two-foot band and stays below the 28.9 px lift boundary.
4. **Happened:** Pinned retarget emitted the planted dance. The grade will read the resulting geometry.

## Entry 14

1. **Read:** rigc build --help and entry 13 contact solve.
2. **Expect:** Exit 0 and a green gate receipt.
3. **Chose / turned down:** Independently compile the candidate for the grader.
4. **Happened:** Candidate build emitted the compiled model and receipt.

## Entry 15

1. **Read:** rigc AUTHORING render command and baseline render grid.
2. **Expect:** Render all 313 frames with physics, geometry, folds and four pass-through pairs.
3. **Chose / turned down:** Keep the same viewport and pixel scale as the baseline to compare the rig side by side.
4. **Happened:** Wrote candidate diagnostics and render. Any pinned-frame clipping is in the render log.

## Entry 16

1. **Read:** PROBLEM.md, Pass table and entry 12 baseline grade.
2. **Expect:** Measure all fourteen rows, expecting contact figures to improve.
3. **Chose / turned down:** Grade the same inputs and flags with candidate-specific files.
4. **Happened:** Saved the complete first candidate grade.

## Entry 17

1. **Read:** Candidate render named a 1.69-unit crop in forearm_r at frames 277–278 and printed both viewport fits.
2. **Expect:** Retain the first grade, and re-render all 313 frames in a viewport containing both fitted boxes with no slot cropping.
3. **Chose / turned down:** Use the union of the measured baseline and candidate boxes with padding. Keep motion, build, pose rate and physics settings fixed.
4. **Happened:** The final full-sequence render completed with no outside-slot diagnostic.

## Entry 18

1. **Read:** Entry 16: 14/14. Entry 17: changed framing only.
2. **Expect:** Grade exit 0; all fourteen decisions and figures equal the already passing grade.
3. **Chose / turned down:** Run the proctor grader again against the final deliverable's actual diagnostics.
4. **Happened:** Final grade passed 14/14, byte-identical to the first planted grade.

## Entry 19

1. **Read:** rigc AUTHORING render --frames-at and final union viewport.
2. **Expect:** Re-render eight baseline samples on the exact final grid.
3. **Chose / turned down:** Keep baseline geometry from entry 11. Use a visual subset at the common viewport for the evidence panels.
4. **Happened:** Baseline visual samples share the final render grid.

## Entry 20

1. **Read:** PROBLEM.md, Measure. ffprobe verified a 313-frame, 24 fps stick video.
2. **Expect:** Eight PNGs, each with the exact-index stick, baseline, and final render in three columns.
3. **Chose / turned down:** Choose the opening and support switch, all three flights, the worst double-support deviation, the minimum graded lift, and the baseline's lowest lifted-foot frame.
4. **Happened:** Created eight exact-frame, three-column PNGs.

## Entry 21

1. **Read:** PROBLEM.md, hand-in. Final grader, render logs, and visual checks of frames 90 and 278.
2. **Expect:** Write the report, findings, tool notes and evidence index. Verify all eight PNGs plus camera times and input provenance.
3. **Chose / turned down:** Use the actual before and after grader outputs and retained render receipts.
4. **Happened:** Report and findings written. The hand-in verification passed.

## Entry 22

1. **Read:** PROBLEM.md, Answer when you finish, and final artifact verification.
2. **Expect:** Write the five answers with the final grader output verbatim.
3. **Chose / turned down:** Build the hand-in from the before/after table, the actual journal counts and the unchanged grader receipt.
4. **Happened:** Wrote the five answers and attached the grader receipt verbatim.

## At the end

- **Where I guessed:** The 0.4–1.18 range is an authored starting clamp, guided by the reported segment ranges. The 0.025 stance was a measured unit conversion rounded up from the 0.0237 allowance. The common viewport adds a small margin to the measured union. I chose representative frame indices from the reported supports, lift extrema and jumps. Entry 3 predicted six chains and wrote seven, since pelvis, trunk and head were each mapped. I recorded the actual count there but missed the required WTF marker for that discrepancy.
- **What I could not find:** The installed package omitted its linked map reference. The reference was accessible at the public release tag. A short shared-viewport preflight was unavailable in the inspected render help. The original footage and the session token counters were unavailable.
