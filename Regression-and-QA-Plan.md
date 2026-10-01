![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **QUALITY PLAN** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Regression and QA Plan

> **Working name:** SAVRONO is a working name pending trademark clearance. See [Risk-Register](Risk-Register) R-16 and [Decision-Register](Decision-Register).

> **Status: planned control.** Activate this full program only for a named, integrated release candidate. Focused checks that prove an active issue remain part of that issue.

## Activation gate

Begin the integrated pass only when all are true:

- an exact release-candidate SHA and included issue/PR list are named;
- the candidate builds from a clean checkout;
- required dependencies and non-production test resources are available;
- a responsible reviewer/authority is named;
- public/live, credential-bearing, paid-provider, or user-data validation has its separate authorization.

## Regression strategy

```mermaid
flowchart LR
    A[Candidate SHA and inclusion list] --> B[Clean install, build, and test]
    B --> C[Focused feature and interface checks]
    C --> D[Desktop, phone, keyboard, motion, and a11y review]
    D --> E[Integration/error-path checks]
    E --> F{Exit evidence complete?}
    F -->|No| G[Issue / corrective slice / retest]
    G --> B
    F -->|Yes| H[Review-ready release evidence package]
```

## Risk-based matrix

| Area | Primary risk | Required candidate evidence |
| --- | --- | --- |
| Shared Worker build | Generated Worker fails or output is absent | `npm ci`, `npm run build`, output verification |
| Existing tests | Test suite regresses despite build success | Explicit `npm test` output at candidate SHA |
| Navigation and public IA | Unapproved structure, lost route, broken menu, or legacy-map regression | Route/menu/source-preservation inventory and SAVRONO-structure review, including Daily Desk/Lifestyle hierarchy and open Lifestyle naming boundary |
| Responsive layout | Phone overflow, clipped controls, inaccessible states | Desktop and phone captures/measurements at affected interfaces |
| Keyboard and dialogs | Focus loss, traps, escape/key handler errors | Keyboard-only flow and dialog/focus-restoration checks |
| Motion and sound | Autoplay, silent preference violation, motion discomfort | Reduced-motion check; sound-off default; ready-asset/opt-in behavior |
| Images/performance | Large transfer, layout shift, text-over-image contrast | Current a11y report plus targeted visual/weight review |
| Feeds/data | Provider/output/empty-state errors or fabricated claims | Approved source contract; empty/error/sample-data behavior |
| Maps/research | Inferred/confused facts or unsourced claims | Named editor/source review; static schematic boundaries |
| User submissions | Consent, storage, eligibility, leakage, or moderation failure | Server-side fail-closed controls and non-production safety evidence |
| Auth/security | Boundary bypass, weak rate limiting, secret/data leakage | Focused failure tests and independent review |
| Release provenance | `main` and live Sites version cannot be reconciled | Resolvable SHA/version record and post-publication verification |

## Exit criteria

- Required build and explicit test commands pass on the recorded candidate SHA.
- Each included issue has acceptance evidence or an explicit, accepted limitation/deferral.
- High-risk changes have relevant negative/error-path evidence.
- Affected visual interfaces have desktop/phone evidence and accessibility checks.
- No unresolved blocker for data loss, authorization, security, route loss, or publication provenance remains.
- Review authority and exact-head review disposition are recorded.

## Evidence record template

| Field | Record |
| --- | --- |
| Candidate | Full SHA and branch |
| Scope | Included issues/PRs and intentional exclusions |
| Commands | Exact commands/workflow run links |
| Environment | Runtime, OS/browser/viewport where relevant |
| Results | Counts and observed behavior |
| Artifacts | Screenshots/reports/log excerpts without sensitive data |
| Findings | Linked issue, severity, owner, and retest state |
| Limitations | Unrun, inconclusive, or environment-bound checks |
| Reviewer | Named non-author reviewer and disposition |
