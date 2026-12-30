# Block for a project's AGENTS.md

Paste this into the project's `AGENTS.md` (or `CLAUDE.md`), adjusting paths and filling in the last lines. It keeps the rules in context even when the skill is not triggered.

```markdown
## Architecture

Use the `vertical-slice-frontend` skill when adding or changing features,
pages, API calls or components.

- Flow: `shared/contract` types -> `shared/services` -> `use-*.ts` hook -> component.
- Features live in `src/features/<name>/` and never import each other.
- Hooks shared by features go in `shared/queries`; shared UI in `components/core`.
- UI never calls services or the HTTP client directly.
- Pages in `src/app/` only read params and compose.
- Style with design tokens only.

Verify with: `<command>`
API spec: `<url or path>`
```
