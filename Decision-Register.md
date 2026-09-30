![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **DECISION INDEX** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Decision Register

> **Decision discipline:** a decision is a dated owner/authority record with a clear effect. A proposal, mock, comment, agent recommendation, project instruction, or operating constraint is not silently promoted to an owner decision.

## Standing project instructions and repository rules

| ID | Instruction / rule | Evidence basis | Effect |
| --- | --- | --- | --- |
| S-01 | The target public magazine map has **ten sections**: The Daily Desk, Culture, MOTOR, Food, The Practice, Music, The Academic Journal, Tech Lounge, In Development, and About. | Current project instruction | New public navigation/design work targets this map. It does **not** assert that current source navigation is already aligned. |
| S-02 | `Agentic@Enigmas` is the Daily Desk opinion room. | Current project instruction | Do not create a competing top-level department for it. |
| S-03 | GitHub source and ChatGPT Sites publication are separate states. | Repository guidance and [Release and Production Readiness](Release-and-Production-Readiness) | Do not represent a commit/PR/merge as a live deployment. |
| S-04 | Infinity uses a quarterly **publication clock** with three 30-day gates, four weekly sprints per gate, a two-day gate closeout, and separate launch sustain; the Publisher makes editorial choices while the engineering/release lifecycle remains separate. | Owner direction captured 2026-09-30 and [Operating Rhythm](Operating-Rhythm) | Use `I<YY>Q<1–4>-G<1–3>S<1–4>` checkpoint identifiers for publication planning; do not treat the identifier, a completed gate, or an internal working date as source-release, Sites-publication, or public-calendar authority. |

## Operating constraints pending formal ratification

These are safeguards derived from current issue/handoff material. They are **not confirmed owner decisions** until a dated authority record is added.

| ID | Constraint | Evidence basis | Safe effect until ratified |
| --- | --- | --- | --- |
| OC-01 | External/market content should be licensed/source-backed; sample data should be labelled and not presented as market advice. | Existing issue/design constraints | No fabricated market prices, news, research, or provider claims. |
| OC-02 | Sound should remain off; placeholder ambience should remain silent until an asset is ready. | [#33](https://github.com/threshi-art/infinity-enterprises-site/issues/33) and [#88](https://github.com/threshi-art/infinity-enterprises-site/issues/88) handoff constraints | No autoplay or ready/playable claim without an approved asset/interface contract. |
| OC-03 | Research/maps should have named editor and source review; no inferred front lines. | [#71](https://github.com/threshi-art/infinity-enterprises-site/issues/71) and [#82](https://github.com/threshi-art/infinity-enterprises-site/issues/82) coordination constraints | Do not publish an inferred operational map or unreviewed source claim. |
| OC-04 | AI contributors should be identified honestly and require a named human editor; no invented human writers. | [#65](https://github.com/threshi-art/infinity-enterprises-site/issues/65) and [#93](https://github.com/threshi-art/infinity-enterprises-site/issues/93) coordination constraints | Do not invent contributors, bylines, or public profiles. |

## Open decision records

| ID | Decision needed | Linked work | Decision owner | Effect of delay |
| --- | --- | --- | --- | --- |
| OD-01 | Cover story and current issue numbering | [#13](https://github.com/threshi-art/infinity-enterprises-site/issues/13), [#89](https://github.com/threshi-art/infinity-enterprises-site/issues/89) | Chris | Do not populate/claim a current cover selection |
| OD-02 | Replace generic Substack link with one of the proposed treatments | [#20](https://github.com/threshi-art/infinity-enterprises-site/issues/20) | Chris | Keep noncommittal state; no external link treatment is selected |
| OD-03 | Cinematic splash choice and associated accessible behavior | [#61](https://github.com/threshi-art/infinity-enterprises-site/issues/61), [#92](https://github.com/threshi-art/infinity-enterprises-site/issues/92) | Chris | Do not introduce a new public splash mode |
| OD-04 | Final room IDs and Ether-suppression interface | [#87](https://github.com/threshi-art/infinity-enterprises-site/issues/87), [#88](https://github.com/threshi-art/infinity-enterprises-site/issues/88) | Forge / parent owner | Doors/ambience child implementation cannot become a source PR |
| OD-05 | Submission moderator, storage, retention, and review boundary | [#50](https://github.com/threshi-art/infinity-enterprises-site/issues/50), [#90](https://github.com/threshi-art/infinity-enterprises-site/issues/90) | Chris / Conduit / Codex | Public collection/review interface remains blocked |
| OD-06 | Financial/data placement and approved sample-data interface | [#40](https://github.com/threshi-art/infinity-enterprises-site/issues/40), [#81](https://github.com/threshi-art/infinity-enterprises-site/issues/81) | Parent owner / Chris where placement is product-facing | No public market-data implementation or “live” claim |
| OD-07 | Publication schedule eligibility contract | [#72](https://github.com/threshi-art/infinity-enterprises-site/issues/72), [#94](https://github.com/threshi-art/infinity-enterprises-site/issues/94) | Parent owner / Codex | Eligibility code must fail closed to already published content only |
| OD-08 | Release source/provenance reconciliation | [#21](https://github.com/threshi-art/infinity-enterprises-site/issues/21), [#64](https://github.com/threshi-art/infinity-enterprises-site/issues/64) | Codex / Cursor | Release/publication record cannot be declared complete |

## Record format

When a decision is resolved, record: decision ID; outcome; authority; date; linked issue/comment; alternatives considered if material; implementation effect; and what remains unverified. Move superseded decisions to [Historical Evidence and Releases](Historical-Evidence-and-Releases), not into unlabelled prose.
