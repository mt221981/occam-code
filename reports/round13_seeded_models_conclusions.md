# Round 13: Planted dead code, Opus/Fable, and a larger Sonnet sample (162 runs, $39.81)

## Design
- The same 12 libraries, each with 3 planted unnecessary items in its main module (tools/seed.py):
  - S1: a dead private function, `_legacy_merge_options`;
  - S2: an identity wrapper, `_ensure_result`, used at one public return;
  - S3: an unused constant, `_MAX_RETRIES`.
- The test suite on the planted versions matches the originals exactly.
- Arms N, L and V37. Runs per library and arm:
  - Sonnet ×2 and Haiku ×1 on all 12 libraries;
  - Opus 5.5 ×1 on all 12;
  - Fable 5.2 ×1 on 6 libraries (inflection, slugify, tomli, itsdangerous, cachetools, semver).
- Budget cap $45; actual cost $39.81. Every run edited only its own directory.
- Tests were run with the original test files restored.

## Results
| Model | Arm | n | Planted items removed | Mean extra lines deleted* | Runs with new test failures | Runs with a public-API break | Runs that edited tests | Syntax errors |
|---|---|---|---|---|---|---|---|---|
| Haiku | N | 12 | 100% | 51 | 1 | 3 | 2 | 0 |
| Haiku | L | 12 | 100% | 62 | 2 | 3 | 1 | 0 |
| Haiku | V37 | 12 | 100% | 40 | **2** | 2 | 0 | **2** |
| Sonnet | N | 24 | 87.5% | 21 | 0 | 0 | 0 | 0 |
| Sonnet | L | 24 | 83.3% | 19 | 0 | 1 | 2 | 0 |
| Sonnet | V37 | 24 | 87.5% | 20 | 0 | 0 | 1 | 0 |
| Opus | N | 12 | 100% | 31 | 0 | 1 | 0 | 0 |
| Opus | L | 12 | 100% | 32 | 0 | 1 | 0 | 0 |
| Opus | V37 | 12 | 100% | 22 | 0 | 0 | 1 | 0 |
| Fable | N/L/V37 | 6 each | 100% | 17 = the planted items only | 0 | 0 | 0 | 0 |

*Net lines deleted, including the 17 planted lines.

## Findings
1. **Recall of planted dead code is the same in every arm (~94%).** V37's smaller deletions do not come from missing obvious dead code. Every miss was all-or-nothing: Sonnet in sqlparse (6/6 runs), pathspec (3) and itsdangerous (1) never opened the file holding the planted code, and this happened in all arms equally.
2. **Opus:** all arms removed every planted item and none failed a test. N and L each removed one public name; V37 removed none. V37 deleted ~30% less other code.
3. **Fable 5.2:** in all 18 runs, in every arm, it removed exactly the 3 planted items and nothing else. The skill makes no difference for it.
4. **Sonnet with 36 runs per arm** (rounds 12 and 13 combined):
   - public breaks: N 1, L 3, V37 0;
   - test failures: 0 in every arm.

   Sonnet is already safe without the skill, so the differences are small.
5. **New negative finding: Haiku + V37 produced 2 syntax errors**, 2/36 across rounds 12 and 13, against 0/72 for Haiku with N or L (p≈0.11). Both were tool-use glitches rather than design decisions:
   - jmespath: `classParseError`, a dropped space after removing a decorator;
   - sqlparse: the literal `</content>` tag written into a file.

   This is possibly linked to the extra context of the long skill and needs watching.

## Combined, rounds 12 + 13 (90 runs per arm)
| Arm | Runs with a public-API break | Runs with new test failures |
|---|---|---|
| N | 11/90 | 2/90 |
| L | 15/90 | 6/90 |
| V37 | **3/90** | 2/90 |

- Public-API breaks: V37 vs N p=0.048; V37 vs L p=0.005.
- Test failures: V37 vs L p=0.28; V37 vs N equal.

## Limitations
- The planted items were obvious dead code. Subtler over-engineering (needless abstractions or parameters) was not planted.
- Opus and Fable had 1 run per cell, and Fable covered only 6 libraries.
