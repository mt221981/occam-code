# occam (general, Hebrew) vs occam-code (SKILL.en.md): consistency and Occam audit

Files:
- General: <plugins-dir>/occam/skills/occam/SKILL.md (~200 words)
- Code: /home/user/occam-code-review/SKILL.en.md (~1430 words, including frontmatter)

Code skill word counts by section (approx.): preamble/modes 165, Necessity 210, Assumption 103, Build 268, Diagnose 223, Cut 223, Check and stop 127, Output 95.

---

## A. Principle-by-principle consistency

| # | General principle (quote, with translation) | Code skill | Verdict |
|---|---|---|---|
| 1 | Motto: "אין להניח ריבוי ללא הכרח. *Pluralitas non est ponenda sine necessitate.*" ("Plurality must not be posited without necessity.") | L8: "Entities must not be multiplied beyond necessity." | **Honored, but the wording changed.** The general skill quotes Ockham's actual wording, which is about *positing plurality*. The code skill uses the later formulation (Clauberg/Poncius), which is about *entities*. The meaning is close. Still, the general skill's version fits its own "assumption = anything posited (claim, step, word)" better than "entities" does. Cosmetic. |
| 2 | Three sources of necessity, and only three: "ניסיון / היגיון / סמכות" (experience / logic / authority) | L25-27: Experience / Logic / Authority, each with a code-specific gloss | **Specialized, faithfully.** |
| 2a | Experience: "נצפה ישירות, בפרט מסוים. הכללה אינה תצפית." ("Observed directly, in a specific case. A generalization is not an observation.") | L25: "One run is evidence for that run. Generalizing from it requires showing that the other cases are of the same kind." | **Specialized.** The code skill allows generalization when sameness is shown, which is really logic layered on experience. Consistent. |
| 2b | Logic: "מובן מאליו, או נובע בהוכחה מהכרחים אחרים" ("Self-evident, or follows by proof from other necessities.") | L26: "follows from the meaning of the terms, or a conclusion that follows from known necessities. State the link." | **Specialized**, and "State the link" adds a useful obligation. |
| 2c | Authority: "הדרישה, המפרט, החוק" ("the requirement, the spec, the law") | L27: "The requirement, the spec, the interface contract, or the project's instructions." | **Specialized.** |
| 2d | "מה שאין לו אחד מהשלושה אינו הכרח, גם אם הוא מקובל, נוח או יפה." ("Whatever has none of the three is not a necessity, even if it is accepted, convenient or beautiful.") | Not stated outright. Partly implied by "Find a source for each necessity" (L23). | **Omitted as a sentence.** In code this matters: "it's the convention / best practice / cleaner" is exactly the over-engineering justification it should reject. |
| 2e | (no counterpart) | L29: "An existing test is binding until an authoritative source shows otherwise." | **Extension, with mild tension.** This gives existing tests a presumption of necessity with no fourth source behind it. It is defensible: a test reads as a recorded authority decision. But the skill should say that is the basis ("a test is treated as recorded authority"). Otherwise it reads as a fourth source, which the general skill forbids ("ורק בהם", "and only these"). |
| 3 | Assumption = "כל מה שמניחים: טענה, סיבה, רכיב, שלב, מילה." ("Everything that is posited: a claim, a cause, a component, a step, a word.") | L33: "An assumption is a condition whose violation changes a required result. Every component assumes something" | **Redefined (specialization with a shift).** In the general skill the component *is* the assumption. In the code skill the component *carries* assumptions (conditions). This is a useful refinement for code, because it makes hidden costs countable. But the skill uses the term both ways: "Check and stop" Q1 ("If your change added it: cut it") treats the assumption as the added thing. Minor internal inconsistency. |
| 4 | "שם אינו דבר... מילה אינה מסבירה ואינה מכסה הכרח." ("A name is not a thing... A word neither explains nor covers a necessity.") | L39: "A name is not a thing. 'Order manager' does not explain why `OrderManager` exists: follow the calls and check what breaks without it." | **Honored and specialized.** The general skill's check, "new thing or just a new word for existing details?", is only partly carried over. The code version tests whether the entity is needed, not whether it is a new label for existing parts (for example, a wrapper or alias). |
| 5 | Build: "להתחיל מכלום. להניח רק כשהכרח נשאר בלי כיסוי." ("Start from nothing. Posit only when a necessity is left uncovered.") | L43: "Start from zero new assumptions. Follow the code path... find what already covers the requirement." | **Specialized.** "New" makes existing code the baseline. This is correct for code: you start from the repository, not from nothing. |
| 6 | "לשווא נעשה ברבים מה שאפשר במעטים: הנחה אחת שמכסה כמה הכרחים קודמת לכמה הנחות." ("It is vain to do with more what can be done with fewer: one assumption covering several necessities comes before several assumptions.") | L45: "One rule that covers several cases is better, as long as it does not widen the scope of the task... Before merging similar code, check whether a change in one requirement forces the same change in the other." | **Specialized with guards.** The co-change check stops false unification (DRY of coincidental similarity). Consistent: if two cases do not share a rule, one assumption does not really cover both. |
| 7 | Reverse direction on existing material: "לכל הנחה, לשאול על איזה הכרח היא מצביעה." ("For each assumption, ask which necessity it points to.") | Cut L69: "For each removal candidate, state a case where removing it would change a required result..." | **Specialized, with the burden of proof shifted.** See #8. |
| 8 | Check: "הנחה בלי הכרח? לחתוך." ("Assumption without necessity? Cut it.") | L69: "Not finding a necessity is not evidence that there is none." L71: "Do not remove validation, error handling, logging, security checks, or tests without positive evidence that they are not needed." L79: "An existing assumption is removed only through 'Cut', and in a review it is only reported." | **Partial contradiction, deliberate and justified.** The general rule cuts on the *absence* of a found necessity. For some categories of existing code, the code skill requires *positive evidence of non-necessity*. This reverses the burden of proof. It can be reconciled through the general skill's own Limit ("מה שנחתך לא הופרך", "what was cut was not refuted") and the fact that in code, observing all callers is often impossible. The eval evidence supports it: round 11, runs without the skill removed public `retryForever`. The skill should say once *why* it departs (removal is itself a change with consequences, and absence of evidence is weak when consumers are unobservable). Without that reason it reads as inconsistency with the parent. |
| 9 | "הכרח בלי כיסוי? להניח." ("Necessity without coverage? Posit.") / "כששתיהן ריקות, לעצור." ("When both are empty, stop.") / "שתי שאלות, ורק שתיים" ("Two questions, and only two") | L77-82: "Two questions only: 1. Assumption without necessity?... 2. Necessity without coverage?... When both are empty, stop." | **Honored nearly verbatim**, specialized for review (report only) and for added vs. existing assumptions. |
| 10 | Limit: "התער שופט מה מותר להניח, לא מה קיים." ("The razor judges what may be posited, not what exists.") | Not stated. | **Omitted.** This is the principle that would justify #8 and #2e, so its absence makes those rules look ad hoc. |
| 11 | "מה שנחתך לא הופרך, והעולם רשאי להיות מורכב. הכרח חדש פותח את הבנייה מחדש." ("What was cut was not refuted, and the world may be complex. A new necessity reopens the build.") | L86: "What was cut was not refuted. A new necessity reopens the build." | **Honored**, except that "the world may be complex" is dropped. The "justified addition" example partly does that job. |
| 12 | Tie: "שתי בניות עוברות? זו עם פחות הנחות קודמת, ואת התיקו שוברת תצפית חדשה, לא טעם." ("Two builds pass? The one with fewer assumptions comes first, and a new observation breaks the tie, not taste.") | L84: "A solution is better only when its list of assumptions is contained in the other's. Otherwise it is a tie: look for a deciding observation, and without one, present the tie and keep the existing implementation if it suffices." | **Contradicts in its criterion, consistent in spirit.** The general skill ranks by *count* (fewer wins). The code skill ranks by *set inclusion* (a strict partial order), so "3 vs 5 different assumptions" is a tie in code but a win in the general skill. The code version is more rigorous, because assumptions are not commensurable, but it is a different rule. Also, "keep the existing implementation" is a default under a tie, which the general skill does not have. It is not "taste", but it is an extra tie-breaker (incumbency). Both departures are defensible. Neither is flagged as a departure. |
| 13 | Output: "התוצאה. בהסבר או בהחלטה, ליד כל הנחה שנשארה ההכרח שלה ומקורו" ("The result. In an explanation or decision, next to each remaining assumption, its necessity and its source.") | L90: "Lead with the result... Cite a source only for a claim the decision rests on, in plain words." | **Relaxed (partial contradiction).** The general skill requires necessity + source for *every* remaining assumption. The code skill requires it only for decision-bearing claims and drops the "experience/logic/authority" labels. This is reasonable for code PR output length, but auditability is lost. |
| 14 | Trigger scope (description) | see D | Overlapping |

Additions with no counterpart in the general skill (specializations or new entities): the mode routing (L12-15), the "cannot ask" fallback (L19), the non-functional necessities checklist (L23), the test-binding rule (L29), the Diagnose section (entirely new; the general skill only names "diagnose a failure" in its trigger), the public-interface definition (L71), and lock-in tests (L73).

---

## B. Occam's test applied to the code skill

Criterion: a rule stays only if it covers a necessity. Here a necessity is (a) a constraint the general skill does not already impose, and that a competent engineer/model does not reliably apply on its own, or (b) one backed by eval evidence (rounds 4-11).

### Genuinely necessary (keep)
- **"Cannot ask" fallback (L19, ~40 words).** Agents often run non-interactively. Without it, "ask" deadlocks or turns into guessing.
- **Review mode "without editing: report..." (L14, ~25 words).** A real constraint that the general skill lacks.
- **Test-binding paragraph (L29, ~75 words).** Prevents the "delete the test to pass" failure, which models really do. Keep it, but name its source (see A#2e).
- **Assumption definition + name rule (L33, L39, ~45 words).** Core translation of the principle into code.
- **Build: scope guard "Remove only what the task asked for or what your change added" (L49, ~30 words) and "Compare only solutions that cover the same necessities... call site" (L47, ~50 words).** Both are non-obvious and Occam-specific. The second is the key insight that pushing responsibility to callers *increases* assumptions.
- **Cut, whole section (~220 words).** Eval-backed. Round 11: without the skill, public `retryForever` was removed in 2/2 runs. Round 10: lock-in tests went from 3/6 to 8/8 after the "even if the cut does not touch it" wording. The public-interface definition is long but every clause was earned by a scenario.
- **Check and stop (~125 words).** Direct specialization of the general skill's core loop.
- **Diagnose: cause in both directions (L59, ~35 words), no-guess on-site instruction (L61, ~35 words), fix at first departure from contract / external violator (L65, ~80 words).** Non-trivial and Occam-relevant: they stop speculative fixes, which are assumptions without an experiential source.

### Candidates for removal or compression (adds nothing beyond the general skill or competent practice)
1. **Assumption examples: cache / retry / shared function (L35-37, ~60 words).** These are textbook engineering knowledge. The shared-function bullet duplicates Build L45 ("check whether a change in one requirement forces the same change in the other"). One example would do, or none.
2. **"Example, missing value" (L51, ~70 words)** together with the **Output example quote (L92, ~40 words)**. The same `parse_limit` / zero story is used twice. The Python `or` vs. default subtlety is competent-engineer knowledge. Keep at most one (the Output quote shows format, so that one is more useful).
3. **Diagnose, first paragraph (L57, ~45 words): minimal repro, separate observation from explanation, cheapest discriminating observation.** Standard debugging practice. "Separate observation from explanation" is the only line tied to the sources model. Compress to one sentence.
4. **"Example, empty list" (L63, ~50 words).** Generic debugging illustration. Candidate.
5. **Mode list (L12-15, ~50 words, minus the review line).** "Implementation: necessity, assumption, build" and similar lines are routing labels, and the headings already imply the order. The general skill itself warns that a name is not a thing. Keep the review constraint and drop or shorten the rest. (Caveat: the routing may help weaker models skip Diagnose on non-bugs. Check with evals.)
6. **"Example, justified addition" (L53, ~65 words): partial.** Keep the point, which is that the razor permits *adding* a component when a necessity requires it (this guards against over-simplification). The details (normalized key, `NULL`, soft deletes, conflict error) are database craft and can be cut to one clause.
7. **Non-functional checklist (L23, ~25 words): borderline keep.** A competent engineer knows these. But it is the main guard against over-simplification ("this check has no visible necessity" when the necessity is security or concurrency), so it is cheap insurance.

Estimated removable: about 250-330 words, roughly 20%, with no loss of constraint. By the skill's own Experience rule, confirm with the existing eval harness (H2/H4/TS scenarios, Haiku). Examples sometimes carry weight for small models that the wording alone does not.

---

## C. Risk of the opposite failures

### Over-simplification (cutting what is needed)
- **Underscore heuristic is Python-centric (L71).** "A name without a leading underscore is not by itself a public interface" carries over to TS (round 11), but not obviously to Go (capitalized exports), Rust (`pub`), Java/C# (`public`), or C headers. An agent in those languages may treat exported symbols as private. Better: "a name the language exports from a published package".
- **"remove code with no such route" (L69).** The listed routes (published interface, configuration, loaded by name) miss framework conventions: DI containers, decorators and registries, pytest fixtures and conftest, Django signals/admin autodiscovery, `entry_points` in pyproject, reflection-built names, serialization fields read by other services, DB migrations. "Configuration" covers only some of these. An empty grep plus no listed route can still remove live code.
- **Output relaxation (A#13).** Dropping source labels for every remaining assumption makes it harder for a reviewer to catch a kept-or-cut decision that rested on nothing.
- **Bug mode skips "Assumption" (L13).** The fix step is in Diagnose, but the assumption list (which surfaces what a fix newly assumes) is not invoked for bugs. "Check and stop" Q1 partly covers this.

### Adding unneeded entities (procedure for its own sake)
- **Lock-in tests "even if the cut does not touch it" (L73).** This adds tests outside the requested change and conflicts with Build's own scope guard ("as long as it does not widen the scope of the task", L45) and L49. Its necessity source is mainly the eval harness, whose hidden tests check exactly those ADR-backed behaviors, so there is a risk of overfitting to the evals. In real repos it may bloat simplification PRs. It also partly justifies itself, since the skill is about locking in what it chose to keep. Consider narrowing to "necessities your cut could plausibly affect", or "...or report them as untested".
- **Four named modes.** Vocabulary that, by the general skill's own standard, may be "a new word for existing details" (see B#5).
- **Diagnose as a whole.** It is a second methodology (scientific debugging) inside an Occam skill. Most of it is justified, but its opening paragraph is procedure a competent engineer already follows.
- **Subset tie rule + incumbency (L84).** This makes nearly every comparison a tie that keeps existing code. That is not an added entity, but it biases toward *keeping* complexity, which is the under-cutting side of the razor, while the general skill's count rule would cut.
- **Duplicated `parse_limit` example** (Build + Output): redundant text.

---

## D. Trigger overlap

- General: "להפעלה כשמבקשים אוקאם / Occam, או כשצריך לבחור בין הסברים או פתרונות מתחרים, לאבחן תקלה, או לפשט קוד, תכנון, טיעון או טקסט." ("Use when Occam is requested, or when choosing between competing explanations or solutions, diagnosing a failure, or simplifying code, design, an argument or text.")
- Code: "Applies Occam's razor to code... Use when someone asks for Occam, or when weighing competing explanations for a bug, alternative implementations, or whether complexity is justified (over-engineering). Not for every routine fix or refactor."

Conflicts:
1. **Both claim the bare keyword "Occam".** In a coding session, "apply Occam here" matches both. The code skill's English description that leads with "to code" will usually win for English requests. A Hebrew request about code ("תפעיל אוקאם על הפונקציה", "run Occam on the function") is likely to load the general skill, which lacks the code safeguards (public interface, tests, review-without-edit).
2. **The general skill is broader in exactly the code domain.** It explicitly lists "לאבחן תקלה" ("diagnose a failure") and "לפשט קוד" ("simplify code") with no "not for routine" exclusion. So the general skill may load on ordinary bug or simplification tasks, where the code skill deliberately does not. That is overtriggering of the less suitable skill.
3. **The code skill's description omits two of its own modes:** "simplify"/"simplification" (the word never appears in its trigger; "over-engineering" only partly stands in) and "review". "Simplify this module" will therefore match the general skill's "לפשט קוד" (and the built-in `simplify` skill), not occam-code. "Review" requests go to `code-review`.
4. **No cross-reference.** Neither description says when to defer to the other.

Recommended fix: add to the general description "(for source code, prefer occam-code)", or remove "קוד" ("code") from its list. Add "simplify" (and possibly "review for unnecessary complexity") to the code description, and a Hebrew keyword such as "אוקאם" ("Occam"), so Hebrew code requests route correctly.

---

## Bottom line
The code skill is a faithful, mostly well-argued specialization. Three substantive departures are not labeled as departures: the burden-of-proof reversal for removing existing code, subset-instead-of-count tie-breaking with incumbency, and relaxed output sourcing. All three are defensible, and one sentence each, ideally reusing the general skill's omitted "the razor judges what may be posited, not what exists", would make them consistent. Roughly 20% (examples and generic debugging advice) could be cut. Confirm with evals first. The main real risks are the Python-centric public-name rule, framework-convention "dynamic routes", and scope creep from lock-in tests. Trigger overlap is real, especially for Hebrew requests and for "simplify" requests about code.
