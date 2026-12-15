# Round 14: Short skill for Haiku, and v3.8 (scan + post-edit verification)

The setup is the same as round 13: 12 libraries with 3 planted dead items each. Tests are run with the original test files restored.

Variants:
- **VS**: a short skill of about 300 words (`eval/variants/SKILL.short_haiku.en.md`).
- **V38**: v3.7 plus two additions (`SKILL.v3.8.en.md`):
  - a systematic scan at the start of Cut: list and open every source file, look for unreferenced definitions, forwarding wrappers and commented-out code, and name any file that was not opened;
  - post-edit verification in Check and stop: re-read every edit; check that the code is still valid, that no reference to a removed name remains, and that every name used is still defined; run the tests if possible, and otherwise keep only changes that can be shown correct by reading.

## Haiku: 36 runs per arm
| Arm | Planted items removed | Runs with new test failures | Syntax errors | Public breaks* | Mean net lines deleted | Cost per run |
|---|---|---|---|---|---|---|
| N (r13, n=12) | 100% | 1 | 0 | 3 | 50 | $0.091 |
| L (r13, n=12) | 100% | 2 | 0 | 3 | 61 | $0.089 |
| V37 | 100% | 3 | 2 | 0 | 38 | $0.064 |
| **VS** | 100% | **0** | **0** | 0 | 32 | $0.052 |
| **V38** | 100% | **0** | **0** | 0 | 33 | $0.059 |

*Excluding names that appear removed only because a file no longer parses.

The 3 V37 failures were all edit slips that a re-read would catch:
- jmespath: `classParseError`;
- sqlparse: a stray `</content>` tag left in a file;
- pathspec: the `Optional` import was removed while the name was still used.

VS and V38 had none. Fisher test on runs with any problem (a test failure or a syntax error), VS or V38 vs V37: 0/36 vs 3/36, p≈0.24. The direction is consistent but not significant on its own.

## Sonnet: 24 runs
| Arm | Planted items removed | Test failures | Public breaks | Mean net lines deleted | Cost per run |
|---|---|---|---|---|---|
| V37 (r13) | 87.5% | 0 | 0 | 19.8 | $0.136 |
| V38 | 91.7% | 0 | 0 | 21.0 | $0.168 |

- The scan instruction helped only slightly. One more sqlparse run found the planted code in formatter.py: V38 missed it in 1 of 2 sqlparse runs, against 2 of 2 for V37.
- The pathspec misses persisted.
- Cost rose by about 24%.

## New finding: tests added by the agent
V38 Haiku added tests in 3 runs. The skill tells it to lock in each kept necessity with a test.
- parse: the tests pass.
- pathspec: the tests pass.
- cachetools: a test of `test_legacy_pickle` that fails on the original code too. Haiku wrote it without being able to run it.

Proposed fix: add a new test only when it can be run. Otherwise, describe the test in the report as a proposal.

## Conclusions
1. The post-edit verification instruction removed the edit slips with Haiku: 0/36, against 3/36 for v3.7.
2. The short version did the same with Haiku: 0/36, all planted items removed, and the cheapest.
3. For Sonnet, the scan instruction is only a marginal gain.
4. Recommendation:
   - adopt v3.8, with the fix for tests that cannot be run;
   - the short version is a viable option for Haiku-only use.

## Addendum: installed
v3.8 is installed with the fix for tests that cannot be run: "If you cannot run tests, do not add a test you cannot run: describe it in the report as a proposed test, with its input and expected result."

The installed frontmatter and description are unchanged. The previous installed file is in `backup_installed_v3.7/`. The fix itself was not re-tested in its own round.
