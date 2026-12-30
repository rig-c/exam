## `mesh-stats` refuses `work/rig` created before `propose` added `motion_seams`
- **I was trying to:** dry-run triangle counts for a new `bust` contour region in Task 04 using the assembled `work/rig` directory from Task 01.
- **The tool gave me:** `FAIL  ASSEMBLY_CONFIG_STALE: runs/2026-12-30-gemini-helium-high-04-soft/config.json — assembly config changed at config.motion_seams; re-run assemble from the current config (see rig-parts guide ASSEMBLY_CONFIG_STALE)`
- **What would have helped:** Either ignore `motion_seams` in `mesh-stats`'s staleness check when it does not affect part PNGs/bounds, or add one sentence in `AUTHORING.md` (*Recipe: a soft region driven by physics*) noting that `work/rig` from before `propose` is rejected by `mesh-stats` once `motion_seams` is copied into `config.json` (and that the `build` output directory should be used instead).
- **Cost:** ~1 minute (one failed `mesh-stats` call before switching to Task 01's `build` output). Got there in the end.

## `build --out out` vs `assemble --out work` place `parts.json` at different depths
- **I was trying to:** pass the up-to-date assembled parts from Task 01's `build` output to `rig-parts mesh-stats --parts`.
- **The tool gave me:** `FAIL  PARTS_FILE_PRESENT: runs/2026-12-30-gemini-helium-high-01-build/out/rig/parts.json — no such file; --parts names the directory holding parts.json and parts/ (work/rig from assemble --out work, or out from build --out out) (see rig-parts guide PARTS_FILE_PRESENT)`
- **What would have helped:** Having the error message itself is clear, so the fix cost very little; what caused the slip was reading `out/rig/mesh_report.json` and `work/rig` in the same paragraph of `AUTHORING.md` (*Choose region spacing against the triangle budget*). A quick note or accepting `out/rig` / warning when `../parts.json` exists would prevent the round trip.
- **Cost:** < 1 minute (one extra `mesh-stats` call). Got there in the end.

## Named animations are not checked for seam openings by `rig-parts check`
- **I was trying to:** verify that our Task 02 `greet` animation (`chest` rotate +3/-2 deg, translatey -6 px, `head` rotate +9/-7 deg, no limb keyed) kept all part seams closed.
- **The tool gave me:** `rig-parts build` / `check` exited 0 with `check: PASS` and checked `greet` only for folds (`ANIMATIONS_DO_NOT_FOLD`), printing `[check]   beside the idle: 1 animation(s), greet — built and gated by rigc with the rig; ANIMATIONS_DO_NOT_FOLD reads each for folds, every other bar here reads the idle`. The `topwear|handwear_l` seam opening (2 frames, max 14 px) only appeared when running `grade.py`.
- **What would have helped:** A CLI option (or summary line) in `rig-parts check` that runs `rigc render --seam` over named animations in `motion.animations_from`, and a note in `AUTHORING.md` (*Recipe: expressions and other named animations*) warning that leaning/lowering `chest` on a `contour` `topwear` weighted to `chest`+`hip` can open the `topwear|handwear_l` seam even when no limb is keyed.
- **Cost:** ~2 minutes (one extra `grade.py` rebuild/re-grade after removing `chest` motion from `greet`). Got there in the end.

## `propose --from-config` passes silently over a 21,971 px `bottomwear` drift body until `yield_refused` is enabled
- **I was trying to:** validate Task 03's supplied `draft.json` and catch structural/rigging problems using `rig-parts propose --from-config`.
- **The tool gave me:** `0 LINT line(s) over 8 mesh(es) and the hip` before `assemble.yield_refused` was set. Only `assemble`'s `drift:` output (`"bottomwear" refuses 21999 px of full:bottomwear ... in a body of 21971 px at 298,653 215x153 ... matching "legwear" (21839 px at alpha >= 250, drawn behind "bottomwear")`) revealed the problem, and only after adding `assemble.yield_refused: ["bottomwear"]` did `propose --from-config` emit `LINT skirt_r2 at [347, 715] is off the art of mesh 'bottomwear'` and `LINT skirt_l2 at [470, 715] is off the art of mesh 'bottomwear'`.
- **What would have helped:** Have `propose --from-config` repeat or summarize large `drift:` bodies recorded in `parts.json` (e.g., as a `LINT` or `WARN` line), since bone placement checks depend on whether the part actually owns the pixels under a chain.
- **Cost:** ~2 minutes (extra `assemble` + `propose --from-config` cycle and visual inspection of `bottomwear.png` and `landmarks_config.png`). Got there in the end.
