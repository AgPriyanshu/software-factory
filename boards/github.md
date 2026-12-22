# GitHub

Use a GitHub Project (the newer Projects, not classic) with a Status field. Cards are issues, either in one `product-management` repo or in each code repo.

## Setup

1. Create an organisation or use your account, with one repo per owned area. Optionally add `product-management` to hold all cards.
2. Create a Project with the Board layout. Edit its Status field to have the options `To do`, `Proposal`, `In progress`, `In review` and `Done`.
3. In the Project's workflows, turn on:
   - "Item closed" sets Status to `Done`
   - "Pull request merged" sets Status to `Done`
   - "Auto-add to project" for the repos that hold cards, if you want new issues added automatically
4. Create labels `story`, `task` and one per repo, in each repo that holds cards.
5. Create the Factory room issue and pin it: `gh issue pin <n> -R <owner>/product-management`.
6. Install `gh`, run `gh auth login`, and add the project scope: `gh auth refresh -s project`.

GitHub has sub-issues, so make each task a sub-issue of its story. Use issue dependencies ("blocked by") where your plan has them, or write `Depends on #<n>` in the description.

## Operations

| Operation | Command |
|---|---|
| List cards with their Status | `gh project item-list <project-number> --owner <owner> --format json --limit 500`. Each item has `status` and `content` (the issue). |
| Read comments | `gh issue view <n> -R <owner>/<repo> --json comments` |
| Post a comment | `gh issue comment <n> -R <owner>/<repo> --body "[ui-expert] ..."` |
| Move a card | `gh project item-edit --project-id <project-id> --id <item-id> --field-id <status-field-id> --single-select-option-id <option-id>`. Get the ids once from `gh project view <number> --owner <owner> --format json` and `gh project field-list <number> --owner <owner> --format json`, and keep them in the owner map file. |
| Linked pull requests | `gh api graphql -f query='query { repository(owner:"<owner>", name:"<repo>") { issue(number:<n>) { closedByPullRequestsReferences(first:20) { nodes { url state mergeable } } } } }'`. `mergeable: CONFLICTING` means a conflict. |
| Close on merge | Put `Closes <owner>/<repo>#<n>` in the pull request description. |

## Notes

- Closing keywords work only when the pull request merges into the repo's **default branch**. If you merge feature work into `dev` and `main` is the default, either make `dev` the default branch or close cards with a workflow that runs on merge.
- GitHub shows each comment's author. A machine user or GitHub App for the agents lets you check approval by author as well as by tag.
- `gh project` commands need the `project` scope on the token.
