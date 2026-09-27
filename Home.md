# Infinity Enterprises site wiki

Welcome. This wiki explains how the Infinity Enterprises website is built, reviewed and published, and what the current redesign involves. It is a guide for contributors. The repository files are the source of truth, and this wiki links to them for every rule.

## What the site is

The site is **The September Issue**, a cinematic editorial publication from Infinity Enterprises covering web design, e-commerce and lifestyle. You can read the live site at https://infinity-enterprises.infinity-ent-8507.chatgpt.site/.

The site runs as a Worker on ChatGPT Sites. Its pages, styles, scripts, editorial catalogs and illustrations live in `src/`, and `build.mjs` produces the Worker at `dist/server/index.js` (from [README.md](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/README.md)).

This GitHub repository is a source mirror. A GitHub commit does not publish the live site. See [Release Process](Release-Process) for how a change actually goes live.

## Where things stand

- The SOVRANO v1 redesign is planned in the tracker issue [#29](https://github.com/threshi-art/infinity-enterprises-site/issues/29) and its 21 sub-issues. No redesign code has been written yet, and nothing from the redesign is live.
- The design pack in `design/sovrano-v1/` is reference material only. It is not approved design and is not part of the build (from [design/sovrano-v1/README.md](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/design/sovrano-v1/README.md)).
- The homepage cover story is not decided yet (see [#13](https://github.com/threshi-art/infinity-enterprises-site/issues/13)).

## Start here

1. Read [How We Work](How-We-Work) for branches, issues, pull requests and checks.
2. Read [Redesign Plan](Redesign-Plan) and [Design System](Design-System) before touching any page layout.
3. Check [Ownership](Ownership) to see who owns what, and leave a comment on an issue before you start work on it.
4. Read [Release Process](Release-Process) to understand what happens after your work lands on `studio`.

The full contributor rules are in [AGENTS.md](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/AGENTS.md). Read it before your first change.

## License

All rights reserved. Copyright (c) 2026 Infinity Enterprises. The code is published for reference only and is not open source. No one may copy, modify, distribute or republish any part of it without prior written permission from Infinity Enterprises (from [LICENSE](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/LICENSE)).

_Last checked against the `studio` branch on 27 September 2026._