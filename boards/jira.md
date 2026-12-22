# Jira

Use a Jira Software project with a board whose columns map to workflow statuses. Code lives in GitHub, GitLab or Bitbucket, connected to Jira.

## Setup

1. Create a Jira Software project, for example with key `SF`. Ticket ids are then `SF-<n>`.
2. Edit the workflow to have the statuses `To Do`, `Proposal`, `In Progress`, `In Review` and `Done`, with transitions between neighbours. Map one board column to each status.
3. Use the Story and Task work types, and link each task to its story through its parent field or an issue link. Use "blocks" links for dependencies.
4. Give each task an owner through a label per repo (`infra`, `ui`, ...) or a component per repo. The owner map file maps those to experts.
5. Create a "Factory room" task with the label `factory-room` and keep it out of the board's columns with a filter, or keep it in `To Do` and never move it.
6. Connect your code host to Jira, for example with GitHub for Jira or the GitLab integration, so that pull requests that mention `SF-<n>` show on the work item.
7. Add an automation rule: when a pull request is merged, move the work items it mentions to `Done`.
8. Create an API token for the account the agents use, and give it to them through environment variables, for example `JIRA_URL`, `JIRA_EMAIL` and `JIRA_API_TOKEN`. Never commit them.

## Operations

All calls use basic auth: `curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" -H "Content-Type: application/json"`.

| Operation | Call |
|---|---|
| List open cards | `GET $JIRA_URL/rest/api/3/search/jql?jql=project=SF AND statusCategory!=Done&fields=summary,status,labels,parent,issuelinks&maxResults=100`. Follow `nextPageToken` for more. |
| Read comments | `GET $JIRA_URL/rest/api/2/issue/SF-<n>/comment?orderBy=created` |
| Post a comment | `POST $JIRA_URL/rest/api/2/issue/SF-<n>/comment` with `{"body": "[ui-expert] ..."}` |
| Move a card | `GET $JIRA_URL/rest/api/2/issue/SF-<n>/transitions` to find the transition to the target status, then `POST` the same path with `{"transition": {"id": "<id>"}}` |
| Linked pull requests | Shown in the work item's Development panel. Or search the code host for pull requests that mention `SF-<n>` in the branch or title, for example `gh pr list --search "SF-<n>"` or `glab mr list --search "SF-<n>"`. |
| Close on merge | Put `SF-<n>` in the branch name and the pull request title, such as `feat/SF-12-sign-up`. The automation rule moves the item to `Done`. |

## Notes

- API v2 takes comments as plain text. API v3 needs Atlassian Document Format, so post comments through v2.
- Jira shows each comment's author. A separate Jira user for the agents lets you check approval by author as well as by tag.
- Branch names already carry the ticket id, so the factory's branch rule (`<type>/<ticket>-<description>`) links the code to the card with no extra step.
