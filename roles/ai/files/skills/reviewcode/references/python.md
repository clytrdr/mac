# Python review reference

Applies only to marimo notebooks (`.py` files with `app = marimo.App(...)`). Use common checks only for other Python files.

## Checks

- Review Markdown strings inside `mo.md(...)` as documentation.
- Report duplicate non-underscore definitions across cells and circular cell dependencies.
- Report in-place mutations of variables defined in another cell (marimo tracks assignments only, so downstream cells do not react).
- Report reading `.value` on a `mo.ui` element in the same cell that creates it (read `.value` downstream).
- Report hard-coded absolute paths or credentials.
- Run `marimo check` (use `.venv/bin/marimo` when present) during review and merge findings. Run it again on modified marimo files after fixes and report new errors.

## Expected marimo patterns

Do not report:

- Multiple `@app.cell` functions named `_`.
- Leading underscores on cell-local variables (`_fig`, `_df`) — private to one cell.
- A bare final expression (`mo.md(...)`, `mo.hstack(...)`) — displayed as cell output.
- Single-element return tuples (`return (df,)`) — used to export variables.
- Boilerplate: `__generated_with`, `app = marimo.App(...)`, `with app.setup:`, `@app.function`, `@app.class_definition`, `if __name__ == "__main__": app.run()`.
