# What the tools were missing

## `rig-parts` README and SKILL loop snippets omit `--no-bust`
- **I was trying to:** Run `rig-parts propose` on a standing figure (Task 01) that does not need a bust soft region.
- **The tool gave me:** `node_modules/@rig-c/parts/README.md` ("The loop, for an agent") and `node_modules/@rig-c/parts/skills/rig-parts/SKILL.md` ("The loop", step 5) both show only `rig-parts propose --parts work/rig --bust-landmarks bust-landmarks.json --source painting.png --out work` without mentioning `--no-bust <reason>`.
- **What would have helped:** Writing `(--bust-landmarks bust-landmarks.json | --no-bust "<reason>")` in the README and SKILL.md loop examples (matching `rig-parts --help`) so an agent building a rig without a bust soft region knows immediately how to omit it.
- **Cost:** ~1 minute checking `rig-parts guide §4.4` and `rig-parts --help`; got there cleanly.

## No single-command help for `rig-parts` subcommands (unlike `rigc help <command>`)
- **I was trying to:** Read the exact flags for `rig-parts propose` without dumping the entire CLI reference.
- **The tool gave me:** `rig-parts guide §4.4 | grep -A 60 "rig-parts propose"` printed nothing, and `rig-parts --help` dumped ~82 KB of combined help text across every subcommand.
- **What would have helped:** A `rig-parts help <command>` subcommand (parallel to `rigc help <command>`) or `rig-parts <command> --help` printing only that subcommand's usage and flags.
- **Cost:** ~1 minute grepping `rig-parts --help`; got there cleanly.

## Large cross-part `drift:` repaint stays informational-only while `build` and `check` pass silently
- **I was trying to:** Diagnose defects in Task 03's supplied seated draft when `rig-parts build` exited 0 and `check` printed `check: PASS; 11 of 20 bar(s) measured`.
- **The tool gave me:** In `assemble` stdout (middle of a ~127 KB build log), `drift: "bottomwear" refuses 21999 px of full:bottomwear (its colour more than 90 off the painting, max channel), in a body of 21971 px at 298,653 215x153 ... the painting is within 90 of "legwear" (21839 px at alpha >= 250, drawn behind "bottomwear"); informational: no gate reads this. ... set assemble.yield_refused: true to yield original refused front pixels...`. Both thighs were baked into `bottomwear.png` (`seam=22338`), and `propose --from-config` reported `0 LINT` on the skirt chains over those thighs until `assemble.yield_refused: ["bottomwear"]` cleared them.
- **What would have helped:** Surfacing large refused-drift bodies (e.g., `> 1000 px` where a behind holder matches the painting, or where `seam=` repaints a large share of a part's visible area) in `check`'s summary / `check.json` alongside `RECOMPOSITE_HOLES`, so an agent that cannot see `parts/*.png` does not miss a major cross-part repaint buried in build stdout.
- **Cost:** ~4 minutes inspecting `.journal/step-1.out`, `out/parts/bottomwear.png`, `out/parts/legwear.png`, re-assembling with `yield_refused`, and moving the skirt chains off the cleared thigh area; got there cleanly.

## Hundreds of 1-px `PART_SUPPORT_REPORT` lines flood `rig-parts build` stdout
- **I was trying to:** Read the `[assemble]` summary (`recomposite vs source`, `drift:`) and `[check]` judgement lines (`TEXTURE_STRETCH`, `TIP_OVER_ROOT`, `CHAIN_LAG`) directly from `rig-parts build` output.
- **The tool gave me:** Every `rig-parts build` run printed ~75–129 KB of output, with the tail dominated by hundreds of `[check]   PART_SUPPORT_REPORT: unowned box [x,y,1,1], area 1 px` lines, truncating the middle of the build output where `[assemble]` and the `[check]` bars appeared.
- **What would have helped:** Printing a compact summary for `PART_SUPPORT_REPORT` in stdout (total count, total area, and the largest 5 boxes — the same pattern `uncovered holes (8-connected): ..., the largest 5 listed` already uses) while keeping the exhaustive box list in `check.json`.
- **Cost:** ~2 minutes across Tasks 01 and 03 grepping `.journal/step-*.out` to read the truncated summary lines; got there cleanly.
