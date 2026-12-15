# Round 15: Pre-registration (written before any run)

## Purpose
1. **Confirmation on unseen libraries.** Does installed v3.8 still beat no skill on 10 libraries never used before? This addresses the risk that rounds 12–14 overfit to the same 12 libraries.
2. **A realistic condition.** Does the skill still add value when the agent can run the test suite?

## Libraries (never used before; latest release tags)
isodate 0.7.2, mistune 3.4.0, more-itertools 11.2.1, python-dotenv 1.2.4, sortedcontainers 2.4.0, termcolor 3.4.0, tinydb 4.9.0, tomlkit 0.15.3, validators 0.36.0, webcolors 25.10.0.

**Excluded before any run:**
- inflect: its AGENTS.md tells agents to fetch an external URL first.
- pluggy: its `.claude/settings.json` adds Bash permissions.
- filelock and packaging: their test suites take 4–10 minutes.
- toolz and schema: no separate tests directory.

The same 3 dead items as in round 13 are planted in each library's largest module. With the planted items, each test suite gives exactly the same result as on the original code.

## Arms and conditions
- **Arms:**
  - N: no skill;
  - V38: the installed v3.8 file.

  L is dropped: it was the worst arm in rounds 12–13.
- **Condition NB** (as in rounds 12–14: no code may be run): Haiku ×3 and Sonnet ×2 per library and arm, 100 runs.
- **Condition B:** the agent may run only `bash rt.sh [pytest args]`, the library's test suite; any other command is denied. Haiku ×2 and Sonnet ×1 per library and arm, 60 runs.
- The task prompt is identical to rounds 12–14.
- Budget cap: $30.

## Metrics (fixed now)
**Primary:**
- **P1.** Runs that removed a public name (apidiff + boundcheck), V38 vs N, condition NB, models pooled. One-sided Fisher test; the hypothesis is V38 < N; α = 0.05.
- **P2.** Runs with new test failures against the baseline, after restoring the original test files. Same comparison as P1.

**Secondary:**
- syntax errors;
- planted-item recall;
- net lines deleted;
- cost;
- runs that edited test files;
- all of the above in condition B, with V38 vs N within B.

**Predictions:**
- P1: V38 < N.
- In condition B, test failures fall in both arms, and the gap in public-API breaks persists, because the tests do not cover the whole public API.

**What counts as failure:** if P1 does not hold in the confirmatory direction (V38 ≥ N), report it as a failure to replicate.
