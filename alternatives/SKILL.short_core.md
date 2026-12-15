---
name: occam-code-short
description: "Occam's razor for simplifying code: remove what is unneeded, keep what outside code relies on."
---

# Simplify code (short)

1. **Be conservative.** Do not remove or rename anything that code outside the package can import (names without a leading underscore, in modules without a leading underscore), and do not remove validation or error handling; remove only private code that is unused.

2. **Scan every file before judging.** List the source files you were asked to simplify and open each one. In each, look for definitions with no reference (search for the name across the whole repository, including configuration such as pyproject.toml entry points, and documentation), wrappers that only forward to something else, and commented-out code. Do not conclude the code is lean from a sample of files.

3. **Re-read after editing.** Read every place you edited. Check that the file is still valid code (no broken keyword, indentation or leftover text), that no reference to a removed name remains, and that every name still used is defined or imported. Run the tests if you can. If you cannot, keep only changes whose correctness you can show by reading.

Report what you removed and where, and what was not run or verified.
