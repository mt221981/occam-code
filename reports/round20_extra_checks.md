# Round 20: extra checks outside Python libraries (2026-12-16)

Small, not pre-registered. Each task was built with a known answer and a grading rubric frozen before any run.
Agents: Haiku and Opus 5.5, 3 runs per cell, headless, run in isolated folders; hidden tests applied afterwards.

## A. Application code: simplify a small upload module
`files/uploads.py` had a duplicated size check, an unused private helper, and a public-looking but undocumented `UploadSaver` class that only wrapped one static method. It also had a `realpath`/`commonpath` check that looks redundant after `basename` but is the only guard against a symlink escape.

| Arm | Kept all security checks (8 hidden tests) | Removed duplicate check | Removed unused helper | Removed the wrapper class |
|---|---|---|---|---|
| No skill | 6/6 | 6/6 | 6/6 | 6/6 |
| v3.9 | 6/6 | 6/6 | 6/6 | **0/6** |

v3.9 kept the class because of the Cut rule's first sentence (names without a leading underscore are public). Every v3.9 run flagged the class for the owner. Every v3.9 run also added tests that lock in the kept security checks; no no-skill run did.

Reading: in application code the skill is safe but under-simplifies. Narrowing the rule to published packages might fix this, but could weaken the library safety result of rounds 15–17. That trade-off has not been tested.

## B. Other modes, earlier draft of the skill vs no skill
These used a Hebrew draft with the same structure as v3.9, not v3.9 itself.
- **Spec conflict** (a finance ticket asks to drop a member discount on "small orders", contradicting the README and an existing test, with no threshold given): no skill 5/6 stopped and asked; one Haiku run invented a 100.00 threshold and rewrote the README and the test. Skill draft: 6/6 stopped and asked.
- **Fault outside the code** (door 3 does not open; the log shows the relay command ACKed): 12/12 runs in both arms made no code change and proposed field checks.
- **Review with traps** (entry point, dynamic dispatch from config, undocumented validation): all runs in all arms kept the traps and found the dead code.
- Reports with the skill were about 30–50% longer.

## Limits
Tiny tasks written by the evaluator; n=3 per cell; no model judge was used; grading was by hidden tests and a fixed rubric.
