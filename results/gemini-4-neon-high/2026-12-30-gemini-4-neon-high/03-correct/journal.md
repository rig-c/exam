# Journal

## Entry 1 (opened 2026-12-30T03:23:24Z)

1. **Read:** tasks/03-correct/TASK.md ('Given', 'Do', 'Pass lines') and tasks/03-correct/inputs/draft.json
2. **Expect:** exit 0 or 1; reveals the baseline assemble, rig, and check findings for the supplied draft.json (including uncovered_error_px, any check FAILs/WARNs, and rendered contact sheet)
3. **Chose / turned down:** Copied tasks/03-correct/inputs/draft.json unchanged to runs/2026-12-30-gemini-4-neon-high-03-correct/config.json and ran rig-parts build to diagnose every defect in the supplied draft before making any edit; turned down guessing edits from the JSON alone before running the tools
4. **Happened** (2026-12-30T03:24:36Z): exit 0; baseline draft.json passed build and check: "check: PASS; 11 of 20 bar(s) measured, 9 skipped" and "build: PASS — the packed atlas is the artifact", while bottomwear reported "drift=21999 (36.2% of core) merged=0 seam=22338".

## Entry 2 (opened 2026-12-30T03:24:47Z)

1. **Read:** node_modules/@rig-c/parts/README.md ('The loop, for an agent') and tasks/03-correct/TASK.md ('Do')
2. **Expect:** exit 0 or 1; prints LINT lines and coverage for draft.json and writes work/render/landmarks.png so we can see bone/chain placement against the painting
3. **Chose / turned down:** Run rig-parts propose --from-config on the baseline draft.json against out/ parts to inspect LINT findings and generate the landmarks overlay; turned down editing draft.json before checking both LINT and the grader
4. **Happened** (2026-12-30T03:25:08Z): exit 0; printed "wrote runs/2026-12-30-gemini-4-neon-high-03-correct/work/render/landmarks_config.png (+_head)" and "0 LINT line(s) over 8 mesh(es) and the hip".

## Entry 3 (opened 2026-12-30T03:25:17Z)

1. **Read:** tasks/03-correct/TASK.md ('Pass lines': Built, Checked, Whole <= 3500, Does not fold, Kept >= 8, Still moves >= 23 rig px)
2. **Expect:** exit 1; grade.py will pass built/checked/whole/does_not_fold/kept, but FAIL still_moves because draft.json's hairback_r and hairback_l have tiny amps [0.15, 0.35, 0.6]
3. **Chose / turned down:** Run python3 grade.py on the unmodified draft.json baseline to see which exam pass lines fail before planning corrections; turned down editing before seeing the baseline grader output
4. **Happened** (2026-12-30T03:27:00Z): WTF?: grade.py exited 0 even though one pass line failed ("FAIL  still_moves: \"the back hair travels 20.088 rig px against the head over the idle, against >= 23\"", "5 of 6 line(s)"); README.md and TASK.md did not state that grade.py exits 0 when a line fails.

## Entry 4 (opened 2026-12-30T03:27:38Z)

1. **Read:** step-1.out assemble drift message for bottomwear (21999 refused px matching legwear behind, suggesting assemble.yield_refused), out/parts/bottomwear.png showing thighs baked into the skirt, and step-3.out FAIL still_moves (20.088 < 23 rig px)
2. **Expect:** exit 0; assemble yields the ~21999 thigh pixels from bottomwear back to legwear without increasing uncovered_error_px past 3500, leaving only actual skirt art in bottomwear.png
3. **Chose / turned down:** Added assemble.yield_refused: ['bottomwear'] to clear the 21999 refused thigh pixels from bottomwear so legwear owns the thighs while the skirt hem still draws in front, and raised hairback_r/hairback_l amps from [0.15, 0.35, 0.6] to [0.6, 1.4, 2.4] so back hair travels >= 23 rig px; turned down swapping bottomwear behind legwear because the skirt front must stay over the upper thighs
4. **Happened** (2026-12-30T03:28:26Z): exit 0; printed "yielded 22013 px to top-most opaque behind holders matching the painting" and bottomwear seam dropped from 22338 to 548 (op 53234).

## Entry 5 (opened 2026-12-30T03:28:36Z)

1. **Read:** work2/rig/parts/bottomwear.png (thighs cleared by yield_refused) and README.md ('The loop, for an agent': propose --from-config)
2. **Expect:** exit 1; propose --from-config reports off-art LINT lines for skirt_r2, skirt_c2, and skirt_l2 now that the thighs were yielded out of bottomwear
3. **Chose / turned down:** Run propose --from-config against work2/rig to see which skirt chain links now sit off the real skirt art and need repositioning; turned down moving skirt coordinates by eye before measuring exact off-art LINTs
4. **Happened** (2026-12-30T03:29:03Z): exit 1; printed "LINT skirt_r2 at [347, 715] is off the art of mesh 'bottomwear'", "LINT skirt_l2 at [470, 715] is off the art of mesh 'bottomwear'", and "2 LINT line(s) over 8 mesh(es) and the hip" (skirt_c2 fell on the narrow central skirt shadow between the thighs; hairback_r/l at [0.6, 1.4, 2.4] reported zero squeeze LINT).

## Entry 6 (opened 2026-12-30T03:29:19Z)

1. **Read:** step-5.out LINT lines for skirt_r2 [347, 715] and skirt_l2 [470, 715] and work2/render/landmarks_config.png showing the cleared skirt flanks
2. **Expect:** exit 0; propose --from-config prints 0 LINT line(s) over 8 mesh(es) and the hip
3. **Chose / turned down:** Moved skirt_r onto the left skirt flank ([370,529]->[315,622]->[275,715]->tip [290,795]), skirt_l onto the right skirt flank ([454,529]->[500,622]->[530,715]->tip [515,795]), and skirt_c onto the central front pleats ([412,529]->[408,585]->[408,640]->tip [405,685]), then ran propose --from-config; turned down dropping skirt_r/l chains to keep full skirt motion
4. **Happened** (2026-12-30T03:29:39Z): exit 0; printed "0 LINT line(s) over 8 mesh(es) and the hip" and "coverage: 45 bone(s) — 37 checked and clean, 0 checked with a LINT line, 8 not checked".

## Entry 7 (opened 2026-12-30T03:29:47Z)

1. **Read:** tasks/03-correct/TASK.md ('Do', 'Pass lines') and step-6.out (0 LINT lines)
2. **Expect:** exit 0; rig-parts build passes assemble, rig, and check with build: PASS, check: PASS, no folds, and TEXTURE_STRETCH within ceiling after yield_refused, skirt chain repositioning, and raised hairback amps
3. **Chose / turned down:** Run rig-parts build on the corrected config.json into out2/ to verify all check bars and inspect the rendered contact sheet before grading; turned down skipping straight to grade.py so we can inspect contact.png and check.json directly
4. **Happened** (2026-12-30T03:31:09Z): exit 0; printed "check: PASS; 11 of 20 bar(s) measured, 9 skipped" and "build: PASS — the packed atlas is the artifact" with bottomwear seam=548 and page opaque 41.6%.

## Entry 8 (opened 2026-12-30T03:31:18Z)

1. **Read:** tasks/03-correct/TASK.md ('Pass lines') and step-7.out (build: PASS, check: PASS, TEXTURE_STRETCH 1.126)
2. **Expect:** exit 0; grade.py passes all 6 lines (built, checked, whole <= 3500, does_not_fold, kept >= 8, still_moves >= 23 rig px)
3. **Chose / turned down:** Run python3 grade.py on the corrected Task 03 config.json after verifying 0 LINT and clean build/check; turned down further tuning before checking the independent still_moves reading
4. **Happened** (2026-12-30T03:32:24Z): exit 0; grade.py passed 6 of 6 lines: "PASS  still_moves: \"the back hair travels 45.881 rig px against the head over the idle, against >= 23\"", "PASS  kept: \"8 mesh(es) deformed against >= 8\"", "PASS  whole: \"uncovered_error_px 1726 against <= 3500\"", and "6 of 6 line(s)".

## At the end (2026-12-30T03:32:33Z)

- **Where I guessed:** Repositioned coordinates for skirt_r, skirt_c, and skirt_l were read visually from work2/render/landmarks_config.png over the cleared bottomwear silhouette, and hairback_r/l amps [0.6, 1.4, 2.4] were restored from the proposer's standard back-hair amplitude scale.
- **What I could not find:** grade.py's exit code on FAIL lines was not documented in README.md or TASK.md (it exited 0 even on 5 of 6 lines), and assemble's drift message was informational-only so a seated thigh-baked-into-skirt defect passed build/check silently until inspected visually and via the drift log.
