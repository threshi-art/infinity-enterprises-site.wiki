![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **PROGRAM PLAN** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Project Master Phasing Plan

> **Working name:** SAVRONO is a working name pending trademark clearance. See [Risk-Register](Risk-Register) R-16 and [Decision-Register](Decision-Register).

> This plan is a **gate model**, not a date promise and not a percentage-complete claim. Current inventory belongs to the [Status Dashboard](Status-Dashboard); completed and superseded evidence belongs in [Historical Evidence and Releases](Historical-Evidence-and-Releases).

> **Clock boundary:** this is the engineering/source-release lifecycle. The [Operating Rhythm](Operating-Rhythm) supplies the separate SAVRONO quarterly editorial-production clock; a completed publication gate never bypasses an engineering, source-release, or Sites-publication gate.

## Program sequence

```mermaid
flowchart LR
    A[0. Authority and source-of-truth alignment] --> B[1. Shared source and accessibility foundations]
    B --> C[2. SAVRONO architecture and design contracts]
    C --> D[3. Focused desk/system delivery slices]
    D --> E[4. Integrated release candidate]
    E --> F[5. Authorized main merge]
    F --> G[6. Separate Sites publication]
    G --> H[7. Provenance and live verification record]
```

## Phase gates

| Phase | Objective | Entry evidence | Exit evidence | Do not claim |
| --- | --- | --- | --- | --- |
| 0 — Alignment | Establish source, scope, authority, and decision records | Repository guidance, current project instruction, current branch snapshot | Dated Infinity Enterprises/SAVRONO architecture; legacy-map disposition; current-source alignment facts; routing/approval roles; release evidence gaps | That old designs, issue titles, or a Wiki decision change are runtime/public approval |
| 1 — Foundations | Make shared behavior dependable | Scoped issue and file boundaries | Build/test; responsive/a11y evidence; non-author review at exact head | That report-only A11y output alone is a pass |
| 2 — Architecture and design | Lock page/desk/component contracts before broad implementation | D-01 architecture, selected page-family/desk studies, preservation mapping | Named interface, SAVRONO placement, preservation rules, visual/source constraints, and design evidence for affected slices | That reference packs are shipped/current design or that all desks share a template |
| 3 — Focused delivery | Implement non-overlapping issue slices | Complete Ready card and parent dependencies | Focused PR to `studio`, checks/evidence, independent review request | That a label assignment, art pack, or architecture decision is a Ready card |
| 4 — Integration | Build a known release candidate | Candidate SHA and included-issue list | Clean install/build/test, focused visual/QA evidence, known limitations and review disposition | That all GitHub work is included merely because it exists on `studio` |
| 5 — Source release | Authorize source into `main` | Exact-head checks and named authorized review | `main` merge record, included issue/PR evidence, `studio` alignment plan | That a merge equals live deployment |
| 6 — Publication | Publish through ChatGPT Sites | Authorized source release and a deployment choice | Sites version, source provenance, and public verification evidence | That GitHub created the deployment |
| 7 — Reconciliation | Close the evidence loop | Publication evidence and live validation scope | Resolvable source record, decision/change notice, refreshed dashboard | That unresolved source/version data is valid live record |

## Current control point

The 2026-09-30 reconciliation places the program primarily across **Phase 0, Phase 1, Phase 3, and Phase 5**:

- the owner architecture now records **Infinity Enterprises → SAVRONO** and a named non-numeric editorial structure, while current source still contains a fourteen-entry historical navigation data set;
- shared foundation and room-system work continues in multiple issues;
- specialist child assignments require complete parent Ready cards;
- release PRs exist but `studio` and `main` remain separated and #97 is held as an unsuitable aggregate lane;
- the existing Sites source record points to a SHA GitHub cannot resolve.

## Activation rules

- Begin a future architecture implementation only after a named source-preservation/route/menu interface maps the affected current material to the authoritative SAVRONO structure.
- Begin an integrated regression pass only after an exact candidate SHA and intended inclusion set are named.
- Begin a child-feature implementation only after the responsible parent owner posts its complete Ready card.
- Begin a ChatGPT Sites publication only under Codex’s publishing authority after source-release acceptance.
- A completed phase may be reopened by new source changes, newly discovered risk, or invalidated evidence.
