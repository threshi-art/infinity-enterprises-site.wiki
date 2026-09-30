![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **MILESTONE MAP** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Integrated Milestone Schedule

> Milestones are evidence gates, not calendar forecasts. “Done” means the recorded evidence exists at the current intended revision and the named authority has completed its role.

## Milestone board

| ID | Milestone | Primary owner | Prerequisites | Evidence required | Current disposition |
| --- | --- | --- | --- | --- | --- |
| M0 | Public IA target and source-alignment record | Chris / Codex / Forge | Current project instruction and source review | Ten-section target documented; current fourteen-entry source gap and migration boundary recorded | **Target recorded; source migration open** |
| M1 | Source and release traceability remediation | Codex / Forge | Current branch snapshot | Resolvable published-source reference, rules/provenance evidence | **Open** — [#21](https://github.com/threshi-art/infinity-enterprises-site/issues/21) |
| M2 | Shared foundation quality baseline | Forge | Scoped shared-shell/a11y issues | Build/test, desktop/phone, keyboard/reduced-motion evidence | **In delivery** — foundational work remains open |
| M3 | Design/room contract baseline | Forge / Chris / Ember | M0, selected visual decisions | Named room/page interfaces, asset constraints, approval record | **Open** — historical SOVRANO material is not sufficient approval |
| M4 | Ready-card conversion for specialist slices | Parent owners / Manus | M2/M3 dependencies where relevant | Exact files, interface, dependencies, preservation rules, tests, reviewer | **Partially blocked** — #81–#94 require parent contracts |
| M5 | Integrated `studio` release candidate | Forge / Codex | M1–M4 scoped inclusion selection | Candidate SHA, included issues, clean build/test, QA evidence, limitations | **Not started as a single candidate** |
| M6 | Authorized `main` release | Codex / Cursor | M5 | Current-head review, required checks, merge record, release notes | **Awaiting review/integration** — see [Status Dashboard](Status-Dashboard) |
| M7 | ChatGPT Sites publication | Codex | M6 and owner direction | Sites version, publication evidence, public check | **Separate action; not implied by M6** |
| M8 | Post-publication reconciliation | Codex / Forge | M7 | Resolvable source record, dashboard refresh, change notice | **Open** |

## Critical-path narrative

1. Correctly distinguish **source release** from **live publication**.
2. Prevent shared shell/design/room work from drifting away from the project-instruction ten-section target while current source still has fourteen navigation entries.
3. Convert contract-blocked specialist tasks into independently reviewable `studio` PRs only after interfaces are supplied.
4. Assemble a declared release candidate rather than treating every `studio` commit as one release.
5. After authorized merge and separate publishing, repair `site-source.json` provenance and preserve the evidence.

## Milestone evidence package

For every milestone, record: exact SHA or version; scope/included issues; command/check links; devices/viewports when visual; reviewer/authority; limitations; and the next action. Store sensitive or private evidence outside the public Wiki.
