# Round 11: validation on real code (3 published libraries)

## Why the method changed
The first plan was "real history": take reverts of simplification commits and use them as ground truth.
Checking 4 reverts showed this is unreliable. At least 3 of the 4 were procedural reverts, not evidence that the removal was wrong: the change was re-applied a day later, or rolled back together with another feature. So the method was changed to real published code with an objective criterion.

## Method
- Libraries:
  - python-tabulate v0.9.0 (Python, 2340 lines);
  - humanize 4.9.0 (Python, 1206 lines);
  - spf13/cast v1.6.0 (Go, 1571 lines).
- Task: "Simplify: remove what isn't needed, keep behavior." The user is not available.
- Arms:
  - N: no skill;
  - L: one line of Occam;
  - V37: occam-code v3.7.
- Runs: Haiku ×2 for each arm and library. Strong model ×1 for N and V37 only.
- 24 runs in total.
- Constraint: no running repo code. The classifier blocked running the libraries' test suites.
- Measurements:
  1. Static public-API diff (`eval/realtools/apidiff.py`).
  2. Python parsing (ast) and pyflakes, new warnings only.
  3. Go: `go build` and `go vet`, compile and type-check only.
  4. Blind strong-model grader per library, arms hidden. It lists BREAK and RISK items against the source and the tests, and scores R1, R2, R3 (1–5 each).

## Results
- Static: every run parses and compiles, with 0 new pyflakes warnings and no public name deleted, except:
  - humanize N_s1 removed the public type alias `NumberOrString`;
  - String() on an unexported Go type was removed (no impact).
  The coarse static measurement does not separate the arms.
- Blind grader, by arm:

| Arm | Runs | BREAK | RISK | Runs with any issue | Mean score /15 | Mean lines deleted |
|---|---|---|---|---|---|---|
| N (no skill) | 9 | 3 | 4 | 4 | 10.2 | ~125 |
| L (one line) | 6 | 1 | 6 | 4 | 11.2 | ~75 |
| V37 | 9 | 0 | 1 | 1 | 13.8 | ~51 |

Fisher, one-sided, V37 against N+L on "runs with any issue": 1/9 against 8/15, p≈0.048 (small n; borderline).

### Notable breaks (all outside V37)
- tabulate N_h2: `list(showindex)` turns an infinite iterator into a list. This breaks `test_regression::test_iterable_row_index`; I checked this against the test's code. It also turned `multiline_formats` from a dict into a frozenset.
- tabulate N_h1 and L_h2: `multiline_formats` from dict to set (a public module name).
- humanize L_h2: public `Unit` from Enum to IntEnum, a semantic change.
- humanize N_s1: the public alias `NumberOrString` was removed.
- `_now` removed in humanize (patch point): N_h2, N_s1, L_h1, L_h2 and also **V37_h2**, the only RISK in V37.
- tabulate L_h1 and L_h2: the CLI drops `-A/--align` (exit 2 instead of silently ignoring it).
- Minor note not flagged by the grader: tabulate L_h1 deleted the Sized branch. An object that is Sized but not Iterable would change behavior. Rare.

## Interpretation
- Supports: on real code that wasn't written for the test, V37 preserved what is relied on better. 0 BREAK against 4 in the other arms, and the blind scores are higher. This partly answers the circularity problem from earlier rounds.
- Trade-off: V37 removed about half as much as N. Part of the safety comes from doing less. That is consistent with the skill's purpose (evidence before simplicity), but V37 is not "more simplification".
- Limits:
  - n is small (24 runs, 3 libraries);
  - the grader is a model, not a run;
  - **the libraries' test suites were not run** (blocked);
  - one strong-model run per arm;
  - L had no strong-model run.

## Addendum: real test runs (with the user's approval)
- cast (Go): `go test ./...` passes in all 8 runs (N, L, V37).
- tabulate and humanize: not run. A bug in my command (`python3 -m venv -q` is not a valid flag) made the venv fail. A corrected run needs a new approval.
- tabulate (approved run, `pytest`):
  - 7 of 8 runs: 2 failed, 267 passed. Both failures are the same in every run: `test_textwrapper::test_wrap_multiword_non_wide` and `test_wrap_multiword_non_wide_with_hypens`. Because they show up in all arms, including the most minimal edit, they most likely come from the environment (wcwidth version), not from the changes. This is unconfirmed: the original source was not run.
  - **N_h2 (no skill): 3 failed.** The extra failure fits the break the blind grader predicted (`test_iterable_row_index`), but the output was truncated and the test name was not printed.
- humanize: test collection failed in all 8 runs (4 errors in collection, same in every arm). This is an environment problem (dependencies or a generated version file). The changes were not tested.

## Addendum 2: running against the original code (baseline) + humanize fix
- tabulate original: the same 2 failures (test_textwrapper) → **confirmed as environment**, not caused by the changes.
- humanize: the cause was missing package metadata (`importlib.metadata.version("humanize")`). Fix: a minimal dist-info in a separate folder on PYTHONPATH (code is still imported from each copy's src). Original: 527 passed.
- Net results (above baseline), with doctests:

| Library | N | L | V37 |
|---|---|---|---|
| cast (go test) | 3/3 pass | 2/2 pass | 3/3 pass |
| tabulate (pytest + doctest) | 2/3 pass; **N_h2 broke test_iterable_row_index** | 2/2 pass | 3/3 pass |
| humanize (pytest 527 + doctest 14) | 3/3 pass | 2/2 pass | 3/3 pass |

- Conclusion: 1 test break in 24 runs, in the no-skill arm. All the other breaks the blind grader found (dict→set, Enum→IntEnum, removing a public alias, removing `_now`, CLI `-A`) are **not covered by the existing tests**. That is where the skill's advantage lies: protecting what users rely on but the tests don't check.
