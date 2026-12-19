# Self-review checklist

Run `git diff origin/<base>...HEAD` and check each item.

**Scope**
- Matches the acceptance criteria (ticket, or the confirmed brief in context mode) and the approved plan. No unrelated changes.
- No stray files: build output, coverage reports, test artifacts, `.env*`, editor/OS files, debug logs. No secrets.

**Architecture and conventions**
- Follows the layering, naming and styling rules in the project's `AGENTS.md` / `CLAUDE.md` / contributing docs.
- Reuses existing helpers and components; no parallel duplicates of existing types or abstractions.
- Public entry points (barrels, registries, route tables, API docs) are updated where the project requires it.

**UI (if applicable)**
- Uses the project's design tokens/components instead of hardcoded values.
- Works in each supported theme and on mobile and desktop.
- Loading, empty and error states exist and errors are surfaced the project's way.
- Accessibility: labels, keyboard navigation, focus states, contrast, semantic elements.

**Tests**
- Tests were written first and assert behavior, not mocks.
- External services are mocked only at the boundary.
- The project's verify command passes locally.

**Git**
- Commits are small and use conventional format (with the ticket id in ticket mode).
- Branch is `<branch>` (`feat/<TICKET>-<slug>` or `feat/<slug>`) and is based on current `origin/<base>`.
