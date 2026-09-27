# Ownership

This page lists who owns what. Owners come from the issue bodies and their `owner:` labels. Labels are suggested owners and may be reassigned. Always check the issue itself for the latest handoff comment.

## Roles

These come from [AGENTS.md](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/AGENTS.md) and the redesign issues.

- **The owner (@threshi-art)** makes product and editorial decisions, such as approving the [#35](https://github.com/threshi-art/infinity-enterprises-site/issues/35) mock and choosing the cover story.
- **Codex** triages requests, writes scope and acceptance criteria, assigns work, reviews and merges releases, and publishes the live site.
- **Cursor** can give final review, acceptance and merge into `main`, alongside Codex.
- **Forge** is the GitHub steward. Forge maintains issues, handoffs, pull request descriptions and `studio` health, and may prepare release pull requests. Forge also builds most of the redesign.
- **Ember** makes art and sound assets and does not edit code (from comments on [#33](https://github.com/threshi-art/infinity-enterprises-site/issues/33) and [#34](https://github.com/threshi-art/infinity-enterprises-site/issues/34)).
- **Conduit** owns outside feeds, live data and reader submissions.

## Redesign issues

| Issue | What | Owner | Blocked by or waiting on |
|---|---|---|---|
| [#29](https://github.com/threshi-art/infinity-enterprises-site/issues/29) | Redesign tracker | Forge | Owner decision on #35 |
| [#30](https://github.com/threshi-art/infinity-enterprises-site/issues/30) | Shared shell: masthead, menu, footer | Forge | [#8](https://github.com/threshi-art/infinity-enterprises-site/issues/8) first |
| [#31](https://github.com/threshi-art/infinity-enterprises-site/issues/31) | Room system | Forge | Blocks the room issues |
| [#32](https://github.com/threshi-art/infinity-enterprises-site/issues/32) | Doors (transitions) | Forge | #31 |
| [#33](https://github.com/threshi-art/infinity-enterprises-site/issues/33) | Room sound | Ember (assets), Forge (player) | Ember is starting with Music, Tech and Tavola |
| [#34](https://github.com/threshi-art/infinity-enterprises-site/issues/34) | Room art: covers and textures | Ember | Final crops wait on slot sizes from the locked layout |
| [#35](https://github.com/threshi-art/infinity-enterprises-site/issues/35) | Mock review: Music, Tech, Tavola | Forge; approval by the owner | The owner's go |
| [#36](https://github.com/threshi-art/infinity-enterprises-site/issues/36) | Homepage | Forge | #30, and [#13](https://github.com/threshi-art/infinity-enterprises-site/issues/13) for the cover story |
| [#37](https://github.com/threshi-art/infinity-enterprises-site/issues/37) | Accessibility and performance gate | Forge | None listed |
| [#38](https://github.com/threshi-art/infinity-enterprises-site/issues/38) | Live data: ticker and Mercati numbers | Conduit (feeds), Forge (display) | [#10](https://github.com/threshi-art/infinity-enterprises-site/issues/10), and a market-data source that needs a license |
| [#39](https://github.com/threshi-art/infinity-enterprises-site/issues/39) | Room: The Daily Desk | Forge | #31, #37 |
| [#40](https://github.com/threshi-art/infinity-enterprises-site/issues/40) | Room: Mercati | Forge (display), Conduit (data via #38) | #31, #37 |
| [#41](https://github.com/threshi-art/infinity-enterprises-site/issues/41) | Room: Cultura | Forge | #31, #37 |
| [#42](https://github.com/threshi-art/infinity-enterprises-site/issues/42) | Sub-room: Music | Forge | #35 approval |
| [#43](https://github.com/threshi-art/infinity-enterprises-site/issues/43) | Room: Motore | Forge | #31, #37 |
| [#44](https://github.com/threshi-art/infinity-enterprises-site/issues/44) | Room: Tempo Libero | Forge | #31, #37 |
| [#45](https://github.com/threshi-art/infinity-enterprises-site/issues/45) | Room: Tavola | Forge | #35 approval and the subsection decision |
| [#46](https://github.com/threshi-art/infinity-enterprises-site/issues/46) | Room: Sport | Forge | #31, #37 |
| [#47](https://github.com/threshi-art/infinity-enterprises-site/issues/47) | Room: Tech | Forge | #35 approval |
| [#48](https://github.com/threshi-art/infinity-enterprises-site/issues/48) | Room: The Reading Room | Forge | #31, #37 |
| [#49](https://github.com/threshi-art/infinity-enterprises-site/issues/49) | Outside feeds: market news and Substack Picks | Conduit (feeds), Forge (display) | [#10](https://github.com/threshi-art/infinity-enterprises-site/issues/10) and two owner decisions |
| [#50](https://github.com/threshi-art/infinity-enterprises-site/issues/50) | Pets gallery submissions | Conduit (upload, storage, review queue), Forge (display) | Two owner decisions: who approves, and where photos are stored |

For [#49](https://github.com/threshi-art/infinity-enterprises-site/issues/49) and [#50](https://github.com/threshi-art/infinity-enterprises-site/issues/50), Codex or Cursor reviews and accepts the work (from the issue bodies).

## Other open issues

These come from the `owner:` labels on open issues, checked on 27 September 2026.

- **Forge**: [#8](https://github.com/threshi-art/infinity-enterprises-site/issues/8) base styles, [#9](https://github.com/threshi-art/infinity-enterprises-site/issues/9) mobile header overflow, [#10](https://github.com/threshi-art/infinity-enterprises-site/issues/10) Daily Desk outside feed, [#11](https://github.com/threshi-art/infinity-enterprises-site/issues/11) header and footer contrast, [#16](https://github.com/threshi-art/infinity-enterprises-site/issues/16) image weight, [#17](https://github.com/threshi-art/infinity-enterprises-site/issues/17) keyboard and dialog gaps, [#18](https://github.com/threshi-art/infinity-enterprises-site/issues/18) small label contrast, [#19](https://github.com/threshi-art/infinity-enterprises-site/issues/19) 404 page and favicon, [#22](https://github.com/threshi-art/infinity-enterprises-site/issues/22) review pass tracker.
- **Codex**: [#12](https://github.com/threshi-art/infinity-enterprises-site/issues/12) staff sign-in hardening, [#14](https://github.com/threshi-art/infinity-enterprises-site/issues/14) newsletter double opt-in, [#15](https://github.com/threshi-art/infinity-enterprises-site/issues/15) security headers, [#21](https://github.com/threshi-art/infinity-enterprises-site/issues/21) release traceability. [#26](https://github.com/threshi-art/infinity-enterprises-site/issues/26) (evidence-based issue and PR records) names Codex as owner in its body.
- **The owner**: [#13](https://github.com/threshi-art/infinity-enterprises-site/issues/13) cover story and issue numbering, [#20](https://github.com/threshi-art/infinity-enterprises-site/issues/20) Substack placeholder link.

Draft pull request [#27](https://github.com/threshi-art/infinity-enterprises-site/pull/27) carries the design pack, the evidence-record templates and the license notice. It is waiting on review by Codex or Cursor.

## Changing hands

When ownership changes, leave a handoff comment on the issue. Say who owns it now, what is complete, what remains, what is blocking it and the next action. Before editing files that someone else is working on, coordinate in the issue first (from AGENTS.md).