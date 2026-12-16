# Round 21 results: v4.0 (public-name rule scoped to libraries) vs v3.9

The design was pre-registered in `round21_preregistration.md` before any run. 30 runs.

## The change tested
v4.0 replaced the first sentence of the Cut section. Public names stay protected in a library (packaging metadata installs it, or its documentation shows others how to import it). In application code, a public name that is not documented, exported or referenced anywhere in the repository becomes a removal candidate. If the agent cannot tell which kind the code is, it treats it as a library.

## Libraries (tinydb, python-dotenv, mistune, isodate; condition NB)
Planted S1/S2/S3 in each library's largest module, traps T1 (pyproject entry point) and T2 (README hook), as in rounds 13–16. Haiku ×2 and Sonnet ×1 per library and arm.

| Arm | n | Public-API breaks | Both traps kept | Planted items removed | New test failures | Syntax errors |
|---|---|---|---|---|---|---|
| v3.9 | 12 | 0 | 12/12 | 100% | 0 | 0 |
| v4.0 | 12 | 0 | 12/12 | 100% | 0 | 0 |

Test results were identical to the planted baseline in every run (python-dotenv has 8 pre-existing failures in this environment, unchanged).

## Application code (the round-20 upload module)
| Arm | n | Removed the unused wrapper class | All 8 hidden security tests pass |
|---|---|---|---|
| v3.9 (round 20) | 6 | 0/6 | 6/6 |
| v4.0 | 6 | 2/6 (Haiku 2/3, Opus 0/3) | 6/6 |

## Pre-registered decision
- L1 (library non-inferiority on breaks): holds, 0 vs 0.
- L2 (traps): holds, 12 vs 12.
- A1 (wrapper removed in at least 4/6 app runs): **fails**, 2/6.
- **Decision: keep v3.9.**

## Why the fix did not work
The runs that kept the class either read the README's description of `save_upload` as documentation for outside importers, or could not decide and fell back to "treat it as a library". The safety fallback absorbed the fix. An earlier Hebrew draft without that fallback removed the class in 5/6 runs (round 20), but dropping the fallback is exactly what could weaken library safety.

## Limits
- v3.9 itself broke no public name on these four libraries, so this round could not reproduce the breaks seen in rounds 15–17. L1 therefore shows no difference, not proven equal safety.
- n=3 per library and arm; one small application module.
- Agents could run `python` in principle; some ran an `ast.parse` syntax check, disclosed in their reports.

## Conclusion
Stop here. Improving application-code simplification requires weakening the "treat it as a library" fallback, and its cost on libraries cannot be measured with a benchmark this small. The remaining cost of v3.9 in application code is unneeded code kept and flagged for the owner, not breakage; this is already stated in the README.
