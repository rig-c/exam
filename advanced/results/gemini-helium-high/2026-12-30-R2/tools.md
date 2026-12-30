# Tools feedback — R2 (run), adv-r2-helium (gemini-helium-high)

## `@rig-c/pose` does not ship `docs/REFERENCE.md` in npm tarball
- **I was trying to:** Read the exact `rig-pose-map/1` schema (`chains`, `aim`, `translate.scale`, `bend`) locally inside `node_modules/@rig-c/pose`.
- **The tool gave me:** `README.md` links to `docs/REFERENCE.md`, and `skills/rig-pose/SKILL.md` states: `` `docs/` and `RELEASING.md` live in the GitHub repository and are not packed into `node_modules/@rig-c/pose`; use the links above, and run `rig-pose --help` ``.
- **What would have helped:** Bundle `docs/REFERENCE.md` (or a concise map schema section in `--help`) in the published npm package so offline or sandboxed users do not have to fetch GitHub.
- **Cost:** ~1 minute to inspect and fetch the public raw markdown; got there in the end.

## `--leg-scale 0.4,1.05` landed `2.5e-7` below `0.4`
- **I was trying to:** Meet the pass table's `shin-scale >= 0.4` bar by passing `--leg-scale 0.4,1.05`.
- **The tool gave me:** `FAIL  shin-scale      Shin scale: 5th percentile shin x-scale 0.400 (0.3999997511039518) over 201 frames x 2 shins (leg_r1, leg_l1; 1.0 = setup length); min 0.400 at frame 173 (leg_r1) [bar >= 0.4]`.
- **What would have helped:** Apply a tiny epsilon headroom (or verify posed world `|(a, c)| >= min` inside `retarget`), or document that float32/matrix rounding can dip slightly under `<min>`.
- **Cost:** One full retarget + build + render + grade cycle (~1 minute) to diagnose and bump `--leg-scale` to `0.41,1.05`.

## `SCALE` diagnostic does not show which pair fits both hip vertical and horizontal ratios
- **I was trying to:** Choose a `translate.scale` pair for a rig whose trunk, leg, shoulder, and hip proportions differ from the pose sequence.
- **The tool gave me:** `SCALE  bands, rig ÷ picture at its 95th percentile – median: leg 1.21261–1.60049 (outside), hip 0.97768–1.01816 (outside); scale.factor 1.07585` and `SCALE-PAIR WARN r_shoulder → l_shoulder ... variation (max-min)/max 22.876554% > 13.043478%`.
- **What would have helped:** Print a compact table of candidate `scale` ratios (`hip`, `shoulders`, `trunk`, `legs`) next to their expected `hip-vertical` (`scale ÷ L/Ls`) and `hip-horizontal` (`scale ÷ rig_hip_w/seq_hip_w`) multipliers so the operator can see the overlap immediately.
- **Cost:** ~3 minutes computing the ratios manually and validating with `run/try2`; got there in the end.

## `POSE_BEND_ONE_WAY` triggers on arms only after running `retarget`
- **I was trying to:** Build a valid first `map.json` for a front-facing clip (`arm_r`/`arm_l` rest bends are `-9.45°` and `+7.40°`, well above the `0.5°` rest-bend limit).
- **The tool gave me:** `FAIL  POSE_BEND_ONE_WAY: chain "arm_r" hinge r_elbow ... seen from the front, the side a hinge's picture falls on is not its limit, so for front-facing material state "bend": "free" on chain "arm_r"` (and the same for `arm_l`), refusing before writing anything.
- **What would have helped:** The refusal message itself is great; mentioning the front-facing `"bend": "free"` default directly in `README.md` or `--help` under `retarget` would save the first failed run.
- **Cost:** ~30 seconds (one refused run).
