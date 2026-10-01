![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **DECISION INDEX** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Decision Register

> **Working name:** SAVRONO is a working name pending trademark clearance. See [Risk-Register](Risk-Register) R-16 and [Decision-Register](Decision-Register).

> **Decision discipline:** a decision is a dated owner/authority record with a clear effect. A proposal, mock, comment, agent recommendation, project instruction, or operating constraint is not silently promoted to an owner decision.

## Confirmed owner architecture decision

| ID | Decision | Evidence basis | Effect |
| --- | --- | --- | --- |
| **D-01** | **Infinity Enterprises is the parent company and operating entity. SAVRONO is its flagship quarterly publication.** SAVRONO’s authoritative public editorial structure is Cover Story; The Daily Desk (News, OSINT, Reading Room, The Practice); Lifestyle *(working label)*; MOTOR; Music; Academic Journal; Tech Lounge; In Development; and About SAVRONO. | Owner decision, [#107 comment](https://github.com/threshi-art/infinity-enterprises-site/issues/107#issuecomment-5921665048), 2026-09-30 | Supersedes the prior fixed ten-section public map and literal ten-world count. Cover Story is first-class and not a Daily Desk article. Lifestyle consolidates Culture/Food/Travel/Fashion-Design/permitted botanical visual culture. MOTOR is broad machines/motion. Documentation, issue-scope, Wiki-control, and backlog reconciliation are authorized; runtime, source-release, deployment, and Sites publication remain separately gated. |
| **D-02** | SAVRONO Annual, SAVRONO App, Infinity Media, Infinity Labs, and Infinity Foundation are companion businesses/products under Infinity Enterprises, not SAVRONO desks. | Same owner decision | Do not use companion names as additional public editorial desks without a separate approved contract. |
| **D-03** | The former “ten autonomous editorial worlds” concept survives only as a **federated visual principle**. | Same owner decision | Desks may have distinct visual language, pacing, and atmosphere while sharing evidence, attribution, rights, accessibility, corrections, disclosure, and reader-agency standards. |
| **D-04** | Owner delegated day-to-day authority to Echo (deputy). Merges to `main` require a sign-off from a bot that did not launch, write, or push to the PR, quoting the full head SHA; the merge is pinned to that SHA. No force push to `main` or `studio`. Live Sites publication stays with Codex. | [#107 comment 5929408681](https://github.com/threshi-art/infinity-enterprises-site/issues/107#issuecomment-5929408681), 2026-10-01; AGENTS.md via #113 (`4608b59`) | Echo may merge clean PRs that meet these conditions. History rewrites need a separate explicit owner yes. |
| **D-05** | Name-scrub scope: current GitHub and Wiki text only; no history rewrite; live-site byline unchanged pending an owner editorial call. | Echo under D-04, [#114 comment 5929414308](https://github.com/threshi-art/infinity-enterprises-site/issues/114#issuecomment-5929414308), 2026-10-01 | One combined edit per affected page; earlier revisions remain in page history by decision. |

## Standing project instructions and repository rules

| ID | Instruction / rule | Evidence basis | Effect |
| --- | --- | --- | --- |
| S-01 | Existing Ether Room, FORM, MOTOR gallery, original essays, project ledger, learning paths, Agentic@Enigmas, and foundation concepts remain source material pending approved public-placement contracts. | D-01 and current project instruction | Do not silently promote any item to a desk, route, product, staff claim, or release claim. |
| S-02 | GitHub source and ChatGPT Sites publication are separate states. | Repository guidance and [Release and Production Readiness](Release-and-Production-Readiness) | Do not represent a commit/PR/merge as a live deployment. |
| S-03 | SAVRONO uses a quarterly **publication clock** with three 30-day gates, four weekly sprints per gate, a two-day gate closeout, and separate launch sustain; the Publisher makes editorial choices while the engineering/release lifecycle remains separate. | Owner direction and [Operating Rhythm](Operating-Rhythm) | Use `I<YY>Q<1–4>-G<1–3>S<1–4>` checkpoint identifiers for publication planning; do not treat an identifier or completed gate as source-release, Sites-publication, or public-calendar authority. |

## Superseded architecture records

| ID | Historical record | Current treatment |
| --- | --- | --- |
| H-IA-01 | Prior ten-section map: Daily Desk, Culture, MOTOR, Food, Practice, Music, Academic Journal, Tech Lounge, In Development, About | Superseded by D-01. Retain as historical source/decision evidence; do not use as current public IA. |
| H-IA-02 | Prior fourteen-entry department model and its route/menu assumptions | Current-source/history evidence only. It may inform a preservation inventory, but does not set current SAVRONO architecture. |
| H-IA-03 | “Ten autonomous editorial worlds” as a literal count/public menu requirement | Superseded by D-03. Retain the federated visual-autonomy principle only. |

## Operating constraints pending formal ratification

These are safeguards derived from current issue/handoff material. They are **not confirmed owner decisions** unless a dated authority record is added.

| ID | Constraint | Evidence basis | Safe effect until ratified |
| --- | --- | --- | --- |
| OC-01 | External/market content should be licensed/source-backed; sample data should be labelled and not presented as market advice. | Existing issue/design constraints | No fabricated market prices, news, research, or provider claims. |
| OC-02 | Sound should remain off; placeholder ambience should remain silent until an asset is ready. | [#33](https://github.com/threshi-art/infinity-enterprises-site/issues/33) and [#88](https://github.com/threshi-art/infinity-enterprises-site/issues/88) handoff constraints | No autoplay or ready/playable claim without an approved asset/interface contract. |
| OC-03 | Research/maps should have named editor and source review; no inferred front lines. | [#71](https://github.com/threshi-art/infinity-enterprises-site/issues/71) and [#82](https://github.com/threshi-art/infinity-enterprises-site/issues/82) constraints | Do not publish an inferred operational map or unreviewed source claim. |
| OC-04 | AI contributors should be identified honestly and require a named human editor; no invented human writers. | [#65](https://github.com/threshi-art/infinity-enterprises-site/issues/65) and [#93](https://github.com/threshi-art/infinity-enterprises-site/issues/93) constraints | Do not invent contributors, bylines, or public profiles. |

## Open decision records

| ID | Decision needed | Linked work | Decision owner | Effect of delay |
| --- | --- | --- | --- | --- |
| OD-01 | Final public name for **Lifestyle** | [SAVRONO architecture](SAVRONO-Publication-Architecture), [#60](https://github.com/threshi-art/infinity-enterprises-site/issues/60), [#76](https://github.com/threshi-art/infinity-enterprises-site/issues/76) | Chris | Use Lifestyle as a working label; do not build a competing public label or route claim. |
| OD-02 | Cover Story/current issue selection and issue numbering | [#13](https://github.com/threshi-art/infinity-enterprises-site/issues/13), [#89](https://github.com/threshi-art/infinity-enterprises-site/issues/89) | Chris | Do not populate or claim a current cover selection. |
| OD-03 | Replace generic Substack link with one proposed treatment | [#20](https://github.com/threshi-art/infinity-enterprises-site/issues/20) | Chris | Keep the noncommittal state; no external-link treatment is selected. |
| OD-04 | Cinematic splash choice and associated accessible behavior | [#61](https://github.com/threshi-art/infinity-enterprises-site/issues/61), [#92](https://github.com/threshi-art/infinity-enterprises-site/issues/92) | Chris | Do not introduce a new public splash mode. |
| OD-05 | Final room IDs and Ether-suppression interface | [#87](https://github.com/threshi-art/infinity-enterprises-site/issues/87), [#88](https://github.com/threshi-art/infinity-enterprises-site/issues/88) | Forge / parent owner | Doors/ambience child implementation cannot become a source PR. |
| OD-06 | Submission moderator, storage, retention, and review boundary | [#50](https://github.com/threshi-art/infinity-enterprises-site/issues/50), [#90](https://github.com/threshi-art/infinity-enterprises-site/issues/90) | Chris / Conduit / Codex | Public collection/review interface remains blocked. |
| OD-07 | Financial/data placement and approved sample-data interface | [#40](https://github.com/threshi-art/infinity-enterprises-site/issues/40), [#81](https://github.com/threshi-art/infinity-enterprises-site/issues/81) | Parent owner / Chris where product-facing | No public market-data implementation or “live” claim. |
| OD-08 | Publication schedule eligibility contract | [#72](https://github.com/threshi-art/infinity-enterprises-site/issues/72), [#94](https://github.com/threshi-art/infinity-enterprises-site/issues/94) | Parent owner / Codex | Eligibility code must fail closed to already published content only. |
| OD-09 | Release source/provenance reconciliation | [#21](https://github.com/threshi-art/infinity-enterprises-site/issues/21), [#64](https://github.com/threshi-art/infinity-enterprises-site/issues/64) | Codex / Cursor | Release/publication record cannot be declared complete. |

## Record format

When a decision is resolved, record: decision ID; outcome; authority; date; linked issue/comment; alternatives considered if material; implementation effect; and what remains unverified. Move superseded decisions to [Historical Evidence and Releases](Historical-Evidence-and-Releases), not unlabelled prose.
