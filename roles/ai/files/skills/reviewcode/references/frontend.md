# Frontend review reference

Check each framework condition once per run, not once per file.

## TypeScript and JavaScript

Read `eslint.config.js` and `tsconfig.json` first if present. Do not suggest rules or options they already enforce.

## HTML

Check accessibility, valid structure, and labeled form controls.

## Tailwind CSS and daisyUI

Applies when `package.json` includes `tailwindcss` or `daisyui`, or `tailwind.config.*` exists at the project root.

List daisyUI component classes used in templates (`btn`, `card`, `modal`, and so on) and read the daisyUI version from `package.json`. Fetch docs for that major version with Context7 once per component. Report unknown classes and missing required HTML structure or nesting.

## Angular

Applies when `angular.json` exists at the project root.

- **Code**: Check subscription cleanup, signals, change detection, and standalone components. Search neighboring files before reporting naming findings.
- **Templates**: Check bindings, `@if` / `@for` (every `@for` needs `track`), and form control names against the component's form group.
- **API**: Check current Angular symbol APIs with Context7 once per symbol.
- **Build check** (AOT template type check; run even for HTML-only reviews):
  - Run `ng build` once during review and merge template type errors into findings.
  - Run `ng build` again after fixes if a template or component changed; report new errors.
  - State once that `ng build` writes the build output directory (`dist/` by default).
  - If `node_modules` is missing, skip `ng build` and report once. Do not run `npm install`.
