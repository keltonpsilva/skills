---
name: feature-workflow
description: Use when implementing a new feature or ticket-driven change from a tracker ticket (e.g. "implement ABC-37", "/feature-workflow ABC-37"). Runs the full flow - plan and brainstorm, isolated git worktree and ticket-named branch, TDD, verification, PR, cleanup.
---

# Feature workflow (ticket → PR)

Invocation: `/feature-workflow <TICKET>` (e.g. `ABC-37`), or ask your agent to use this skill for a ticket. The argument is the ticket id (`<PREFIX>-<n>`). If it is missing, ask for it (or for a short description if the work has no ticket; then use `feat/<slug>` and skip tracker steps).

Several agents may work on the same repo at the same time. Isolation (one worktree and one branch per ticket) is what makes that safe.

Throughout, `<TICKET>` is the ticket id, `<ticket>` its lower-case form, `<slug>` a kebab-case title (≤ 5 words), `<base>` the repo's default branch (`git symbolic-ref --short refs/remotes/origin/HEAD | sed 's#origin/##'`, usually `main`), and `<repo>` the primary checkout's folder name.

## Hard rules

- Never edit files in the primary checkout, and never commit to `<base>`. The one exception is follow-up changes after delivery (step 9), which go on the existing feature branch.
- Never write code before the plan is approved by the user (step 2).
- Never merge the PR, never push to `<base>`, never use `--no-verify`, never `git worktree remove --force`.
- Never touch worktrees or branches you did not create (`git worktree list` to inspect).
- If something blocks you (dirty state, branch collision, `gh`/tracker auth failure), stop and report. Don't work around it.

## 0. Learn the project's conventions

Read the project's agent/contributor docs first (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `README.md`, testing docs). Note:

- the **verify command** that mirrors CI (e.g. `npm run check`, `make ci`, `pnpm test && pnpm lint && pnpm build`); find it in the docs, `package.json` scripts, the Makefile or the CI config;
- the **install command** and any gitignored files a fresh checkout needs (`.env*`);
- architecture, styling, naming and commit conventions;
- how e2e/integration tests are run.

If the docs name a ticket prefix or branch convention, it overrides the defaults below.

## 1. Read the ticket

- Fetch the ticket with the tracker MCP/CLI if your agent has one (Linear, Jira, GitHub issues): title, description, acceptance criteria, scope/surface, linked docs.
- No tracker access: ask the user to paste the ticket.
- Cross-check any roadmap or spec docs the project keeps (e.g. `docs/`).
- Set the ticket to **In Progress** (skip silently if there is no tracker access).

## 2. Plan and brainstorm (before any code)

1. Explore the codebase. Find what already exists (helpers, services, hooks, shared components). Reuse before writing new code.
2. Read the relevant framework/library docs the project points to (bundled docs in `node_modules`, `docs/`, ...) before using unfamiliar or recently changed APIs.
3. If you touch an external API contract, read the project's API docs and verify against the live spec or schema.
4. UI work: use whatever design/accessibility skills your agent has installed.
5. **Ask the user questions.** As many as needed: scope, out-of-scope, edge cases, loading/empty/error states, mobile vs desktop, theming, a11y, API gaps, copy. Prefer your agent's structured-question tool if it has one. Don't guess on product decisions.
6. Write the plan: files per layer, tests to write first, risks, open questions. Present it and **wait for approval**.

## 3. Create the worktree and branch

Details and exact commands: [references/worktree.md](references/worktree.md).

- Branch: `feat/<TICKET>-<slug>`.
- Worktree: `../<repo>.worktrees/<ticket>`, created from fresh `origin/<base>`.
- Abort if the branch or path already exists. Another agent owns it.
- In the worktree: copy the gitignored env files the project needs, run the install command.
- From now on, **every command runs with the worktree as cwd**. Use a unique `PORT` for dev servers / e2e runs.

## 4. Implement with TDD

Follow [test-driven-development](../test-driven-development/SKILL.md) and the project's testing docs: failing test first, minimal code, refactor. Mock external services only at the boundary (the project's mocking approach).

- Follow the architecture, layering, styling and naming rules from the project's docs (step 0). Reuse existing abstractions; don't introduce parallel ones.
- Keep changes scoped to the approved plan.

Commit in small logical steps. Conventional commit format with the ticket id, e.g. `feat: ship Privacy and Terms pages (<TICKET>)`. Add whatever attribution lines your harness requires.

## 5. Verify

- Run the verify command from step 0. It must pass; this mirrors CI. Fix failures, never skip them.
- Run the relevant e2e journeys if user flows changed.
- UI changes: run the app and exercise the golden path where your agent can (light and dark, mobile and desktop, if the app supports them).

## 6. Self-review

Review your own diff against `origin/<base>` using `code-review` / `simplify` if your agent has them. Otherwise walk [references/review-checklist.md](references/review-checklist.md). Fix findings and re-run the verify command.

## 7. Push and open the PR

```bash
git push -u origin feat/<TICKET>-<slug>
gh pr create --base <base> --title "feat: <summary> (<TICKET>)" --body "<see below>"
```

PR body: summary, ticket link plus a closing keyword (`Closes <TICKET>`), test plan (commands run and results), screenshots for UI changes, open follow-ups. Then set the ticket to **In Review** and comment the PR link on it (skip if there is no tracker access).

## 8. Clean up

From the primary checkout (not from inside the worktree):

```bash
git worktree remove ../<repo>.worktrees/<ticket>
git worktree prune
```

Keep the remote branch. If removal fails because of uncommitted changes, report it instead of forcing. Finish by giving the user the PR URL. For later changes, see step 9.

## 9. Follow-up changes after delivery

If more changes are needed after delivery (review feedback, a missed requirement), the worktree is already deleted. **Do not create a new worktree.** Work on the existing branch instead ([references/worktree.md](references/worktree.md)):

```bash
git status --short   # must be clean, otherwise stop and report
git fetch origin
git checkout feat/<TICKET>-<slug>
git pull --ff-only origin feat/<TICKET>-<slug>
```

Then implement with TDD (step 4), run the verify command (step 5), commit in small steps, and `git push`. The existing PR updates; don't open a new one. Never commit to `<base>`.
