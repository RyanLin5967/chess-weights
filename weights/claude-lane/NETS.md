# Claude lane nets (2026-11-29), WSP: exact solves only, no gradients

| net | sha256 (unzipped, first 16) | engine | how built | measured |
|---|---|---|---|---|
| b2run2.packed.nnue | 364b752f7fad9a1d | packed L1=128 (Codex's packed build) | parent window-256 net + exact per-stack ridge readouts (9.1M positions), integer-rounded | static holdout R2 0.812 (parent 0.778); run1 sibling vs parent: -3.5 +/- 18.7 Elo, 400 games 10+0.1 |
| quad128.packed.nnue | 25de5917f11e7c70 | packed L1=256 | + 64 new FT pairs compiled from an exact quadratic correction (eigenterms), readouts re-solved; exactness 75/75 | static R2 0.816; interim vs b2run2 -19 [-58, +20] (148 games), vs official -384 [-459, -328] (167 games), 10+0.1, development book |

Neither beats the parent in games. Diagnosis: static R2 on raw scores does not track Elo; error on near-equal positions does
(parent 203, these ~230, official 126). Unzip with gunzip; load with EvalFile on the matching engine build.
