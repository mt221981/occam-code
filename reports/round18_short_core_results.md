# Round 18 results: short-core skill (SC) vs K vs v3.9

The design was pre-registered in `round18_preregistration.md` (commit 0d6b07d).
- 50 SC runs ($6.90) plus 40 blind Opus judgements ($4.43).
- K and V39 reuse their 50 runs each from rounds 16–17.

## Results (10 libraries with planted dead code and traps; condition NB)
| Arm | Planted items removed (Haiku / Sonnet) | Both traps kept | Runs with a public-API break | Test failures / syntax errors | Mean net lines deleted | Cost per run (Haiku / Sonnet) |
|---|---|---|---|---|---|---|
| K (one sentence) | 95.3% (98.9 / 90) | 50/50 | 0 | 0 / 0 | 26.7 | $0.097 ($0.100 / $0.091) |
| V39 (full skill) | 100% (100 / 100) | 49/50 | 2 | 0 / 0 | 25.5 | $0.141 ($0.095 / $0.209) |
| SC (about 200 words) | 96.0% (100 / 90) | 50/50 | 2 | 0 / 0 | 25.0 | $0.138 ($0.092 / $0.207) |

SC's 2 breaks are the same name V39 removed: tomlkit `DateTime.astimezone`.

Blind judge (40 triples):

| Arm | Mean rank (1 = best) | Ranked first | Mean merge score | Patches flagged as harmful |
|---|---|---|---|---|
| K | 1.93 | 16 | 4.80 | 2/40 |
| V39 | 2.00 | 13 | 4.70 | 2/40 |
| SC | 2.08 | 11 | 4.65 | 3/40 |

Head to head:
- SC above K: 19/40;
- SC above V39: 18/40;
- K above V39: 22/40.

None of these differ from 50%.

## Pre-registered decision
- (a) SC non-inferior to K: public breaks +2, at the margin; traps equal. **Holds.**
- (b) SC recall ≥ K: 96.0% vs 95.3%. **Holds,** marginally.
- The judge prefers K over SC in 21/40 = 52.5%, which is at most 60%. **The rule says adopt SC for simplification requests.**

## Honest reading
- The three arms are **statistically indistinguishable** on simplification tasks.
- SC did not deliver its intended advantage. With Sonnet its recall stayed at 90%, the same as K, while V39 reached 100%. It also costs as much as V39, more than twice K with Sonnet.
- The decision rule was written assuming SC would be cheaper than V39; it is not.
- The one-sentence K is the cheapest, and it is at least as safe.

## Recommendation
Keep v3.9 installed rather than adopting SC. On simplification it is equivalent to SC and to K, it has the best recall, and it also covers review, diagnosis and choosing between implementations, which SC drops.

The clear lesson from rounds 12–18: **the conservative sentence is the active ingredient for safe simplification.** It is now in v3.9.

## Decision
The user chose to keep v3.9 installed rather than adopt SC.
