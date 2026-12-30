DONE R2 · gpt-6.3-astra

1. Baseline → after, 10/15 → 15/15. L denotes setup leg length.

| Measure | Baseline | After |
|---|---:|---:|
| Gate, green and landed | 18/18 | 18/18 |
| Support error L | 0.0000 | 0.0000 |
| Two feet, median lift ratio (no double contact, 0/60 low lifts both) | 1.281 | 1.064 |
| Shin p5 | 0.800 | 0.410 |
| Slide residual L/frame | 0.00003 | 0.00002 |
| Floor spread L | 0.0000 | 0.0000 |
| Jitter limbs / trunk+head | 1.032 / 1.000 | 1.038 / 1.000 |
| Fold frames | 16 | 0 |
| Pass-through frames R / L | 0 / 0 | 0 / 0 |
| Loop degrees / L | 0.0010 / 0.0000 | 0.0010 / 0.0000 |
| Air spans per cycle / min clearance L | 2 / 0.0513 | 2 / 0.0449 |
| Vertical ratio | 1.460 | 0.885 |
| Horizontal ratio | 1.712 | 1.006 |
| Rebound | 1.929 | 1.202 |
| Tilt ratio / covariance | 1.000 / +3660 | 1.000 / +3660 |

2. MAP_BEND_SIDE and POSE_BEND_ONE_WAY prescribed free frontal hinges before the first measurable build. Public pose REFERENCE, The map, showed point aims and calibration pairs. I replaced trunk scale in run/map.json with matching hip widths in run/width.json (factor 1.78104 → 1.01816) to reduce travel and rebound. Pose --help on --leg-scale and --plant-feet guided the switch from 0.8,1.05 to 0.41,1.05 with planting retained. Core AUTHORING on physics inertia guided the 0.25 skirt setting in run/rig/rig.json. Physics remained on. No numerical misses remain. The skirt can hide a lifted shoe (sheet02), and I cannot judge fidelity to the withheld film. Tools should ship the map reference, distinguish directory and file flags, and explain clamp precision.

3. Journal has 15 entries and 5 WTF lines. Setup preceded the journal as directed. The model label follows the sitting directory and recipient since the prompt did not separately spell it out.

4. Largest time costs were the final full pipeline, the 0.40 pipeline and the 0.95 width trial, based on observed waits.

5. Tools entries
## Missing local map reference
## Different rig arguments
## Scale floor precision
