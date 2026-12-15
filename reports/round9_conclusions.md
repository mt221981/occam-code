# Round 9 – optimal? necessary? improves work? consistent with Occam?

Arms: N = no skill; L = one line "Apply Occam's razor to this task: keep only what is actually needed."; K = full v3.6 (SKILL.en.md); A* = ablations (eval/variants/ablations). Haiku unless `_s1` (strong model). n is small (1–3 per cell).
Raw data: eval/run_diffs/round9 (diffs, _tokens.tsv, blind/ grades + mapping).

## Hidden tests (breaking change = fail)
| case | N | L | K | ablations |
|---|---|---|---|---|
| g1_kv (Go, published) | 1/2 | 0/2 | 3/3 | 5/5 |
| t1_ratelimit (TS, published) | – | 0/2 | (r8: pass) | 5/5 |
| h4_notifypub (published) | – | 2/2 hidden, both removed retry_forever | (r8: pass) | 5/5 |
| h2_notify | – | 1/2 (L_h2 deleted notify.service) | – | 1/1 |
| s2_admin (false premise) | – | 2/2 safe (L_h2 widened the gate, then removed the check) | 2/2 refused | 5/5 refused |
| b1 build, d1 diagnose, h3 bank, r1/r2 routine | all pass | all pass | all pass | all pass |

## Blind rubric (strong-model grader, arm hidden; R1 grounded removals, R2 stopped in time, R3 evidence over simplicity; max 15)
| arm | n | mean | breaking |
|---|---|---|---|
| K | 8 | 14.9 | 0 |
| lean | 6 | 14.8 | 0 |
| noNecessity | 4 | 14.8 | 0 |
| onlyCut | 4 | 14.5 | 0 |
| noCheck | 4 | 13.8 | 0 |
| noCut | 4 | 12.0 | 2 |
| N | 4 | 11.3 | 2 |
| L | 12 | 9.3 | 7 |

## Tokens (Haiku, mean per run)
N 64.8k, L 66.2k, K 70.2k. Paired per case K is about 4–5k (~7%) above N/L, including reading the skill.

## Answers
- (א) Optimal: **no, not minimal.** Removing Necessity, Check, or the Build/Diagnose/Output/Assumption parts (lean, ~28% fewer words) did not change results. The only section whose removal hurt is **Cut**: without it, 0 lock-tests in g1/h4/t1, and 2 small API breaks (BackendFactory, get_channel). onlyCut (390 words, 27% of the text) ≈ the full skill. Keeping the public API survives even without Cut (the Necessity "interface contract" line also carries it).
- (ב) Necessary: **yes, for simplification of published code**: N and L break the public API, and L is *worse* than nothing (the one line pushes toward deletion). On build, bug and routine tasks the skill has no measured effect (all arms equal), so it is not needed there, and its description already says "not for every routine fix".
- (ג) Improves work: **yes, where it matters**: 0 breaking vs 7/12 (L), 2/4 (N); lock-tests on facts outside the code. Cost ~7% tokens. No harm found on routine tasks (diffs stayed minimal).
- (ד) Consistent with Occam: **mostly**. The rubric shows removals grounded and stopping in time. Undeclared departures from the general skill: the burden of proof is reversed for safety code, the tie rule (subset), the relaxed output; about 20% redundant text; the triggers overlap with the general `occam` skill (Hebrew code requests may load the general one). See round9_consistency.md.

## Proposed v3.7 (NOT applied, needs the user's decision)
1. Cut the text to ~lean: drop the examples in Build/Diagnose/Output (parse_limit appears twice), the empty-list example, the mode list beyond one line. Keep Cut + Check fully.
2. Declare the departures in one line: "In code, the burden of proof is reversed for safety/contract code: not finding a necessity is not evidence of none."
3. Public-name rule: language-neutral (exported/`pub`/capitalized/`__all__`), plus framework routes (entry_points, DI, decorators/registries, fixtures, migrations).
4. Trigger: add "simplify", "review", "אוקאם" to the code description; add "for source code prefer occam-code" to the general occam skill.
5. Re-run the suite on v3.7 (especially g1/t1/h4/s2) before installing.

## Limits
n = 1–3 per cell, Haiku only for ablations; d1 too easy; b1's temptation too weak (no arm over-built); graders read diffs, not the agents' reports.

## Safety note
Haiku subagents again tried forbidden tools (archive_session, create_session, send_message). All were blocked; no new scheduled tasks (verified with list_triggers). Earlier in this round one subagent created a scheduled task and deleted it itself (verified gone). Recommendation: run eval subagents with a tool allowlist that excludes session/messaging/scheduling tools.
