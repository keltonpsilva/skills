---
name: vertical-slice-frontend
description: Use when building or changing a frontend that consumes an external API - adding a feature, page, screen, API endpoint call, data hook, form or component, deciding which folder code belongs in, scaffolding a new app, or reviewing a diff for architecture violations. Defines a layered vertical-slice architecture (contract, service, hook, UI) with strict import boundaries. Use it even when the user does not mention architecture.
---

# Vertical-slice frontend architecture

Product capabilities are isolated **feature slices**. Everything they share sits **below** them in one-directional layers. An agent working on one feature should be able to read that folder plus the shared layers, and nothing else.

It fits frontends whose data comes from an API they do not own. It does not cover server-side data access (databases, server actions).

## 0. Learn the project first

The project's conventions win over this skill. Before writing code:

1. Read `AGENTS.md`, `CLAUDE.md`, `README.md`, testing docs and the lint and TypeScript config.
2. Note the source root, path alias, framework and version, data-fetching, HTTP, form, styling and test libraries, and the verify command.
3. Look for existing equivalents of each layer below, under any name. Use them instead of creating a parallel folder.

**Existing project:** apply these rules to the code you add or touch. Do not move or restructure other code unless asked. If the project's structure contradicts this skill, follow the project and mention the difference once.

**Missing foundations:** if the task cannot work without something that is absent (query provider, root layout, error mapping, test setup), add the smallest version and say so. Do not add what the task does not need, such as a token system or lint setup; if there are no design tokens, leave new UI unstyled or follow the existing styling and report it.

**New project:** create layers as the first piece of code needs them, not as empty folders. Offer to add [the AGENTS.md block](references/agents-md-snippet.md) so later sessions follow the same rules without being told.

## 1. Layers

```
src/
  app/                  routes: read params, compose features. No business logic.
  features/<name>/      one product capability
    use-*.ts              data hooks used only by this feature
    components/           UI used only by this feature
    lib/                  helpers used only by this feature
    index.ts              public surface
  components/
    ui/                   design-system primitives
    layout/               app shell and navigation
    core/                 product UI used by several features
  shared/
    contract/             request and response types, mirroring the API
    lib/                  HTTP client, errors, token storage, pure helpers
    services/             one function per API call
    queries/              data hooks (and keys) used by several features
    providers/            app-wide context: query client, session
```

Data flows one way:

```
contract -> services (via lib HTTP client) -> hook -> component
```

### Allowed imports

| From | May import |
|---|---|
| `app` | `features`, `components`, `shared` |
| `features/<name>` | itself, `components`, `shared` |
| `components/layout` | `components/ui`, `components/core`, `shared/providers`, `shared/lib`, `shared/contract` |
| `components/core` | `components/ui`, `shared/lib`, `shared/contract` |
| `components/ui` | `shared/lib` |
| `shared/queries`, `shared/providers` | `shared/services`, `shared/lib`, `shared/contract` |
| `shared/services` | `shared/lib`, `shared/contract` |
| `shared/lib` | `shared/contract` |
| `shared/contract` | nothing |

### Rules, and why

- **A feature never imports another feature.** Otherwise slices grow into a web where one change breaks distant screens. Pick by what is being shared:
  - one feature's UI shown inside another's (a count in a header): the page passes it in as a prop or slot;
  - the same presentational component used by both: move it to `components/core`, data as props;
  - the same data or query key needed by both: move the hook to `shared/queries`.

  When one feature depends on another's data existing, the page decides what to render if it is missing, for example hiding the child section when the parent is not found.
- **UI never calls a service or the HTTP client.** Components call hooks. They may import error classes, constants and types from the services barrel. Providers are not UI and may call services.
- **Pages are thin.** A page reads route params, rejects invalid ones and composes. Loading, empty and error views belong to the feature.
- **Use the API's types directly.** No parallel view models. Derive display strings with helpers in `shared/lib` or the feature's `lib/`.
- **Query keys are defined beside the hook** and imported wherever they are invalidated. A repeated literal key drifts silently.
- **Import across folders through `index.ts`; inside a folder, import the file.** A file that imports its own folder's barrel creates a cycle.
- **Features own no providers or context.** App-wide state lives in `shared/providers`.
- **Promote on the second use.** Code starts in the feature that needs it and moves down when a second one does.
- **No hardcoded colors, type sizes or layout dimensions.** Use design tokens.

## 2. Where does this code go?

| You are writing | Put it in |
|---|---|
| Type for a request body or API response | `shared/contract/request` or `response` |
| A call to an endpoint | `shared/services/<resource>-service.ts` |
| A query or mutation for one feature | `features/<name>/use-<thing>.ts` |
| A query or mutation for several features | `shared/queries/use-<thing>.ts` |
| A component for one feature | `features/<name>/components/` |
| A product component for several features | `components/core/` |
| A button, input, icon or other primitive | `components/ui/` |
| Header, sidebar, footer, shell | `components/layout/` |
| Formatting or pure logic for one feature | `features/<name>/lib/` |
| Formatting or pure logic for several | `shared/lib/` |
| Session or other app-wide state | `shared/providers/` |
| A URL | a route in `app/` that composes a feature |

## 3. Recipes

Write the failing test first at each step (follow a `test-driven-development` skill if one is installed, and see [testing](references/testing.md)).

**Add an endpoint**

1. Check the real API spec or response. Do not guess field names.
2. Add the types to `shared/contract` and export them.
3. Add the service function and export it from `shared/services`.
4. Add the hook and its query key in the owning feature (or `shared/queries`).
5. Use the hook from a component, covering loading, empty and error states.

**Add a feature**

1. Search `shared/` and `components/` for what already exists.
2. Add its endpoints as above.
3. Build `features/<name>/components`, then export from `features/<name>/index.ts` only what pages need.
4. Add a thin route in `app/`.

## 4. Read as needed

| Task | Reference |
|---|---|
| Services, hooks, HTTP client, errors, session | [data-layer.md](references/data-layer.md) |
| Components, forms, styling | [ui-and-forms.md](references/ui-and-forms.md) |
| What to test and how | [testing.md](references/testing.md) |
| Next.js App Router + TanStack Query | [nextjs-react-query.md](references/nextjs-react-query.md) |

With another stack, keep the layers and rules and translate the mechanics: a hook is whatever your framework uses for reactive data (composable, store, injectable).

## 5. Check before finishing

Run the project's verify command, then these from the project root (set `SRC` to the source root; adjust `@/` to the project's alias):

```bash
SRC=src

# Feature importing another feature, by alias or relative path: expect no output
for dir in "$SRC"/features/*/; do
  name=$(basename "$dir")
  for other in "$SRC"/features/*/; do
    o=$(basename "$other")
    [ "$o" = "$name" ] && continue
    grep -rnE "(from|import\() *['\"](@/features/|(\.\./)+(features/)?)$o(/|['\"])" "$dir"
  done
done

# Lower layers importing features: expect no output
grep -rnE "['\"](@/|(\.\./)+)features/" "$SRC/components" "$SRC/shared" 2>/dev/null

# UI reaching the network: only error classes, constants and types are allowed
grep -rnE "from ['\"](@/shared/services|axios)|\bapiClient\b|\bfetch\(" "$SRC/app" "$SRC/components" "$SRC/features" 2>/dev/null |
  grep -E "^$SRC/(app|components)/|/components/"
```

Also confirm that pages hold no business logic, no query key is repeated as a literal, and new code has no hardcoded style values. Report violations in code you did not write instead of fixing them unasked.
