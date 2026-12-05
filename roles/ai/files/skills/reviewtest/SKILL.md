---
name: reviewtest
description: Follow these guidelines when you write, review, modify, or refactor tests. Defines language-agnostic conventions for test selection, structure, mocking, and verification, with language-specific references.
---

Review, write, modify, or refactor tests for the files in the user request. Edit the test files directly and run the tests to verify your changes.

## Workflow

1. Identify the target source files and test files.
   - If the user passed a directory, expand it recursively. In a git repository, use `git ls-files --cached --others --exclude-standard -- <directory>`. Exclude generated and vendored directories (`.git/`, `node_modules/`, `.venv/`, `venv/`, `__pycache__/`, `dist/`, `build/`, `coverage/`).
   - If the user passed a source file, find its matching test file, if one exists.
   - If the user passed a test file, find the source file under test.
   - Do not open credential files (`.env`, `*.pem`, `*.key`, `.vault_pass`).
2. Read `AGENTS.md` and the test runner configuration (such as `pyproject.toml`, `jest.config.*`, or `package.json`) if they exist. Project-specific rules in `AGENTS.md` take priority over general defaults.
3. Read the reference for each language in the target files. Read each reference once per language, not once per file:

   | Language | File types | Reference |
   | --- | --- | --- |
   | Python | `.py` | `references/python.md` |
   | TypeScript / JavaScript | `.ts`, `.tsx`, `.mts`, `.cts`, `.js`, `.jsx`, `.mjs`, `.cjs` | `references/typescript.md` |
   | Other | any other language | none — common rules only |

4. For each source file and test file pair:
   1. Read the source file under test and the existing test file, if one exists.
   2. List the behaviors of the source file. Map each existing test to a behavior.
   3. Add, simplify, rename, or remove tests. Apply all common rules and language reference rules to existing tests in the file too.
5. Run the changed test files with the project test runner. Follow the command rules in `AGENTS.md` and the language reference.
6. Report the changes and the test outcome. Do not commit changes. Leave changes for the user to review.

## Suppression Comments

Do not add linter or type-checker suppression comments (such as `# noqa`, `# type: ignore`, `eslint-disable`, `// @ts-ignore`, or `// @ts-expect-error`). Fix the root cause.

Exception: a type-checker suppression or targeted cast is allowed when a test passes a value of the wrong type on purpose. See the language reference for the preferred form.

## Test Selection

Fewer and simpler tests are better. Test behavior, not coverage numbers.

Keep or add a test only if a change to the source code can make this test fail while all other tests pass. Otherwise, remove the test or do not add it. Common cases:
- Another test already runs the same path. Move the assertion into that test.
- The conditions are independent and already tested separately.

Also remove a test, or do not add it, in these cases:
- The test needs many stacked mocks. It tests implementation details.
- The test checks internal invariants or type-narrowing assertions instead of runtime behavior.

Keep each test simple:
- Use only the setup and mocks that the behavior needs.
- Do not put conditionals in a test body.
- Use a loop in a test body only to prepare test data. Do not assert inside a loop. Use parametrized tests instead.

## Test Organization

- Follow the project convention for test file location and naming. See the language reference for defaults.
- Group related tests by function, class, component, or behavior.
- Name each test after the condition and the expected result. Rename vague names such as `test_1`, `test_success`, `test_basic`, or `works`.
- Add a comment or docstring only for context that the test name cannot hold, such as why a setup is needed or a related bug. Remove comments and docstrings that only repeat the test name.

## Mocking and Isolation

- Mock only external boundaries (HTTP clients, API services, router, timers, or global objects). Do not mock the unit under test or pure helpers unless needed to trigger an error path.
- Restore any faked timers, globals, or spies after each test so tests stay isolated.
- Assert on the mock object that the test created. Do not assert through typed attributes of the object under test.
- Check only the arguments that matter to the behavior. When a call takes many arguments or fields, check only the relevant fields unless the full payload is the behavior under test.
