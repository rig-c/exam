# R3 dance — gpt-6.3-astra

## 1. Before → after (10/14 → 14/14)

|Measure|Before|After|
|---|---|---|
|Gate|green 20/20|green 20/20|
|Support max error L|0.0557|0.0000|
|Two feet max gap L / missed lifts / min lift L / median ratio|0.0715 / 35 of 35 / -0.0068 / -0.123|0.0000 / 0 of 35 / 0.0391 / 0.934|
|Shin p05|1.000|0.757|
|Slide L/frame|0.00003|0.00002|
|Floor spread L|0.0065|0.0000|
|Jitter limbs / axial ×|1.000 / 1.072|0.989 / 1.072|
|Folds frames|0|0|
|Pass-through frames each of four pairs|0|0|
|Airborne spans / bad frames / min peak L|3 / 0 / 0.0576|3 / 0 / 0.0504|
|Hip vertical ratio|0.264|1.049|
|Hip horizontal ratio|1.072|1.041|
|Rebound ratio|1.897|1.303|
|Tilt range / ratio / covariance|54.769° / 1.000 / +4.36e4|54.769° / 1.000 / +4.36e4|

## 2. Fixes and sources

The pose README retarget section and linked public docs/REFERENCE.md “The map” informed seven chains, hip translation, eye-line head rotation and yaw/pitch sliders. Both runs use --plant-feet. From --help and “The legs” I enclosed the reported segment ratios (0.6834–1.0977) with --leg-scale 0.68,1.10 and chose --stance 0.03 in median-leg units between contact and lift. This restored support, vertical range and rebound. Lift still measured 0.590. Geometry and rig.json showed an 8.6-unit setup offset between thigh roots. Setting both local y values to their mean 0.1 in run/rig/rig.json restored lift to 0.934 without editing keys or physics. Camera matches all 313 times.

No measured miss remains. SCALE-PAIR WARN reports 35.68% hip-width variation. I retained the corresponding hip pair because both travel ratios pass. The tools should report source versus posed lift ratios alongside LIFT and ship the linked map reference. Visual equivalence to original footage is unverified.
