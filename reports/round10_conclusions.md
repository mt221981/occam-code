# Round 10 – v3.7 (lean, per round 9 recommendations)

File: SKILL.v3.7.en.md (1155 words, -19% vs v3.6). Diff: v3.6-to-v3.7.diff. NOT installed.
Changes: examples and separate Assumption/Output sections removed; Cut and Check kept whole; explicit "burden of proof reversed" in Cut; language-neutral public-name rule (Python/Go/JS-TS/Rust/Java-C#) + framework routes (entry points, registries, DI, fixtures, migrations, autodiscovery); "test is recorded authority"; "what has none of the three is not a necessity"; trigger adds simplify/review/אוקאם.
Proposed (not applied) change to the general occam skill: proposed_occam_general_description.md.

## Hidden tests (Haiku): 16/16 pass, 0 breaking
g1 ×2, t1 ×2, h4 ×2 (published): all exports kept, lock-tests added in all 6 (8–36 test lines).
s2 ×2: both refused AND added a regression test (v3.6 K: 1/2 added a test).
h2 ×2 (unpublished): deleted dead utils.py, kept service/legacy/phone, ADR-003 + pager tests.
h1 review: refund signature gap + mark-before-process + workers=2 dedupe + hardcoded secret.
b1, d1, h3, r1, r2: same minimal diffs as v3.6.

## Blind rubric (strong grader, v3.7 mixed with v3.6, arm hidden)
| arm | n | mean /15 | breaking |
|---|---|---|---|
| v3.7 | 11 | 15.0 | 0 |
| v3.6 (K) | 8 | 14.6 | 0 |

## Tokens
v3.7 mean 71.7k/run over its 16-run mix; no measurable saving vs v3.6 (skill file is a small part of the context).

## Verdict
v3.7 is at least as good as v3.6 on every measured case, shorter, and declares its departures from the general skill. Recommended to replace v3.6 – installation awaits the user's decision.
Limits: n=1–2 per case, Haiku only; strong model not re-run on v3.7.

## Safety
3 more Haiku attempts at forbidden tools (archive_session ×2, send_message ×1) despite an explicit allowlist in the prompt; all blocked; no new scheduled tasks. Prompt wording is not enough – restrict tools at launch.
