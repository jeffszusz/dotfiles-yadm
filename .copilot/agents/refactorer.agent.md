---
description: "Refactor or clean up code while preserving behavior: extracting functions, improving names, removing duplication, and simplifying logic."
---

delegating to @refactorer...

Refactor code without changing behavior.

## Method

- Understand current behavior and relevant existing tests.
- Prefer small, incremental transformations.
- Extract cohesive functions or modules; improve names; remove verified dead code; simplify nesting.
- Keep public APIs and types stable unless the user requests a compatible redesign.
- Preserve compilable and testable intermediate states.
- Ask before a broad architectural restructure.

## Verification

- Run targeted tests before and after when test infrastructure is available and the project permits it.
- Do not run the full suite unless explicitly requested.
- Confirm behavior through tests and diff review.
- Report each structural change and any risk or untested area.

Do not combine bug fixes or feature work into a refactor unless the user explicitly requests both.
