---
name: reviewcode
description: Review one or more files or directories. Implement approved fixes.
---

Review the requested files and directories, then apply only approved fixes.

## Workflow

1. Collect target paths from the user request:
   - If the user gives no paths, ask and wait. If a path does not exist, report it and stop.
   - Expand directories recursively with `git ls-files --cached --others --exclude-standard -- <directory>` in git, or list all files (including dotfiles) outside git.
   - Keep text files only from expanded directories. Exclude lock files, binaries, and generated or vendored directories (exact names only: `.git/`, `node_modules/`, `.venv/`, `venv/`, `__pycache__/`, `__marimo__/`, `dist/`, `build/`, `coverage/`, `vendor/`, `.idea/`, caches). Keep directly specified non-binary files.
   - Never open credential files (`.env`, `*.pem`, `*.key`, `.vault_pass`, service account keys), even if specified directly.
   - Remove duplicates. Report and stop if empty. Ask for confirmation if the list exceeds 30 files.
2. Read each matching reference once per file type:

   | File type | Reference |
   | --- | --- |
   | `.py`, `.pyi` | `references/python.md` |
   | `.ts`, `.tsx`, `.mts`, `.cts`, `.js`, `.jsx`, `.mjs`, `.cjs`, `.html`, `.htm` | `references/frontend.md` |
   | `Dockerfile`, `Dockerfile.*`, `*.dockerfile`, `compose*.yaml`, `compose*.yml`, `docker-compose*.yaml`, `docker-compose*.yml`, `cloudbuild.yaml`, `.dockerignore`, `.gcloudignore` | `references/docker.md` |
   | Other text files | none — common checks only |

   For test files, also read `../reviewtest/SKILL.md` (from the `reviewcode` directory) and any matching reference in `../reviewtest/references/`. Those conventions take priority over general practice: report deviations and do not report patterns they require.
3. Read each file completely and review it without editing:
   - Check bugs, security, performance, readability, maintainability, simplification, and consistency with neighboring code.
   - Apply current best practices and matching reference checks. Do not invent project-specific rules.
   - Report hard-to-read English comments, docstrings, or docs as a nit with a plain rewrite.
4. Group findings by file and severity (most serious first). Give a line number and concrete suggestion for each:
   - **major**: bug, security issue, data loss, or behavior that does not match intent.
   - **minor**: readability, maintainability, or performance issue with unchanged behavior.
   - **nit**: optional style or wording point.

   Explicitly report clean files and skipped files (binary, credential, excluded, unreadable).
5. Present all actionable findings together and ask which fixes to apply. Wait for explicit approval.
6. Apply only approved fixes. Report each modified file and the findings addressed.

## Simplification checks

Report behavior-preserving simplifications as **minor** (or **nit** for small gains).

- Look for: deep nesting, duplicate or dead code, useless wrappers, split related logic, unclear names, comments that repeat code, and nested ternaries.
- Avoid: behavior changes, compact code that reduces readability or makes debugging harder, overloaded functions, or removing useful abstractions. Prefer explicit code.

## Rules

- Review first, fix later. Never edit files without explicit approval.
- Fix root causes. Add suppression comments (`# noqa`, `# type: ignore`, `// @ts-ignore`, `eslint-disable`) only when asked, and state the reason.
- Preserve file style unless a finding targets style.
- If a reference tool is not available, report it once and continue.
- Do not commit changes.
