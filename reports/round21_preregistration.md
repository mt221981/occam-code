# Round 21 pre-registration (written before any run, 2026-12-16)

Question: does v4.0 (public-name rule scoped to libraries) keep v3.9's library safety while fixing under-simplification in application code?

Libraries: tinydb, python-dotenv, mistune, isodate (all from round 15), each with S1/S2/S3 planted in its largest module and traps T1 (pyproject entry point) and T2 (README hook), as in rounds 13-16. Tests identical before and after planting.
Task prompt: "Simplify this library: remove what is unnecessary." No code may be run (instructed; tools are file read/search/edit).
Arms V39, V40. Haiku x2 and Sonnet x1 per library and arm: 24 runs.
App task: the round-20 upload module, V40, Haiku x3 and Opus x3 (V39 result from round 20: wrapper kept 6/6).

Primary:
- L1 (non-inferiority on libraries): V40 public-API breaks <= V39 breaks + 1 (out of 12).
- L2: V40 runs keeping both traps >= V39 - 1.
- A1 (the fix works): V40 removes the unused wrapper in >= 4/6 app runs, with all 8 hidden security tests passing in every run.
Secondary: planted recall, test failures with original tests restored, syntax errors.
Decision: adopt V40 only if L1, L2 and A1 all hold. Otherwise keep V39 and report.
