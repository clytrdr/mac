# TypeScript and JavaScript test reference (Jest)

Applies to `.ts`, `.tsx`, `.mts`, `.cts`, `.js`, `.jsx`, `.mjs`, and `.cjs` test files.

## Running Tests

Read `package.json` and `jest.config.*` first to check the test script and `testMatch` pattern.

- Run a single test file through the package script: `npm test -- path/to/file.jest-spec.ts`.
  The script may pass required Node flags such as `--experimental-vm-modules`, so prefer `npm test -- <path>` over invoking `jest` directly.
- If `node_modules` is missing, report it and stop. Do not run `npm install`.

## Suppression Comments and Types

- Do not add `eslint-disable`, `// @ts-ignore`, or `// @ts-nocheck`. Fix the root cause.
- Exception: use a targeted cast (such as `{ invalid: true } as NgForm` or `http as unknown as HttpClient`) for minimal stubs of large framework types, or `// @ts-expect-error` with a short explanation when a test passes a wrong type on purpose.
- Type `jest.fn` with the real signature when the test checks typed arguments or overrides return values: `jest.fn<DiaryService['diaryUploadImage']>(() => of(image))` or `jest.Mock<HttpHandlerFn>`.

## Test Organization

- Colocate each test file next to its source file. Use the filename suffix configured in `jest.config.*` (for example, `*.jest-spec.ts` when `testMatch` is `['**/*.jest-spec.ts']`, or `*.spec.ts` / `*.test.ts` otherwise). Check neighboring test files before you create a new file.
- Import Jest globals explicitly from `@jest/globals` when the project uses ESM (`extensionsToTreatAsEsm` or `useESM: true`):

  ```ts
  import { afterEach, beforeEach, describe, expect, it, jest } from '@jest/globals';
  ```

- Group tests with `describe(...)` named after the unit or behavior (for example, `describe('OrderStatus', ...)` with nested `describe('onSuspend', ...)` or `describe('Layout server time', ...)`).
- Name each `it(...)` with a short present-tense statement of behavior and condition (for example, `it('does not call the time endpoint when signed out', ...)`). Avoid `should ...` prefixes and vague names.
- Use `it.each([...])` instead of asserting inside a loop.
- Prefer `async () => { ... }` or synchronous RxJS observables (`of(...)`, `throwError(...)`) over `done` callbacks.
- Define shared fixture objects at module level or use a small factory with `Partial<T>` overrides (`makeStatus(overrides: Partial<OrderStatusModel> = {})`) so each test specifies only the fields it cares about.

## Angular Tests (Node Environment)

Apply this section only when `angular.json` exists at the project root and Jest runs in `testEnvironment: 'node'` without `TestBed`.

- Import `@angular/compiler` near the top of the file so Angular classes can instantiate in Node without `TestBed`:

  ```ts
  import '@angular/compiler';
  ```

- Create an injector with `Injector.create({ providers: [...] })` and instantiate components or run functional guards and interceptors inside `runInInjectionContext(injector, () => ...)`:

  ```ts
  function setup(authenticated: boolean, infoTime: () => Observable<typeof TIME>) {
    const infoService = { infoTime: jest.fn(infoTime) };
    const injector = Injector.create({
      providers: [
        { provide: AppAuthService, useValue: { isAuthenticated: signal(authenticated), logout: jest.fn() } },
        { provide: InfoService, useValue: infoService },
        { provide: Router, useValue: { events: NEVER, url: '/docs/rules' } },
        { provide: DestroyRef, useValue: { onDestroy: () => () => undefined } },
      ],
    });
    const component = runInInjectionContext(injector, () => new Layout());
    return { component, infoService };
  }
  ```

- Prefer a local `setup(...)` helper function that returns `{ component, ...mocks }` over mutable `let` variables in `beforeEach` when tests vary inputs or dependencies. Use `beforeEach` and `afterEach` for shared environment hooks such as timers or globals.
- Provide only the dependencies and methods that the test exercises. Use real Angular `signal(...)` instances and synchronous RxJS observables (`of(...)`, `throwError(...)`, `NEVER`).
- For `ActivatedRoute`, pass `{ paramMap: of(convertToParamMap({ id })) }` for reactive params or `{ snapshot: { queryParams: {} } }` when the code reads `snapshot`.
- Clean up timers, subscriptions, and object URLs after each test:
  - When the component registers `DestroyRef.onDestroy(...)` callbacks (for example, polling timers), collect those callbacks in the test and run them in `afterEach`.
  - Otherwise, call `component.ngOnDestroy()` or the cache cleanup method before the test ends.

## Mocking, Timers, and Globals

### Dependency injection over module mocks

- Prefer passing mocks through dependency injection (`{ provide: Service, useValue: mock }`) or constructor arguments over `jest.mock(...)` module patching. ESM mode does not hoist `jest.mock(...)` calls reliably, and injected mocks stay explicit.
- Keep default happy-path stubs in `setup(...)` and use `mockReturnValueOnce(...)` inside a test for one-off failures or retries.

### Timers

- Use `jest.useFakeTimers()` (or `jest.useFakeTimers({ now: new Date('...') })` for fixed current time) and advance time explicitly with `jest.advanceTimersByTime(...)`.
- Always restore real timers with `jest.useRealTimers()` in `afterEach` or a `finally` block.

### Browser globals in Node

When code accesses browser globals (such as `document` or `confirm`) in `testEnvironment: 'node'`, save the original descriptor and restore it in `afterEach`:

```ts
const originalConfirm = Object.getOwnPropertyDescriptor(globalThis, 'confirm');

beforeEach(() => {
  Object.defineProperty(globalThis, 'confirm', {
    configurable: true,
    value: jest.fn(() => true),
  });
});

afterEach(() => {
  if (originalConfirm) Object.defineProperty(globalThis, 'confirm', originalConfirm);
  else Reflect.deleteProperty(globalThis, 'confirm');
});
```

### Assertions on mocks

- Assert on the mock object returned by `setup(...)` or created in the test (`expect(service.diaryUpdate).toHaveBeenCalledWith(...)`, `expect(infoService.infoTime).not.toHaveBeenCalled()`).
- Use `toHaveBeenCalledWith(...)` with exact values when checking the full payload.
- Use `expect.objectContaining({ ... })` when checking only specific fields of an object argument.
