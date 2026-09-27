# Release Process

This page summarizes the release and publishing rules in [AGENTS.md](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/AGENTS.md), [README.md](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/README.md) and the [pull request template](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/.github/PULL_REQUEST_TEMPLATE.md).

## The key point

**A GitHub commit or merge is never the same as a live deployment.** The live site is built and published through the ChatGPT Sites project, separately from GitHub (from README.md and AGENTS.md). Work can be merged to `main` and still not be live.

## Who does what

- **Codex** coordinates the release to `main`, the sync of the clean release copy, and the live Sites publication (from AGENTS.md).
- **Codex or Cursor** are the only ones who give final review, acceptance and approval, and merge pull requests into `main`. Others may leave findings for them to assess (from AGENTS.md).
- **Forge** keeps the issue queue, pull request descriptions and `studio` health current. Forge may prepare a release pull request but does not accept, approve or merge one (from AGENTS.md).

## Steps

1. **Work lands on `studio`.** Each change is a focused, buildable commit linked to its issue, and CI builds it (from AGENTS.md and [ci.yml](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/.github/workflows/ci.yml)).
2. **Release pull request.** Forge or Codex opens a pull request from `studio` to `main` and links every included issue. For each issue it repeats the restated problem, the corrective action taken and the objective evidence at the exact head commit (from AGENTS.md).
3. **Pause and review.** Codex or Cursor coordinates a pause on pushes to `studio`, then reviews the build and the diff at the exact head (from AGENTS.md). A green CI run is not design approval, and a pull request is not merged just because CI passed (from draft pull request [#27](https://github.com/threshi-art/infinity-enterprises-site/pull/27)).
4. **Merge.** Codex or Cursor merges the accepted release into `main`. No force pushes (from AGENTS.md).
5. **Realign `studio`.** After the merge commit lands, Forge or Codex fast-forwards `studio` to the new `main` before the next release cycle (from AGENTS.md).
6. **Sync.** An automated sync fast-forwards the clean release copy of `main`. If it stops because of local edits, authentication or diverged history, inspect the problem and do not bypass its checks (from AGENTS.md).
7. **Publish.** Codex publishes the live site through the Sites project. This is a separate step from the merge (from AGENTS.md).
8. **Record the published version.** After publishing, the source changes and the exact Sites version are brought back to this mirror and recorded in [site-source.json](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/site-source.json). Forge may prepare that mirror update only after verifying the exact published Sites version and source commit, and Codex or Cursor reviews it (from AGENTS.md and README.md).

## Closing issues

Use `Closes #N` in a pull request only when every acceptance criterion is met. If a live check or publication is still pending, use `Refs #N` and close the issue later (from the pull request template). Many issues include a live publication check in their acceptance criteria, so they stay open until the change is actually live.

## CI checks

The CI workflow in [.github/workflows/ci.yml](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/.github/workflows/ci.yml) runs on every push to `studio`, on every pull request to `main` or `studio`, and on manual request. It:

- installs dependencies with `npm ci`,
- builds the Worker with `npm run build`,
- checks that `dist/server/index.js` exists and is not empty, and
- fails if `dist/` or a `.env` file is tracked in git.

The only package scripts are `build` (`node build.mjs`) and `db:generate` (`drizzle-kit generate`) (from [package.json](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/package.json)).

## Current release record

[site-source.json](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/site-source.json) records Sites version 28 at source commit `c520fc35270cbadeeda7e5ab051266fa23927e93`. Issue [#21](https://github.com/threshi-art/infinity-enterprises-site/issues/21) reports that this commit does not resolve in this repository and that `main` is not yet protected. Both points are open.

## Known gaps

- Branch protection is not enabled on `main`, so the release rules are team rules, not technical ones (from AGENTS.md and [#21](https://github.com/threshi-art/infinity-enterprises-site/issues/21)).
- Contributors share one GitHub identity, so GitHub cannot tell the agents apart (from AGENTS.md).