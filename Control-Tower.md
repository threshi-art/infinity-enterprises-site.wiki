![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **COMMAND CENTER** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Control Tower

> **Working name:** SAVRONO is a working name pending trademark clearance. See [Risk-Register](Risk-Register) R-16 and [Decision-Register](Decision-Register).

> **Control purpose:** make the next safe action visible without collapsing implementation, review, release, and publication into one state.

The Control Tower is a human-maintained operating view. Linked issues and pull requests remain authoritative for exact scope and acceptance criteria; the [Status Dashboard](Status-Dashboard) is the timestamped source for live GitHub counts and heads.

![Control-center layout map](assets/control-center-map.png)

> **Layout reading:** authority and direction establish boundaries; work orchestration routes the queue; evidence and quality gates work; release and learning preserve the result. The map is an orientation diagram, not live telemetry.

## Architecture control point

The controlling editorial model is **Infinity Enterprises → SAVRONO**. SAVRONO’s Cover Story, Daily Desk, Lifestyle *(working)*, MOTOR, Music, Academic Journal, Tech Lounge, In Development, and About SAVRONO structure governs future issue/package contracts—not current runtime navigation. See [SAVRONO Publication Architecture](SAVRONO-Publication-Architecture).

## Delivery lanes

| Lane | Primary work | Accountable authority | Current gate |
| --- | --- | --- | --- |
| Source integrity and release | `studio` hygiene, release PR review, provenance, publication record | Principal architect (Codex) for final `main` acceptance; Echo (deputy solutions architect) may merge under the exact-head separation-of-duties rule; principal architect (Codex) for Sites publication | Keep the aggregate #97 lane held; review #103 independently at its exact head; resolve source/provenance evidence |
| SAVRONO architecture and design | Parent/publication/desk/product contract, template references, future route/menu mapping | Chris for architecture decisions; principal architect (Codex)/Forge for affected delivery work; Manus for reconciliation record | Use D-01; no runtime/navigation change until a focused Ready contract exists |
| Cover Story and current issue | Quarterly centerpiece, story selection, cover/numbering, editorial picks | Chris / named editorial owner | Cover Story needs selection, rights, source, visual, and access evidence; it is not a Daily Desk article |
| Daily Desk and research | News, OSINT, Reading Room, Practice, sourced links, contributor/editor rules | Forge / Puck / Conduit / Chris by issue | Named editor, source/rights contract, public-placement decision, and no inferred operational claims |
| Lifestyle and cultural work | Culture, Food, Travel, Fashion/Design, permitted botanical visual culture | Chris / Forge by issue | Final Lifestyle name remains open; no competing route/brand claim or promotional botanical content |
| Motor, music, research, and technology | MOTOR, Music/Ether, Academic Journal, Tech Lounge desk-specific contracts | Forge / Ember / Puck / Conduit / Manus by issue | Preserve existing material; source/rights/data/asset contracts; reader agency; exact interface/reviewer |
| Integrations and data | feeds, sample/market data, analytics, D1-backed features, submissions | Conduit/Codex by issue | Written provider, storage, privacy, and fail-closed contracts |
| Companion products | SAVRONO Annual/App, Infinity Media/Labs/Foundation | Chris / product owner | Separate product/public-claim scope; never consume editorial-desk capacity by default |
| Specialist child slices | #81–#94 and other delegated narrow features | Named child owner; parent owner supplies Ready handoff | Exact files, interface, preservation rules, tests, reviewer, and dependencies must be posted first |
| Governance and documentation | issue/PR evidence, Wiki, decision records, change notices | Forge/Codex/Manus by scope | Keep records current without asserting acceptance or production success |

## Near-term control objectives

| Priority | Objective | Completion evidence |
| ---: | --- | --- |
| 1 | Lock the SAVRONO architecture record without changing runtime behavior | D-01 recorded; Wiki, issue, PR, and backlog contracts reconciled; historical record preserved |
| 2 | Establish the release source of truth | Exact branch/SHA, included issue list, green current-head checks, non-author review, authorized merge record |
| 3 | Preserve good work while rescoping stale IA | #77’s composition/cover studies preserved; #101 held and re-keyed; #60/#76/#109 contract language aligned |
| 4 | Protect reader-facing quality | Build/test evidence, desktop/phone review, WCAG/reduced-motion checks, and documented limitations at the exact head |
| 5 | Convert blocked specialist assignments into Ready cards | Parent-owner handoff includes files, interface, dependencies, preservation rules, test command/evidence, and reviewer |

## Explicit non-goals

- This page does not create a new GitHub Project, change a branch rule, publish the ChatGPT Site, or authorize a merge.
- It does not treat an old map, unlabelled work, or green CI as ready.
- It does not choose the final Lifestyle name or any other owner decision on the owner’s behalf.
- It does not schedule or enable automation. Proposed automation remains isolated in [Future Watchtower](Future-Watchtower).

## Operating rhythm

1. **Read:** take one GitHub snapshot and check active issue/PR comments.
2. **Route:** classify every item by workstream, architecture element, readiness state, and named next owner/action.
3. **Execute:** use focused branches/PRs only after handoff readiness is explicit.
4. **Verify:** record exact SHA, commands/checks, visual scopes, limitations, and reviewer state.
5. **Integrate:** authorized review/merge to `studio`, then formal release to `main`.
6. **Publish:** Codex separately publishes ChatGPT Sites and records verifiable provenance.
7. **Learn:** retain superseded snapshot evidence and move optional ideas to the Parking Lot.
