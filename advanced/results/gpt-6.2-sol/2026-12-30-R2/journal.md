# Journal — gpt-6.2-sol, Advanced R2 run, 2026-12-30

## Entry 1

1. **Read:** PROBLEM.md / Tools and the bridge setup message.
2. **Expect:** npm install exits 0 and installs the three pinned packages.
3. **Chose / turned down:** Use npm as requested. Leave the supplied rig and sequence untouched.
4. **Happened:** npm install exited 0. Read CLI contracts and input names next.

## Entry 2

1. **Read:** rig-c README / Bun CLI and installed launchers: "runs on Bun, which was not found on PATH".
2. **Expect:** npm installs the Bun runtime within run/runtime and its launcher prints a version.
3. **Chose / turned down:** Install Bun under the run directory. A global install would exceed the exam's write boundary.
4. **Happened:** Local Bun installation and version check exited 0. Use its bin directory for the exam CLIs.

## Entry 3

1. **Read:** @rig-c/pose README / What the rig needs and public Reference / The map; supplied rig bones and the sequence's body-18 joint names.
2. **Expect:** A map naming nine limb, torso and head targets plus the hip tilt target, resolved by the retarget CLI.
3. **Chose / turned down:** Use free hinges for this frontal footage, map toes via the existing ankle endpoints, and start with the documented trunk scale pair as the baseline to measure. Keep the eyes as a line for head roll.
4. **Happened:** Wrote the map with 11 mapped bones (eight limb bones plus hip, chest and head). Feet remain existing ankle endpoints. The retarget run will check resolution.

## Entry 4

1. **Read:** @rig-c/pose README / rig-pose retarget and installed rig-pose 1.7.0 help.
2. **Expect:** Green gate, retarget report and baseline motion under run/before.
3. **Chose / turned down:** Run the default leg behavior for a baseline before tuning stance and segment compression.
4. **Happened:** Retarget exited 0 and wrote the motion, report and gated build. Next measure the baseline.

## Entry 5

1. **Read:** PROBLEM.md / Pass table and rig-c AUTHORING §8.2, §8.3 and §8.5.
2. **Expect:** Reusable measurement script that builds, renders at the source rate with physics on, then calls the supplied grader.
3. **Chose / turned down:** Keep one exact sequence of commands for before and after. Keep each invocation's raw output and close its journal entry before the next action.
4. **Happened:** Wrote run/measure.sh with separate build, render and grading entries.

## Entry 6

1. **Read:** rig-c README / build
2. **Expect:** Exit 0 and output in run/before/build.log.
3. **Chose / turned down:** Build the same motion explicitly so the grader gets actual rigc build stdout.
4. **Happened:** Exit 0. run/before/build.log is retained.

## Entry 7

1. **Read:** rig-c AUTHORING §8.2, §8.3 and §8.5
2. **Expect:** Exit 0 and output in run/before/render.log.
3. **Chose / turned down:** Render on the pose grid with physics on and both named cloth pairs; preserve all frames.
4. **Happened:** Exit 0. run/before/render.log is retained.

## Entry 8

1. **Read:** PROBLEM.md / Pass table and tools/grade.py --cycle help
2. **Expect:** Exit 1 and output in run/before/grade.log.
3. **Chose / turned down:** Run the supplied grader against the exact retarget report, map, build and render.
4. **Happened:** Exit 1. run/before/grade.log is retained.

## Entry 9

1. **Read:** Baseline 7/15, SCALE-fit outside the leg and hip bands; @rig-c/pose Reference / The map and planted feet; installed --contact-keys help; rig-c AUTHORING §8.3 and physics mix.
2. **Expect:** A copied rig with a positive reduced skirt physics mix, a hip-width scale pair, and 40 explicit contact changes matching the printed stride.
3. **Chose / turned down:** Widen the 84-unit thigh-root span to 100 units so hip-width scale (about 1.21 world units/px) also matches the rig/sequence leg-length ratio. Set skirt physics mix to 0.45 on its own constraints to limit bending without freezing the mesh. Use the supplied contact timings over the automatic detector's early lift-off. Keep source and before artifacts untouched.
4. **Happened:** Wrote the three candidate inputs, including 40 contact changes. The physics values and scale calibration still need measurement.

## Entry 10

1. **Read:** @rig-c/pose help / --plant-feet, --stance and --leg-scale, baseline graders and the measured segment ratios in the report.
2. **Expect:** Green candidate and landed ankles with the documented 20 flight spans.
3. **Chose / turned down:** Pin contacts only on stance, use a 0.42 shin clamp with room for support stretch up to 1.20, set stance tolerance at 0.025 median leg lengths, and leave smoothing and idle overlays off.
4. **Happened:** Retarget exited 0. Check the spans and actual ankle trajectories in the grade.

## Entry 11

1. **Read:** rig-c README / build
2. **Expect:** Exit 0 and output in run/after/build.log.
3. **Chose / turned down:** Build the same motion explicitly so the grader gets actual rigc build stdout.
4. **Happened:** Exit 0. run/after/build.log is retained.

## Entry 12

1. **Read:** rig-c AUTHORING §8.2, §8.3 and §8.5
2. **Expect:** Exit 0 and output in run/after/render.log.
3. **Chose / turned down:** Render on the pose grid with physics on and both named cloth pairs; preserve all frames.
4. **Happened:** Exit 0. run/after/render.log is retained.

## Entry 13

1. **Read:** PROBLEM.md / Pass table and tools/grade.py --cycle help
2. **Expect:** Exit 1 and output in run/after/grade.log.
3. **Chose / turned down:** Run the supplied grader against the exact retarget report, map, build and render.
4. **Happened:** Exit 1. run/after/grade.log is retained.

## Entry 14

1. **Read:** run/after/grade.log and run/after/report.json / feet.supports and feet.jumps.
2. **Expect:** An alternate contact file whose support spans end immediately before the detected flights.
3. **Chose / turned down:** Move the support-to-flight boundary one frame earlier on each stride. The grader allows one frame of timing difference, and the previous run's overlap made it impossible for the supporting ankle to lift by the report's first airborne frame. Keep the successful cloth and scale changes fixed.
4. **Happened:** The first cycle now declares r at 0, flight at 3, l at 10 and flight at 13.

## Entry 15

1. **Read:** Installed retarget --contact-keys help and trial input from entry 14.
2. **Expect:** Exit 0 with matching support and airborne boundaries in the report.
3. **Chose / turned down:** Reuse the same rig and leg settings; isolate release timing.
4. **Happened:** Retarget exited 0. The first two spans are recorded in the transcript. Measure all frames next.

## Entry 16

1. **Read:** rig-c README / build
2. **Expect:** Exit 0 and output in run/trial-contact/build.log.
3. **Chose / turned down:** Build the same motion explicitly so the grader gets actual rigc build stdout.
4. **Happened:** Exit 0. run/trial-contact/build.log is retained.

## Entry 17

1. **Read:** rig-c AUTHORING §8.2, §8.3 and §8.5
2. **Expect:** Exit 0 and output in run/trial-contact/render.log.
3. **Chose / turned down:** Render on the pose grid with physics on and both named cloth pairs; preserve all frames.
4. **Happened:** Exit 0. run/trial-contact/render.log is retained.

## Entry 18

1. **Read:** PROBLEM.md / Pass table and tools/grade.py --cycle help
2. **Expect:** Exit 0 and output in run/trial-contact/grade.log.
3. **Chose / turned down:** Run the supplied grader against the exact retarget report, map, build and render.
4. **Happened:** Exit 0. run/trial-contact/grade.log is retained.

## Entry 19

1. **Read:** run/trial-contact/grade.log: "RESULT PASS (15 pass, 0 fail, 0 skip of 15 rows)".
2. **Expect:** A complete after bundle at run/after, with the same rig and the final trial's motion, build, render and raw result bytes.
3. **Chose / turned down:** Preserve the earlier 12-pass bundle and the exact trial paths referenced by the winning report. Copy the winning artifacts to the required after directory without modifying their contents.
4. **Happened:** Published the winning run into run/after and matched the rig, grader output and geometry byte for byte.

## Entry 20

1. **Read:** PROBLEM.md / Measure, baseline fold at frame 31 and the after airborne minimum at frame 199.
2. **Expect:** Ten 1152×420 PNGs with stick figure, baseline and final render at the same 30 fps frame index.
3. **Chose / turned down:** Extract only the necessary frames from the supplied stick video and use the actual rendered PNGs. Include representative ground, release, flight and landing frames plus the two diagnostic extremes. Use independent fitted rig viewports with equal panel height.
4. **Happened:** Evidence generator exited 0. Check a representative plate and verify the file sizes next.

## Entry 21

1. **Read:** Before and final grader logs, all ten comparison dimensions, the frame 7 plate, and the installed package messages used in entries 1–20.
2. **Expect:** report.md with 15 paired rows, findings.md, evidence/README.md, and three actual tool limitations in tools.md.
3. **Chose / turned down:** Report the full measurements and observed visual limits. Cite the actual installed or public package sections. Leave both failed and successful trial outputs in place.
4. **Happened:** Wrote the report, findings, evidence index and three tool feedback entries. Both raw grader outputs remain available.

## Entry 22

1. **Read:** PROBLEM.md / Pass table, and the verified winning trial now copied into run/after.
2. **Expect:** Final grader exit 0 on the canonical paths, with the exact same output as the winning trial.
3. **Chose / turned down:** Grade the published run against its copied geometry, diagnostics and map and original sequence. Record the actual UTC finish clock immediately after grading.
4. **Happened:** Exit 0, 15 passed, zero failed or skipped. Output matches the winning trial byte for byte.

## Entry 23

1. **Read:** PROBLEM.md / Answer when you finish and the verified canonical grader log.
2. **Expect:** A bridge-ready answer with the paired figures, fixes, journal counts, time costs, tool titles and verbatim grader output.
3. **Chose / turned down:** Generate the answer from the checked report and raw grader output. Keep the response in the run directory as a submission copy.
4. **Happened:** Wrote the five answers and copied the final grader output verbatim into run/answer.md.

## At the end

- **Where I guessed:** I chose the 0.45 skirt mix, 0.025 stance band, 0.42–1.20 scale limits and 420 px evidence size for this run. The 0.42 minimum gives a 0.02 margin over the required shin bar. The root width comes from the measured scale match, rounded from 100.2. The model label comes from the provisioned working directory, since no filled model name appeared in the message. None of these tuning decisions changes the grader thresholds.
- **What I could not find:** The installed README linked to a reference document it did not ship. The pinned help did not describe an overlap between explicit stance and detected flight. This session exposed no token accounting figure for the exam usage file.
