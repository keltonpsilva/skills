# Worktree, branch and cleanup commands

Run setup from the primary checkout. Names depend on the mode. `<slug>` is a kebab-case summary (≤ 5 words); `<TICKET>` is the ticket id (e.g. `ABC-37`) and `<ticket>` its lower-case form.

| | Ticket mode | Context mode |
|---|---|---|
| `<key>` | `<ticket>` | `<slug>` |
| `<branch>` | `feat/<TICKET>-<slug>` | `feat/<slug>` |

Replace `<key>` and `<branch>` below accordingly.

## Create

```bash
PRIMARY="$(git rev-parse --show-toplevel)"
REPO="$(basename "$PRIMARY")"
WT="$PRIMARY/../$REPO.worktrees/<key>"
BRANCH="<branch>"

git fetch origin
BASE="$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null | sed 's#^origin/##')"
BASE="${BASE:-main}"

# Abort if another agent already owns this ticket or slug
git worktree list | grep -i "<key>" && echo "worktree exists, stop" && exit 1
git show-ref --verify --quiet "refs/heads/$BRANCH" && echo "branch exists, stop" && exit 1
git ls-remote --exit-code --heads origin "$BRANCH" && echo "remote branch exists, stop" && exit 1

mkdir -p "$PRIMARY/../$REPO.worktrees"
git worktree add "$WT" -b "$BRANCH" "origin/$BASE"

cd "$WT"
# Gitignored files a fresh checkout needs (env files, local config)
for f in "$PRIMARY"/.env*; do [ -e "$f" ] && cp "$f" . ; done
# Project install command, e.g. npm ci | pnpm install --frozen-lockfile | yarn --immutable | bundle install | uv sync
<install command from the project docs>
```

If the ticket explicitly targets a `release/*` branch, branch from `origin/<that branch>` and use it as the PR `--base`.

## Concurrency

- Use a unique port per agent (e.g. `PORT=3101`). For e2e runners, check the config for how the port is set and override it.
- Never run commands in another agent's worktree. `git worktree list` shows all of them.
- Don't share build output or dependency folders (`node_modules`, `.venv`, `target`, ...) between worktrees. Each has its own.

## Follow-up changes after delivery (no new worktree)

The worktree is deleted at clean-up, so do not create another one. Work on the existing branch in the primary checkout:

```bash
git status --short   # must be clean, otherwise stop and report
git fetch origin
git checkout <branch>
git pull --ff-only origin <branch>
```

Commit and `git push` to the same branch; the open PR updates. Never commit to the base branch.

## Clean up (after the PR is open)

From the primary checkout:

```bash
git worktree remove ../<repo>.worktrees/<key>   # no --force
git worktree prune
```

- Dirty tree: stop and report. Do not force.
- Keep the remote branch. After the PR merges, the local branch can be deleted with `git branch -d`.
