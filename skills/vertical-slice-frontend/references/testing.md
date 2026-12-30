# Testing

Write the failing test first and watch it fail (follow a `test-driven-development` skill if one is installed). Use the project's runner; the examples assume Vitest, Testing Library, MSW and Playwright.

## What to test per layer

| Layer | Test | Location |
|---|---|---|
| `shared/lib`, feature `lib/` | unit | beside the file |
| `shared/services` | integration against a mocked network | `*.integration.test.ts` beside the file |
| `shared/providers` | integration | beside the file |
| components | behavior: what the user sees and does | beside the file |
| critical journeys | end to end | `e2e/` |

Prefer the smallest test that proves the behavior. Component tests cover their hooks, so a hook needs its own test only when it has real logic.

Shared helpers live in `tests/`: network mocks, fixture builders for contract types, and a render helper.

## Mock the network, not your modules

Mock at the API boundary (MSW for unit and component tests, `page.route` for Playwright) so hooks, services and the HTTP client all run for real. Never call a live backend.

```ts
// tests/mocks/server.ts
export const server = setupServer(); // add shared handlers here

// tests/setup.ts, listed in the runner's `setupFiles`
beforeAll(() => server.listen({ onUnhandledRequest: "error" })); // MSW 3: onUnhandledFrame
afterEach(() => {
  cleanup(); // needed when the runner's test globals are off
  server.resetHandlers();
});
afterAll(() => server.close());
```

To import these as `@/tests/...`, add that alias to both the TypeScript and test runner config.

```tsx
// tests/utils/render.tsx: a fresh query client per test, with retries off.
// Async and wrapped in Suspense so pages that call `use(params)` can resolve.
export async function renderWithProviders(ui: ReactElement) {
  const client = new QueryClient({
    defaultOptions: { queries: { retry: false }, mutations: { retry: false } },
  });
  return act(async () =>
    render(ui, {
      wrapper: ({ children }) => (
        <QueryClientProvider client={client}>
          <Suspense fallback={null}>{children}</Suspense>
        </QueryClientProvider>
      ),
    }),
  );
}
```

With axios in jsdom, set `apiClient.defaults.adapter = "http"` in setup to avoid CORS preflights.

## One verify command

Give the project a single script that runs lint, type check, tests and build, matching CI, so "is it done?" has one answer.
