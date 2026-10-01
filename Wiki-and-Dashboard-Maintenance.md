![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **MAINTENANCE FIELD** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Wiki and Dashboard Maintenance

> **Working name:** SAVRONO is a working name pending trademark clearance. See [Risk-Register](Risk-Register) R-16 and [Decision-Register](Decision-Register).

## Scope and ownership

This Wiki is an engineering/control surface for the Infinity source mirror. It does not modify source code, change GitHub branch protections, publish ChatGPT Sites, or create a background automation service by itself.

The documented current refresh mode is **manual reconciliation**. It exists to prevent the Wiki from presenting old snapshots as current.

## Dashboard refresh procedure

1. Fetch one read-only GitHub snapshot: `main`/`studio` heads and comparison, open issues, open PRs, exact-head checks/reviews, workflow state, rulesets, and Sites provenance record.
2. Write the snapshot timestamp and source boundary on [Status Dashboard](Status-Dashboard).
3. Reconcile every listed PR/issue count with the roster in [Detailed Action Plan](Detailed-Action-Plan).
4. State what the snapshot cannot verify: unpublished local work, private data, live Sites behavior not observed, or a human acceptance decision absent its record.
5. Update volatile current state only in the dashboard/action plan; historical pages should link there instead of duplicating counts.
6. Validate navigation, internal links, the dated [SAVRONO Publication Architecture](SAVRONO-Publication-Architecture), historical-map supersession labels, preservation of factual current-source inventory, and absence of sensitive/local-machine material.
7. Commit/push ordinary Wiki history with a factual message. Never force-push to hide a correction.

## Page freshness conventions

| Label | Meaning |
| --- | --- |
| **Current manual snapshot** | Timestamped reconciliation from named public/repository sources |
| **Historical** | Preserved evidence; not a current operational claim |
| **Reference-only** | Useful material that must not drive product/release behavior without a new approved record |
| **Proposed** | Design/process/automation idea not yet approved or enabled |
| **Blocked** | Named contract/decision/dependency is absent; no implementation authority implied |

## Editing rules

- Preserve prior useful content through Git history and the [Wiki Audit and Migration Map](Wiki-Audit-and-Migration-Map); do not bulldoze it silently.
- Avoid duplicate dashboards, competing issue lists, and unsourced “current” statements.
- Link to GitHub issues/PRs rather than copying their volatile content.
- Never put secrets, private team content, visitor data, credentials, local path/host details, or unpublished content in the public Wiki.
- Keep automation ideas in [Future Watchtower](Future-Watchtower) until separately specified, reviewed, and approved.
- Update the [Change Log and Records](Change-Log-and-Records) only for material control/governance changes, not every typo.

## Navigation quality check

Before publishing a refresh, ensure Home and Sidebar link to every active page; new current-control pages are discoverable; moved predecessor pages link to their successor; and no dead/obsolete navigation implies old records are authoritative.
