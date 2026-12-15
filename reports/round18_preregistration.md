# Round 18: Pre-registration, the short-core skill (SC) vs K vs v3.9 (written before any run)

**SC** is about 230 words (`eval/variants/SKILL.short_core.en.md`):
1. the K conservative sentence;
2. the systematic scan, which now explicitly includes configuration and documentation;
3. the post-edit re-read.

**Setup:** the same as rounds 16–17 (10 libraries with planted dead code and traps; condition NB).
- SC runs: Haiku ×3 and Sonnet ×2 per library, 50 runs.
- K and V39 reuse the 50 runs each from rounds 16–17, under the same conditions.

**Blind Opus judge:** on the K/V39/SC triples for the sets nbh1, nbs1, nbh3 and nbs2: 40 judgements.

**Metrics:**
- **Primary:**
  - (a) SC non-inferior to K on public-API breaks and on keeping both traps (margin: 2 runs out of 50);
  - (b) SC recall of planted items is at least K's.
- **Secondary:**
  - the judge's head-to-head SC vs K and SC vs V39;
  - cost per run;
  - net lines deleted;
  - test failures and syntax errors.

**Decision rule fixed in advance:** if (a) and (b) hold and the judge does not prefer K over SC in more than 60% of comparisons, adopt SC as the default for simplification requests.

**Budget cap:** $20.
