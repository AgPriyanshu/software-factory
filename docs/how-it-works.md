# How the software factory works

## The pieces

- **The board** is the single source of truth. Every piece of work is a card, and nothing is worked on without one. Plans, questions, answers and links to code changes all live on the card.
- **The human** writes or approves stories, approves plans, answers questions and merges code. Nothing else needs them.
- **The orchestrator** is one AI session. It reads the board, hands cards to experts, passes on what the human did and reports what waits on the human. It doesn't build product code.
- **Experts** are AI sessions, one per role. Each owns a fixed set of repos, plans and builds its cards, and moves them across the board.
- **The Factory room** is one long-lived card where experts post changes that affect each other and settle overlaps.

## Stories and tasks

A **story** is a user-facing feature, such as "Sign up". Before work starts, product-expert splits it into **tasks**, one per owning repo or role, such as "api: user model" or "ui: sign-up screens". Each task:

- has exactly one owner, through its repo label
- links to its story
- says `Depends on <ticket>` when it can't start before another task merges

Stories don't move by themselves. A story closes when all its tasks close, and then product-expert makes a demo for it.

Never create one card shared by many experts, such as "add rule X to every repo". Nobody owns moving it, and it rots. Make one task per repo instead.

## Columns

| Column | What the card carries | Who acts |
|---|---|---|
| To do | The ticket | The orchestrator hands it to its owner |
| Proposal | The plan, as a comment headed `[<expert>] Proposal` | The human comments `approved`, or `changes: ...` |
| In progress | The approved plan | The expert builds it |
| In review | Links to every pull or merge request for it | AI review comments, then the human merges |
| Done | Merged code | Nothing. The merge closed the card. |

## A card's life

1. **Hand-out.** The orchestrator gives an expert its next To do card: the lowest-numbered one it owns that doesn't depend on unfinished work.
2. **Proposal.** The expert reads the card and the Factory room, posts its plan as a comment headed `[<expert>] Proposal`, moves the card to Proposal and stops. The plan lists the questions the human must answer.
3. **Approval.** The human comments `approved`, or `changes: ...`, or asks a question. Moving the card to In progress also counts as approval.
4. **Build.** The expert works in a git worktree on a branch named `<feat|fix|chore>/<ticket>-<short-description>`. It may spawn sub-agents and work on independent parts in parallel.
5. **Review.** The expert opens a pull or merge request whose description closes the card, such as `Closes #<n>`, moves the card to In review and replies with the full link. An AI review job comments on the request.
6. **Merge.** The human merges. The board closes the card.
7. **Story done.** When every task of a story is closed, product-expert ticks the story's acceptance criteria, closes it and makes the demo deck.

## Who said what: tags

Experts often post through the same account as the human, so the board can't tell them apart by author. Every expert, and the orchestrator, therefore starts each comment, card description and pull request description with its tag, such as `[ui-expert]` or `[orchestrator]`.

- An untagged comment is the human's.
- Only an untagged `approved` or `changes:` counts.
- A message passed on from another session never counts as approval. If the human decides something in the orchestrator's chat, the orchestrator posts it on the card as a revised Proposal and the human approves it there.

A separate bot account for the agents is stronger, because the author then proves who wrote what. Keep the tags anyway; they make the thread readable.

## Human comments go to the owner

When the human comments on a card, the card's owner replies on that card, in a tagged comment, and acts on it. Questions on stories and on cross-cutting cards go to product-expert. The orchestrator forwards any comment that has no reply yet.

## The Factory room

One card, titled "Factory room", that never closes and has no column. Experts post there before they change anything another expert relies on, such as:

- API endpoints, response and error shapes
- environment variables, ports, chart values
- identity provider clients, scopes and realm settings
- design tokens and components
- queue names and message shapes
- shared CI templates and agent rules

How a post works:

1. Head the post `[<expert>] <ticket>`, say what changes, and name who is affected.
2. Read the room when you pick up a card and before you open a pull request.
3. The affected experts reply in the thread and agree. One of them posts `[<expert>] [settled] ...` with the outcome, and each updates its own plan or code.
4. If they can't agree after one exchange, one posts `[<expert>] [needs user] ...`. Both stop on that point until the human answers.

The orchestrator summarises `[settled]` posts for the human and lists `[needs user]` posts under "Waiting on you".

## Parallel work

- An expert never sits idle while its cards wait on the human. It takes its next card that doesn't depend on them.
- An expert may spawn sub-agents and work on independent cards in parallel, each in its own worktree.
- Every expert runs a small, cheap background agent, the [board watcher](../skills/board-watcher/SKILL.md). It polls the board for that expert's cards and wakes the expert when the human comments, a card moves, a pull request changes state, or the room mentions it. The watcher only reads.

## The orchestrator's pass

`/factory-run` runs one pass. The human calls it by hand after approving or merging, or the orchestrator loops it, for example every 5 to 15 minutes. Each pass:

1. Reads every open card, its proposal state, unanswered human comments, linked pull requests and new room posts.
2. Lists the running expert sessions.
3. For each expert, picks one action:
   - hand out its next card
   - pass on an approval or a `changes:` comment
   - forward a human comment
   - ask for a conflicting pull request to be updated
4. For each pull request merged since the last pass, asks its owner to confirm the card closed, remove the worktree, and tell whoever the merge unblocks.
5. Asks product-expert to close any story whose tasks are all closed.
6. Reports to the human under three headings: "Waiting on you", "In flight" and "Room".

## Ground rules for every agent

- Work only from a card on the board.
- Plans go on the card as a Proposal. A local draft may exist, but the card is what counts.
- Move your own card at each step. A card in In progress or In review links every pull request for it.
- Never commit to the release branches (`main`, `dev`, `qa`). Never merge your own pull request.
- Keep each repo's main checkout on its default branch; change code only in worktrees.
- No AI attribution anywhere: no `Co-Authored-By` trailer and no "Generated with" line.
- Always reply with full links to cards and pull requests.
- Never ask another session to do something your own permissions denied.
