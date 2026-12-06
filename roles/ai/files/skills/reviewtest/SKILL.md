---
name: reviewtest
description: Guidelines for writing, reviewing, modifying, or refactoring tests. Defines language-agnostic conventions with language-specific references. Edits test files directly without approval.
---

Review, write, modify, or refactor tests for the requested files. Edit test files directly and run tests to verify changes.

## Workflow

1. Collect target paths from the user request.
   - Ask and wait if no paths are given. Report and stop if a path does not exist.
   - Expand directories recursively (`git ls-files --cached --others --exclude-standard -- <directory>` in a git repo; list all files outside). Exclude `.git/`, `node_modules/`, `.venv/`, `venv/`, `__pycache__/`, `dist/`, `build/`, `coverage/`.
   - Pair each source file with its matching test file, and each test file with its source file under test.
   - Skip credential files (such as `.env`, `*.pem`, `*.key`, `.vault_pass`, or service account keys) and report them.
   - Report and stop if the target list is empty. Ask for confirmation if it exceeds 30 files.
2. Read `AGENTS.md` and test runner configs (`pyproject.toml`, `jest.config.*`, `package.json`) if present. Rules in `AGENTS.md` take priority.
3. Read each matching language reference once (for other languages or runners, use common rules only):
   - Python (`pytest`, `.py`): `references/python.md`
   - TypeScript / JavaScript (`Jest`, `.ts`, `.tsx`, `.mts`, `.cts`, `.js`, `.jsx`, `.mjs`, `.cjs`): `references/typescript.md`
4. For each source/test pair: read both files, list the source behaviors, map existing tests to behaviors, and add, simplify, rename, or remove tests. Apply all rules to existing tests too.
5. Run changed test files with the project test runner per `AGENTS.md` and the language reference.
6. Report the changes and test outcome.

## Suppression Comments

Do not add linter or type-checker suppression comments. Fix the root cause.
Exception: a type-checker suppression or targeted cast is allowed when intentionally passing a wrong type or building a minimal stub for a large type (see the language reference).

## Test Selection

- Fewer and simpler tests are better. Test behavior, not coverage numbers.
- Keep or add a test only if a source change can fail it while all other tests pass. Otherwise remove or omit it (for example, move the assertion into another test that runs the same path, or drop tests combining independent conditions already tested separately).
- Remove or omit tests that need many stacked mocks (implementation details) or check internal invariants or type narrowing instead of runtime behavior.
- Use only the setup and mocks the behavior needs. Do not put conditionals in a test body.
- Use a loop only to prepare test data, never for assertions. Use parametrized tests instead.

## Test Organization

- Follow project conventions for test location and naming (see the language reference for defaults).
- Group related tests by function, class, component, or behavior.
- Name each test after the condition and expected result. Rename vague names (`test_1`, `test_success`, `test_basic`, `works`).
- Add a comment or docstring only for context the name cannot hold (such as setup reasons or related bugs). Remove comments that repeat the test name.

## Mocking and Isolation

- Mock only external boundaries (HTTP clients, API services, router, timers, globals). Do not mock the unit under test or pure helpers unless needed to trigger an error path.
- Restore faked timers, globals, and spies after each test.
- Assert on mocks the test created, not through typed attributes of the unit under test.
- Assert only the call arguments or fields that matter, unless the full payload is under test.

## Rules

- Edit test files only. Never edit production source code.
- If a test fails because of a source bug, report the bug instead of changing the source code.
- Do not commit changes. Leave them for user review.
