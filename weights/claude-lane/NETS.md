# Claude lane nets (2026-11-29), WSP: exact solves only, no gradients

| net | sha256 (unzipped, first 16) | engine | how built | measured |
|---|---|---|---|---|
| b2run2.packed.nnue | 364b752f7fad9a1d | packed L1=128 (Codex's packed build) | parent window-256 net + exact per-stack ridge readouts (9.1M positions), integer-rounded | static holdout R2 0.812 (parent 0.778); run1 sibling vs parent: -3.5 +/- 18.7 Elo, 400 games 10+0.1 |
| quad128.packed.nnue | 25de5917f11e7c70 | packed L1=256 | + 64 new FT pairs compiled from an exact quadratic correction (eigenterms), readouts re-solved; exactness 75/75 | static R2 0.816; interim vs b2run2 -19 [-58, +20] (148 games), vs official -384 [-459, -328] (167 games), 10+0.1, development book |
| repair2_avg5.packed.nnue (added 2026-11-30) | 327f915e2d1ffc0f | packed L1=128 (base_c1 build) | average of 5 all-layer stream snapshots + exact repair (deep pass C53/C59), WSP only | vs OFFICIAL Stockfish (nn-684d0e60e71d, official-pgo): -324.5 +/- 26.6 Elo, 400 games 10+0.1, development book, no draw adjudication (= ~3375 if official is taken as ~3700, an approximate anchor, not a measured rating); vs parent +122.0 +/- 22.8 (400 g). Best measured WSP net; still well below official |

b2run2 and quad128 do not beat the parent in games. Diagnosis: static R2 on raw scores does not track Elo; error on near-equal positions does
(parent 203, these ~230, official 126). Unzip with gunzip; load with EvalFile on the matching engine build.
