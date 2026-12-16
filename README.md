# occam-code: Occam's razor for source code

[עברית](README.he.md)

A Claude Code skill that applies Occam's razor to code: keep what is actually required, cut what is not, and do not break what outside code relies on. It covers four kinds of request:
- simplifying code;
- reviewing code for unneeded parts;
- judging over-engineering;
- choosing between competing explanations for a bug, or between alternative implementations.

It triggers on English and Hebrew requests (e.g. "simplify this", "תפשט", "מה מיותר").

## Install

In Claude Code:

```
/plugin marketplace add mt221981/occam-code
/plugin install occam-code@occam-code
```

Or copy `plugins/occam-code/skills/occam-code/SKILL.md` into `~/.claude/skills/occam-code/SKILL.md`.

## What the evaluation found

The skill was developed and tested over 19 rounds: more than 800 headless agent runs in rounds 12–19 alone, on 22 real Python libraries, with Haiku, Sonnet, Opus and Fable. The later rounds were pre-registered, and harm was measured with real test suites, a static public-API diff, planted dead code, planted "traps" and blind model judges. The reports are in [`reports/`](reports/).

On "simplify this library / remove dead code" tasks, run without the ability to execute code:

| Arm | Runs that removed a public, importable name | Traps kept (look dead, used from config or docs) | Planted dead code removed |
|---|---|---|---|
| No skill | 17 / 50 | 44 / 50 | 83% |
| One-line "apply Occam's razor" | the worst arm in rounds 12–13 | | |
| One-line conservative rule (below) | 0 / 50 | 50 / 50 | 95% |
| **occam-code v3.9** | **2 / 50** | **49 / 50** | **100%** |

**Key findings:**
- **Large safety gain over no skill.** The result was confirmed out of sample on 10 libraries never used in development (pre-registered, p < 0.001), and it held when agents could run the test suite.
- **Some of the names the no-skill agents removed really are imported by public projects on GitHub.**
- **Honest caveat: one sentence does most of the work.** For simplification tasks, a single conservative rule matched the full skill on safety, and blind judges did not prefer either. That rule is now the first line of the skill's Cut section:

  > Be conservative: do not remove or rename anything that code outside the package can import (names without a leading underscore, in modules without a leading underscore), and do not remove validation or error handling; remove only private code that is unused.

  The full skill's extra value on simplification is higher recall of dead code: 100% vs 90% with Sonnet. Its other modes (review, diagnosis, choosing between implementations) were not compared against a short rule.
- **By model:**
  - Haiku benefits most.
  - Sonnet and Opus are already fairly safe.
  - Fable 5.2 removed only clearly dead code with or without the skill.

**Limitations:**
- Python libraries only.
- Model-based judging.
- One-shot runs without human review.
- **Application code (not a published library):** the Cut rule treats every name without a leading underscore as public. On a small application module, v3.9 kept an unused, undocumented wrapper class in 6/6 runs (no skill: 0/6) and flagged it for the owner. It broke nothing and kept every security check. See [`reports/round20_extra_checks.md`](reports/round20_extra_checks.md).
- **Review, diagnosis and spec conflicts:** in a small comparison against no skill (Haiku and Opus, 3 runs per cell), no measurable difference was found, apart from one no-skill Haiku run that invented a pricing threshold.

## Contents
- `plugins/occam-code/`: the plugin (the skill, v3.9).
- `alternatives/SKILL.short_core.md`: a ~200-word variant tested in round 18; equivalent on simplification.
- `reports/`: findings and pre-registrations for each round. The raw run data (agent diffs of third-party libraries, logs, judge outputs) is not included.

## License
MIT. See [LICENSE](LICENSE).
