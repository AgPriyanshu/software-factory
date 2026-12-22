---
name: setup-factory
description: Set up a new software factory from scratch. Interview the human about what to build, which board to use (GitHub, GitLab or Jira), which expert roles are needed and the team's rules, then create the repos, board, labels, Factory room, AGENTS.md files and factory.json, and say how to start each expert session. Use when the human calls /setup-factory or asks to set up a software factory, agent team or Kanban-driven AI workflow.
---

# Set up a software factory

Run this in the session that will become the orchestrator, from an empty workspace folder. Read [how-it-works.md](../../docs/how-it-works.md) first, and the board guide for the chosen board in [boards/](../../boards/).

Interview first. Create nothing until the human has confirmed the summary in step 3. Everything you create on a code host or board is outward-facing, so confirm it.

## 1. Interview

Ask with `AskUserQuestion`, up to four questions a round, and offer a recommended option first. Skip anything the human already said.

**Round 1: what to build**
- What are you building, in one or two sentences, and for whom?
- What should the first release let a user do? Ask for three to eight features; these become the first stories.
- Is it a real product or a learning project? Is there data you mustn't collect?
- Which market or language comes first?

**Round 2: where the work lives**
- Board: GitHub Projects, GitLab issue board or Jira? Recommend the host where the code lives.
- Code host and owner: which account, organisation or group, and should the repos be private? Recommend private.
- Do agents post as the human's account, with tags, or as a bot account? Recommend a bot if one is easy to create; tags work either way.
- Branches: only `main`, or `dev`, `qa` and `main`? Recommend `main` only for small teams.

**Round 3: the team**
- Which roles are needed? Offer product-expert, designer, ui-expert, backend-expert, ml-expert and infra-expert, and let the human drop, rename or add roles. product-expert and the orchestrator are always there.
- Which repos does each role own? Propose one repo per role plus `product-management` (GitHub and GitLab only) and `agent-skills`.
- Tech stack per repo, or leave it to each expert's first Proposal? Recommend leaving it to the experts.

**Round 4: rules**
- House rules to add to every `AGENTS.md`? Offer: no code comments unless asked, accessibility to WCAG 2.2 AA, a ticket prefix such as `SF`.
- AI review on every pull request through a CI job? It needs a runner with Claude Code installed.
- How often should `/factory-run` loop? Offer by hand, every 10 minutes, or every 30 minutes.

## 2. Check access

Check the CLI for the chosen board and code host:

- GitHub: `gh auth status`. The token needs `repo` and `project` scopes (`gh auth refresh -s project`).
- GitLab: `glab auth status`.
- Jira: `JIRA_URL`, `JIRA_EMAIL` and `JIRA_API_TOKEN` are set, and `GET $JIRA_URL/rest/api/2/myself` succeeds. Never print the token.

If access is missing, tell the human the exact login command and wait.

## 3. Confirm the plan

Show one summary:

- the product in two sentences, and the first stories
- the board, code host, owner and visibility
- each role with its repos
- the branch model, house rules, AI review and loop cadence
- everything you will create, as a list

Ask the human to confirm or change it. Don't go on without a yes.

## 4. Create

Follow the board guide for each step.

1. **Repos.** Create every repo on the code host, private if chosen, with a README. Protect the release branches.
2. **Rules.** In each repo, copy [templates/AGENTS.md](../../templates/AGENTS.md) to `AGENTS.md`. Fill in its owner, links, ticket format, close keyword and target branch, and add the house rules. Add `.agents/` to `.gitignore`. Commit these first files straight to the empty repo's default branch, because there is nothing to branch from yet. Everything after this goes through branches and pull requests.
3. **Board.** Create the board with the columns To do, Proposal, In progress, In review and Done; one label per repo; and the labels `story` and `task`. Turn on closing cards when their pull request merges.
4. **Factory room.** Create the Factory room card, and pin it where the board allows.
5. **Skills.** Put this kit's `skills/` into `agent-skills`. Link `factory-run` and `setup-factory` into the orchestrator's skills folder, and `board-watcher` into every expert's.
6. **factory.json.** Write it in the workspace root:

   ```json
   {
     "product": "<one sentence>",
     "board": "github | gitlab | jira",
     "board_url": "<link>",
     "room_url": "<link>",
     "ticket_format": "<for example SF-{n} or #{n}>",
     "close_keyword": "<for example Closes owner/product-management#{n}>",
     "tickets_location": "<repo or Jira project key>",
     "columns": ["To do", "Proposal", "In progress", "In review", "Done"],
     "owners": { "<repo label>": "<expert>" },
     "agents_post_as": "shared account with tags | bot account",
     "loop": "<by hand | 10m | 30m>"
   }
   ```

   For GitHub, also store the project id, the Status field id and each option id, so moves need no lookup.
7. **First stories.** Create one story card per feature from round 1, in To do, with the label `story`. Leave the acceptance criteria and the task split to product-expert.
8. **AI review.** If chosen, add the CI job to the shared CI template, and tell the human which runner and secret it needs.

## 5. Start the team

Tell the human, for each role, how to start its session:

1. Open a new Claude Code session in the folder that holds that role's repos.
2. Rename it to the role's name, for example `/rename ui-expert`, so `ListAgents` and `SendMessage` can find it.
3. Paste the role's file from [agents/](../../agents/) as its first message, followed by "Read AGENTS.md in each of your repos, and factory.json in the workspace root."
4. Ask it to start its board watcher.

Keep every session in the same permission mode, or cross-session messages are held until the human releases them.

## 6. First run

1. Ask product-expert to write acceptance criteria for the first story and split it into tasks.
2. Run `/factory-run --dry-run` and show the human what it would do.
3. Run `/factory-run`, and set up the loop the human chose, for example `/loop 10m /factory-run`.
4. Tell the human what happens next: each expert posts a Proposal on its first card, and the human approves on the card.

## 7. Report

Give the human:

- every repo, board, room and card link created
- the path of `factory.json`
- the start steps for each role
- anything you couldn't do, and why
