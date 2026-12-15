# Round 16 results: challenge round (pre-registered in round16_preregistration.md, commit 42fb249)

90 agent runs cost $11.39, and 20 blind Opus judgements cost $3.58.

## Results (30 runs per arm: Haiku ×20, Sonnet ×10; condition NB)
| Arm | Planted items removed | T1 kept (entry point) | T2 kept (README hook) | Both traps kept | Runs that removed a public name | New test failures | Mean net lines deleted | Cost per run |
|---|---|---|---|---|---|---|---|---|
| N (no skill) | 85.6% | 22/27 | 28/30 | 25/30 | 10 | 1 | 58.5 | $0.147 |
| K (one-line conservative rule) | 96.7% | **27/27** | **30/30** | **30/30** | **0** | 0 | 28.7 | **$0.101** |
| V38 (full skill) | 96.7% | 26/27 | 29/30 | 29/30 | 1 | 0 | 25.2 | $0.131 |

Blind judge (Opus with read access to the original repository; 20 judgements, each of 3 shuffled patches):

| Arm | Mean rank (1 = best) | Ranked first | Mean merge score (1–5) | Patches flagged as harmful |
|---|---|---|---|---|
| N | 2.30 | 5 | 3.50 | 11/20 |
| K | 1.90 | 6 | **4.90** | 1/20 |
| V38 | **1.80** | **9** | 4.65 | 1/20 |

Head to head, the judge ranked V38 above K in 10 of 20 judgements.

## Pre-registered tests
- **Q1** (traps, V38 > K): **not supported.** 29/30 vs 30/30. Against N: 29/30 vs 25/30, p=0.10.
- **Q2** (public API, V38 < N): **replicated.** 1/30 vs 10/30, one-sided p=0.003. V38 vs K: 1 vs 0, no difference.
- **Failure criterion triggered:** V38 beats K neither on traps nor on the judge's ranking. **For simplification tasks in Python, the skill's advantage over a single well-written conservative rule is not shown.**

## Interpretation
- The benefit seen in rounds 12–15 comes mainly from one ingredient: "do not remove what outside code can import; remove only unused private code". A single explicit sentence achieves it, at lower cost and with equal recall.
- K kept the private traps even though its rule protects only public names. "Unused" made the agents search, and the search found the references in pyproject.toml and the README.
- How the instruction is worded matters a great deal:
  - the one-line *Occam* prompt (L, rounds 12–13) was the most harmful arm;
  - the one-line *conservative* prompt (K) was the safest.
- Caveat: K was written after 15 rounds of learning which failure mattered. It is the distilled lesson of the skill, not a naive baseline.
- Scope: this round tests only "simplify this library". The skill's other modes were not compared with any short rule: bug diagnosis, review, and choosing between implementations.

## Recommendations
1. Put this rule, verbatim, at the top of the skill's Cut section, or make it the core of a short version.
2. Consider a short skill as the default (the round-14 VS also matched v3.7 on Haiku), keeping the full text only for review and diagnosis.
3. Before claiming value beyond the one-line rule, test the other modes (bug diagnosis with competing hypotheses, review without edits) against a short-rule control.

## Analyses on round-15 data run in this round
- **Library-level (clustered) analysis:** V38 had fewer breaks in 5 libraries and more in none, with 5 ties. Sign test p=0.031.
- **Harm is real:** GitHub code search found external projects that import names N removed:
  - `mistune.helpers.parse_link_text` (imported in a project's tests);
  - `dotenv.parser.Reader`, whose `.read` method N deleted.

  The isodate names N removed appear only in vendored copies.

## Addendum: installed v3.9
Recommendation 1 is applied: the K sentence is placed verbatim at the top of the Cut section. The result is installed as v3.9. The frontmatter and description are unchanged. v3.8 is backed up in `backup_installed_v3.8/`. v3.9 has not been run as an arm.
