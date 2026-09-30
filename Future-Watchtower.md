![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **FUTURE LAB** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Future Watchtower

> **Status: proposed, not enabled.** This page specifies a safe direction for future reconciliation automation. It does not create a schedule, workflow, webhook, background job, or permission.

## Objective

Reduce stale Wiki status without creating a second source of truth or granting automation the authority to merge, close, publish, modify product decisions, read private systems, or access sensitive content.

## Proposed scope

A future Watchtower may collect **public/repository GitHub metadata only**:

- `main` and `studio` head SHAs and branch relation;
- open issue/PR inventory, labels, assignees, and latest updates;
- current-head check state and raw public review-comment references;
- workflow, branch-protection, and ruleset state;
- resolvability of the Sites source SHA recorded in `site-source.json`.

It must not read local worktrees, browser sessions, restricted local-operation data, ChatGPT Sites control-plane data, credentials, private chat, user submissions, or visitor analytics beyond an explicitly approved and sanitized source.

## Required design contract before approval

| Contract area | Required condition |
| --- | --- |
| Owner | Named human/agent owner and maintainer |
| Trigger | Explicit schedule/event and time zone; no surprise background execution |
| Data boundary | Exact GitHub endpoints/fields; public-safe filtering; no secrets/private systems |
| Mode | Dry-run preview first; explicit apply mode only after review |
| Output | One timestamped dashboard block plus an audit log; no separate generated status files in source |
| Mutation policy | May commit Wiki only when data changed and Wiki worktree is clean; never touch application source or GitHub issue states |
| Tests | Deterministic fixture-based tests for counts, labels, escape/sanitization, stale/partial API responses, and no-change behavior |
| Failure policy | Fail closed: do not publish partial/inconsistent snapshot; report why and preserve prior dashboard |
| Review evidence | Never infer a passing review from GitHub approval/author fields. Report review as **unknown** unless a parseable non-author comment identifies agent, exact SHA, scope, and blocker disposition; otherwise provide only raw comment reference. |
| Review | Bounded factual review of initial implementation and any permission/scope expansion |
| Rollback | Ordinary Git revert; no force push or history rewriting |

## Proposed architecture

```mermaid
flowchart LR
    A[Read-only GitHub snapshot] --> B[Normalize and validate]
    B --> C{Complete and internally consistent?}
    C -->|No| D[No mutation; report failure]
    C -->|Yes| E[Render dashboard candidate]
    E --> F[Dry-run diff]
    F --> G{Apply explicitly approved?}
    G -->|No| H[Retain preview only]
    G -->|Yes| I[Clean Wiki commit]
    I --> J[Post-run verification]
```

## Guardrails

- No autonomous merge, release, publication, deletion, issue closure, label reassignment, or reviewer impersonation.
- No claim of live site health, production quality, technical merge enforcement, or human acceptance from GitHub metadata alone.
- No date/count output without its source timestamp.
- No run when required GitHub data is incomplete or mismatched.
- No change when the snapshot content is unchanged.

## Approval path

Create a dedicated issue with scope, threat/safety model, acceptance criteria, test fixture plan, owner, reviewer, and rollback plan. Obtain the appropriate approval before enabling any trigger. Until then, use the manual procedure in [Wiki and Dashboard Maintenance](Wiki-and-Dashboard-Maintenance).
