![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **RISK RADAR** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Risk Register

> **Working name:** SAVRONO is a working name pending trademark clearance. See [Risk-Register](Risk-Register) R-16 and [Decision-Register](Decision-Register).

> Ratings are decision aids, not claims of verified incident severity. Reassess against current issue/PR evidence during every release candidate review.

| ID | Risk | Likelihood | Impact | Current control / owner | Trigger / mitigation evidence |
| --- | --- | --- | --- | --- | --- |
| R-01 | `studio` and `main` divergence produces an ambiguous release source | High | High | Codex release authority; Forge branch stewardship | Name exact candidate/inclusion set; deliberate reconcile/review; no assumed fast-forward |
| R-02 | Sites version/source record names an unresolved commit | High | High | [#21](https://github.com/threshi-art/infinity-enterprises-site/issues/21); Codex/Forge | Verify resolvable SHA/version/timestamp after publication; correct record through review |
| R-03 | The authoritative **SAVRONO structure**, dated current-source fourteen-entry navigation data, and historical map/room references are conflated | High | High | [SAVRONO architecture](SAVRONO-Publication-Architecture); design/IA review and migration contract | Preserve factual source inventory; mark former 9/10/14/count claims historical; require explicit mapping; prohibit numeric/autonomy acceptance criteria |
| R-04 | Green report-only A11y is mistaken for release acceptance | Medium | High | Quality page/release checklist | PR/release record distinguishes report, required checks, non-author review, and authority |
| R-05 | Passing CI tests are mistaken for complete release coverage | Medium | Medium | CI plus focused/release evidence | Record route, visual, data/security, and negative evidence not represented by the Node suite |
| R-06 | Specialist child code begins without parent interface/dependency contract | High | Medium | Ready-card gate; parent owners | Stop at local/prototype work; post files/interface/tests/reviewer before PR |
| R-07 | Data/finance/feed features create unlicensed, misleading, or unsupported content claims | Medium | High | Conduit/Codex/Chris contracts | Approved source/license; sample-data disclosure; empty/error handling; no invented prices/market facts |
| R-08 | Existing or new user-data paths expose consent, verification, retention, access, abuse, or authorization gaps | Medium | High | Current `/api/subscribe` and `/api/contact` source paths; security issues | Named retention/deletion and access owner; consent/verification lifecycle; rate-limit/abuse tests; authorization/threat review; candidate-head evidence |
| R-09 | Sound/motion violates visitor expectation or accessibility | Medium | Medium | Ember/Forge/Manus manifest/controls | Opt-in only; silent placeholders; reduced-motion path; ready-asset state required |
| R-10 | Visual work regresses phone layout or keyboard/focus behavior | Medium | Medium | Forge/a11y reviewers | 1440/390 evidence, keyboard/dialog/focus checks, route-specific review |
| R-11 | Shared GitHub identity obscures responsibility or acceptance state | High | Medium | Role matrix; explicit comment/PR attribution | Record actor, exact head, reviewer, action, and authority in text—not identity alone |
| R-12 | Wiki becomes a competing stale source of truth | Medium | Medium | Dashboard timestamp policy; audit/migration map | Current facts only in manual snapshot dashboard; historical pages link to it and state status |
| R-13 | Checks and review rules rely on manual discipline; branch protection enforces PR requirement and blocks force pushes but approval count remains 0 by design | Medium | Medium | AGENTS.md manual gates; release checklist; `protect-main` and `protect-studio` rulesets require PR and block force push/deletion; Build check required on `protect-main` | Record branch-protection/ruleset state at candidate head; named authority and exact-head review remain mandatory; manual separation-of-duties rule is auditable but not technically enforced by approval count |
| R-14 | Companion business/product names become implied launches or extra editorial desks | Medium | High | D-01 architecture boundary; product/rights/release gates | Present SAVRONO Annual/App and Infinity Media/Labs/Foundation as concepts only until their own approved scopes/evidence exist |
| R-15 | Lifestyle or botanical visual culture is presented as instruction, promotion, or an undisclosed commercial relationship | Medium | High | Editorial Charter; named editor/rights/disclosure review | Require Lifestyle working-label treatment, non-instructional/non-promotional scope, sources/rights, and relationship disclosure before publication |
| R-16 | Publication name SAVRONO is used as settled before trademark clearance; historical SOVRANO is a near-match to a live US class 16 mark (USPTO SN 76577005) | Medium | High | Owner decision; single `PUBLICATION_NAME` config value (AGENTS.md); Puck name screen 2026-09-30 | Treat SAVRONO as a working name on all pages; no new public SOVRANO use; attorney search covering SAVRONO and SOVRANO before launch or any paid name asset |

## Escalation levels

- **Stop-work:** suspected secret/user-data exposure, security bypass, active misleading public claim, unapproved payment/collection, or irreconcilable release source.
- **Block release:** unresolved provenance, source/build/test failure, unavailable required review, unaddressed user-data/security evidence, serious accessibility/navigation defect, missing owner decision that changes public behavior, unclear branch-control state, or a source change that asserts a superseded architecture.
- **Track and mitigate:** report-only quality finding, performance debt, design refinement, or an explicitly accepted minor deferral.

Every mitigation must cite an issue/PR/evidence source and a named owner; a statement of intent is not mitigation completion.
