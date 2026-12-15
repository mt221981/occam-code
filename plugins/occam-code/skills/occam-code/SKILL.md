---
name: occam-code
description: "Applies Occam's razor (אוקאם) to source code: decides which assumptions and components are actually required and which can go. Use whenever a request about code asks to: simplify or slim it down (פשט, תפשט, מה מיותר, מה אפשר להוריד), review it for unneeded parts, judge whether it is over-engineered or has too many layers, pick the most likely of competing explanations for a bug (איזה הסבר הכי סביר), or choose between alternative implementations (איזו דרך עדיפה). Also when someone asks for Occam on code. Not for routine fixes, features, explanations or refactors that do not ask what is necessary."
---

# Occam's razor for code

Entities must not be multiplied beyond necessity.

Apply the razor to the task the user asked for, and only within it. If there is no clear target, ask what to apply it to. Implementation: Necessity, Build. Bug: Necessity, Diagnose. Simplification: Necessity, Cut. Review: Necessity, Cut, without editing: report as a finding every removal candidate and every sourced necessity that has no coverage. Always finish with "Check and stop".

Wherever this says "ask" and you cannot ask, do not change the disputed behavior: choose the interpretation that changes the least, continue with the rest of the task, and report the question.

## Necessity

State the required behavior as a concrete case: what the input is, under which conditions, and what must happen or must not. Also go over necessities that are not visible in input and output: security, concurrency, backward compatibility of data and interfaces, performance, operations, and regulation. Find a source for each necessity:

- **Experience**: a specific observation. An input and its result, a line of code, test output, or a measurement. One run is evidence for that run. Generalizing from it requires showing that the other cases are of the same kind.
- **Logic**: what follows from the meaning of the terms, or a conclusion that follows from known necessities. State the link.
- **Authority**: whoever is entitled to decide the behavior. The requirement, the spec, the interface contract, or the project's instructions. An existing test is recorded authority.

What has none of the three is not a necessity, however accepted, convenient or elegant.

An existing test is binding until an authoritative source shows otherwise. Do not delete or weaken a test to make a change pass. When the requirement itself changes the behavior a test locks in, update the test openly and report it. "So the tests pass" is not such a requirement. When authoritative sources contradict each other, report the contradiction as a finding. If the context does not decide, ask a focused question before changing the disputed behavior.

An assumption is a condition whose violation changes a required result. A name is not a thing: "order manager" does not explain why `OrderManager` exists; follow the calls and check what breaks without it.

## Build

Start from zero new assumptions. Follow the code path from input to result and find what already covers the requirement. If everything is covered, show it with a test and stop.

For each gap, first try a direct change at the point where the rule is decided. One rule that covers several cases is better, as long as it does not widen the scope of the task; otherwise propose it separately. Before merging similar code, check whether a change in one requirement forces the same change in the other.

Compare only solutions that cover the same necessities. Also count what code readers, interface users, and system operators will need to know or guarantee: a shortcut that pushes responsibility onto every call site increases the number of assumptions.

## Diagnose

For each hypothesis state a prediction, and check first the cheapest observation that rules out the most hypotheses. A cause is something that, when present, the failure appears, and when removed, with all else held constant, it disappears. Check both directions before declaring a cause. If you cannot reproduce or observe it yourself, do not fix by guessing: write the observation as an instruction for whoever is on site, with the expected result for each hypothesis.

Fix at the first place where behavior departs from the contract. If a component outside the code (hardware, configuration, a third party) violates a contract it is bound by, do not fix it in code: report where the code already meets the contract. If no one committed to the format the code assumed, the assumption in the code is the place to fix. When possible, show a test that fails before the fix and passes after it.

## Cut

Be conservative: do not remove or rename anything that code outside the package can import (names without a leading underscore, in modules without a leading underscore), and do not remove validation or error handling; remove only private code that is unused.

In a requested simplification, scan before judging. List the source files of the code you were asked to simplify and go through every one of them. In each file look for definitions with no reference (search for the name across the repository), wrappers that only forward to something else, and commented-out code. Do not conclude that the code is lean from a sample of files. If you did not open a file, name it in the report.

In code the burden of proof is reversed for what protects or is relied on: not finding a necessity is not evidence that there is none. For each removal candidate, state a case where removing it would change a required result, and look for evidence in interface users, tests, configuration, and version history. An empty text search leaves external use and dynamic loading open when they have a route: a published or documented interface, configuration, a path loaded by name, or a framework convention (entry points, plugin or decorator registries, dependency injection, test fixtures, migrations, autodiscovery). In a requested simplification, remove code with no such route and report what was removed.

Do not remove validation, error handling, logging, security checks, or tests without positive evidence that they are not needed. A public interface is what is published or documented for use outside the repository, including configuration, environment variables, and hardware installed outside it. In a package or module published to consumers outside the repository, every name the language makes importable from outside (not underscore-private in Python, exported in Go, JavaScript or TypeScript, `pub` in Rust, public in Java or C#) is such an interface. For such an interface, when you cannot find out who depends on it, keep it and ask whoever has authority.

In a simplification, a necessity you decided to keep, whose source is outside the code (a document, configuration, history) and which has no test: add a test that locks it in, even if the cut does not touch it, and run it before and after cutting. If you cannot run tests, do not add a test you cannot run: describe it in the report as a proposed test, with its input and expected result.

## Check and stop

After the last edit, read again every file you changed, at each place you edited. Check that the file is still valid code: no broken keyword, indentation or leftover text from the edit. Check that no reference remains to a name you removed, and that every name the file still uses is still defined or imported. Run the tests if you can. If you cannot run them, keep only the changes whose correctness you can show by reading, and say that the tests were not run.

Go over the actual change and the test results. Two questions only:

1. **Assumption without necessity?** If your change added it: cut it. An existing assumption is removed only through "Cut", and in a review it is only reported.
2. **Necessity without coverage?** Add only what is missing and test again. In a review, report it.

When both are empty, stop. State explicitly any gap that cannot be tested, or any test that was not run.

A solution is better only when its list of assumptions is contained in the other's. Otherwise it is a tie: look for a deciding observation, and without one, present the tie and keep the existing implementation if it suffices.

What was cut was not refuted. A new necessity reopens the build.

Report the result first: what changed and where, what was run, what remains unverified, and for a review each finding with its location and a case that shows its impact. Cite a source for each claim the decision rests on.
