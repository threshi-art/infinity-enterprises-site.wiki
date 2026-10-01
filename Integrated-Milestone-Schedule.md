![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **MILESTONE MAP** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Integrated Milestone Schedule

> **Working name:** SAVRONO is a working name pending trademark clearance. See [Risk-Register](Risk-Register) R-16 and [Decision-Register](Decision-Register).

> Milestones are evidence gates, not calendar forecasts. “Done” means the recorded evidence exists at the current intended revision and the named authority has completed its role.

## Milestone board

| ID | Milestone | Primary owner | Prerequisites | Evidence required | Current disposition |
| --- | --- | --- | --- | --- | --- |
| M0 | SAVRONO architecture and source-alignment record | Chris / Turris / Forge / Codex | [#107 decision](https://github.com/threshi-art/infinity-enterprises-site/issues/107#issuecomment-5921665048) and source review | Infinity Enterprises/SAVRONO boundary; named SAVRONO structure; legacy-map disposition; current fourteen-entry source fact; no runtime-authorization statement | **Architecture recorded; documentation/backlog reconciliation in progress; source migration not authorized** |
| M1 | Source and release traceability remediation | Codex / Forge | Current branch snapshot | Resolvable published-source reference, rules/provenance evidence | **Open** — [#21](https://github.com/threshi-art/infinity-enterprises-site/issues/21) |
| M2 | Shared foundation quality baseline | Forge | Scoped shared-shell/a11y issues | Build/test, desktop/phone, keyboard/reduced-motion evidence | **In delivery** — foundational work remains open |
| M3 | Page-family and desk-contract baseline | Forge / Codex / Chris / Ember | M0, selected design decisions | Named architecture placement, interface, preservation rules, asset constraints, approval record | **Open** — historical SOVRANO material is useful reference, not implementation approval |
| M4 | Ready-card conversion for specialist slices | Parent owners / Manus | M0–M3 dependencies where relevant | Exact files, interface, dependencies, preservation rules, tests, reviewer | **Partially blocked** — #81–#94 require parent contracts |
| M5 | Integrated `studio` release candidate | Forge / Codex | M1–M4 scoped inclusion selection | Candidate SHA, included issues, clean build/test, QA evidence, limitations | **Not started as a single candidate** |
| M6 | Authorized `main` release | Principal architect (Codex); Echo (deputy solutions architect) may merge under the exact-head separation-of-duties rule; Codex and Cursor may still merge where assigned | M5 | Current-head review, required checks, merge record, release notes | **Awaiting focused review/integration** — see [Status Dashboard](Status-Dashboard) |
| M7 | ChatGPT Sites publication | Codex | M6 and separate owner/release direction | Sites version, publication evidence, public check | **Separate action; not implied by M6** |
| M8 | Post-publication reconciliation | Codex / Forge | M7 | Resolvable source record, dashboard refresh, change notice | **Open** |

## Critical-path narrative

1. Preserve the distinction between **source release** and **live publication**.
2. Use the authoritative SAVRONO structure—not a fixed-count map—to prepare any future source-alignment or route/menu contract while retaining the dated fourteen-entry source fact.
3. Convert contract-blocked specialist tasks into independently reviewable `studio` PRs only after interfaces are supplied.
4. Assemble a declared release candidate rather than treating every `studio` commit as one release.
5. After authorized merge and separate publishing, repair `site-source.json` provenance and preserve the evidence.

## Milestone evidence package

For every milestone, record: exact SHA or version; scope/included issues; command/check links; devices/viewports when visual; reviewer/authority; limitations; architecture/release boundaries; and next action. Store sensitive or private evidence outside the public Wiki.
