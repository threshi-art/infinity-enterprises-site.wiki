# Redesign Plan (SOVRANO v1)

The redesign is tracked in [#29](https://github.com/threshi-art/infinity-enterprises-site/issues/29), "Redesign tracker: every section is its own world". This page summarizes that tracker. The issues are the source of truth.

## Goal

The owner's direction (27 September 2026) is that walking into each section should feel like stepping into a different world, not a recolored copy of one page. Music, Tech and Tavola in particular must not feel alike (from [#29](https://github.com/threshi-art/infinity-enterprises-site/issues/29)).

A few things stay the same everywhere so nobody gets lost: the masthead, the menu, the footer, the focus ring and the accessibility basics. Everything else can change from room to room (from [#29](https://github.com/threshi-art/infinity-enterprises-site/issues/29)).

## Status

- 21 sub-issues are filed, [#30](https://github.com/threshi-art/infinity-enterprises-site/issues/30) to [#50](https://github.com/threshi-art/infinity-enterprises-site/issues/50). None is closed yet.
- Foundation work is in progress: base styles fixes ([#8](https://github.com/threshi-art/infinity-enterprises-site/issues/8)), contrast remediation ([#11](https://github.com/threshi-art/infinity-enterprises-site/issues/11), [#18](https://github.com/threshi-art/infinity-enterprises-site/issues/18)), Ether Room updates ([#55](https://github.com/threshi-art/infinity-enterprises-site/issues/55), [#56](https://github.com/threshi-art/infinity-enterprises-site/issues/56)), and the fourteen department index ([#60](https://github.com/threshi-art/infinity-enterprises-site/issues/60)) have landed on `studio`. None of the room themes are live yet.
- Issue [#60](https://github.com/threshi-art/infinity-enterprises-site/issues/60) introduced a revised publication blueprint that reconciles the section naming and navigation.
- The design pack reached `studio` through [#28](https://github.com/threshi-art/infinity-enterprises-site/issues/28) and is carried by draft pull request [#27](https://github.com/threshi-art/infinity-enterprises-site/pull/27). The pack is reference material and does not by itself approve the redesign.

## Build order

The tracker suggests this order (from [#29](https://github.com/threshi-art/infinity-enterprises-site/issues/29)).

### Foundation

- [#8](https://github.com/threshi-art/infinity-enterprises-site/issues/8) Base styles missing on 15 pages. This is a blocker for shared CSS and lands first.
- [#30](https://github.com/threshi-art/infinity-enterprises-site/issues/30) Shared shell: SOVRANO Infinitum masthead, nine-section menu and footer. It can fold in [#9](https://github.com/threshi-art/infinity-enterprises-site/issues/9) and [#11](https://github.com/threshi-art/infinity-enterprises-site/issues/11).
- [#31](https://github.com/threshi-art/infinity-enterprises-site/issues/31) Room system: one spec per section for type, layout, motion, sound, texture and door.
- [#35](https://github.com/threshi-art/infinity-enterprises-site/issues/35) Mock review of Music, Tech and Tavola. This is the owner's approval gate before any room is built.

### Systems

- [#32](https://github.com/threshi-art/infinity-enterprises-site/issues/32) Doors: transitions between sections, with a reduced-motion version.
- [#33](https://github.com/threshi-art/infinity-enterprises-site/issues/33) Room sound: a loop and an entry sound per room, off by default.
- [#34](https://github.com/threshi-art/infinity-enterprises-site/issues/34) Room art: section covers and tiling textures.
- [#36](https://github.com/threshi-art/infinity-enterprises-site/issues/36) Homepage: new masthead, with highlights filled from story tags.
- [#37](https://github.com/threshi-art/infinity-enterprises-site/issues/37) Accessibility and performance gate for all rooms.
- [#38](https://github.com/threshi-art/infinity-enterprises-site/issues/38) Live data: The Daily Desk headline ticker and Mercati numbers.
- [#49](https://github.com/threshi-art/infinity-enterprises-site/issues/49) Outside feeds: Mercati market news and Substack Picks, shown as headline, link and our own summary.
- [#50](https://github.com/threshi-art/infinity-enterprises-site/issues/50) Pets gallery submissions: consent, metadata stripping and review before publishing.

### Rooms

- [#39](https://github.com/threshi-art/infinity-enterprises-site/issues/39) The Daily Desk (Nocturne)
- [#40](https://github.com/threshi-art/infinity-enterprises-site/issues/40) Mercati (Ledger)
- [#41](https://github.com/threshi-art/infinity-enterprises-site/issues/41) Cultura (Atelier)
- [#42](https://github.com/threshi-art/infinity-enterprises-site/issues/42) Music, a sub-room of Cultura
- [#43](https://github.com/threshi-art/infinity-enterprises-site/issues/43) Motore (Paddock)
- [#44](https://github.com/threshi-art/infinity-enterprises-site/issues/44) Tempo Libero (Riviera)
- [#45](https://github.com/threshi-art/infinity-enterprises-site/issues/45) Tavola (Trattoria)
- [#46](https://github.com/threshi-art/infinity-enterprises-site/issues/46) Sport (Arena)
- [#47](https://github.com/threshi-art/infinity-enterprises-site/issues/47) Tech (Circuit)
- [#48](https://github.com/threshi-art/infinity-enterprises-site/issues/48) The Reading Room (Library)

## Dependencies on existing issues

- [#8](https://github.com/threshi-art/infinity-enterprises-site/issues/8) must land first because it is shared CSS.
- [#9](https://github.com/threshi-art/infinity-enterprises-site/issues/9) (mobile header overflow), [#11](https://github.com/threshi-art/infinity-enterprises-site/issues/11) and [#18](https://github.com/threshi-art/infinity-enterprises-site/issues/18) (contrast) and [#17](https://github.com/threshi-art/infinity-enterprises-site/issues/17) (keyboard and dialog gaps) overlap with the shell and the accessibility gate.
- [#10](https://github.com/threshi-art/infinity-enterprises-site/issues/10) (broken outside feed) blocks [#38](https://github.com/threshi-art/infinity-enterprises-site/issues/38) and [#49](https://github.com/threshi-art/infinity-enterprises-site/issues/49).
- [#13](https://github.com/threshi-art/infinity-enterprises-site/issues/13) (cover story and issue numbering) needs an owner decision before the homepage cover slot is filled.

## Rules for every sub-issue

These come from [#29](https://github.com/threshi-art/infinity-enterprises-site/issues/29):

- Code goes to `studio` through a cloud agent, never directly to `main`. Final review and merge to `main` are done by Codex or Cursor, and live publication is a separate Codex step. Other contributors leave review findings but do not declare work accepted.
- WCAG 2.2 AA is the floor. Sound stays off until the visitor turns it on. A calm version exists for reduced motion.
- No live payments, no real prices, and no invented quotes or reviews. Any market numbers or headlines in mocks are labeled sample data.
- Media must be original or CC0, with the source recorded.

## Open decisions

These are not decided yet. Each one waits on the owner (from [#29](https://github.com/threshi-art/infinity-enterprises-site/issues/29), [#49](https://github.com/threshi-art/infinity-enterprises-site/issues/49) and [#50](https://github.com/threshi-art/infinity-enterprises-site/issues/50)):

- Go or changes on the three-room mock in [#35](https://github.com/threshi-art/infinity-enterprises-site/issues/35). Not decided yet.
- Tavola subsections, for example Recipes, Restaurants and Wine, or a single feed. Not decided yet.
- Menu label: "Sport" or "Sport (Forge & Flow)". Not decided yet.
- Whether OSINT & Tradecraft sits under The Daily Desk or The Reading Room. Not decided yet.
- The homepage cover story ([#13](https://github.com/threshi-art/infinity-enterprises-site/issues/13)). Not decided yet.
- The crest founding year. MMXXVI is a placeholder. Not decided yet.
- The market-data source for [#38](https://github.com/threshi-art/infinity-enterprises-site/issues/38), which needs a license. Not decided yet.
- Which newsletters go in Substack Picks, and who writes the feed summaries ([#49](https://github.com/threshi-art/infinity-enterprises-site/issues/49)). Not decided yet.
- Who approves Pets gallery submissions, and where the photos are stored ([#50](https://github.com/threshi-art/infinity-enterprises-site/issues/50)). Not decided yet.

## Done means

The tracker is complete when every sub-issue is closed against its own acceptance criteria with evidence in its pull request, the owner approved the [#35](https://github.com/threshi-art/infinity-enterprises-site/issues/35) mock before any room build started, the [#37](https://github.com/threshi-art/infinity-enterprises-site/issues/37) gate passes for every room, `npm ci` and `npm run build` pass on `studio` at the release commit, and Codex or Cursor has done the final review and merge to `main`. Live publication is a separate Codex step (from [#29](https://github.com/threshi-art/infinity-enterprises-site/issues/29)).