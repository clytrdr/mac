# TypeScript and JavaScript test reference (Jest)

Applies to `.ts`, `.tsx`, `.mts`, `.cts`, `.js`, `.jsx`, `.mjs`, and `.cjs` test files in projects that use Jest.

## Running Tests

- Read `package.json` and `jest.config.*` first for the test script and `testMatch` pattern.
- Run a single file via the package script (`npm test -- <path>`) rather than running `jest` directly, because the script may pass Node flags such as `--experimental-vm-modules`.
- If `node_modules` is missing, report it and stop. Do not run `npm install`.

## Conventions

- No `eslint-disable`, `// @ts-ignore`, or `// @ts-nocheck`. Exception: targeted casts (`{ invalid: true } as NgForm`, `http as unknown as HttpClient`) for minimal stubs of large framework types, or `// @ts-expect-error` with a short reason when intentionally passing a wrong type.
- Type `jest.fn` with the real signature when checking typed arguments or overriding returns: `jest.fn<MediaService['uploadImage']>(() => of(image))` or `jest.Mock<HttpHandlerFn>`.
- Colocate test files next to source files with the `jest.config.*` suffix (e.g., `*.jest-spec.ts`, `*.spec.ts`, `*.test.ts`). Check neighboring test files first.
- In ESM projects (`extensionsToTreatAsEsm` or `useESM: true`), import Jest globals explicitly: `import { afterEach, beforeEach, describe, expect, it, jest } from '@jest/globals';`.
- Group tests with `describe(...)` (`describe('OrderForm', ...)` with nested `describe('onSubmit', ...)`). Name each `it(...)` in present tense without `should ...` (e.g., `it('does not call the time endpoint when signed out', ...)`).
- Use `it.each([...])` instead of asserting in a loop.
- Prefer `async () => { ... }` or synchronous RxJS observables (`of(...)`, `throwError(...)`) over `done` callbacks.
- Define shared fixtures at module level or use a factory with `Partial<T>` overrides (`makeOrder(overrides: Partial<OrderModel> = {})`).

## Angular Tests (Node Environment)

Apply only when the project uses Angular (`angular.json` exists) and Jest runs in `testEnvironment: 'node'` without `TestBed`.

- Add `import '@angular/compiler';` near the top of the file so Angular classes instantiate in Node.
- Create an injector with `Injector.create({ providers: [...] })` and run components, functional guards, or interceptors inside `runInInjectionContext(injector, () => ...)`:

  ```ts
  function setup(authenticated: boolean, getTime: () => Observable<typeof TIME>) {
    const clockService = { getTime: jest.fn(getTime) };
    const injector = Injector.create({
      providers: [
        { provide: AuthService, useValue: { isAuthenticated: signal(authenticated), logout: jest.fn() } },
        { provide: ClockService, useValue: clockService },
      ],
    });
    return { component: runInInjectionContext(injector, () => new HeaderComponent()), clockService };
  }
  ```

- Prefer a local `setup(...)` helper returning `{ component, ...mocks }` over mutable `let` variables in `beforeEach` when inputs vary. Use `beforeEach` and `afterEach` for shared environment hooks (timers, globals).
- Provide only dependencies and methods the test uses. Use real Angular `signal(...)` and synchronous RxJS observables (`of(...)`, `throwError(...)`, `NEVER`).
- For `ActivatedRoute`, pass `{ paramMap: of(convertToParamMap({ id })) }` for reactive params or `{ snapshot: { queryParams: {} } }` for snapshot reads.
- Clean up timers, subscriptions, and object URLs after each test: collect `DestroyRef.onDestroy(...)` callbacks and run them in `afterEach`, or call `component.ngOnDestroy()` / cleanup methods before the test ends.

## Mocking, Timers, and Globals

- Prefer dependency injection (`{ provide: Service, useValue: mock }`) or constructor arguments over `jest.mock(...)`. ESM mode does not hoist `jest.mock(...)` before static imports, and injected mocks stay explicit.
- Keep default success stubs in `setup(...)` and use `mockReturnValueOnce(...)` for one-off failures or retries.
- Use `jest.useFakeTimers()` (or `{ now: new Date('...') }`) with `jest.advanceTimersByTime(...)`, and always restore with `jest.useRealTimers()` in `afterEach` or `finally`.
- Assert on mocks returned by `setup(...)` or created in the test. Use `toHaveBeenCalledWith(...)` for full payloads and `expect.objectContaining({ ... })` for specific fields.
- For browser globals (`document`, `confirm`) in Node, save and restore the original descriptor in `afterEach`:

  ```ts
  const orig = Object.getOwnPropertyDescriptor(globalThis, 'confirm');
  beforeEach(() => {
    Object.defineProperty(globalThis, 'confirm', { configurable: true, writable: true, value: jest.fn(() => true) });
  });
  afterEach(() => {
    if (orig) Object.defineProperty(globalThis, 'confirm', orig);
    else Reflect.deleteProperty(globalThis, 'confirm');
  });
  ```
