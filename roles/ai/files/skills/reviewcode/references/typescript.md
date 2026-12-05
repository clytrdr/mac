# TypeScript and JavaScript review reference

Applies to `.ts`, `.tsx`, `.mts`, `.cts`, `.js`, `.jsx`, `.mjs`, and `.cjs`.

If the project has an `eslint.config.js` or a `tsconfig.json`, read it first. It tells you which rules and compiler options are already enforced. Do not suggest a rule or a compiler option that the configuration already enforces.

In addition, apply current, widely recommended TypeScript practices. Do not invent project-specific rules.

## Test files

For a TypeScript or JavaScript test file, the conventions in the `reviewtest` skill take priority over general practice. Read `../reviewtest/SKILL.md` and `../reviewtest/references/typescript.md` (from the `reviewcode` directory) before you report a finding on a test file. Report a deviation from those conventions as a finding. Do not report a pattern the skill asks for, such as instantiating an Angular component with `Injector.create` and `runInInjectionContext` instead of `TestBed`.

## Angular

Applies when `angular.json` exists at the project root.

Review against current Angular recommendations: subscription cleanup, signals, change detection, standalone components. Before you report a naming finding, search the neighboring files and compare the names. To check the current API of an Angular symbol, look it up with Context7. Look up each symbol once.

### Build check

AOT compilation checks template bindings against component types.

- During the review pass (step 5 of `SKILL.md`), run `ng build` once per run. Merge the template type errors into the findings.
- After the fixes (step 8), run `ng build` again if a fix changed a template or a component. Report a new error.
- `ng build` writes the build output directory (`dist/` by default). Say so once in the report.
- If `node_modules` is missing, skip these commands and say so once — do not run `npm install`.
