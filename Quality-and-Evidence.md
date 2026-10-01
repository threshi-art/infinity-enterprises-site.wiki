![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **EVIDENCE LAB** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Quality and Evidence

> **Rule:** evidence describes what was observed at a stated revision. It never expands authority, turns a report into acceptance, or converts a source merge into a live publication.

## Current automated checks

| Check | What current source shows | Trigger / enforcement | What it proves | What it does not prove |
| --- | --- | --- | --- | --- |
| **CI / Build** | `npm ci`, `npm run build`, `npm test`, non-empty `dist/server/index.js`, and a guard against tracked `dist/` or `.env` files | Push to `main` and `studio`; PRs targeting either; manual dispatch. A workflow result is not itself a technical merge block while branch-protection state is unconfigured. | Clean dependency install/build, Node test-suite result, and repository-output hygiene at that head | Visual correctness, full test coverage, human acceptance, source publication |
| **Repository test suite** | Node tests for feeds, feed integration, page views, smoke, suspect-day analysis, and Ukraine map | Executed in CI and may be run locally for focused/negative evidence | The executed assertions at the named head | Coverage of every route, visual behavior, privacy/security threat, or release condition |
| **A11y gate** | Builds, installs Playwright Chromium, runs `tools/a11y-gate.mjs`, uploads JSON/Markdown reports | Push/PR to `main` and `studio`; `continue-on-error: true` | Route/viewport accessibility/performance observations in the artifact | A blocking merge gate or human visual/UX acceptance |
| **Visual review** | Screenshot helper exists for selected routes at 1440 and 390 px | Manual/issue-level | What the captures show at named viewport/head | Cross-browser or real-device coverage beyond stated evidence |

## A11y gate coverage and limitations

The current gate enumerates public routes, runs at **1440×900** and **390×844**, collects axe findings, estimates transferred bytes against a 1 MB budget, measures layout shift, observes reduced-motion behavior, and emits reports. It is report-only in GitHub Actions.

Any dashboard claim about current violation counts, page weight, or visual quality requires a dated artifact link or an exact local run record. Historical reports must be labelled historical.

## Required evidence by change type

| Change type | Minimum evidence |
| --- | --- |
| Source-only logic | Exact head SHA; `npm ci`; `npm run build`; relevant `npm test`/focused test command; expected and negative/failure behavior where meaningful |
| Visual/CSS/UI | All source-only evidence plus affected desktop and phone screenshots/measurements; keyboard/focus and reduced-motion checks where interactive |
| Data/feed/integration | Contract/source approval; privacy/license boundary; empty/error behavior; no claim of live data without verified provider evidence |
| Existing or new user data path | Named retention/deletion and access owner; consent/verification lifecycle; abuse/rate-limit tests; authorization/threat review; candidate-head evidence. Current source paths include `/api/subscribe` and `/api/contact`; this is source evidence, not a live-publication claim. |
| Security/auth | Threat/boundary statement; fail-closed/error evidence; focused review; no sensitive artifacts in public records |
| Release | Candidate SHA; included issues/PRs; current-head checks; independent review; branch-control/ruleset state; named merge authority; known limitations |
| Publication | Sites version, resolvable source provenance, timestamp, public verification scope, and named publishing authority |

## Review rules

1. Review applies to an **exact current head**. A subsequent push requires recheck.
2. The reviewer is non-author and the review records blockers, major findings, deferred minor findings, and scope.
3. The PR body links the issue, restates the problem, records corrective action actually taken, cites objective evidence, and states the next reviewer/authority action.
4. Use `Closes #N` only when every acceptance criterion is met; otherwise use `Refs #N` and state the pending condition.
5. Never state a passing test, device check, publishing action, or production result that was not performed.

## Known quality-control gaps

- CI runs `npm test`, but a green test suite does not establish complete route, visual, privacy/security, or release coverage.
- Both `main` and `studio` are protected under the `protect-main` and `protect-studio` rulesets as of 2026-10-01. The `protect-main` ruleset requires a pull request, blocks force pushes and deletions, and requires the Build status check. Approval count remains 0 by design; review is enforced by manual rule and auditable evidence.
- The A11y workflow is report-only and cannot serve as the sole merge gate.
- A historical baseline should never be presented as current without a current artifact.
- The live Sites source record is unresolved at the latest reconciliation snapshot. See [Risk Register](Risk-Register).
