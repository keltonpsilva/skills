# skills

Reusable agent skills (Claude Code, OpenCode and any agent that reads `SKILL.md` folders) that can be installed into any project.

## Skills

| Skill | What it does |
| --- | --- |
| [`feature-workflow`](skills/feature-workflow/SKILL.md) | Ticket or written context → plan → isolated git worktree → TDD → verify → PR → cleanup. |
| [`test-driven-development`](skills/test-driven-development/SKILL.md) | Failing test first, minimal code, refactor. |
| [`vertical-slice-frontend`](skills/vertical-slice-frontend/SKILL.md) | Architecture for frontends that consume an API: feature slices, contract → service → hook → UI, strict import boundaries. |

## Install

Every skill is self-contained: install only the ones you want, one at a time. Set `SKILL` to a name from the table above.

### Into a project

Run from the root of the project you want to use the skill in:

```bash
SKILL=vertical-slice-frontend   # the one skill to install

# 1. download (shallow clone into a temp dir, removed afterwards)
TMP="$(mktemp -d)"
git clone --depth 1 https://github.com/keltonpsilva/skills.git "$TMP"

# 2. copy that skill into the project (replaces an older copy)
mkdir -p .agents/skills
rm -rf ".agents/skills/${SKILL:?}"
cp -R "$TMP/skills/$SKILL" .agents/skills/
rm -rf "$TMP"

# 3. expose it to the agents you use (relative symlinks)
mkdir -p .claude/skills .opencode/skills
ln -sfn "../../.agents/skills/$SKILL" ".claude/skills/$SKILL"
ln -sfn "../../.agents/skills/$SKILL" ".opencode/skills/$SKILL"
```

Commit `.agents/skills`, `.claude/skills` and `.opencode/skills` so the whole team gets the skill. Only keep the agent folders you actually use. To pin a release, add `--branch <tag>` to the clone.

Check it worked: start your agent in the project and ask it to list its skills.

### Globally (every project)

```bash
SKILL=vertical-slice-frontend   # the one skill to install

# clone once; later installs reuse it
[ -d ~/.keltonpsilva-skills ] || git clone https://github.com/keltonpsilva/skills.git ~/.keltonpsilva-skills
mkdir -p ~/.claude/skills
ln -sfn ~/.keltonpsilva-skills/skills/"$SKILL" ~/.claude/skills/"$SKILL"
```

### Update

- Project install: re-run the project commands for that skill. This replaces its folder, including any local edits.
- Global install: `git -C ~/.keltonpsilva-skills pull` updates every skill you have linked.

### Optional companions

`feature-workflow` and `vertical-slice-frontend` follow `test-driven-development` when it is installed, and work without it.

## Per-project setup

For `vertical-slice-frontend`, also paste [this block](skills/vertical-slice-frontend/references/agents-md-snippet.md) into the project's `AGENTS.md`.

The skills are project-agnostic and discover conventions at run time. For best results, document these in the project's `AGENTS.md` / `CLAUDE.md`:

- the verify command that mirrors CI and the install command;
- architecture, styling and commit conventions;
- the ticket prefix and tracker (Linear, Jira, GitHub issues), if any (optional: without a ticket, pass a description and the skill runs in context mode).

Requirements for `feature-workflow`: `git` (worktrees) and the `gh` CLI for opening PRs.
