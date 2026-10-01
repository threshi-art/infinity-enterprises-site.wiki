![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **OPERATIONS FIELD** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Automation and Operations Register

> This register describes only automation verified in current repository source. It does not authorize a new background process, external integration, or live-data claim.

## Current automation and helper inventory

| Tool / workflow | Function | Trigger/cadence | Inputs/outputs | Owner boundary | Safety/evidence boundary |
| --- | --- | --- | --- | --- | --- |
| `.github/workflows/ci.yml` | Clean install/build, Node test suite, and output hygiene | Push to `main`/`studio`, PR to either, manual dispatch | Node LTS; `npm ci`; build; `npm test`; `dist`/`.env` guard | Repository contributors; release authority remains principal architect (Codex) | Does not publish, approve, or technically replace a current branch/review gate |
| `.github/workflows/a11y.yml` | Browser a11y/performance report | Push/PR to `main`/`studio` | Built Worker; Playwright Chromium; report artifacts | Engineering/a11y owners | `continue-on-error: true`; report-only, 30-day artifact retention; exists only on `studio` as of 2026-10-01, not yet on `main` |
| `tools/a11y-gate.mjs` | Route/viewport axe, byte, CLS, reduced-motion observations | Called by A11y workflow or manually | Reports `a11y-report.json` and `.md` | Engineering/a11y owners | Observational; strict mode exists but current workflow does not use it |
| `tools/take-screenshots.mjs` | Capture selected desktop/phone route screenshots | Manual helper | Built Worker; Playwright; selected routes at 1440/390 | Visual reviewer/author | Do not publish operator paths or treat helper output as broad device coverage |
| `scripts/suspect-days.mjs` | Identify anomalous aggregate page-view days | Manual CLI after approved D1 export | JSON aggregation; optional cleared-day list | Analytics owner | Does not validate traffic quality; first seven usable days establish baseline; never expose visitor data |
| Restricted local sync helper | Maintains a restricted local mirror under its own operational controls | Not documented as a public workflow | Repository source only | Authorized local operator | Not a public release mechanism; this Wiki intentionally omits platform, storage, installation, and machine details |
| `npm test` | Node test suite | CI plus manual focused/release evidence | Feed, page-view, smoke, analytics, Ukraine map tests | Author/reviewer | Record focused/negative cases when the standard suite does not demonstrate the claim |

## Operating rules

1. Workflows must state whether they **block**, **report**, or **only assist**. Do not promote report-only results to a merge gate by prose.
2. Automation that touches user data, credentials, payments, production, publishing, storage, external APIs, or scheduled processes needs a named owner, input contract, failure policy, and appropriate authorization before use.
3. No tool output belongs in the Wiki if it exposes credentials, restricted local-operation details, visitor data, private discussions, or unpublished material.
4. Restricted local helpers must not be treated as a release/publishing substitute or bypassed through force/reset behavior.
5. New automation proposals belong in [Future Watchtower](Future-Watchtower) until they have a reviewed specification and explicit approval.

## Operations evidence record

For any operational run, record the tool/workflow, exact source revision, inputs (sanitized), trigger, observed output, side effects, failure/rollback behavior, operator/owner, and limitations. Link to the resulting issue/PR/release record as appropriate.
