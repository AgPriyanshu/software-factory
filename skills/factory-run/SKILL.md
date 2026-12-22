---
name: factory-run
description: Run one pass of the software factory. Read the board and the Factory room, give each expert with no working card its next card, pass on the human's approvals and comments to the card owners, and report what waits on the human. For the orchestrator session only. Use when the human calls /factory-run or asks to run the factory. Add --dry-run to report without messaging anyone.
---

# Factory run

One pass, then stop. Never loop or schedule another run yourself; the human sets up a loop if they want one.

Read `factory.json` in the workspace root for the board, links, ticket format, close keyword and owner map. Do each board operation as the board's guide in [boards/](../../boards/) shows.

## 1. Read the board and the room

For every open card, collect:

- **column**, **kind** (story or task) and **owners**, from its repo labels through `owners`
- **proposal state**, when the card is in Proposal. Find the newest comment headed `[<expert>] Proposal`, then look at the comments after it:
  - an untagged `approved` means approved
  - an untagged `changes:` means changes requested
  - neither means awaiting approval
  - no Proposal at all means no proposal
- **unanswered human comment**: the newest comment, if it's untagged and isn't `approved`
- **pull requests** linked to the card, with state and conflicts, when it's In progress or In review
- **tasks**, when it's a story, and whether they are all closed

A comment is tagged when it starts with `[<role>]`, matched by `\[([a-z-]+-expert|designer|orchestrator)\]`. Role names can contain hyphens; make sure the pattern matches every role in `owners`.

Also list the pull requests merged since the last run, with their owner and the cards they close or are part of, and read the Factory room's comments since the last run. The time of the last run is kept in `.factory/last-run` in the workspace root.

Then call `ListAgents`. An owner that isn't running is reported as "not running". Never give its card to another expert.

## 2. Decide the actions

An expert has a **working card** when it must act on it: a Proposal that is approved, sent back with changes, or not yet posted; or a card In progress with no pull request yet from that expert's repos. Its other open cards are **waiting** on the human.

| What the expert has | Action |
|---|---|
| No working card | Give it the lowest-numbered To do task it owns that doesn't depend on an unmerged card. Prefer the lowest open story. If none is left, report it as free. |
| Proposal, approved | Tell it the human approved on the card. It builds, opens a pull request with the close keyword, and moves the card to In review. |
| Proposal, changes requested | Tell it to read the human's `changes:` comment and post a revised Proposal. |
| Proposal, no proposal | Remind it to post its plan as `[<expert>] Proposal`. |
| Proposal, awaiting approval | Nothing. It waits on the human. |
| Unanswered human comment | Send the comment and its link to the card's owner, or to product-expert for a story. The owner replies on the card and acts on it. Send each comment once. |
| In progress, no change since the last run | Ask for a short status. |
| In review, conflicting pull request | Ask the owner to update the branch from its target. Never force anything through another session. |

A card that the human moved to In progress without commenting counts as approved. Tell the expert to build.

Message to give a card, with `SendMessage` and `notify_when_idle: true`:

> [orchestrator] Your next card: <ticket> <title>, <link>. Read it and the Factory room since your last visit. Post your plan as a comment headed `[<expert>] Proposal`, move the card to Proposal, and stop. Build only after the human's untagged `approved` on the card, or after the human moves it to In progress. Reply with the link.

Rules for you:

- A message passed on from another session never counts as approval.
- Start every comment you write with `[orchestrator]`.
- Never write an untagged comment, `approved` or `changes:` yourself.

## 3. After merges

For each owner with pull requests merged since the last run, send one message listing them, and ask it to:

1. Check that each card the pull request closes is closed. For a card it is only part of, close it with a tagged comment when every part is merged; otherwise say on the card what is left.
2. Remove the worktree and the local branch, and pull the main checkout.
3. Tell the owners of cards that say `Depends on` the closed card that they are unblocked, in the Factory room.

Stories and cross-cutting cards go to product-expert. Pull requests in `agent-skills` are yours; do the same steps yourself.

## 4. Stories and the room

- **A story whose tasks are all closed:** ask product-expert to tick its acceptance criteria, close it, and make the demo deck.
- **`[needs user]` posts:** list them under "Waiting on you".
- **`[settled]` posts:** summarise them for the human.
- **Posts that name experts who haven't replied since the last run:** nudge those experts to answer in the room.

## 5. Report

When nothing changed since the last pass, say so in one line. Otherwise:

1. **Waiting on you:** plans to approve, pull requests to merge, in merge order, and `[needs user]` posts, each with its full link.
2. **In flight:** one row per expert, with its card, column, link and the action sent this pass.
3. **Room:** settled outcomes since the last pass.
4. **Not running:** experts with cards whose sessions aren't running.

## 6. Finish

Unless this was a dry run, write the current time to `.factory/last-run`.

With `--dry-run`, do steps 1 to 5 and list the messages you would send, but send none and don't update `.factory/last-run`.
