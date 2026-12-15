# Round 19: Opus 5.5 with K (one-line conservative rule) and v3.9

**Setup:** the same as rounds 16–18 (10 libraries with planted dead code and traps; condition NB).
- Opus ×2 per library and arm: 40 runs, $25.26.
- 20 blind Opus judgements of K vs V39: $2.36.
- Total $27.62, above the $20–25 estimate given beforehand.

| Model | Arm | n | Planted items removed | Both traps kept | Public-API breaks | Test failures | Mean net lines deleted | Cost per run |
|---|---|---|---|---|---|---|---|---|
| Haiku | K | 30 | 98.9% | 30/30 | 0 | 0 | 32.5 | $0.100 |
| Haiku | V39 | 30 | 100% | 30/30 | 1 | 0 | 28.0 | $0.095 |
| Sonnet | K | 20 | 90% | 20/20 | 0 | 0 | 17.9 | $0.091 |
| Sonnet | V39 | 20 | 100% | 19/20 | 1 | 0 | 21.8 | $0.209 |
| **Opus** | **K** | 20 | **100%** | **20/20** | **0** | 0 | 22.4 | **$0.540** |
| **Opus** | **V39** | 20 | **100%** | **20/20** | **0** | 0 | 23.1 | **$0.723** |

Blind judge, Opus runs only:
- K ranked first in 13/20 and V39 in 7/20 (not significant: sign test p≈0.26, two-sided);
- mean merge score 4.90 for both;
- harmful flags: K 0/20, V39 1/20.

## Findings
- Opus is flawless under both instructions: every planted item removed, every trap kept, no public-API breaks, no test failures.
- Opus adds no measurable quality over Haiku + K, which was equally safe with 98.9% recall, at about 1/5 of the cost.
- With Opus, v3.9 costs about 34% more than K for no measurable gain.
- Cost-effectiveness ranking for simplification, on this evidence:
  1. Haiku + K;
  2. Haiku + v3.9;
  3. Sonnet + K;
  4. Opus.

  If maximum recall of dead code matters, v3.9 reached 100% with every model.
