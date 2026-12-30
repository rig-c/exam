# Tools feedback — R3 (dance), gemini-helium-high

## `docs/REFERENCE.md` is missing from `@rig-c/pose` npm package
- **I was trying to:** Look up the exact `rig-pose-map/1` schema, especially the `face` slider block and `translate.scale` rules.
- **The tool gave me:** `node_modules/@rig-c/pose/README.md` links to `[docs/REFERENCE.md](docs/REFERENCE.md)`, and `skills/rig-pose/SKILL.md` notes "`docs/` and `RELEASING.md` live in the GitHub repository and are not packed into `node_modules/@rig-c/pose`". No local `docs/` directory existed.
- **What would have helped:** Packing `docs/REFERENCE.md` (or a concise map-schema reference) into the npm tarball alongside `README.md` and `skills/`, just as `rig-c` and `@rig-c/parts` pack their `docs/`.
- **Cost:** ~2 minutes to locate and fetch the `v1.7.0` tag's `REFERENCE.md` from GitHub; got there cleanly.

## No warning for detached/pre-split shin attachment offsets
- **I was trying to:** Verify that the rig's leg art moved properly with `leg_r1` and `leg_l1` after `retarget` passed 14/14.
- **The tool gave me:** `rigc build` reported green (`53 assertions: 24 measured (24 passed, 0 failed)`), `rigc render --pass-through` reported `0 of 313 frames` on all four pairs, and `rig-pose retarget` printed no warning about `shin_r` (`local y: +47.33`) and `shin_l` (`local y: -48.60`) both sitting at `worldX = 0.0` (the pre-split `shins.png` centre).
- **What would have helped:** A diagnostic check in `rigc build` or `rigc inspect` flagging region attachments whose perpendicular offset from their parent bone exceeds a fraction of the bone/image width, or whose setup world centres overlap another limb's bone.
- **Cost:** ~4 minutes to spot visually in `run/evidence/f0153`, `f0219`, `f0251`, match `shin_r.png`/`shin_l.png` back into `shins.png`, and rebuild; fixed cleanly.

## `--stance` example value vs. median-vs-p95 leg-length units
- **I was trying to:** Choose a `--stance` value that pins two-foot frames (`≤ 0.02 Ls`) without planting lifted frames (`> 0.04 Ls`).
- **The tool gave me:** `rig-pose retarget --help` gave `default: off; 0.07 is the card's` and explained that `--stance` uses FEET's median hip → ankle leg length rather than `LEG-SCALE`'s 95th-percentile straight length; on this clip, `0.07` median legs = `42.8 px` = `0.059 Ls`, which exceeds the clip's maximum ankle separation (`0.058 Ls`).
- **What would have helped:** Printing the clip's ankle-height-difference distribution (and the equivalent value in both median-leg and p95-leg units) on the `FEET` summary line even before `--stance` is passed, so the user does not have to compute the unit conversion separately.
- **Cost:** ~2 minutes of Python inspection to convert `0.02 Ls` / `0.04 Ls` into median-leg units (`0.0237`–`0.0473`) and pick `0.035`; worked on the first try.

## `rigc inspect --at` defaults to 12 fps even for 24 fps renders
- **I was trying to:** Inspect frame 219 (`t = 9.125s`) of the `dance` animation rendered at 24 fps.
- **The tool gave me:** `rigc inspect: --at 9.125 is not on the 12 fps frame grid render draws "dance" on: the frames either side are 109 (9.0833s) and 110 (9.1667s). Name one of them, or pass --fps for another grid`.
- **What would have helped:** Clearer mention in `rigc inspect --help` or auto-matching the existing render's fps (or accepting a `--frame 219` flag alongside `--at`).
- **Cost:** < 1 minute (the error message was clear and re-running with `--fps 24` worked immediately).
