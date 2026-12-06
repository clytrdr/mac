# Python test reference (pytest)

Applies to `.py` test files in projects that use pytest.

## Running Tests

Run `pytest tests/path/to/test_file.py`. Do not pass `-n auto`; the sandbox blocks xdist workers and hangs. Pass `-n 0` if the project configuration adds `-n`.

## Conventions

- No `# noqa` or `# type: ignore`. Exception: `# type: ignore` when intentionally passing a wrong type.
- Do not test for `AssertionError` (`assert` checks invariants, not runtime behavior).
- Use `@pytest.mark.parametrize` instead of asserting in a loop.
- Mirror source paths under `tests/`.
- Create one class per function (`Test<FunctionName>`, e.g., `TestParseOrder`) or per class (`Test<ClassName>`).
- Name tests `test_<condition>_<expected_result>` (e.g., `test_empty_input_returns_none`).

## Database Tests (TortoiseORM)

Apply only when the project uses TortoiseORM and defines `db` in `tests/conftest.py`.

- Add `@pytest.mark.usefixtures("db")` to the test class and use async test methods. Plain `@pytest.fixture` on `async def` and unmarked async tests assume `pytest-asyncio` with `asyncio_mode = "auto"`; in `strict` mode, use `@pytest_asyncio.fixture` and `@pytest.mark.asyncio`.
- If `tests/conftest.py` defines a seed fixture depending on `db` (such as `seed_data`), use it when standard seed data is needed. Use `db` alone when a minimal setup is clearer.
- For per-class setup, pass `db` or the seed fixture into an `autouse` fixture so it runs after the database exists (then the class does not need `usefixtures`):

  ```python
  @pytest.fixture(autouse=True)
  async def _setup(self, seed_data):
      self.item = await _create_item()
  ```

- Never mock database models. Exception: patch a model method to trigger a database error.

## Router Tests (FastAPI)

Apply only in FastAPI projects.

- Create a minimal `FastAPI` app and include the router at module level.
- Without database access, use `TestClient` and synchronous test methods.
- With database access, use `async with httpx.AsyncClient(transport=httpx.ASGITransport(app=app), base_url="http://testserver") as client:` and async test methods (match the project's `pytest-asyncio` mode).
- Assert on `response.status_code` and the response body (`response.json()` for JSON responses).

## Mocking

- Use `@patch.object` for class methods, with `new_callable=AsyncMock` for async methods: `@patch.object(Cls, "method", new_callable=AsyncMock)`.
- Use `@patch("pkg.module.Name")` with a string literal for imported module-level names. Never use f-strings or `@patch.object(module, "Name")`.
- Assert on the patched mock, not through type-annotated attributes of the unit under test (type checkers reject mock assert methods on real types).
- Use `assert_called_once_with(...)` only when checking every argument. Do not use `assert_called_with()` (it checks only the last call without call count and requires all arguments). For partial checks, verify call count and unpack `call_args`:

  ```python
  mock_request.assert_called_once()
  _, kwargs = mock_request.call_args
  assert kwargs["json"]["status"] == "active"
  ```
