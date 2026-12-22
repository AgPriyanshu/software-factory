# GitLab

This is the board the factory first ran on: a group-level issue board on GitLab Free, with every card in one `product-management` project.

## Setup

1. Create a group with one project per repo, plus `product-management` for the cards.
2. Create group labels `To do`, `Proposal`, `In progress` and `In review`, one label per repo, plus `story` and `task`.
3. Create a group issue board with one list per column label. Open and Closed are built in.
4. Create the Factory room issue in `product-management`. GitLab Free can't pin issues, so share its link and mention it in every `AGENTS.md`.
5. Install `glab` and run `glab auth login`. Agents use `glab` for everything below.

GitLab Free has no epics, scoped labels or "blocks" links. Link each task to its story as "related", and write `Depends on #<n>` in its description.

## Operations

Set `P=<group>%2Fproduct-management` (the project path, URL-encoded).

| Operation | Command |
|---|---|
| List open cards | `glab api "projects/$P/issues?state=opened&per_page=100"`. The column is whichever column label the issue has. |
| Read comments | `glab api "projects/$P/issues/<n>/notes?sort=asc&per_page=100"`. Skip notes with `"system": true`. |
| Post a comment | `glab issue note <n> -R <group>/product-management -m "[ui-expert] ..."` |
| Move a card | `glab api -X PUT projects/$P/issues/<n> -f add_labels="Proposal" -f remove_labels="To do"` |
| Linked merge requests | `glab api projects/$P/issues/<n>/related_merge_requests`. Read `state`, `has_conflicts` and `detailed_merge_status` (`conflict` or `need_rebase`). |
| Story's tasks | `glab api projects/$P/issues/<n>/links` |
| Close on merge | Put `Closes <group>/product-management#<n>` in the merge request description. It closes the issue when the merge request merges into the project's default branch. |

## Notes

- `related_merge_requests` lists any merge request that mentions the issue, including those that only say `Part of ...#<n>`. Use `Part of` for one step of a bigger card and `Closes` for the last one.
- A merge request's `references.full` can name the wrong project for cross-project mentions. Read the project from its `web_url` instead.
- If agents share the human's account, every note has the same author, so rely on tags. See [how-it-works.md](../docs/how-it-works.md#who-said-what-tags).
