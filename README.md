# skills

Reusable agent skills (Claude Code, OpenCode and any agent that reads `SKILL.md` folders) that can be installed into any project.

## Skills

| Skill | What it does |
| --- | --- |
| [`feature-workflow`](skills/feature-workflow/SKILL.md) | Ticket or written context → plan → isolated git worktree → TDD → verify → PR → cleanup. Depends on `test-driven-development`. |
| [`test-driven-development`](skills/test-driven-development/SKILL.md) | Failing test first, minimal code, refactor. |

## Install

Install `feature-workflow` together with `test-driven-development` (it links to it by relative path).

Per project (symlink so updates here flow through, or `cp -R` to pin a version):

```bash
SKILLS=/path/to/this/repo/skills
mkdir -p .agents/skills
cp -R "$SKILLS/feature-workflow" "$SKILLS/test-driven-development" .agents/skills/

# expose to the agents you use
mkdir -p .claude/skills .opencode/skills
for s in feature-workflow test-driven-development; do
  ln -s ../../.agents/skills/$s .claude/skills/$s
  ln -s ../../.agents/skills/$s .opencode/skills/$s
done
```

Globally for Claude Code: copy or symlink both folders into `~/.claude/skills/`.

## Per-project setup

The skills are project-agnostic and discover conventions at run time. For best results, document these in the project's `AGENTS.md` / `CLAUDE.md`:

- the verify command that mirrors CI and the install command;
- architecture, styling and commit conventions;
- the ticket prefix and tracker (Linear, Jira, GitHub issues), if any (optional: without a ticket, pass a description and the skill runs in context mode).

Requirements: `git` (worktrees) and the `gh` CLI for opening PRs.
