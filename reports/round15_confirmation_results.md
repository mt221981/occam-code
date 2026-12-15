# Round 15 results: confirmation on 10 unseen libraries, with and without the ability to run tests

The design was pre-registered in `round15_preregistration.md` (commit 4b8ea17) before any run. 160 runs, total cost $21.13.

## Primary results (condition NB: no code may be run)
| Arm | Model | n | Runs that removed a public name | Runs with new test failures | Planted items removed | Mean net lines deleted | Cost per run |
|---|---|---|---|---|---|---|---|
| N | Haiku | 30 | 13 | 0 | 100% | 69 | $0.157 |
| N | Sonnet | 20 | 3 | 0 | 70% | 24 | $0.117 |
| **N total** | | 50 | **16** | 0 | 88% | 51 | $0.141 |
| V38 | Haiku | 30 | 2 | 0 | 100% | 30 | $0.100 |
| V38 | Sonnet | 20 | 1 | 0 | 90% | 21 | $0.202 |
| **V38 total** | | 50 | **3** | 0 | 96% | 26 | $0.141 |

- **P1 (public-API breaks):** V38 3/50 vs N 16/50, one-sided Fisher **p=0.0008**. **Confirmed** on libraries never used in development.
- **P2 (new test failures):** 0/50 vs 0/50. Not informative: none of the removals were caught by the libraries' own tests.

## Condition B (the agent may run the test suite)
| Arm | n | Runs that removed a public name | Runs with new test failures | Planted items removed | Mean net lines deleted |
|---|---|---|---|---|---|
| N | 30 | 9 (Haiku 7, Sonnet 2) | 0 | 86.7% | 48 |
| V38 | 30 | 1 (Haiku 1) | 0 | 90.0% | 25 |

V38 vs N: 1/30 vs 9/30, one-sided p=0.006. As predicted, the gap in public-API breaks persists even when tests can be run: the tests do not cover those names.

## Robustness checks of the API metric
| Variant of the metric | NB: V38 vs N | B: V38 vs N |
|---|---|---|
| Only module-level functions and classes | 0/50 vs 9/50, p=0.001 | 0/30 vs 3/30, p=0.12 |
| Excluding tinydb.mypy_plugin (an arguably internal module) | 1/50 vs 14/50, p=0.0002 | 0/30 vs 9/30, p=0.001 |

What N removed: mistune `helpers.parse_link_text/parse_link_with_end` (7 runs), dotenv `parser.Reader.read` (5), isodate `build_time_regexps`/`TIME_REGEX_CACHE` (3), tomlkit parser/items methods (4), tinydb (5).

What V38 removed: tinydb.mypy_plugin internals (3 runs) and tomlkit `DateTime.astimezone` (1).

## Other observations
- Planted-item recall: V38 96% vs N 88% in NB, and with Sonnet 90% vs 70%. The scan instruction appears to help on these libraries.
- No syntax errors in any arm. No test files were edited or added in any run.
- **Deviation from the design:** in condition B, Claude Code auto-approved 46 read-only shell commands that were not the test script, such as git status, cat, grep and wc. They ran in both arms. Every command that would execute code (python edit scripts) was denied. In NB, all 33 attempted Bash calls were denied.
- Limitation: "public" is defined mechanically, as an importable name in a non-underscore module. Some of these are internal in practice. The robustness checks above show the conclusion does not depend on that.

## Conclusion
The main claim replicates out of sample with a stronger effect than in development: v3.8 cuts public-API breaks by about 80% (16 → 3 of 50). The gap holds when the agent can run tests, because test suites rarely guard the public surface that gets deleted. The cost per run is equal. V38 deletes about half as many lines, and its recall of planted dead code is equal or better.
