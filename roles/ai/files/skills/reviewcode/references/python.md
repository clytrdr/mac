# Python review reference

Applies to `.py` and `.pyi`.

Apply current, widely recommended Python practices. Do not invent project-specific rules.

## Test files

For a pytest test file, the conventions in the `reviewtest` skill take priority over general practice. Read `../reviewtest/SKILL.md` and `../reviewtest/references/python.md` (from the `reviewcode` directory) before you report a finding on a test file. Report a deviation from those conventions as a finding. Do not report a pattern the skill asks for, such as a test with no docstring.

## marimo notebooks

Applies to `.py` files that define a marimo app (`app = marimo.App(...)`).

### Checks

- Review Markdown strings inside `mo.md(...)` as documentation.
- Report multiple cells that define the same non-underscore variable, or circular dependencies between cells.
- Report a cell that mutates a variable defined in another cell. marimo tracks assignments, not in-place mutations. Downstream cells do not react to an in-place mutation.
- Report a cell that reads `.value` on a `mo.ui` element created in the same cell. Read `.value` in a downstream cell instead.
- Report a hard-coded absolute path or a credential in a cell.
- During the review pass (step 5 of `SKILL.md`), run `marimo check` (use `.venv/bin/marimo` when present) on the marimo files. Merge errors and warnings into the findings.
- After the fixes (step 8), run `marimo check` again on each modified marimo file. Report any new error.
- If `marimo` is not available, skip these commands and report this once.

### Expected marimo patterns

Do not report these standard marimo patterns as findings:

- Multiple `@app.cell` functions named `_`.
- Leading underscores on cell-local variables (such as `_fig` or `_df`). marimo keeps underscore-prefixed variables private to one cell.
- A bare final expression in a cell (such as `mo.md(...)` or `mo.hstack(...)`). marimo displays the final expression as cell output.
- Single-element return tuples such as `return (df,)`. marimo uses return tuples to export variables to other cells.
- marimo boilerplate: `__generated_with`, `app = marimo.App(...)`, `with app.setup:`, `@app.function`, `@app.class_definition`, and `if __name__ == "__main__": app.run()`.
