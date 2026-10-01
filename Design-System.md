![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **DESIGN FIELD** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Design System and Information Architecture

> **Working name:** SAVRONO is a working name pending trademark clearance. See [Risk-Register](Risk-Register) R-16 and [Decision-Register](Decision-Register).

## Authority boundary

The controlling architecture is [SAVRONO Publication Architecture](SAVRONO-Publication-Architecture), recorded by the owner on [#107](https://github.com/threshi-art/infinity-enterprises-site/issues/107#issuecomment-5921665048).

- **Infinity Enterprises** is the parent company and operating entity.
- **SAVRONO** is the flagship quarterly publication.
- The old fixed ten-section map, the fourteen-entry data model, and the literal “ten autonomous editorial worlds” count are **not** current public-IA authority.
- The federated visual principle remains: shared publisher safeguards, distinct desk experiences.
- This record does **not** authorize routes, navigation, source edits, release, deployment, or Sites publication.

## SAVRONO editorial architecture for future implementation

| Element | Design/IA implication | Current implementation boundary |
| --- | --- | --- |
| **Cover Story** | Treat as a first-class quarterly cover/feature object with its own narrative, art, layout, and media contract | Not a Daily Desk article; no story, route, or cover selection is implied by this record |
| **The Daily Desk** | A coherent but internally varied desk for News, OSINT, Reading Room, and The Practice | Subareas need their own source/editor/interface contracts before a public placement claim |
| **Lifestyle** *(working label)* | One desk family with room for Culture, Food, Travel, Fashion / Design, and permitted botanical visual culture | Final name remains owner-open; do not promote a former subarea as a competing top-level identity |
| **MOTOR** | A broad machine-and-motion visual world, not only supercars/racing | Preserve existing MOTOR material until a reviewed contract maps it |
| **Music / Academic Journal / Tech Lounge** | Each may have a distinct pace, material palette, image grammar, and content mode | Do not claim rights, peer review, live data, product access, or contributors without evidence |
| **In Development / About SAVRONO** | Clear state labels and accountability/provenance are part of the design | Do not turn a concept, prototype, or future product into a public launch claim |

SAVRONO Annual, SAVRONO App, Infinity Media, Infinity Labs, and Infinity Foundation are **companion business/product lines**, not additional desks. Existing Ether Room, FORM, MOTOR gallery, original essays, project ledger, learning paths, Agentic@Enigmas, and foundation concepts remain source material until a specific contract establishes a public placement.

## Current source alignment

The existing `src/departments.mjs` currently declares fourteen historical navigation entries and `build.mjs` uses that data in the current Worker source. This is evidence of the **existing source state** only. It is neither a claim that the source is architecture-aligned nor permission to replace it.

Any future navigation/page migration must include:

1. a route/menu mapping from current source material to the authoritative SAVRONO structure;
2. explicit preservation, redirect, discovery, or retirement handling for every affected route, asset, article, and label;
3. a decision for the final Lifestyle name where the public interface requires one;
4. desktop and phone evidence, keyboard/focus/reduced-motion evidence, and meaningful alt/credit/provenance treatment;
5. an independent exact-head review; and
6. an explicit source-release and separate Sites-publication disposition.

## Durable visual and experience constraints

- Preserve existing source pages, articles, illustrations, assets, and route history unless an approved issue specifies a change.
- Use original, licensed, public-domain, or otherwise authorized assets; record source/provenance.
- Do not represent generated illustration as real people, clients, staff, field reporting, or documentary evidence.
- Never create real payments/prices, invented testimonials, invented market data, or invented contributor identities.
- Sound is **off by default**; an ambience controller remains silent until an asset is explicitly ready and a visitor opts in.
- Support `prefers-reduced-motion`; transitions need a calm/fallback path.
- Meet WCAG 2.2 AA as the minimum target, including text over imagery, focus, keyboard flow, meaningful alt text, and color-independent cues.
- A design system can share interaction safety and publisher standards without imposing one visual template on all desks.
- Design review requires actual desktop and phone evidence for affected visual interfaces, not CI alone.

## Historical design material

Earlier **SOVRANO** materials contain nine-, ten-, and fourteen-room maps, named room themes, page studies, and future-layout exploration. Preserve them as **historical/reference evidence** because they can inform art direction, component constraints, research, and source-preservation work. They are not current navigation authority.

Every future source implementation must cite this architecture record plus a specific issue-level Ready contract. If a historical name or visual world is reused, the contract must state its new placement and what has been preserved or deliberately changed.

## Design review record

| Review question | Required evidence |
| --- | --- |
| Does the slice honor the parent/publication/desk boundary without inventing a route or product? | Issue-level architecture mapping and explicit scope boundary |
| Does it preserve current source material or explain its handling? | Route/menu/source/asset inventory and before/after evidence |
| Is the desk legible at desktop and phone without a generic global template? | At least one relevant desktop and one phone viewport capture/measurement |
| Is accessibility protected? | Keyboard/focus/reduced-motion/contrast evidence appropriate to the changed interface |
| Are assets legitimate and correctly described? | Source/rights/manifest record; no false real-world attribution |
| Does the change avoid unapproved public claims? | Explicit review of labels, contributors, data, pricing, companion products, and publication status |
