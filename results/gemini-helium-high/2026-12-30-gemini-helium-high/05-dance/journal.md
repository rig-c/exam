# Journal

## Entry 1 (opened 2026-12-30T03:59:12Z)

1. **Read:** tasks/05-dance/TASK.md, fixtures/mannequin/README.md (The joints, Planted-leg reach, Signs), and fixtures/mannequin/config.json
2. **Expect:** exit 0; grade.py evaluates Task 01's 4 lines plus dance_as_timed (4.0 s), closes (<= 0.5 px), both_hands (>= 100 px), whole_body (>= 15 px), on_its_feet (<= 6 px), keeps_time (>= 0.5), and dance_does_not_fold
3. **Chose / turned down:** Copy fixtures/mannequin/config.json unchanged except motion.animations_from='dance.json'; author a 4.0 s (120 BPM) 2-beat-symmetric dance keeping hip y in [-36, -8] and x in [-22, 22] (verified IK margin >= 6.607 rig px across all 97 frames), elbow bends strictly inward within [-36, 36] deg (inside [-45, 45]), wrist follow-through within [-24, 24] deg, chest/neck/head counter-groove, and fixed ankle IK targets
4. **Happened** (2026-12-30T04:03:42Z): WTF?: expected on_her_feet to pass because IK reach margin was >= 6.607 rig px, but grade.py printed FAIL on_her_feet: "the end of a leg (`shin_l`, `shin_r`) gets 6.1 rig px from where it meets `foot_l`, `foot_r`, against <= 6.0" (10 of 11 line(s); keeps_time hit 1.0, both_hands 238.8/242.7, whole_body 48.1, closes 0.0) because shin tilt rotates its bottom-4% vertex average relative to the level foot vertex even while the ankle IK target stays fixed.

## Entry 2 (opened 2026-12-30T04:03:54Z)

1. **Read:** Step 1 WTF output (on_her_feet 6.1 rig px vs <= 6.0) and fixtures/mannequin/README.md (What the ankle line reads)
2. **Expect:** exit 0; grade.py prints 11 of 11 line(s) PASS (3 skipped), with on_her_feet <= 6.0 rig px, whole_body >= 15.0, both_hands >= 100.0, and keeps_time >= 0.5
3. **Chose / turned down:** Reduced hip sway from [-22, 22] to [-15, 15] and hip dip from [-36, -8] to [-24, -5] (verified IK reach margin >= 4.092 rig px) to lessen shin tilt relative to the level foot vertices; kept all arm, hand, chest, neck, and head tracks and 2-beat timing unchanged
4. **Happened** (2026-12-30T04:07:21Z): exit 0; printed "11 of 11 line(s), 3 skipped", PASS on_her_feet (4.93 rig px against <= 6.0), PASS keeps_time (1.0 against >= 0.5), PASS both_hands (238.8 and 242.7), PASS whole_body (39.0), PASS closes (0.0), PASS dance_does_not_fold: [].

## At the end (2026-12-30T04:07:27Z)

- **Where I guessed:** Dance choreography angles (shoulders -28/+16, elbows +12..+36 / -12..-36, wrists -24..+24, chest rotate +/-7 and translatey +/-3, neck +/-4, head +/-9, hip x +/-15 and y -24..-5) were authored for 120 BPM musicality and human joint limits; the first hip range (x +/-22, y -36..-8) failed on_her_feet at 6.1 rig px and was reduced to x +/-15, y -24..-5 (4.93 rig px).
- **What I could not find:** fixtures/mannequin/README.md explains that on_her_feet reads shin bottom-4% vertices against the level foot vertex, not the IK target, but gives no angle/hip-dip estimate for staying inside 6.0 rig px; only running grade.py revealed 6.1 rig px at hip y=-36, x=+/-22.
