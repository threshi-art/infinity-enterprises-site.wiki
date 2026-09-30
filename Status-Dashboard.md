![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **RECONCILIATION BOARD** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Status Dashboard

> **Manual reconciliation snapshot — 2026-09-29 21:50 PT.** This page is not a live monitor. Recheck linked GitHub records before acting on review, merge, closure, or publication.

## Executive dashboard

| Signal | Snapshot | Meaning / next gate |
| --- | --- | --- |
| `main` | [`5dff235`](https://github.com/threshi-art/infinity-enterprises-site/commit/5dff23526646c63645868a5b10eb9ad6789c58da) | Current reviewed release branch at snapshot time |
| `studio` | [`100340e`](https://github.com/threshi-art/infinity-enterprises-site/commit/100340e1e6ed8bb785fbd9b714578c292f12915a) | Shared delivery branch at snapshot time |
| Branch relation | `studio` 81 commits ahead, 1 behind `main`; GitHub reports **diverged** | Release integration must deliberately reconcile the current heads; no assumed fast-forward |
| Open issues | **74** | The complete routing roster is in [Detailed Action Plan](Detailed-Action-Plan) |
| Open PRs | **6** | Exact heads and check snapshots appear below |
| GitHub workflows | **CI** and **A11y gate (report-only)** active | CI runs build and `npm test`; A11y is report-only. Neither replaces named exact-head review or release authority. |
| Branch-control signal | `main` and `studio` branch-protection endpoints not configured at snapshot | Treat review/check conditions as manual AGENTS.md gates; record current ruleset/protection state before a merge decision |
| Published source record | `site-source.json` records Sites version 28 at `c520fc…` | GitHub cannot resolve that commit in the repository; tracked release-traceability gap ([#21](https://github.com/threshi-art/infinity-enterprises-site/issues/21)) |

## Open pull-request board

| PR | Target | Exact snapshot head | State at snapshot | What is waiting for |
| ---: | --- | --- | --- | --- |
| [#106](https://github.com/threshi-art/infinity-enterprises-site/pull/106) | `studio` | `be71ee3` | CI ✓; A11y report ✓; `owner:manus`, `status:in-progress` | Before review, change to `status:needs-review` and record a named non-author exact-head reviewer; then review charter-doc scope only. |
| [#104](https://github.com/threshi-art/infinity-enterprises-site/pull/104) | `studio` | `71efedd` | CI ✓; A11y report ✓; no owner/status label | Before review/merge, restore exactly one `owner:` label and `status:needs-review`; then obtain exact-head review of public repository-hygiene wording. |
| [#103](https://github.com/threshi-art/infinity-enterprises-site/pull/103) | `main` | `13f5e71` | CI ✓; A11y report ✓; `status:needs-review`, no owner label | Before release review, restore exactly one `owner:` label; then verify candidate scope, divergence, review evidence, and merge authority at the current head. |
| [#101](https://github.com/threshi-art/infinity-enterprises-site/pull/101) | `studio` | `971be48` | CI ✓; A11y report ✓; `owner:codex`, `status:needs-review` | Independent review and `studio` integration decision |
| [#97](https://github.com/threshi-art/infinity-enterprises-site/pull/97) | `main` | `4d5b621` | CI ✓; A11y report ✓; `owner:forge`, `status:needs-review` | Release review; compare with newer release slice before acting |
| [#77](https://github.com/threshi-art/infinity-enterprises-site/pull/77) | `studio` | `6710b39` | CI ✓; A11y report ✓; `owner:codex`, `status:needs-review` | Independent review and scoped integration decision |

> A green **A11y gate** is report-only by workflow configuration. Green CI/A11y evidence also does not establish visual approval, release acceptance, technical branch enforcement, or live publication.

## Open-work distribution

| Labeled owner | Open issues | Control interpretation |
| --- | ---: | --- |
| `owner:forge` | 37 | Primary engineering/design delivery lane; requires focused, non-overlapping slices |
| `owner:manus` | 12 | Specialist child issues and Wiki control work; begin source work only after a complete Ready handoff on the relevant issue |
| `owner:codex` | 6 | Release, security, and product-architecture authority lane |
| `owner:conduit` | 5 | Data, feeds, submissions, and analytics lane |
| `owner:chris` | 4 | Owner decisions and content/product selections |
| `owner:ember` | 3 | Original artwork/audio asset lane |
| `owner:puck` | 1 | Research/verification lane |

Only **5** open issues carried `status:awaiting-release`, **2** carried `status:in-progress`, and **1** carried `status:needs-review` in this snapshot. Unlabeled issues must not be assumed Ready.

## Current release blockers and decision gates

1. `studio` and `main` are diverged; a release must identify its exact intended source and integrate/rebase through the approved workflow.
2. The public Sites provenance record is unresolved: version 28 names a commit GitHub cannot resolve.
3. **Approved target:** the project instruction specifies ten public sections. **Current source:** `src/departments.mjs` still supplies fourteen entries to main navigation/home index. Block a navigation-release claim until an approved migration maps/removes the extra entries and supplies route/menu evidence.
4. Branch-protection endpoints for `main` and `studio` are unconfigured at this snapshot; checks and review are manual gates until current technical enforcement is verified.
5. A11y workflow reporting is valuable but explicitly non-blocking; release acceptance needs the human/authorized review gate specified in repository guidance.
6. Several specialist child issues remain contract-blocked—not merely idle—including ambience, doors, live/financial data, maps, schedule eligibility, and submissions.
7. Existing `/api/subscribe` and `/api/contact` source paths require candidate-specific retention/access, verification, abuse, and authorization evidence; source presence is not a live-publication claim.

## Refresh rule

A future update must gather branch heads, compare state, open issues, open PRs, current-head checks, review-comment evidence, branch-protection/ruleset state, and Sites provenance from **one timestamped GitHub snapshot**. It must state what it does **not** verify. See [Wiki and Dashboard Maintenance](Wiki-and-Dashboard-Maintenance) and [Future Watchtower](Future-Watchtower).
