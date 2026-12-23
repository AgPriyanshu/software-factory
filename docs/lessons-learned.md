# Lessons learned

Each lesson comes from something that went wrong in the first factory run, and each produced a rule that is now in [how-it-works.md](how-it-works.md).

| What happened | The rule it produced |
|---|---|
| Cards shared by five experts ("add this rule to every repo") stayed In progress after all their code merged. Each expert thought someone else would move them. | One owner per card. Split cross-cutting work into one task per repo. |
| Pull requests opened before the board existed didn't say which card they closed, so merging them closed nothing. | Every pull request description closes its card. |
| The human opened a card in review and couldn't see what had been done. | A card in Proposal carries its plan; a card in In progress or In review links every pull request. |
| An expert's comment had no tag and looked like the human's. | Every agent comment starts with its tag. Only untagged comments count as the human's. |
| A tag with a hyphen in the role name, `[backend-ai-expert]`, didn't match the tag pattern, so that expert's `approved` would have counted. | Match tags with `[a-z-]+-expert`, and test the pattern on every role name. |
| The orchestrator passed on a wording change, and one expert rightly refused it, because a relayed message isn't approval. | The orchestrator posts the change on the card as a revised Proposal, and the human approves it there. |
| The orchestrator moved a card to In progress itself. An expert couldn't tell whether the human had moved it. | Only the human moves a card to In progress as approval. Agents never move a card past Proposal on their own. |
| With a limit of one card per expert, every expert sat idle while their plans waited for review. | No idle experts: take the next independent card while others wait. Sub-agents and parallel worktrees are allowed. |
| Experts learned about approvals only when the orchestrator ran its pass. | Each expert runs a cheap board watcher, and the orchestrator's pass loops. |
| Messages to a session in a different permission mode were held until the human released them. | Run every session in the same permission mode. |
| A push denied to one session could have been retried by another. | Never ask a peer to do what your own permissions denied; tell the human instead. |
| A repo's main checkout was switched to a feature branch while other sessions used it. | Keep main checkouts on their default branch. Change code only in worktrees. |
| A new repo was missing on the hosting server, so its expert couldn't push. | Create every repo on the server before its first card. |
| AI attribution trailers ended up in commit history and needed rewriting before the first push. | No attribution in commits, descriptions or comments, set in every repo's AGENTS.md from day one. |
| The human merged pull requests and couldn't tell whether anyone followed up: cards closed, worktrees removed, waiting experts unblocked. | After every merge, the owner confirms the card closed, removes its worktree, and tells whoever it unblocks. The orchestrator's pass checks this. |
| Five watchers polling every 3 minutes, plus a 5-minute orchestrator pass that read every card, hit the board's API rate limit. | Poll less often (watchers every 5 to 10 minutes, the orchestrator every 15), and read only cards that changed. |
| Two experts' settle posts crossed: each accepted the other's answer at the same moment, so the room said two opposite things. | The first `[settled]` post in a thread stands. A later one that contradicts it is a correction and must say so. |
| An expert restarted the shared local stack on other ports while it was already running, which reset other experts' test state. | Check whether the local stack is already running before starting it, and reuse it. Announce restarts in the Factory room. |
