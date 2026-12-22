# Boards

The factory needs a board that can do these things. Each guide shows how its board does them.

| # | Operation | Used by |
|---|---|---|
| 1 | List open cards with their column, labels and story link | orchestrator, watchers |
| 2 | Read a card's comments, oldest first, with their time | orchestrator, watchers, experts |
| 3 | Post a comment on a card | experts, orchestrator |
| 4 | Move a card to another column | experts |
| 5 | Find the pull or merge requests linked to a card, with state and conflicts | orchestrator, watchers |
| 6 | Close a card when its pull request merges | the board itself |
| 7 | Keep one long-lived card as the Factory room | everyone |

Guides:

- [GitLab](gitlab.md): issue boards with label lists
- [GitHub](github.md): GitHub Projects with a Status field
- [Jira](jira.md): Jira Software boards with workflow statuses

## Words that change per board

| This kit says | GitLab | GitHub | Jira |
|---|---|---|---|
| card | issue | issue in a project | work item (issue) |
| pull request | merge request (MR) | pull request (PR) | linked PR or MR from GitHub, GitLab or Bitbucket |
| column | label list | Status field option | workflow status |
| ticket id | `#<n>` in the tickets project | `owner/repo#<n>` | `KEY-<n>` |
| close keyword | `Closes group/project#<n>` | `Closes owner/repo#<n>` | an automation rule on "pull request merged" |
