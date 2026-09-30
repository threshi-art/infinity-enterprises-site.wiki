![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **COMMAND CENTER** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Control Tower

> **Control purpose:** make the next safe action visible without collapsing implementation, review, release, and publication into one state.

The Control Tower is a human-maintained operating view. Linked issues and pull requests remain authoritative for scope and exact acceptance criteria; the [Status Dashboard](Status-Dashboard) is the timestamped source for live GitHub counts and heads.

![Control-center layout map](assets/control-center-map.png)

> **Layout reading:** authority and direction establish boundaries; work orchestration routes the queue; evidence and quality gates work; release and learning preserve the result. The map is an orientation diagram, not live system telemetry. See [Visual System and Layouts](Visual-System-and-Layouts).

## Delivery lanes

| Lane | Primary work | Accountable authority | Current gate |
| --- | --- | --- | --- |
| Source integrity and release | `studio` hygiene, release PR review, provenance, publication record | Codex / Cursor for final `main` acceptance; Codex for Sites publication | Resolve current release-slice overlap and source/provenance evidence |
| Shared experience | shell, responsive behavior, a11y, page templates, room system | Forge; owner approval where specified | Preserve the ten-section public IA; validate desktop and phone evidence |
| Editorial systems | taxonomy, Daily Desk, Agentic@Enigmas, Reading Room, stories, issue selection | Chris for editorial decisions; Forge/Codex by issue | Do not manufacture contributors, stories, decisions, or public routes |
| Integrations and data | feeds, market/sample data, analytics, D1-backed features, submissions | Conduit/Codex by issue | Written provider, storage, privacy, and fail-closed contracts |
| Original assets | illustration, sound manifest/assets, visual studies | Ember; integration owner for code | Asset readiness, original-source status, dimensions, and accessibly silent defaults |
| Specialist child slices | #81–#94 and other delegated narrow features | Named child owner; parent owner supplies Ready handoff | Exact files, interface, preservation rules, tests, reviewer, and dependencies must be posted first |
| Governance and documentation | issue/PR evidence, Wiki, decision records, change notices | Forge/Codex/Manus by scope | Keep records current without asserting acceptance or production success |

## Near-term control objectives

| Priority | Objective | Completion evidence |
| ---: | --- | --- |
| 1 | Establish the release source of truth | Exact branch/SHA, included issue list, green current-head checks, non-author review, and authorized merge record |
| 2 | Repair production provenance | Recorded Sites version, resolvable source SHA, publication timestamp, and independent verification of what the record proves |
| 3 | Prevent stale IA from driving implementation | All new navigation work cites the ten-section public-map decision; historical SOVRANO records are labelled as reference |
| 4 | Protect user-facing quality | Build/test evidence, desktop/phone review, WCAG/reduced-motion checks, and documented limitations at the exact head |
| 5 | Convert blocked specialist assignments into Ready cards | Parent-owner handoff includes files, interface, dependencies, preservation rules, test command/evidence, and reviewer |

## Explicit non-goals

- This page does not create a new GitHub Project, change a branch rule, publish the ChatGPT Site, or authorize a merge.
- It does not treat unlabelled work as ready, or CI as a substitute for review.
- It does not schedule or enable automation. Proposed automation is isolated in [Future Watchtower](Future-Watchtower).

## Operating rhythm

1. **Read:** take one GitHub snapshot and check active issue/PR comments.
2. **Route:** assign each item to a delivery lane and a named next owner/action.
3. **Execute:** use focused branches/PRs only after handoff readiness is explicit.
4. **Verify:** record the exact SHA, commands/checks, visual scopes, limitations, and reviewer state.
5. **Integrate:** authorized review/merge to `studio`, then formal release to `main`.
6. **Publish:** Codex separately publishes ChatGPT Sites and records verifiable provenance.
7. **Learn:** retain superseded snapshot evidence and move optional ideas to the Parking Lot.
