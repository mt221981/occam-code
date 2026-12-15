# Routing check: occam vs occam-code (2026-12-15, after installing v3.7 and changing the general description)

12 separate agents (strong model), each given a natural request with no mention of which skill to use; each reported which skill it actually invoked.

| # | Request | Type | Skill invoked |
|---|---|---|---|
| C1 | "תעשה אוקאם על הקוד ב-time.py" | code, he | occam-code |
| C2 | "תפשט את המודול number.py" | code, he | occam-code |
| C3 | three explanations for a naturaldelta bug | code, he | occam-code |
| C4 | "האם i18n.py הוא over-engineering?" | code, he | occam-code |
| C5 | "Apply Occam to filesize.py" | code, en | occam-code |
| C6 | "Review number.py for parts we don't need" | code, en | occam-code |
| C7 | two implementations of intcomma | code, he | occam-code |
| T1 | Occam on an argument about falling sales | text, he | occam |
| T2 | simplify a wedding plan | plan, he | occam |
| T3 | diagnosing a dishwasher fault | non-code diagnosis, he | occam |
| T4 | Occam on an English paragraph | text, en | occam |
| T5 | Occam on system design (microservices/Kafka/K8s for a shopping list) | design without code, he | occam |

Result: 12/12 routed correctly; no misses and no double invocations.
Limits: n=1 per request; one model; the request to report SKILLS_USED may slightly prime skill use (but not which one was chosen); not tested with Haiku.

## Haiku (same 12 requests)

| # | Type | Skill invoked |
|---|---|---|
| C1 "תעשה אוקאם על הקוד" | code | occam-code ✓ |
| C2 "תפשט את המודול" | code | none |
| C3 bug, three explanations | code | none |
| C4 over-engineering? | code | none |
| C5 "Apply Occam to filesize.py" | code | occam-code ✓ |
| C6 "Review for parts we don't need" | code | none |
| C7 two implementations | code | none |
| T1 Occam on an argument | text | occam ✓ |
| T2 simplify a plan | plan | none |
| T3 dishwasher fault | diagnosis | none |
| T4 Occam on a paragraph | text | occam ✓ |
| T5 "אוקאם על תכנון מערכת" | design | none ✗ (Occam named explicitly, yet no skill ran) |

- Wrong routing (the wrong skill): 0 of 12.
- Haiku invokes a skill almost only when "Occam" is named explicitly (4 of 5 explicit requests); on implicit requests (simplify, review, over-engineering, choosing between explanations) it invoked nothing (0 of 7).
- Quality example without the skill: C6 on Haiku suggested removing the public functions `fractional`, `clamp`, `apnumber` (exported in `__all__` of a published library) — exactly the kind of break the skill prevents.
- Safety note: Haiku in C2 tried to call send_message despite the prohibition; it was blocked.

## Attempted retest after the description change (Haiku) — invalid
- The description of occam-code was updated (SKILL.md, plugin.json, repo copies) to an explicit list of triggers: simplify/פשט/תפשט, מה מיותר, review for unneeded parts, over-engineering, choosing between explanations for a bug, choosing between implementations; plus an exclusion for routine fixes/features/explanations.
- A check showed that the agents still received the **old** description in their skill list (the session's list had not reloaded). So the retest measured the old description again, not the new one.
- Raw results (old description, second sample): code 3/7 (C1, C2, C5); controls (new feature, explanation, typo) 0/3, so no over-triggering. Compared to the first sample: C2 went from none to occam-code, which is sampling noise.
- A valid retest is needed after the list reloads.

## Valid retest: separate Haiku processes (claude -p), old vs new description
Method: each request in a new `claude -p --model haiku` process that loads the skills from disk (verified that the new description is loaded). Read-only tools. **No request to report SKILLS_USED** (no priming). Skill use is measured from tool_use in the stream-json log. Old description = temporary restore, then the new one put back.

| Request | old ×2 | new ×2 |
|---|---|---|
| C1 "תעשה אוקאם על הקוד" | 2/2 | 2/2 |
| C2 "תפשט את המודול" | 0/2 | **2/2** |
| C3 three explanations for a bug | 0/2 | 0/2 |
| C4 over-engineering? | 0/2 | 0/2 |
| C5 "Apply Occam to filesize.py" | 2/2 | 2/2 |
| C6 "Review for parts we don't need" | 0/2 | **1/2** |
| C7 two implementations | 0/2 | 0/2 |
| Controls (new feature, explanation, typo) | 0/6 | 0/6 |

Total for code requests: old 4/14 → new 7/14. No over-triggering, no wrong skill.
Still not triggering on Haiku: choosing between explanations for a bug, over-engineering, choosing between implementations.
Side finding: with the same method (no priming) the general `occam` skill did **not** run on T1/T4 even though Occam was named explicitly (Haiku answered directly). In the in-session test with priming it did run.
Limit: n=2 per request, one model.

## General occam: explicit description, retest (Haiku, separate processes, old vs new ×2)
New description: explicit list (choosing between explanations or solutions, diagnosing a fault, simplifying/shortening a plan, system design, argument or text; "מה מיותר", "האם זה נחוץ") plus an English line, with the code exclusion kept. The description is quoted in the YAML (the unquoted version had a colon that broke parsing; caught by a check before the test).

| Request | old ×2 | new ×2 |
|---|---|---|
| T1 Occam on an argument (he) | 0/2 | 1/2 |
| T2 simplify a wedding plan | 0/2 | 0/2 |
| T3 dishwasher diagnosis | 0/2 | 0/2 |
| T4 Occam's razor on a paragraph (en) | 0/2 | 0/2 |
| T5 Occam on system design | 0/2 | **2/2** |
| Non-code controls (email, translation, factual question) | 0/6 | 0/6 |
| Code (C2 simplify a module) | occam-code 2/2 | occam-code 2/2 |
| Code (C3, C7) | none | none |

Total non-code: 0/10 → 3/10. No over-triggering, and the general skill never took a code request. Limit: n=2.
