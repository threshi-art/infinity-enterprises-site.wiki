# Design System

This page summarizes the SOVRANO v1 design decisions recorded in [design/sovrano-v1/README.md](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/design/sovrano-v1/README.md) and in the redesign issues. The design pack in [design/sovrano-v1/](https://github.com/threshi-art/infinity-enterprises-site/tree/studio/design/sovrano-v1) is **reference only, not approved design**. Nothing in it is live, and it is not part of the production build. Placeholder copy is used throughout.

## Name and masthead

- The name is SOVRANO INFINITUM. The second word can change per section, for example SOVRANO Motore or SOVRANO Moda (from the design pack README).
- The homepage masthead reads **SOVRANO Infinitum**, using Ember's ivory and champagne wordmark from `masthead/`. There is no oxblood on the navy homepage (from the design pack README).

## Homepage

The homepage keeps the current Nocturne design. Only the masthead and the menu change (from the design pack README and [#36](https://github.com/threshi-art/infinity-enterprises-site/issues/36)).

- Navy #0c1a2a, cream #f4f1eb and rust #c77c55.
- A big serif cover story beside a full-height image.
- The sound toggle and the section bar.
- The chosen mock is `forge-web-mocks/pages/home-nocturne.png`.
- The cover story is not decided yet. The cover slot stays a placeholder until [#13](https://github.com/threshi-art/infinity-enterprises-site/issues/13) is decided.

Homepage highlights will be queries on the story data, not hand-placed copies. The cover is the latest `current-issue` story, the Editor's Pick row is `editors-pick`, and the section rail is the latest `featured` story per section (from [#36](https://github.com/threshi-art/infinity-enterprises-site/issues/36)). The story data shape is:

```
{ section, subsection?, tags: [editors-pick, featured, current-issue], hero, dek, author, date }
```

## Navigation

The top menu has nine sections, in this order (from the design pack README and [#30](https://github.com/threshi-art/infinity-enterprises-site/issues/30)):

1. The Daily Desk
2. Mercati
3. Cultura
4. Motore
5. Tempo Libero
6. Tavola
7. Sport
8. Tech
9. The Reading Room

Whether the menu says "Sport" or "Sport (Forge & Flow)" is not decided yet.

The footer holds House of SOVRANO, Infinity Enterprises (About and In Development), Shop (test mode only) and the newsletter, The Letter (from the design pack README).

## One house, ten rooms

Each section page gets its own room theme. Every room shares the masthead, the fonts (Bodoni Moda, Playfair Display and Inter Tight), the hairline rule, the grid and the focus ring (from the design pack README). The redesign goes further than color: each room will also have its own type, layout, motion, sound, texture and door (transition), defined in the room system in [#31](https://github.com/threshi-art/infinity-enterprises-site/issues/31).

| Theme | Page | Background | Ink | Accent | Room issue |
|---|---|---|---|---|---|
| Maison | House of SOVRANO | #3a1015 | #f3ece0 | #cdb27a | none yet |
| Nocturne | The Daily Desk | #0c1a2a | #f4f1eb | #c77c55 | [#39](https://github.com/threshi-art/infinity-enterprises-site/issues/39) |
| Ledger | Mercati | #0f2620 | #f1ece0 | #cdb27a | [#40](https://github.com/threshi-art/infinity-enterprises-site/issues/40) |
| Atelier | Cultura | #f4f1eb | #1b1216 | #8a2a30 | [#41](https://github.com/threshi-art/infinity-enterprises-site/issues/41) |
| Paddock | Motore | #121316 | #f3ece0 | #cdb27a | [#43](https://github.com/threshi-art/infinity-enterprises-site/issues/43) |
| Riviera | Tempo Libero | #eef2f1 | #10262b | #0f5663 | [#44](https://github.com/threshi-art/infinity-enterprises-site/issues/44) |
| Trattoria | Tavola | #f6ece0 | #2a1a12 | #8a3f1c | [#45](https://github.com/threshi-art/infinity-enterprises-site/issues/45) |
| Arena | Sport | #181b20 | #f2f0ea | #e2b93b | [#46](https://github.com/threshi-art/infinity-enterprises-site/issues/46) |
| Circuit | Tech | #0d0f13 | #e8ecef | #7fcfe0 | [#47](https://github.com/threshi-art/infinity-enterprises-site/issues/47) |
| Library | The Reading Room | #17121b | #ebe3d5 | #cdb27a | [#48](https://github.com/threshi-art/infinity-enterprises-site/issues/48) |

Music is a sub-room of Cultura with its own look, tracked in [#42](https://github.com/threshi-art/infinity-enterprises-site/issues/42). Its exact colors are chosen in the [#35](https://github.com/threshi-art/infinity-enterprises-site/issues/35) mock review. The mock of all ten themes is `forge-web-mocks/pages/vibes.png`.

Two color rules from the design pack README:

- Paddock race red #d4202a is for lines and shapes only (3.6:1), never text.
- Never put rust text on cream (2.9:1).

## Accessibility floor

WCAG 2.2 AA is the minimum for every page and every room (from [#29](https://github.com/threshi-art/infinity-enterprises-site/issues/29) and [#37](https://github.com/threshi-art/infinity-enterprises-site/issues/37)). In practice this means:

- **Contrast**: every text and background pair passes AA, including text over covers and textures.
- **Focus states**: a visible focus ring everywhere, a skip link, and a keyboard path through the menu, a room and an article.
- **Alt text**: meaningful images carry alt text. Color is never the only signal; for example, Mercati up and down numbers carry a sign and an arrow.
- **Reduced motion**: `prefers-reduced-motion` removes movement, and doors become a short cross-fade or nothing.
- **Sound**: nothing plays until the visitor turns sound on.

The [#37](https://github.com/threshi-art/infinity-enterprises-site/issues/37) gate also sets a budget of under 1 MB transferred on first load per room page with sound off, and no layout shift from textures or fonts.

## Imagery and fonts

- All imagery in the design pack is AI-generated illustration made by Ember. It does not show real people or models, and it must never be captioned as real models, clients or staff (from [ASSETS.md](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/design/sovrano-v1/ASSETS.md)).
- The images are 1024x576 or 1280x720 and need upscaling before any full-bleed use (from the design pack README).
- Bodoni Moda is from Google Fonts under the SIL Open Font License 1.1 (from ASSETS.md). New fonts must be self-hosted or from a permissive source, with licenses noted (from [#31](https://github.com/threshi-art/infinity-enterprises-site/issues/31)).
- The crest year MMXXVI is a placeholder.

## Content rules

From the design pack README and the room issues:

- Outside market news is shown as a link, our own summary and a credit to the source. We never copy article text or images.
- Every Mercati page carries "Not investment advice." Every figure is either live from a licensed source or labeled "Sample data."
- Pets gallery photos need the owner's consent and AI-edit labels, and never show owner names or locations.
- Gossip only when sourced.
- The Journal must not claim to be peer-reviewed.
- Ads use no real brand logos, names or signature brand colors.

## What is in the design pack

The folder [design/sovrano-v1/](https://github.com/threshi-art/infinity-enterprises-site/tree/studio/design/sovrano-v1) contains:

- `README.md` (decisions) and `ASSETS.md` (Ember's asset manifest)
- `forge-web-mocks/pages/`: page mocks, including `home-nocturne` (the chosen homepage), an earlier `home`, `vibes` (the ten themes) and the House of SOVRANO mocks `hq`, `hq-phone` and `hq-board`
- `forge-web-mocks/ads/`: ad and social format mocks
- `forge-web-mocks/shorts/`: a 9x16 reveal short and its source
- `sovrano-crest/`: crest, badges and favicons
- `masthead/`: the SOVRANO Infinitum wordmark and crest lockup
- `editorial-art/`: editorial illustrations and one cover per section in `covers/`
- `logo-drafts/`: earlier wordmark explorations, not for shipping
- `ia/sitemap-v1.md`: the draft sitemap

Keep the folder layout intact so the HTML mocks can find their images. The generator scripts are kept for reference only.