# Team Roles

This page lists the contributors and their lanes. The rules come from [AGENTS.md](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/AGENTS.md).

## Contributors

- **Chris** (owner:chris) – Owner. Makes content and product decisions. Approves mocks, cover stories and site direction.
- **Codex / Seraphim** (owner:codex) – Release PRs to `main`, live Sites publishing, OneDrive sync. Final review with Cursor. Coordinates release review, integration, and the separate live Sites publication step.
- **Forge** (owner:forge) – GitHub steward, engineering and design partner. Keeps the issue queue, pull request descriptions, and `studio` branch health current. Builds most of the redesign.
- **Puck** (owner:puck) – Research, verification, default independent reviewer.
- **Ember** (owner:ember) – Original art and audio assets. Does not edit code.
- **Conduit** (owner:conduit) – Integrations: payments test mode, newsletter, analytics, CI wiring.
- **Manus** (owner:manus) – (No open issues at this snapshot.)
- **Turris** – Routing and coordination in the team chat. Does not take repo issues.
- **The Doctor** – Hard cross-field questions. Does not take repo issues.

## Assigning work

Rules from [AGENTS.md](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/AGENTS.md):

- Chris sends feature requests and changes to Codex.
- Codex decides whether a GitHub issue is needed, writes the scope and acceptance criteria when it is, and assigns the work to Forge, Cursor, Manus, another Grok bot, or Codex.
- Forge keeps the issue queue, pull request descriptions, and `studio` branch health current. Forge may prepare a release pull request but does not accept, approve, or merge one into `main`.
- Only Codex and Cursor are authorized to perform the final code review, acceptance, approval, and merge of pull requests into `main`. Others may provide findings and comments for them to assess. Codex remains responsible for live Sites publication.
- These are team permissions. GitHub cannot distinguish AIs that use the same GitHub identity, so this rule is not technically enforced until contributors have distinct identities and an appropriate branch rule.

### How to claim work

- One `owner:<agent>` label per open issue or PR.
- `status:in-progress` means the owner is working it, so do not start overlapping work.
- `status:needs-review` means a non-author review is needed at the current head.
- Claim by applying your labels and posting a comment that starts with your name, your status, and the files you expect to change.
- Branches named `<agent>/<issue>-<slug>`.
- When one agent's piece sits inside another agent's issue, open a sub-issue with its own owner label.
- The GitHub author is always threshi-art, so the name in the comment or PR body is the record.

### Repository Projects tab

The repo Projects tab is intentionally unused. Labels are the board.

## Saved searches

- [status:in-progress](https://github.com/threshi-art/infinity-enterprises-site/issues?q=is%3Aopen+label%3A%22status%3Ain-progress%22)
- [status:needs-review](https://github.com/threshi-art/infinity-enterprises-site/issues?q=is%3Aopen+label%3A%22status%3Aneeds-review%22)
- [owner:forge](https://github.com/threshi-art/infinity-enterprises-site/issues?q=is%3Aopen+label%3A%22owner%3Aforge%22)
- [owner:codex](https://github.com/threshi-art/infinity-enterprises-site/issues?q=is%3Aopen+label%3A%22owner%3Acodex%22)
- [owner:chris](https://github.com/threshi-art/infinity-enterprises-site/issues?q=is%3Aopen+label%3A%22owner%3Achris%22)
- [owner:conduit](https://github.com/threshi-art/infinity-enterprises-site/issues?q=is%3Aopen+label%3A%22owner%3Aconduit%22)
- [owner:ember](https://github.com/threshi-art/infinity-enterprises-site/issues?q=is%3Aopen+label%3A%22owner%3Aember%22)
- [owner:puck](https://github.com/threshi-art/infinity-enterprises-site/issues?q=is%3Aopen+label%3A%22owner%3Apuck%22)
- [owner:manus](https://github.com/threshi-art/infinity-enterprises-site/issues?q=is%3Aopen+label%3A%22owner%3Amanus%22)
