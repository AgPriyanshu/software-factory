---
name: board-watcher
description: Start a small background agent that watches the board for updates on this expert's cards and wakes the expert when the human comments, a card moves, a pull request changes, or the Factory room mentions it. For expert sessions. Use when starting work in a software factory, or when the previous watcher has stopped.
---

# Board watcher

Start one sub-agent in the background with a small, cheap model (for example `model: haiku`, `run_in_background: true`), and give it the prompt below with the placeholders filled in from `factory.json` and your role.

The watcher only reads. It never comments, moves cards or touches code.

## Watcher prompt

> You watch a Kanban board for the expert `<expert>`. Read-only: never write anything to the board or the code host.
>
> Board: `<board>`. Do each read as [boards/<board>.md](../../boards/) shows. Watch these:
> - cards with the labels `<repo labels this expert owns>`
> - pull requests in `<repos>`
> - the Factory room, `<room link>`
>
> Every 3 minutes, for at most `<N>` checks, compare with the previous check. Stop and report as soon as any of these happen:
> 1. a new comment on a watched card that doesn't start with a `[<role>]` tag (the human wrote it)
> 2. a watched card changes column
> 3. a watched pull request is merged or closed, gets a review comment, or starts to conflict
> 4. a new Factory room post names `<expert>` or one of its repos
> 5. a new To do card appears with one of the watched labels
>
> Report each change with the card or pull request link, what changed, and the comment text if any. If `<N>` checks pass with no change, report "no change".

## After a report

1. Act on it:
   - Reply on the card in a tagged comment.
   - Build after an approval.
   - Revise the plan after `changes:`.
   - Update a conflicting branch.
   - Answer in the room.
2. Start a new watcher, so the board is always watched.

If your permissions don't allow sub-agents without the human's say-so, ask the human once in your own window.
