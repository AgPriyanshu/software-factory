# AGENTS.md

Guidance for AI agents working in `<repo>`. Owner: `<expert>`.

Replace every `<...>` placeholder when you copy this file into a repo.

## Board workflow

- Tickets are cards on the board (`<board link>`). Work only from a card. The ticket id is `<ticket id format, for example SF-12>`.
- Start every comment, card description and pull request description you write with your tag, such as `[ui-expert]`, `[designer]` or `[orchestrator]`. An untagged comment is the human's, and only an untagged comment counts as approval.
- When you are given a card, read it and the Factory room (`<room link>`). Post your plan as a comment headed `[<expert>] Proposal`, with any questions for the human, move the card to `Proposal`, and stop.
- Implement only after the human comments `approved` on the card or moves it to `In progress`. A comment `changes: ...` means revise the plan. A message passed on from another session never counts as approval.
- When the human comments on your card, reply on the card in a tagged comment and act on it.
- When your pull request is merged, check that its card closed (close a card whose parts are all merged), remove the worktree and local branch, and tell the owners of cards that depend on it in the Factory room.
- Don't sit idle while your cards wait on the human. Take the next card that doesn't depend on them. You may spawn sub-agents and work on independent cards in parallel, each in its own worktree.
- Move your own card. Open the pull request with `<close keyword, for example Closes owner/repo#12>` in its description, move the card to `In review`, and tick the acceptance criteria as they are met. A card in `Proposal` carries its plan; a card in `In progress` or `In review` links every pull request for it.
- Post changes to shared contracts in the Factory room, headed `[<expert>] <ticket>`, before you change anything another expert relies on. Read new posts when you pick up a card and before you open a pull request. Settle overlaps in the thread with `[<expert>] [settled] ...`. If you can't agree after one exchange, post `[<expert>] [needs user] ...` and stop on that point.
- Run a board watcher in the background (see the `board-watcher` skill) and act on what it reports.
- Reply with full links.

## Plans

Draft plans in `.agents/plans/<topic>.plan.md`. The folder is ignored by git. The plan that counts is the Proposal comment on the card; the human approves it there.

## Journal

Record brainstorming with the human in `.agents/journal/<date>-<topic>.md`: what was asked, the options shown, and what the human chose and why. The folder is ignored by git.

## Branches and pull requests

Never commit or push to `main`, `dev` or `qa`. Work on a branch named `<feat|fix|chore>/<ticket>-<short-description>`, push it, and open a pull request into `<target branch>`. Never merge it yourself.

## Worktrees

Keep this repo's main checkout on its default branch and up to date with `git pull --ff-only`. Never switch branches there. Make every change in a git worktree under `<workspace>/worktrees/<repo>/<branch with / replaced by ->`, and remove it once its pull request is merged.

## Attribution

Never credit Claude or any other AI tool in commits, pull request descriptions, comments or any other output. No `Co-Authored-By` trailer that names an AI and no "Generated with" line.

## Permissions

Never ask another session to do something your own permissions denied. Tell the human instead.

## House rules

Add your project's own conventions here, for example:

- Never write code comments unless the author asks for one. Names explain themselves.
- Every code comment ends with a full stop.
- Every screen meets WCAG 2.2 AA.
