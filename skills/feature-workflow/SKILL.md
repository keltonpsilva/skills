---
name: feature-workflow
description: Use when implementing a new feature or change from a tracker ticket (e.g. "implement ABC-37", "/feature-workflow ABC-37") or from a written description when there is no ticket (e.g. "/feature-workflow add a status filter to the list"). Runs the full flow - plan and brainstorm, isolated git worktree and named branch, TDD, verification, PR, cleanup.
---

# Feature workflow (ticket or context → PR)

Invocation: `/feature-workflow <TICKET>` or `/feature-workflow <context>`, or ask your agent to use this skill. The argument is one of:

- **Ticket mode**: a ticket id (`<PREFIX>-<n>`, e.g. `ABC-37`), or context that mentions one. The ticket is the source of truth.
- **Context mode**: free-form text (or a pasted spec) describing what to build, with no ticket. The confirmed brief from step 1 is the source of truth.

If the argument is missing, ask for a ticket id or a description before doing anything else.

Several agents may work on the same repo at the same time. Isolation (one worktree and one branch per ticket or context) is what makes that safe.

Throughout, `<TICKET>` is the ticket id, `<ticket>` its lower-case form, `<slug>` a kebab-case summary (≤ 5 words; in context mode, derive it from the brief and confirm it with the user), `<key>` the identifier used for the worktree (see table), `<branch>` the feature branch name, `<base>` the repo's default branch (`git symbolic-ref --short refs/remotes/origin/HEAD | sed 's#origin/##'`, usually `main`), and `<repo>` the primary checkout's folder name.

| | Ticket mode | Context mode |
|---|---|---|
| Key (`<key>`) | `<ticket>` | `<slug>` |
| Branch (`<branch>`) | `feat/<TICKET>-<slug>` | `feat/<slug>` |
| Worktree | `../<repo>.worktrees/<ticket>` | `../<repo>.worktrees/<slug>` |
| Commit / PR title | `feat: <summary> (<TICKET>)` | `feat: <summary>` |

## Hard rules

- Never edit files in the primary checkout, and never commit to `<base>`. The one exception is follow-up changes after delivery (step 9), which go on the existing feature branch.
- Never write code before the plan is approved by the user (step 2).
- Never merge the PR, never push to `<base>`, never use `--no-verify`, never `git worktree remove --force`.
- Never touch worktrees or branches you did not create (`git worktree list` to inspect).
- If something blocks you (dirty state, branch collision, `gh` auth failure, tracker auth failure in ticket mode), stop and report. Don't work around it.

## 0. Learn the project's conventions

Read the project's agent/contributor docs first (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `README.md`, testing docs). Note:

- the **verify command** that mirrors CI (e.g. `npm run check`, `make ci`, `pnpm test && pnpm lint && pnpm build`); find it in the docs, `package.json` scripts, the Makefile or the CI config;
- the **install command** and any gitignored files a fresh checkout needs (`.env*`);
- architecture, styling, naming and commit conventions;
- how e2e/integration tests are run.

If the docs name a ticket prefix or branch convention, it overrides the defaults above.

## 1. Read the ticket or confirm the context

**Ticket mode**

- Fetch the ticket with the tracker MCP/CLI if your agent has one (Linear, Jira, GitHub issues): title, description, acceptance criteria, scope/surface, linked docs.
- No tracker access: ask the user to paste the ticket.
- Set the ticket to **In Progress** (skip silently if there is no tracker access).

**Context mode** (no tracker calls, no status updates)

- Restate the context as a short brief: goal, surface touched, acceptance criteria, out of scope, and the proposed `<slug>`.
- Ask the user to confirm or correct the brief. Don't plan until they do. If the context is too thin to write acceptance criteria, ask for what is missing.

**Both modes**

- Cross-check any roadmap or spec docs the project keeps (e.g. `docs/`).

## 2. Plan and brainstorm (before any code)

1. Explore the codebase. Find what already exists (helpers, services, hooks, shared components). Reuse before writing new code.
2. Read the relevant framework/library docs the project points to (bundled docs in `node_modules`, `docs/`, ...) before using unfamiliar or recently changed APIs.
3. If you touch an external API contract, read the project's API docs and verify against the live spec or schema.
4. UI work: use whatever design/accessibility skills your agent has installed.
5. **Ask the user questions.** As many as needed: scope, out-of-scope, edge cases, loading/empty/error states, mobile vs desktop, theming, a11y, API gaps, copy. Prefer your agent's structured-question tool if it has one. Don't guess on product decisions.
6. Write the plan (against the ticket, or the confirmed brief in context mode): files per layer, tests to write first, risks, open questions. Present it and **wait for approval**.

## 3. Create the worktree and branch

Details and exact commands: [references/worktree.md](references/worktree.md).

- Branch and worktree: names from the table above (`<branch>` and `<key>`), created from fresh `origin/<base>`.
- Abort if the branch or path already exists. Another agent owns it.
- In the worktree: copy the gitignored env files the project needs, run the install command.
- From now on, **every command runs with the worktree as cwd**. Use a unique `PORT` for dev servers / e2e runs.

## 4. Implement with TDD

Follow the project's testing docs: write a failing test first, watch it fail, write the minimal code to pass, then refactor. If a `test-driven-development` skill is installed, follow it too. Mock external services only at the boundary (the project's mocking approach).

- Follow the architecture, layering, styling and naming rules from the project's docs (step 0). Reuse existing abstractions; don't introduce parallel ones.
- Keep changes scoped to the approved plan.

Commit in small logical steps. Conventional commit format, plus the ticket id in ticket mode, e.g. `feat: ship Privacy and Terms pages (<TICKET>)` or, in context mode, `feat: ship Privacy and Terms pages`. Add whatever attribution lines your harness requires.

## 5. Verify

- Run the verify command from step 0. It must pass; this mirrors CI. Fix failures, never skip them.
- Run the relevant e2e journeys if user flows changed.
- UI changes: run the app and exercise the golden path where your agent can (light and dark, mobile and desktop, if the app supports them).

## 6. Self-review

Review your own diff against `origin/<base>` using `code-review` / `simplify` if your agent has them. Otherwise walk [references/review-checklist.md](references/review-checklist.md). Fix findings and re-run the verify command.

## 7. Push and open the PR

```bash
git push -u origin <branch>
gh pr create --base <base> --title "feat: <summary> (<TICKET>)" --body "<see below>"
```

In context mode, leave out the ` (<TICKET>)` suffix.

PR body: summary, test plan (commands run and results), screenshots for UI changes, open follow-ups. In ticket mode, also add the ticket link plus a closing keyword (`Closes <TICKET>`), then set the ticket to **In Review** and comment the PR link on it (skip if there is no tracker access). In context mode, include the confirmed brief (goal and acceptance criteria) instead, and no `Closes` line.

## 8. Clean up

From the primary checkout (not from inside the worktree):

```bash
git worktree remove ../<repo>.worktrees/<key>
git worktree prune
```

Keep the remote branch. If removal fails because of uncommitted changes, report it instead of forcing. Finish by giving the user the PR URL. For later changes, see step 9.

## 9. Follow-up changes after delivery

If more changes are needed after delivery (review feedback, a missed requirement), the worktree is already deleted. **Do not create a new worktree.** Work on the existing branch instead ([references/worktree.md](references/worktree.md)):

```bash
git status --short   # must be clean, otherwise stop and report
git fetch origin
git checkout <branch>
git pull --ff-only origin <branch>
```

Then implement with TDD (step 4), run the verify command (step 5), commit in small steps, and `git push`. The existing PR updates; don't open a new one. Never commit to `<base>`.
