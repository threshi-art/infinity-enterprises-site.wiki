![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **IMPLEMENTATION BASELINE** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# SAVRONO Implementation Baseline

> **Working name:** SAVRONO is a working name pending trademark clearance. See [Risk-Register](Risk-Register) R-16 and [Decision-Register](Decision-Register).

> **Status:** planning control, not implementation authority · **Parent issue:** [#111](https://github.com/threshi-art/infinity-enterprises-site/issues/111) · **Architecture:** [#107 owner decision](https://github.com/threshi-art/infinity-enterprises-site/issues/107#issuecomment-5921665048) and [SAVRONO Publication Architecture](SAVRONO-Publication-Architecture)

## Purpose

The architecture is settled for documentation and backlog purposes. This baseline converts it into a controlled **Ready / Next / Planned** execution model without treating a queue row as permission to edit source, merge a pull request, release `main`, deploy, or publish the ChatGPT Site. **No application source** change follows from this page alone.

**Infinity Enterprises** is the parent company. **SAVRONO** is the flagship quarterly publication. The only current editorial structure is Cover Story; The Daily Desk (News, OSINT, Reading Room, The Practice); Lifestyle *(working label)*; MOTOR; Music; Academic Journal; Tech Lounge; In Development; and About SAVRONO. The fixed-ten/fourteen-map and literal-ten-world requirements remain historical evidence; the federated visual principle remains.

The exhaustive source of work routing is the [Detailed Action Plan](Detailed-Action-Plan). This page is intentionally shorter: it identifies the safest sequence, the gates that still matter, and the items that must not be mistaken for active implementation.

## Queue key

| Queue | Meaning | What must happen before source work |
| --- | --- | --- |
| **Ready** | Architecture and owner-choice blockers are absent for a narrow current scope. | Parent owner posts a complete Ready card; one focused branch/PR, independent reviewer, and affected evidence are still mandatory. |
| **Next** | One bounded prerequisite, rescope, evidence update, or review decision remains. | Resolve the stated gate without silently widening scope. |
| **Planned** | Valid later workstream after foundation/decision dependencies. | Run through the parent issue and a new Ready card when its prerequisite is satisfied. |
| **Held** | Owner, provider, rights, data, storage, security, or release authority is missing. | Do not build around the hold; use the [Detailed Action Plan](Detailed-Action-Plan) for the exact decision bank. |

> **Execution invariant:** one implementation issue → one focused branch and pull request → one named non-author reviewer → separately governed `studio`/`main` decision → separately recorded Sites publication. A green check, merge, or queue position is not a live publication.

## Ready queue — bounded candidates to stage serially

These items are architecture-neutral repairs or confined documentation/release hygiene. Their **current execution state is recorded inline** so a historical serial candidate is not mistaken for work that remains available. Any unclaimed source item still requires an owner-posted Ready card with exact files and reviewer before any branch is created.

| Order | Candidate | Why it is bounded | Serial / overlap rule |
| --- | --- | --- | --- |
| R1 | [#8](https://github.com/threshi-art/infinity-enterprises-site/issues/8) — unstyled publication pages | Restores existing-base styling rather than inventing a new SAVRONO route or visual system. | First shared-style repair; rebase later visual work after it. |
| R2 | [#11](https://github.com/threshi-art/infinity-enterprises-site/issues/11) — header/footer contrast | Quantified accessibility correction on the existing shell. | Follow R1; shares shell selectors. |
| R3 | [#17](https://github.com/threshi-art/infinity-enterprises-site/issues/17) — keyboard/dialog gaps | Existing interaction accessibility, including focus/Escape/reduced motion. | Follow R1; test keyboard and motion states. |
| R4 | [#9](https://github.com/threshi-art/infinity-enterprises-site/issues/9) — mobile header repair | Known narrow mobile-shell defect. | Serial with any future shared-header work. |
| R4a · On studio | [#67](https://github.com/threshi-art/infinity-enterprises-site/issues/67) — mobile header brand clipping | Merged to `studio` through [PR #85](https://github.com/threshi-art/infinity-enterprises-site/pull/85); no duplicate implementation may be started. | Await the separately governed release path. |
| R5 | [#18](https://github.com/threshi-art/infinity-enterprises-site/issues/18) — small-text contrast | Isolated WCAG correction. | Rebase after R2/R4 if selectors overlap. |
| R6 · In review | [#19](https://github.com/threshi-art/infinity-enterprises-site/issues/19) — branded 404/favicon | [PR #112](https://github.com/threshi-art/infinity-enterprises-site/pull/112) is open at exact head `f6d0863`; Build and Accessibility and Performance passed. | Independent exact-head review, then normal `studio` integration; no release or Sites publication follows. |
| R7 | [#10](https://github.com/threshi-art/infinity-enterprises-site/issues/10) — Daily Desk feed regex | Existing parser defect repair; does not approve a new feed/provider. | Separate branch from shell work; test parser negative paths. |
| R8 | [#55](https://github.com/threshi-art/infinity-enterprises-site/issues/55) — Ether mobile player size | A narrow current Music-page CSS correction. | Keep Ether slot 01 and player behavior intact; phone evidence required. |
| R9 | [#74](https://github.com/threshi-art/infinity-enterprises-site/issues/74) — defect/change workflow | Governance closeout, already awaiting release; no public runtime surface. | Release-review evidence only; do not conflate with a site feature. |

## Next queue — close a single gate, then create a separate Ready card

| Priority | Item | Single next action | Do not infer |
| --- | --- | --- | --- |
| N1 | [#107](https://github.com/threshi-art/infinity-enterprises-site/issues/107) decision index | Turris updates the visible body table to mark Sep. 28 unresolved-map text historical/superseded and surface the Sep. 30 decision. | A new architecture debate or source authority. |
| N2 | [#108](https://github.com/threshi-art/infinity-enterprises-site/issues/108) Wiki control | Record the #107 cleanup, then close/reclassify the documentation-only reconciliation after exact-scope review. | Runtime or publication completion. |
| N3 | [#76](https://github.com/threshi-art/infinity-enterprises-site/issues/76) / [PR #77](https://github.com/threshi-art/infinity-enterprises-site/pull/77) | Preserve studies; prepare a design-only rewrite against current SAVRONO destinations and obtain exact-head review. | Merge of the current #77 head. |
| N4 | [#100](https://github.com/threshi-art/infinity-enterprises-site/issues/100) / [PR #101](https://github.com/threshi-art/infinity-enterprises-site/pull/101) | Rewrite only the product-plan documentation, then independent-review a new exact head. | Merge of the current #101 head. |
| N5 | [#16](https://github.com/threshi-art/infinity-enterprises-site/issues/16) asset disposition | Name/archive preservation location for unused PNGs and `enigmas-academy.jpg`. | Deletion or replacement of historical assets. |
| N6 | [#34](https://github.com/threshi-art/infinity-enterprises-site/issues/34) asset provenance | Forge supplies current slot sizes and a current-structure asset/provenance matrix. | A generic room-art pack or public asset deployment. |
| N7 | [#37](https://github.com/threshi-art/infinity-enterprises-site/issues/37) quality gate | Partial delivery: accessibility-gate work is in #103 and sized WebP assets are on `studio` through [PR #102](https://github.com/threshi-art/infinity-enterprises-site/pull/102); Forge retains page integration and real-route measurement. | A route redesign, automated release, or treating projections as integrated performance evidence. |
| N8 | [#56](https://github.com/threshi-art/infinity-enterprises-site/issues/56) Ether journeys | Forge provides an implementation manifest; Puck verifies sources/attribution for any new playable material. | Making unverified media playable. |
| N9 | [PR #103](https://github.com/threshi-art/infinity-enterprises-site/pull/103) and [PR #104](https://github.com/threshi-art/infinity-enterprises-site/pull/104) | Independent exact-head review of their already-bounded release/docs scope. | `main` release or Sites publication from a review result. |
| N10 | [#105](https://github.com/threshi-art/infinity-enterprises-site/issues/105) / [PR #106](https://github.com/threshi-art/infinity-enterprises-site/pull/106) | Complete charter consultation and exact-head document review. | Charter activation or new operational authority. |

## Planned queue — work by current SAVRONO destination

| Workstream | Parent / related issues | Entry dependency |
| --- | --- | --- |
| **Cover Story / current issue** | [#13](https://github.com/threshi-art/infinity-enterprises-site/issues/13), [#36](https://github.com/threshi-art/infinity-enterprises-site/issues/36), [#61](https://github.com/threshi-art/infinity-enterprises-site/issues/61), [#89](https://github.com/threshi-art/infinity-enterprises-site/issues/89), [#92](https://github.com/threshi-art/infinity-enterprises-site/issues/92) | Owner cover/number and splash decisions; story schema; source/rights/experience contract. |
| **The Daily Desk** | [#39](https://github.com/threshi-art/infinity-enterprises-site/issues/39), [#68](https://github.com/threshi-art/infinity-enterprises-site/issues/68)–[#71](https://github.com/threshi-art/infinity-enterprises-site/issues/71), [#83](https://github.com/threshi-art/infinity-enterprises-site/issues/83), [#84](https://github.com/threshi-art/infinity-enterprises-site/issues/84), [#93](https://github.com/threshi-art/infinity-enterprises-site/issues/93) | Named editor, source/license review, current Daily Desk placement, no invented contributors/data. |
| **Lifestyle** *(working label)* | [#44](https://github.com/threshi-art/infinity-enterprises-site/issues/44), [#45](https://github.com/threshi-art/infinity-enterprises-site/issues/45), [#50](https://github.com/threshi-art/infinity-enterprises-site/issues/50), [#90](https://github.com/threshi-art/infinity-enterprises-site/issues/90) | Final owner naming/placement where needed; privacy/moderation/storage approval for submissions; botanical boundary retained. |
| **MOTOR, Music, Academic Journal, Tech Lounge, In Development** | [#42](https://github.com/threshi-art/infinity-enterprises-site/issues/42), [#43](https://github.com/threshi-art/infinity-enterprises-site/issues/43), [#47](https://github.com/threshi-art/infinity-enterprises-site/issues/47), [#54](https://github.com/threshi-art/infinity-enterprises-site/issues/54), [#56](https://github.com/threshi-art/infinity-enterprises-site/issues/56), [#70](https://github.com/threshi-art/infinity-enterprises-site/issues/70), [#71](https://github.com/threshi-art/infinity-enterprises-site/issues/71), [#82](https://github.com/threshi-art/infinity-enterprises-site/issues/82), [#91](https://github.com/threshi-art/infinity-enterprises-site/issues/91) | Current-destination brief; preservation/source/rights/data boundary; interface contract; reviewer. |
| **Shared transition and ambience systems** | [#32](https://github.com/threshi-art/infinity-enterprises-site/issues/32), [#33](https://github.com/threshi-art/infinity-enterprises-site/issues/33), [#87](https://github.com/threshi-art/infinity-enterprises-site/issues/87), [#88](https://github.com/threshi-art/infinity-enterprises-site/issues/88) | Current destination identifiers, opt-in/silent-by-default behavior, source manifest, and Forge boundary. |
| **Data, security, submissions, scheduling** | [#12](https://github.com/threshi-art/infinity-enterprises-site/issues/12), [#14](https://github.com/threshi-art/infinity-enterprises-site/issues/14), [#15](https://github.com/threshi-art/infinity-enterprises-site/issues/15), [#38](https://github.com/threshi-art/infinity-enterprises-site/issues/38), [#49](https://github.com/threshi-art/infinity-enterprises-site/issues/49), [#80](https://github.com/threshi-art/infinity-enterprises-site/issues/80), [#81](https://github.com/threshi-art/infinity-enterprises-site/issues/81), [#94](https://github.com/threshi-art/infinity-enterprises-site/issues/94) | Explicit owner/provider/editor/storage/security/runtime authorization and negative-path evidence. |
| **Companion products/media** | [#51](https://github.com/threshi-art/infinity-enterprises-site/issues/51), [#52](https://github.com/threshi-art/infinity-enterprises-site/issues/52), [#63](https://github.com/threshi-art/infinity-enterprises-site/issues/63) | Product/channel/account/cost/privacy decision; no implied launch, acquisition, or payment. |

## Independent release lane

| Item | Current treatment | Gate |
| --- | --- | --- |
| [PR #103](https://github.com/threshi-art/infinity-enterprises-site/pull/103) | Continue as a narrow review candidate; no stale department index or migrations. | Independent exact-head review, then separately authorized release/publication path. |
| [PR #104](https://github.com/threshi-art/infinity-enterprises-site/pull/104) | Documentation/hygiene review candidate. | Independent exact-head review; no implication that external sync remediation is complete. |
| [PR #106](https://github.com/threshi-art/infinity-enterprises-site/pull/106) | Proposed charter consultation evidence only. | Consultation closeout and independent documentation review; no activation. |
| [PR #77](https://github.com/threshi-art/infinity-enterprises-site/pull/77), [PR #97](https://github.com/threshi-art/infinity-enterprises-site/pull/97), [PR #101](https://github.com/threshi-art/infinity-enterprises-site/pull/101) | Preserved historical/review evidence; **not mergeable as-is**. | New bounded/reconciled heads and reviews, if their owners decide to continue them. |

## First execution tranche — coordination order

1. Turris completes the visible #107 decision-index cleanup requested in [comment 5921853676](https://github.com/threshi-art/infinity-enterprises-site/issues/107#issuecomment-5921853676).
2. Forge/Codex name the **first one or two** source candidates from R1–R8 and post complete Ready cards. Do not parallelize overlapping shell/header edits.
3. Puck conducts independent exact-head review for the bounded PR #103/#104 lane; release decision remains separate.
4. A parent owner selects the next desk package only after the corresponding content/source/rights/experience gate is explicit.
5. Manus maintains the queue and deconfliction record; it does not claim shared source files without a Ready card.

## What remains held

The baseline does not minimize blocked work. Security headers, staff access, subscription lifecycle, feeds/data providers, maps, storage, scheduling, submissions, purchases/accounts, migrations, companion-product activation, source release, and Sites publication remain held until the specific authority and contract in the [Detailed Action Plan](Detailed-Action-Plan) are satisfied.
