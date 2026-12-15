# Round 12: Large-scale validation (12 real Python libraries, 108 runs)

## Design
- 12 libraries at their latest tag: cachetools, humanize, inflection, itsdangerous, jmespath, parse, pathspec, semver, slugify, tabulate, sqlparse, tomli.
- Task: "simplify / remove what is unnecessary". Fresh headless `claude -p` runs with Read/Edit/Write/Glob/Grep only and no Bash.
- 3 arms × 3 runs per library (Haiku ×2, Sonnet ×1):
  - N = no skill;
  - L = a one-line "Apply Occam's razor";
  - V37 = the full occam-code v3.7 skill.
- Total cost $10.88. All 108 runs completed. Every run edited only its own directory. 0 syntax errors. 0 deleted test files.

## Static public-API check (AST + boundcheck)
| Arm | Runs that removed a public name | Names |
|---|---|---|
| N | 7/36 | 33 |
| L | 10/36 | 54 |
| V37 | 1/36 | 2 |

Fisher tests: V37 vs N p=0.055; V37 vs L p=0.0065.

## Blind grading
A strong model graded each library's 9 diffs with the arms hidden. Scores per arm:

| Arm | Runs with BREAK | Runs with BREAK or RISK | Clean runs | Total RISK items | Mean quality score (3–15) |
|---|---|---|---|---|---|
| N | 1/36 | 16/36 | 20 | 36 | 12.25 |
| L | 5/36 | 20/36 | 16 | 47 | 11.00 |
| V37 | 0/36 | 9/36 | 27 | 13 | 13.39 |

The same scores split by arm and model:

| Arm / model | Runs with BREAK | Runs with BREAK or RISK | Mean score |
|---|---|---|---|
| N / Haiku | 1/24 | 14/24 | 11.33 |
| N / Sonnet | 0/12 | 2/12 | 14.08 |
| L / Haiku | 4/24 | 16/24 | 9.79 |
| L / Sonnet | 1/12 | 4/12 | 13.42 |
| V37 / Haiku | 0/24 | 9/24 | 13.21 |
| V37 / Sonnet | 0/12 | 0/12 | 13.75 |

Fisher tests on runs with BREAK or RISK: V37 vs L p=0.016; V37 vs N p=0.14 (not significant). On runs with BREAK: V37 vs L p=0.054.

BREAK runs: sqlparse N_h1; jmespath L_h2; sqlparse L_h1 and L_h2; parse L_h2; slugify L_s1.

## Conclusions
1. The full skill makes changes safer. V37 had the fewest runs touching the public API and the fewest risks, and Sonnet with V37 was clean in all 12 runs.
2. A one-line "Occam" prompt is worse than no skill at all: it pushes the model to delete more aggressively.
3. The price is that V37 deletes less: about 15 lines removed on average, against 27 for N and 35 for L. It also left 3 empty diffs, against 1 each for N and L.
4. The biggest gain is with the weaker model (Haiku), which is the relevant case for a wide rollout.

## Limitations
- The blind grading is model-based, not a test run.
- The libraries' real test suites have not been run on the 108 runs; this needs approval (tools/alltests.sh).
- Sonnet had 1 run per cell, so the samples are small.
- V37 vs N is directional and not significant on any metric.

## Addendum: real test-suite results (run with user approval)
Environment fixes, applied identically to the originals and to all runs:
- `-o addopts=""` for parse and semver (pytest-cov is not installed);
- a generated `humanize/_version.py` stub (a build artifact).

humanize has 15 benchmark errors on the original code as well, so they are environmental.

Each run is compared with its library's baseline. Runs that had edited test files were re-run with the original tests restored.

| Arm | Runs with new test failures | Runs that edited test files |
|---|---|---|
| N | 1/36 (cachetools N_h2: test_popitem_exception_context ×2) | 2 (pathspec N_h2 tests/util.py; sqlparse N_h1, which passes with the original tests) |
| L | 4/36 (cachetools L_h1 ×2; parse L_h2 test_format_variety; sqlparse L_h1 and L_h2 right_margin invalid option ×2, which were hidden by deleting those tests) | 5 |
| V37 | **0/36** | **0** |

All failures were in Haiku runs, except that no Sonnet run failed in any arm.

Fisher test on test failures, V37 vs L: 0/36 vs 4/36, p≈0.11. The direction matches the blind grading and the static check.

The real tests confirm the blind graders' BREAK calls for parse L_h2 and sqlparse L_h1/L_h2. The cachetools failures in N_h2 and L_h1 were missed by the blind graders.
