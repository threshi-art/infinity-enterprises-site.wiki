![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **RISK RADAR** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Risk Register

> Ratings are decision aids, not claims of verified incident severity. Reassess against current issue/PR evidence during every release candidate review.

| ID | Risk | Likelihood | Impact | Current control / owner | Trigger / mitigation evidence |
| --- | --- | --- | --- | --- | --- |
| R-01 | `studio` and `main` divergence produces an ambiguous release source | High | High | Codex release authority; Forge branch stewardship | Name exact candidate/inclusion set; deliberate reconcile/review; no assumed fast-forward |
| R-02 | Sites version/source record names an unresolved commit | High | High | [#21](https://github.com/threshi-art/infinity-enterprises-site/issues/21); Codex/Forge | Verify resolvable SHA/version/timestamp after publication; correct record through review |
| R-03 | Project-instruction ten-section target and current fourteen-entry source navigation are conflated | High | High | Design/IA review and migration contract | State target versus current source; block navigation-release claim until route/menu migration evidence exists |
| R-04 | Green report-only A11y is mistaken for release acceptance | Medium | High | Quality page/release checklist | PR/release record distinguishes report, required checks, non-author review, and authority |
| R-05 | Passing CI tests are mistaken for complete release coverage | Medium | Medium | CI plus focused/release evidence | Record route, visual, data/security, and negative evidence not represented by the Node suite |
| R-06 | Specialist child code begins without parent interface/dependency contract | High | Medium | Ready-card gate; parent owners | Stop at local/prototype work; post files/interface/tests/reviewer before PR |
| R-07 | Data/finance/feed features create unlicensed, misleading, or unsupported content claims | Medium | High | Conduit/Codex/Chris contracts | Approved source/license; sample-data disclosure; empty/error handling; no invented prices/market facts |
| R-08 | Existing or new user-data paths expose consent, verification, retention, access, abuse, or authorization gaps | Medium | High | Current `/api/subscribe` and `/api/contact` source paths; [#12](https://github.com/threshi-art/infinity-enterprises-site/issues/12), [#14](https://github.com/threshi-art/infinity-enterprises-site/issues/14), [#15](https://github.com/threshi-art/infinity-enterprises-site/issues/15), [#50](https://github.com/threshi-art/infinity-enterprises-site/issues/50), [#90](https://github.com/threshi-art/infinity-enterprises-site/issues/90) | Named retention/deletion and access owner; consent/verification lifecycle; rate-limit/abuse tests; authorization/threat review; candidate-head evidence. Source presence is not proof of live deployment. |
| R-09 | Sound/motion violates visitor expectation or accessibility | Medium | Medium | Ember/Forge/Manus manifest/controls | Opt-in only; silent placeholders; reduced-motion path; ready-asset state required |
| R-10 | Visual work regresses phone layout or keyboard/focus behavior | Medium | Medium | Forge/a11y reviewers | 1440/390 evidence, keyboard/dialog/focus checks, route-specific review |
| R-11 | Shared GitHub identity obscures responsibility or acceptance state | High | Medium | Role matrix; explicit comment/PR attribution | Record actor, exact head, reviewer, action, and authority in text—not identity alone |
| R-12 | Wiki becomes a competing stale source of truth | Medium | Medium | Dashboard timestamp policy; audit/migration map | Current facts only in manual snapshot dashboard; historical pages link to it and state their status |
| R-13 | Checks and review rules are treated as technically enforced while branch protection is unconfigured | Medium | High | AGENTS.md manual gates; release checklist | Record branch-protection/ruleset state at candidate head; named authority and exact-head review remain mandatory until technical enforcement is verified |

## Escalation levels

- **Stop-work:** suspected secret/user-data exposure, security bypass, active misleading public claim, unapproved payment/collection, or irreconcilable release source.
- **Block release:** unresolved provenance, source/build/test failure, unavailable required review, unaddressed user-data/security evidence, serious accessibility/navigation defect, missing owner decision that changes public behavior, or unclear branch-control state.
- **Track and mitigate:** report-only quality finding, performance debt, design refinement, or an explicitly accepted minor deferral.

Every mitigation must cite an issue/PR/evidence source and a named owner; a statement of intent is not mitigation completion.
