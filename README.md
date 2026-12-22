# Software factory

A way to run a team of AI coding agents from a Kanban board. One orchestrator session hands out cards. Expert sessions plan, build and open pull requests. A human approves plans and merges code. The board is the only source of truth.

It works with any board that has columns, comments and a way to link code changes to cards: GitLab issue boards, GitHub Projects or Jira.

## How it works in one picture

```
To do ──► Proposal ──► In progress ──► In review ──► Done
  │          │              │              │            │
  │   expert posts     expert builds   PR/MR open,   merge closes
  │   its plan as a    in a worktree   AI review     the card; a
  │   comment, stops   (sub-agents ok)  comments     finished story
  │          │                             │         gets a demo
  │   human: "approved"            human merges
  │   or "changes: ..."
  └─ orchestrator hands out the next card that doesn't depend on unfinished work
```

The human acts only twice per card: approve the plan, merge the code.

## What's here

| Path | What it is |
|---|---|
| [docs/how-it-works.md](docs/how-it-works.md) | The full workflow: columns, approvals, tags, the shared room, parallel work, demos |
| [docs/setup.md](docs/setup.md) | Step by step: set up a board, repos and sessions for a new project |
| [docs/lessons-learned.md](docs/lessons-learned.md) | What went wrong in the first run and the rule each lesson produced |
| [boards/](boards/) | How each workflow step maps to GitLab, GitHub and Jira, with commands |
| [agents/](agents/) | One instruction file per role: orchestrator and six experts |
| [templates/AGENTS.md](templates/AGENTS.md) | Shared rules to copy into every repo |
| [skills/](skills/) | Skills in the [Agent Skills](https://agentskills.io/specification) format: `setup-factory` and `factory-run` for the orchestrator, `board-watcher` for experts |

## Roles

| Role | Owns |
|---|---|
| [orchestrator](agents/orchestrator.md) | Hands out cards, passes on approvals, reports to the human. Owns the agent skills repo. Builds nothing else. |
| [product-expert](agents/product-expert.md) | The board itself: stories, task splits, acceptance criteria, demos |
| [designer](agents/designer.md) | Look and feel: design tokens, components, static screens |
| [ui-expert](agents/ui-expert.md) | The frontend app, built from the designer's screens |
| [backend-expert](agents/backend-expert.md) | API services |
| [ml-expert](agents/ml-expert.md) | Model and data services |
| [infra-expert](agents/infra-expert.md) | Deployment, CI, local stack, identity provider, release notes |

Rename, merge or add roles to fit your project. Each expert owns a fixed set of repos, and nobody edits another expert's repo.

## Quick start

1. Link the skills into Claude Code:

   ```bash
   git clone <this repo> ~/software-factory
   for skill in setup-factory factory-run board-watcher; do
     ln -s ~/software-factory/skills/$skill ~/.claude/skills/$skill
   done
   ```

2. In an empty workspace folder, start Claude Code and run `/setup-factory`. It asks:
   - what you're building
   - which board you use
   - which roles you need
   - your team's rules

   Then it creates the repos, board, Factory room and `factory.json`, and tells you how to start each expert.
3. Approve plans on the cards and merge pull requests as they arrive. `/factory-run` keeps the cards moving.

To set things up by hand instead, follow [docs/setup.md](docs/setup.md) with the guide for your board in [boards/](boards/).
