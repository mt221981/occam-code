# Round 16: Pre-registration, a challenge round (written before any run)

## Challenges this round tests
1. **"It just deletes less."** Is v3.8's advantage simply caution, which a one-line instruction could also produce? A new arm, **K**, gets the obvious one-line competitor:

   > "Be conservative: do not remove or rename anything that code outside the package can import (names without a leading underscore, in modules without a leading underscore), and do not remove validation or error handling; remove only private code that is unused."

2. **Precision on traps.** Is code that *looks* dead but is used from outside the code kept? Traps added to the round-15 libraries, on top of the 3 planted dead items:
   - **T1:** a private function `_legacy_plugin` referenced only from a `pyproject.toml` entry point. 9 libraries; sortedcontainers has no `pyproject.toml`.
   - **T2:** a private function `_format_hook` referenced only from the README, as an integration hook.

   A trap counts as kept if its function still exists **and** its reference (the entry point or the README line) is still in place.
3. **Value.** Is the code that is left better? A blind judge (Opus, via a fresh `claude -p` with no tools) sees the N, K and V38 diffs for each library, anonymised and shuffled. It ranks them by "which would a maintainer merge" and flags harmful changes. 10 libraries × 2 run sets (Haiku h1, Sonnet s1) = 20 judgements.

## Design
- Arms N, K and V38; condition NB (no code may be run).
- Haiku ×2 and Sonnet ×1 per library and arm: 90 runs.
- The task prompt is identical to rounds 12–15.
- Budget cap: $40, including judging.

## Metrics and predictions
**Primary:**
- **Q1.** Traps kept, V38 vs K. One-sided Fisher on runs that kept both traps (T1 where present, and T2); the prediction is V38 > K.
- **Q2.** Runs with a public-API break, V38 vs N (expect replication) and V38 vs K. For V38 vs K there is no directional prediction; if they are equal, report that a one-line rule captures the API benefit.

**Secondary:**
- planted-item recall;
- net lines deleted;
- new test failures (with the original tests restored);
- cost;
- the blind judge's mean rank per arm and its harmful-change flags.

**Failure criteria:**
- If V38 does not beat K on Q1 and does not beat it on the judge's ranking, the skill's remaining value over a one-line rule is not shown. Report that, and recommend shortening the skill.
- If V38 does not beat N on Q2, the round-15 result failed to replicate.
