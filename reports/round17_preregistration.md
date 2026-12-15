# Round 17: Pre-registration, v3.9 vs K vs no skill (written before any run)

**Setup:** the same as round 16. The 10 round-15 libraries, with the 3 planted dead items and the 2 traps; condition NB.

**Runs:**
- V39 (the installed v3.9 file) on the round-16 replicates nbh1, nbh2 and nbs1: 30 runs.
- A new replicate of all three arms (N, K, V39) on nbh3 and nbs2: 60 runs.
- Each arm therefore has 50 runs, pooling with round 16 for N and K.

**Blind Opus judge:** the same protocol as round 16, on the N/K/V39 patch triples for the nbh1, nbs1, nbh3 and nbs2 sets: 40 judgements.

**Metrics:**
- **Primary 1.** Runs with a public-API break, V39 vs N; one-sided Fisher, the prediction is V39 < N.
- **Primary 2 (non-inferiority).** V39 vs K on public-API breaks and on keeping both traps. V39 counts as non-inferior if it has at most 2 more failing runs than K out of 50.
- **Secondary:** the judge's mean rank and merge score (V39 vs K); planted-item recall; net lines deleted; cost; test failures; syntax errors.

**Interpretation fixed in advance:** if V39 is non-inferior to K and the judge prefers V39 in more than 50% of head-to-head comparisons, the full skill adds value beyond the rule. If the judge is at 50% or below, it does not, for this task type.

**Budget cap:** $35.
