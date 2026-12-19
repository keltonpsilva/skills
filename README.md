# skills

Reusable agent skills (Claude Code, OpenCode and any agent that reads `SKILL.md` folders) that can be installed into any project.

## Skills

| Skill | What it does |
| --- | --- |
| [`feature-workflow`](skills/feature-workflow/SKILL.md) | Ticket or written context → plan → isolated git worktree → TDD → verify → PR → cleanup. Depends on `test-driven-development`. |
| [`test-driven-development`](skills/test-driven-development/SKILL.md) | Failing test first, minimal code, refactor. |

## Install

Install `feature-workflow` together with `test-driven-development` (it links to it by relative path, so they must sit side by side).

### Into a project

Run from the root of the project you want to use the skills in:

```bash
# 1. download (shallow clone into a temp dir, removed afterwards)
TMP="$(mktemp -d)"
git clone --depth 1 https://github.com/keltonpsilva/skills.git "$TMP"

# 2. copy the skills into the project
mkdir -p .agents/skills
cp -R "$TMP"/skills/feature-workflow "$TMP"/skills/test-driven-development .agents/skills/
rm -rf "$TMP"

# 3. expose them to the agents you use (relative symlinks)
mkdir -p .claude/skills .opencode/skills
for s in feature-workflow test-driven-development; do
  ln -sfn ../../.agents/skills/$s .claude/skills/$s
  ln -sfn ../../.agents/skills/$s .opencode/skills/$s
done
```

Commit `.agents/skills`, `.claude/skills` and `.opencode/skills` so the whole team gets them. Only keep the agent folders you actually use. To pin a release, add `--branch <tag>` to the clone.

Check it worked: start your agent in the project and run `/feature-workflow` (Claude Code) or ask it to list its skills.

### Globally (every project)

```bash
git clone https://github.com/keltonpsilva/skills.git ~/.keltonpsilva-skills
mkdir -p ~/.claude/skills
ln -sfn ~/.keltonpsilva-skills/skills/feature-workflow ~/.claude/skills/feature-workflow
ln -sfn ~/.keltonpsilva-skills/skills/test-driven-development ~/.claude/skills/test-driven-development
```

### Update

- Project install: re-run the commands above (the `cp -R` overwrites the old copy; delete the old folders first if files were removed upstream).
- Global install: `git -C ~/.keltonpsilva-skills pull`.

## Per-project setup

The skills are project-agnostic and discover conventions at run time. For best results, document these in the project's `AGENTS.md` / `CLAUDE.md`:

- the verify command that mirrors CI and the install command;
- architecture, styling and commit conventions;
- the ticket prefix and tracker (Linear, Jira, GitHub issues), if any (optional: without a ticket, pass a description and the skill runs in context mode).

Requirements: `git` (worktrees) and the `gh` CLI for opening PRs.
