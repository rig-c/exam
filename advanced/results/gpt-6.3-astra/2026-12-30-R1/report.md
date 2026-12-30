DONE R1 walk — gpt-6.3-astra (from the sitting directory, no explicit model field in the delivered prompt). Solo session.

1. Before → after, 7/10 → 10/10. Distances in leg lengths unless specified.

| Row | Before | After |
|---|---|---|
| Gate, 21 measured of 53, 0 failed | green 11/11 | green 17/17 |
| Support max, 224 grounded | 0.0608 | 0.0000 |
| Two feet max over 35 / missed lifts of 168 / min lift / median ratio | 0.0074 / 168 / -0.0097 / -0.010 | 0.0000 / 0 / 0.0256 / 0.913 |
| Shin p05 / min | 1.000 / 1.000 | 0.631 / 0.451 |
| Slide max per frame, 209 steps | 0.02409 | 0.00002 |
| Floor spread, 7 cycles | 0.0000 | 0.0000 |
| Jitter limbs / trunk+head vs source | 1.000 / 1.000 | 0.988 / 1.000 |
| Fold frames, 6 meshes | 0 | 0 |
| Pass-through frames R / L | 0 / 0 | 0 / 0 |
| Loop angle / position | 0.0000° / 0.0000 | 0.0000° / 0.0000 |

2. Pose public docs/REFERENCE.md “The map” supplied the chain, aim and free bend rules. Mapped chest, eye line, both arms and legs with mid-hip translation. Fixed-length links barely lifted on frontal motion. From rig-pose --help and before/report.json feet.segments, --leg-scale 0.45,1.01 covers measured ratios 0.451–1.009. --plant-feet anchors vertical support while following in-place ankle x. --stance 0.023 gives 9.03–9.33 px using side medians, between the 8.53 px two-foot and 17.07 px lift thresholds. Kept dense keys, original physics (44 constraints), rig and map unchanged between runs. The grader removes +0.99595 units/frame closure after correction. Both use scale 1.77071.

No failed rows remain. SCALE-PAIR WARN persists (trunk span variation 13.116044% vs 13.043478%). The fixed scale passes the relative slide test but cannot certify film proportions. Frame 165 shows boot compression with a short projected shin. Ankle measurements cannot certify sole contact or toe roll. See findings.md. Render includes an endpoint at 224, handled by the grader. The CLI could show stance in both median and p95 units in summary and ship the linked map reference.

3. Six journal entries, zero WTF?: lines. Missing runtime and docs surfaced during read-only discovery.
4. Largest time costs by observation were baseline rendering including idle, corrected rendering, and resolving runtime setup including Bun installation.
5. Tools entries are “Missing map reference” and “Runtime discovery”.
