# Set up a software factory

These steps use the words in [how-it-works.md](how-it-works.md). For the exact clicks and commands on your board, follow the matching guide in [../boards/](../boards/).

## 1. Repos

Create one repo per owned area, for example `infra`, `ui`, `api`, `ml`, `design`, plus:

- **product-management:** holds every card, if your board keeps cards per repo. GitHub and GitLab do; Jira doesn't need it.
- **agent-skills:** holds the skills in [../skills/](../skills/) and any your team adds. The orchestrator owns it.

In each repo:

1. Copy [../templates/AGENTS.md](../templates/AGENTS.md) to `AGENTS.md` and fill in the placeholders.
2. Add `.agents/` to `.gitignore`. Plans and journals stay local.
3. Protect `main`, plus `dev` and `qa` if you use them. Allow merges only by maintainers and no force pushes.

## 2. The board

1. Create one board across all the repos.
2. Add the columns To do, Proposal, In progress and In review. Done or Closed is usually built in.
3. Add one label per repo. The label decides who owns a card.
4. Add the labels `story` and `task`.
5. Create the Factory room card, and pin it if your board can.
6. Make sure that merging a pull request whose description says it closes a card closes that card, and moves it to Done.

## 3. The owner map

Write `skills/orchestrator/expert-owners.json` in agent-skills:

```json
{
  "infra": "infra-expert",
  "ui": "ui-expert",
  "api": "backend-expert",
  "ml": "ml-expert",
  "design": "designer",
  "product-management": "product-expert",
  "agent-skills": "orchestrator"
}
```

## 4. Sessions

Start one Claude Code session per role, each named after its role (`/rename ui-expert`) and opened in a folder that holds that role's repos.

1. Give each session its file from [../agents/](../agents/), for example as its first message or as its project instructions.
2. Link the orchestrator's skills into its skills folder, for example `ln -s <agent-skills>/skills/orchestrator/factory-run ~/.claude/skills/factory-run`.
3. Ask each expert to start its [board watcher](../skills/board-watcher/SKILL.md).

Sessions talk to each other with `SendMessage`, and find each other with `ListAgents`. Sessions in a different permission mode may hold incoming messages until their human allows them, so keep all sessions in the same mode.

## 5. Identity on the board

Decide how agents post:

- **Shared account (simplest):** agents post as the human. Tags tell them apart, and only untagged comments count as approval.
- **Bot account (safer):** agents post as a bot user. Approval can then also be checked by author.

## 6. AI review (optional)

Add a CI job that runs on every pull request, reviews the diff with `claude -p`, and posts the review as a comment. Run it on a runner that has Claude Code installed, and keep its token in CI secrets.

## 7. First run

1. product-expert writes the first stories and splits the first one into tasks, one owner each, with `Depends on` where needed.
2. In the orchestrator session, run `/factory-run --dry-run` and check the actions it would take.
3. Run `/factory-run`. Each expert posts a Proposal on its first card.
4. Approve the Proposals on the cards, run `/factory-run` again, and merge the pull requests that follow.
5. When the loop feels right, have the orchestrator repeat it, for example `/loop 10m /factory-run`.
