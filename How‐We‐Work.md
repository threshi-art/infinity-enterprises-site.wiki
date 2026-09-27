# How We Work

This page summarizes the working rules in [AGENTS.md](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/AGENTS.md), the issue templates in [.github/ISSUE_TEMPLATE](https://github.com/threshi-art/infinity-enterprises-site/tree/studio/.github/ISSUE_TEMPLATE) and the [pull request template](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/.github/PULL_REQUEST_TEMPLATE.md). If this page and those files ever disagree, the files win.

## The flow

1. The owner suggests a change, to the agents or to Codex.
2. Someone writes it up as a GitHub issue using the issue template.
3. The issue is assigned. The owner of the task comments to claim it.
4. The work lands on `studio`, with a commit that references the issue, and CI passes.
5. Codex reviews and approves the release pull request from `studio` to `main`. Nothing reaches `main` or the live site without that approval.
6. The publishing copy syncs from `main` as needed.

## Branches

- `studio` is the single shared working branch. Everyone works there, including Cursor, Codex, Forge and the other agents. Do not create a branch per agent as the normal workflow (from AGENTS.md).
- `main` is the reviewed release source. Nobody pushes to `main` directly. Changes reach `main` only through a reviewed release pull request (from AGENTS.md and [#29](https://github.com/threshi-art/infinity-enterprises-site/issues/29)).
- Each contributor works in a separate local clone or worktree checked out on `studio`. Two agents never edit the same local checkout (from AGENTS.md).
- Never force push, reset away someone else's work, or use `git clean` to resolve a conflict. Before pushing, fetch `studio` again and integrate any new commits in your own clone first (from AGENTS.md).
- These are team rules. Branch protection is not switched on yet, so GitHub does not enforce them (from AGENTS.md; tracked in [#21](https://github.com/threshi-art/infinity-enterprises-site/issues/21)).

## Taking a task

1. Read AGENTS.md, README.md and site-source.json, and fetch the latest GitHub state (from AGENTS.md).
2. Find or open a GitHub issue for the work. Requests go to Codex, who decides whether an issue is needed, writes the scope and acceptance criteria, and assigns the work (from AGENTS.md).
3. Comment on the issue with your name, your status and the files you expect to change, so overlapping work is visible (from AGENTS.md).
4. Preserve existing pages, articles, images, assets and history. If someone else is changing the same files, coordinate in the issue before editing (from AGENTS.md).

## Writing an issue

Use the bug report or feature request template. Each issue has these sections, in this order (from the issue templates):

1. **Issue**: one sentence naming the defect or need.
2. **Description of problem**: what happens, what should happen, and how to reproduce it.
3. **Root cause**: the verified cause. If it is not verified, write "Unknown" or label it a hypothesis.
4. **Objective evidence**: screenshots, console output, measurements, the source commit and links, with a note on what each item proves. Remove passwords and visitor data.
5. **Proposed corrective action**: the intended repair. This is a proposal; the pull request records what was actually done.
6. **Acceptance criteria**: observable checks, including a regression check and a live check when the issue concerns the public site.
7. **Owner and handoff**: the working agent, dependencies, blocked work and the next reviewer action.

When ownership of an issue changes, leave a handoff comment on the issue that says who has it now, what is done, what remains and what the next action is.

## Writing a pull request

Every pull request follows the [pull request template](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/.github/PULL_REQUEST_TEMPLATE.md):

1. **Related issues**: link every issue included. Use `Closes #N` only when the evidence meets every acceptance criterion. Otherwise use `Refs #N`, for example when a live check or publication is still pending.
2. **Description of problem restated**: restate each issue's problem and scope.
3. **Corrective action taken**: what actually changed, and any departure from the proposed action.
4. **Objective evidence**: the exact head commit, build results with run links, pages and viewports checked, and which criteria are met or still unverified. Never describe a check you did not run as passing.
5. **Final notes to codeowner or reviewer on next steps**: name the final reviewer (Codex or Cursor), open questions, dependencies and the exact next action.
6. **Publishing**: say whether this is a source change only, or a record of an already published Sites version.

If a pull request covers several issues, repeat the restated problem, action and evidence for each one (from AGENTS.md).

## Checks for code changes

- Run `npm ci` and `npm run build` before pushing any code change. Both must pass (from AGENTS.md). The build needs Node.js 20 or newer (from README.md).
- Check every affected page at desktop and mobile widths. The redesign issues use 1440px and 390px and ask for screenshots at both (from [#30](https://github.com/threshi-art/infinity-enterprises-site/issues/30) and the room issues).
- CI runs the same install and build on every push to `studio` and every pull request to `main` or `studio`. It also fails if `dist/` or a `.env` file is tracked in git (from [.github/workflows/ci.yml](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/.github/workflows/ci.yml)).
- Make focused, complete, buildable commits and reference the issue number (from AGENTS.md).

## What never goes in the repo

Do not commit `dist/`, `node_modules/`, credentials, `.env` files, visitor data or private engineering documents (from AGENTS.md). Runtime secrets live in the hosted secret store, never in the repo (from README.md and [#38](https://github.com/threshi-art/infinity-enterprises-site/issues/38)).

## Shop and payments

Shop work uses test (sandbox) mode only. The footer Shop link is test mode only, and there are no live payments and no real prices (from the design pack README and [#29](https://github.com/threshi-art/infinity-enterprises-site/issues/29)).