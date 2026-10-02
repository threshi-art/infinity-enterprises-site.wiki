![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **CHANGE LEDGER** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Change Log and Records

> **Working name:** SAVRONO is a working name pending trademark clearance. See [Risk-Register](Risk-Register) R-16 and [Decision-Register](Decision-Register).

> **Purpose:** provide a common, evidence-first change lifecycle across human and multi-agent contributors without replacing GitHub’s issue and pull-request records.

## Lifecycle

```mermaid
flowchart LR
    A[Problem Report: observed defect or need] --> B[Triaged issue and scope]
    B --> C[Change Request: Ready implementation contract]
    C --> D[Focused PR and evidence]
    D --> E[Review / integration / release decision]
    E --> F[Change Notice: completed or deferred disposition]
    E --> G[Problem Report reopened if evidence fails]
```

## Record types

| Record | Where it lives | Required content | State transition |
| --- | --- | --- | --- |
| **Problem Report (PR)** | GitHub issue using the applicable issue template | Problem/need, known or unknown root cause, objective evidence, proposed correction, acceptance criteria, owner | Triaged when scope/owner/dependencies are explicit |
| **Change Request (CR)** | Issue Ready-card comment, or a tightly linked child issue | Exact files, interface/contract, dependencies, preservation rules, tests/evidence, reviewer, target branch | Ready only after parent/authority posts the complete contract |
| **Change Package** | Focused pull request | Actual corrective action, exact head, tests/checks, visual evidence, limitations, requested review | Reviewable at exact current head |
| **Change Notice (CN)** | Issue/PR comment plus historical release record when material | Final disposition: merged, published, deferred, rejected, or superseded; evidence links; authority; remaining limitations | Closed only when the stated acceptance/production condition is met |

## Naming convention

Use the GitHub issue number as the durable key. For example:

- **PR-88** — reported need for opt-in room ambience controller.
- **CR-88** — parent-owner Ready card containing final room IDs, Ether suppression interface, test plan, and reviewer.
- **CN-88** — merge/release/publication disposition with exact evidence; it may remain `Refs #88` while a required live check is pending.

This convention is documentation and traceability; it does not alter GitHub’s pull-request abbreviation or GitHub label semantics.

## Required handoff fields

| Field | Why it matters |
| --- | --- |
| Owner and authority | Distinguishes contributor from decision/merge/publish authority |
| Exact source boundary | Prevents overlapping edits and hidden scope growth |
| Interface/contract | Makes parent/child implementation testable |
| Dependencies and preservation rules | Prevents overwriting existing content/behavior |
| Evidence plan | States commands, routes, viewports, negative cases, and limitations |
| Reviewer and acceptance gate | Avoids generic “review needed” ambiguity |
| Release/publication state | Prevents “implemented,” “merged,” and “live” from being conflated |

## Change log table

| Date | Record | State | Summary | Evidence / authority |
| --- | --- | --- | --- | --- |
| 2026-09-29 | WIKI-CN-001 | Proposed refresh package | Replaces stale Wiki snapshot model with controlled manual reconciliation, risk, decision, release, and automation records | Bounded factual review required before final Wiki publish |
| 2026-09-30 | WIKI-CN-002 | Owner-directed operating model | Adds the quarterly publication clock: three 30-day gates, four weekly sprints per gate, protected closeouts, G3 source/publication handoff, sustain overlap, and `I<YY>Q<1–4>-G<1–3>S<1–4>` / `I<YY>Q<1–4>-G<1–3>C` checkpoint conventions | [Operating Rhythm](Operating-Rhythm); owner direction captured 2026-09-30; no source, automation, or live-publication change |
| 2026-09-30 | WIKI-CN-003 | Owner-directed architecture reconciliation | Records Infinity Enterprises as parent and SAVRONO as flagship quarterly publication; replaces current fixed-ten/fourteen/literal-ten-world guidance with the SAVRONO editorial structure and federated visual principle; preserves historical maps as evidence | [#107 owner decision](https://github.com/threshi-art/infinity-enterprises-site/issues/107#issuecomment-5921665048), [SAVRONO Publication Architecture](SAVRONO-Publication-Architecture); Wiki/issue/backlog scope only—no source, route, release, deployment, or Sites-publication change |
| 2026-09-30 | WIKI-CN-004 | SAVRONO implementation baseline | Converts the reconciled backlog into a serial Ready / Next / Planned planning queue; records the #107 index-cleanup governance nit and independent release-lane boundaries | [#111](https://github.com/threshi-art/infinity-enterprises-site/issues/111), [SAVRONO Implementation Baseline](SAVRONO-Implementation-Baseline); planning control only—no source, route, release, deployment, or Sites-publication change |
| 2026-10-01 | WIKI-CN-005 | Queue-state reconciliation | Removes #67 and #19 from the available Ready pull, records #67 on `studio` through PR #85, #19 in independent review through PR #112, and #37 as partial asset/gate delivery pending Forge integration and remeasurement | [#114 finding 4](https://github.com/threshi-art/infinity-enterprises-site/issues/114#issuecomment-5929366880), [#111](https://github.com/threshi-art/infinity-enterprises-site/issues/111); Wiki/backlog correction only—no source, release, deployment, or Sites-publication change |
| 2026-10-01 | WIKI-CN-006 | Combined #114 documentation pass | Merge authority per AGENTS.md at 4608b59 (Echo may merge under exact-head separation of duties); branch protection confirmed (`protect-main` and `protect-studio` rulesets active); private name changed to "principal architect" on current text; SAVRONO marked as working name pending clearance; post-squash studio update method recorded; Echo and Ember roles updated; PR table refreshed with #112 and #113; divergence count updated to 81 ahead, 2 behind as of 2026-10-01; live Sites v29 vs `site-source.json` v28 gap noted; D-04 and D-05 added to Decision-Register; R-16 added to Risk-Register | [#114 plan comment 5929414308](https://github.com/threshi-art/infinity-enterprises-site/issues/114#issuecomment-5929414308) and findings; AGENTS.md authority via #113 (`4608b59`); Wiki/documentation only—no source, release, deployment, or Sites-publication change |
| 2026-10-02 | WIKI-CN-007 | Consolidated visual-direction review mirror | Mirrors the complete #127 design package: six original conceptual studies, Tech Lounge desk bible, House Figure controls, asset-intake register, Seraphim historical/exploratory board annotation, bot/Seraphim handoffs, and a source-to-Wiki traceability protocol | [#127](https://github.com/threshi-art/infinity-enterprises-site/issues/127), [PR #128](https://github.com/threshi-art/infinity-enterprises-site/pull/128), [Visual Direction Review Packet](SAVRONO-Visual-Direction-Review-Packet); review/documentation evidence only—no source, route, release, deployment, or Sites-publication change |

Update this table only for material governance/release/Wiki-control changes. Routine issue activity stays in GitHub.
