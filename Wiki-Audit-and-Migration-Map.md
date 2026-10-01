![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **MIGRATION MAP** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Wiki Audit and Migration Map

> **Working name:** SAVRONO is a working name pending trademark clearance. See [Risk-Register](Risk-Register) R-16 and [Decision-Register](Decision-Register).

> **Audit basis:** every page in the predecessor Wiki was reviewed against the current repository source, current GitHub snapshot, and the architecture authority available at the time. The current successor authority is [SAVRONO Publication Architecture](SAVRONO-Publication-Architecture), recorded 2026-09-30; earlier target-map findings remain historical audit evidence.

## Classification legend

- **Current:** correct but may need structural expansion.
- **Historical:** useful evidence but not current operational state.
- **Conflicting:** contradicts verified source, a standing project instruction, or current branch/workflow facts.
- **Incomplete:** useful starting point missing required control detail.
- **Replace / redirect:** preserved stable link now points to the governing successor.

## Predecessor page map

| Predecessor page | Classification | Audit finding | Modernized destination |
| --- | --- | --- | --- |
| `Home` | Incomplete | Strong intent and product boundary; lacked control-tower structure and target-versus-current-source IA distinction | Rewritten [Home](Home) |
| `Status Dashboard` | Historical / stale | Snapshot heads, PRs, owners, and counts were outdated | Rewritten [Status Dashboard](Status-Dashboard) with timestamped manual snapshot rule |
| `Team Roles` | Incomplete | Useful lanes but lacked clear responsibility/accountability/authority separation | Rewritten [Team Roles](Team-Roles) |
| `Open Decisions` | Conflicting / stale | Retained fourteen-department uncertainty and former fixed-map claims | Redirect to [Decision Register](Decision-Register) and [SAVRONO Publication Architecture](SAVRONO-Publication-Architecture) |
| `Quality and Evidence` | Conflicting | Reflected an earlier CI state; current `ci.yml` runs `npm test` | Rewritten [Quality and Evidence](Quality-and-Evidence) |
| `Parking Lot` | Incomplete | Empty table without admission/control rules | Rewritten [Parking Lot](Parking-Lot) |
| `Resources` | Current but incomplete | Good baseline links; missing automation/change-control/current control pages | Rewritten [Resources](Resources) |
| `Design System` | Historical / conflicting | Valuable design research but nine/ten/fourteen-section statements conflict with current SAVRONO structure | Rewritten [Design System](Design-System) with reference boundary |
| `How We Work` | Partly current | Useful branch/process rules but needed Ready-card and release/publication separation | Rewritten [How We Work](How-We-Work) |
| `Redesign Plan` | Historical / stale | Useful principles; dated status, issue order, and old IA not current | Preserved as [Historical Reference](Redesign-Plan) |
| `Ownership` | Stale | Dated issue/owner listing | Stable-link summary to [Workstream Ownership](Workstream-Ownership) |
| `Release Process` | Conflicting / incomplete | Correct distinction principle but inherited incorrect CI test claim and lacked candidate/publish gates | Stable-link summary to [Release and Production Readiness](Release-and-Production-Readiness) |
| `_Sidebar` | Incomplete | Could not reach modern control surfaces | Rewritten navigation |
| `_Footer` | Incomplete | Too little provenance/evidence context | Rewritten footer |

## New control pages

The modernization adds: [Control Tower](Control-Tower), [Workstream Ownership](Workstream-Ownership), [Project Master Phasing Plan](Project-Master-Phasing-Plan), [Integrated Milestone Schedule](Integrated-Milestone-Schedule), [Detailed Action Plan](Detailed-Action-Plan), [Regression and QA Plan](Regression-and-QA-Plan), [Automation and Operations Register](Automation-and-Operations-Register), [Risk Register](Risk-Register), [Decision Register](Decision-Register), [Change Log and Records](Change-Log-and-Records), [Historical Evidence and Releases](Historical-Evidence-and-Releases), [Wiki and Dashboard Maintenance](Wiki-and-Dashboard-Maintenance), [Future Watchtower](Future-Watchtower), [SAVRONO Publication Architecture](SAVRONO-Publication-Architecture), [Editorial Charter](Editorial-Charter), [Federated Editorial Worlds](Federated-Editorial-Worlds), [Brand Positioning and Marketing](Brand-Positioning-and-Marketing), [Visual System and Layouts](Visual-System-and-Layouts), and [Wiki Visual Page System](Wiki-Visual-Page-System).

## Preservation note

No predecessor content was silently discarded as a source-of-truth deletion. Durable ideas are retained, reclassified, linked to their successor, and remain recoverable in ordinary Wiki Git history.
