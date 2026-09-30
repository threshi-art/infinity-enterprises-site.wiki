![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **DESIGN FIELD** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Design System and Information Architecture

## Authority boundary

The repository contains useful SOVRANO design studies and historical room-system material. Those files are **reference material**, not a replacement for the current project instruction, a recorded owner decision, or the existing publication source. They must not be read as approval to introduce a different public department map.

## Project-instruction public information architecture target

The current project instruction defines the target public magazine map as exactly:

| Order | Public section | Notes |
| ---: | --- | --- |
| 1 | The Daily Desk | Includes the **Agentic@Enigmas** opinion room |
| 2 | Culture | Existing cultural/editorial material remains source-backed |
| 3 | MOTOR | Retains the existing MOTOR gallery as content/project material |
| 4 | Food | Existing Food material |
| 5 | The Practice | Existing practice-oriented material |
| 6 | Music | May connect to the Ether Room as a sub-experience, not a new top-level department |
| 7 | The Academic Journal | Must not claim peer review without actual editorial/academic basis |
| 8 | Tech Lounge | Existing technology culture and project material |
| 9 | In Development | Project/portfolio and work-in-progress material |
| 10 | About | Publication, people, standards, and related about content |

The Ether Room, FORM, original essays, project ledger, learning paths, foundation concepts, research collections, and other experiences are discoverable content, projects, or subsections under this target. They are not additional top-level menu departments.

### Current source alignment

This target is **not yet a claim about the checked source implementation**. At the 2026-09-29 21:50 PT review, `src/departments.mjs` declared fourteen entries and `build.mjs` rendered them into main navigation/home index. Any navigation implementation must first carry an approved migration contract: route/menu mapping, preservation of existing content, explicit handling of legacy names, responsive/keyboard evidence, and non-author review.

## Durable visual and experience constraints

- Preserve existing source pages, articles, illustrations, assets, and route history unless an approved issue specifies a change.
- Use original, licensed, or otherwise authorized assets. Asset source/provenance stays explicit.
- Do not represent AI-generated illustration as real people, clients, staff, or reportage.
- Never create real payments/prices, invented testimonials, invented market data, or invented contributor identities.
- Sound is **off by default**; an ambience controller remains silent until an asset is explicitly ready and a visitor opts in.
- Support `prefers-reduced-motion`; transitions need a calm/fallback path.
- Meet WCAG 2.2 AA as the minimum target, including text over imagery, focus, keyboard flow, meaningful alt text, and color-independent cues.
- Design review requires actual desktop and phone evidence for affected visual interfaces, not CI alone.

## Historical SOVRANO material

Earlier pages referred to nine/ten/fourteen-room maps, named room themes, and future layout studies. This material is retained in repository history and design references because it can inform art direction, component constraints, and research. It is **not current navigation authority**. Each future implementation must cite the project-instruction ten-section target and a specific issue-level contract.

## Design review record

| Review question | Required evidence |
| --- | --- |
| Does the slice move toward the ten-section target without silently removing source content? | Route/menu migration diff and current-page screenshots |
| Is visual behavior legible at desktop and phone? | At least one relevant desktop and one relevant phone viewport capture/measurement |
| Is accessibility protected? | Keyboard/focus/reduced-motion/contrast evidence appropriate to the changed interface |
| Are assets legitimate and correctly described? | Source or manifest record; no false real-world attribution |
| Does the change avoid unapproved product claims? | Explicit review of labels, contributors, data, pricing, and publication status |
