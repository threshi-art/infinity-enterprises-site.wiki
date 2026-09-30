![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **RELEASE GATE** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Release and Production Readiness

> **Non-negotiable distinction:** source integration, `main` release, and ChatGPT Sites publication are separate events with separate evidence.

## Readiness flow

```mermaid
flowchart LR
    A[Focused issue slice] --> B[PR to studio]
    B --> C[Exact-head build, test, visual evidence]
    C --> D[Non-author review]
    D --> E[Authorized studio integration]
    E --> F[Named release candidate]
    F --> G[Codex acceptance and authorized main merge]
    G --> H[Codex publishes ChatGPT Site]
    H --> I[Record resolvable provenance and public verification]
```

![Release evidence ladder](assets/release-evidence-ladder.png)

> The visual ladder is a reading aid: **green CI, a PR merge, or a source commit do not prove publication**. The checklist below remains the governing operational record.

## Readiness checklist

### 1. Focused source slice

- [ ] Linked issue has scope, known/unknown root cause, acceptance criteria, dependencies, and named owner.
- [ ] No overlapping file boundary is actively owned by another contributor, or coordination is recorded.
- [ ] Implementation is focused and uses the agreed working-branch pattern.
- [ ] Code changes run `npm ci`, `npm run build`, and relevant focused tests; the repository suite is run/recorded when release relevant.
- [ ] UI changes have stated desktop/phone visual evidence, keyboard/focus evidence, and reduced-motion/sound checks where applicable.
- [ ] A slice touching existing or new user data supplies retention/deletion and access ownership, consent/verification lifecycle, abuse/rate-limit tests, authorization/threat review, and candidate-head evidence.
- [ ] PR records exact head, corrective action, evidence, limitations, and requested reviewer action.

### 2. `studio` integration

- [ ] Current `studio` has been fetched and the PR is based/integrated deliberately.
- [ ] A non-author review applies to the PR’s exact current head and identifies reviewer, scope, and blocker disposition in comment text.
- [ ] All required checks are understood by type; report-only A11y is not misreported as a blocking pass.
- [ ] Deferred minor findings are explicitly listed and accepted by the appropriate authority.
- [ ] The merge record links the review evidence and intended next gate.

### 3. `main` release candidate

- [ ] Candidate SHA and included issue/PR list are named.
- [ ] `studio`/`main` relation is reconciled intentionally; divergence is not ignored.
- [ ] Build, tests, quality evidence, risks, and limitations are captured at the candidate head.
- [ ] Branch-protection endpoint and applicable ruleset state are recorded. At the 2026-09-29 21:50 PT check, `main` and `studio` branch-protection endpoints were not configured; treat checks and review as manual AGENTS.md gates until technical enforcement is verified.
- [ ] Codex records final release acceptance; Cursor or Codex may execute the authorized `main` merge.
- [ ] The release note distinguishes included work from work merely present on `studio`.

### 4. ChatGPT Sites publication

- [ ] Codex has the authority and source release chosen for publication.
- [ ] Sites publication is performed separately from GitHub merge.
- [ ] Publication record identifies source SHA, Sites version, timestamp, and verification scope.
- [ ] `site-source.json` is updated only with verifiable, resolvable provenance.
- [ ] Live checks state route/device/behavior observed and any limitation.

## Current readiness constraints

At the 2026-09-29 21:50 PT reconciliation, `studio` was 81 commits ahead and 1 behind `main`, so GitHub reported it as diverged. The record for Sites version 28 referenced `c520fc…`, which GitHub could not resolve in this repository. These are release-traceability conditions to fix, not reasons to treat a current PR as rejected.

## Authority table

| Action | Authorized role |
| --- | --- |
| Open/prepare scoped `studio` PR | Assigned contributor / Forge under issue contract |
| Independent review finding | Non-author reviewer |
| `studio` integration administration | Shared workflow per repository guidance; Forge coordinates branch health |
| Final release acceptance | Codex |
| Authorized merge to `main` | Cursor or Codex, after Codex acceptance is recorded |
| ChatGPT Sites publication | Codex under Chris’s owner direction |
| Owner product/editorial decisions | Chris |

## Production incident / rollback rule

If a publication creates a public defect, privacy/security concern, or misleading content claim: preserve a minimal evidence record, open/route a focused issue, stop further rollout when necessary, identify responsible authority, and use the safe documented rollback/publishing procedure. Do not erase history, force-push, or change provenance to hide the event.
