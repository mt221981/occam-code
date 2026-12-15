# Round 17 results: v3.9 vs K (one-line conservative rule) vs no skill

The design was pre-registered in `round17_preregistration.md` (commit 56267ec).
- 90 new runs ($11.39) plus 40 blind Opus judgements ($6.45).
- N and K pool round 16 with the new replicate, giving 50 runs per arm.

## Results (condition NB; 10 libraries with planted dead code and traps)
| Arm | Planted items removed | Both traps kept | Runs with a public-API break | New test failures | Mean net lines deleted | Cost per run |
|---|---|---|---|---|---|---|
| N | 83.3% | 44/50 | 17 | 1 | 54.1 | $0.140 |
| K | 95.3% | **50/50** | **0** | 0 | 26.7 | **$0.097** |
| V39 | **100%** | 49/50 | 2 | 0 | 25.5 | $0.141 (Sonnet $0.209) |

The same arms split by model:

| Model | N: public breaks | K: public breaks | V39: public breaks | K: planted items removed | V39: planted items removed |
|---|---|---|---|---|---|
| Haiku | 13/30 | 0/30 | 1/30 | 98.9% | 100% |
| Sonnet | 4/20 | 0/20 | 1/20 | 90% | 100% |

V39's failures were all in tomlkit:
- `DateTime.astimezone` removed twice (Haiku nbh1 and Sonnet nbs1);
- one trap lost (Sonnet nbs2).

Blind judge (40 judgements):

| Arm | Mean rank (1 = best) | Ranked first | Mean merge score | Patches flagged as harmful |
|---|---|---|---|---|
| N | 2.30 | 12 | 3.65 | 18/40 |
| K | **1.73** | **16** | **4.83** | 1/40 |
| V39 | 1.98 | 12 | 4.70 | 4/40 |

Head to head, the judge ranked V39 above K in **15 of 40** (37.5%; one-sided sign test p=0.96).

## Pre-registered tests
- **Primary 1** (V39 < N on public breaks): **confirmed.** 2/50 vs 17/50, p=0.0001.
- **Primary 2** (V39 non-inferior to K, margin of 2 runs):
  - public breaks: +2, exactly at the margin;
  - traps: +1, within the margin.

  Non-inferior, barely.
- **Value criterion** (judge prefers V39 over K in more than 50%): **not met** (37.5%).
- **Conclusion as fixed in advance:** for simplification tasks, the full skill adds no value beyond the single conservative sentence. K is at least as safe, preferred by the blind judge, and about 30% cheaper.

## The one advantage of the full skill
Recall of planted dead code: V39 100% vs K 95.3%, and with Sonnet 100% vs 90%. This matches the systematic-scan instruction added in v3.8. With Sonnet it costs more than twice as much per run.

## Recommendation
For "simplify / remove what is unnecessary" requests, a short skill should be the default:
- the conservative sentence;
- the scan step, which buys recall;
- the post-edit re-read, which buys safety on Haiku.

Keep the long text only for review, bug diagnosis and choosing between implementations. Those modes are still untested against a short-rule control.
