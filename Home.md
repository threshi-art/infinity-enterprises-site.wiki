# Infinity Enterprises Site Wiki

Welcome. This wiki explains how the Infinity Enterprises website is built, reviewed and published. It is a guide for contributors and records the current state of work in the repository. The repository files are the source of truth, and this wiki links to them for every rule.

## What the site is

**The September Issue** is a cinematic editorial publication from Infinity Enterprises covering web design, e-commerce and lifestyle. The site is live at https://infinity-enterprises.infinity-ent-8507.chatgpt.site/.

The site runs as a Worker on ChatGPT Sites. Its pages, styles, scripts, editorial catalogs and illustrations live in `src/`, and `build.mjs` produces the Worker at `dist/server/index.js`. This GitHub repository is a source mirror. A GitHub commit does not publish the live site.

## Start here

| Page | Purpose |
|------|---------|
| [Status Dashboard](Status-Dashboard) | Snapshot of open PRs, issues and checks at the last refresh |
| [Team Roles](Team-Roles) | Contributors and their lanes; assigning work |
| [Open Decisions](Open-Decisions) | Decisions waiting on Chris |
| [Quality and Evidence](Quality-and-Evidence) | CI checks, accessibility baseline, review rules |
| [Parking Lot](Parking-Lot) | Ideas that are not yet an issue or PR |
| [Resources](Resources) | Links to repository guides and standards |
| [Design System](Design-System) | SOVRANO v1 design decisions |
| [How We Work](How-We-Work) | Branches, issues, pull requests and checks |
| [Redesign Plan](Redesign-Plan) | SOVRANO v1 build tracker and status |
| [Ownership](Ownership) | Roles and who owns each issue |
| [Release Process](Release-Process) | How changes reach `main` and the live site |

## The publication flow

```mermaid
graph TB
    A[Chris suggests a change] --> B[Issue is written with scope and acceptance criteria]
    B --> C[Owner label applied]
    C --> D[Work lands on studio through a PR]
    D --> E[Non-author agent reviews at exact head]
    E --> F{Review passes?}
    F -->|No| D
    F -->|Yes| G[Codex carries release PR to main]
    G --> H[Codex or Cursor reviews and merges]
    H --> I[Codex publishes live Site]
    I --> J[Codex syncs OneDrive]
    J --> K[Mirror update recorded in site-source.json]
```

## Operating surfaces

| Surface | What it shows |
|---------|---------------|
| [Issues + labels](https://github.com/threshi-art/infinity-enterprises-site/issues) | The assignment board |
| Saved label searches | [status:in-progress](https://github.com/threshi-art/infinity-enterprises-site/issues?q=is%3Aopen+label%3A%22status%3Ain-progress%22), [status:needs-review](https://github.com/threshi-art/infinity-enterprises-site/issues?q=is%3Aopen+label%3A%22status%3Aneeds-review%22) |
| [Pull requests](https://github.com/threshi-art/infinity-enterprises-site/pulls) | Code review and merge queue |
| [Actions](https://github.com/threshi-art/infinity-enterprises-site/actions) | Build and Accessibility and Performance checks |
| [site-source.json](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/site-source.json) | Recorded live version |

## Evidence boundary

What counts as proof and what does not:

- A GitHub commit is not a live deployment. The live version is whatever `site-source.json` records after Codex publishes.
- CI green is not visual approval. A green check proves the code builds, not that the design is right.
- No credentials, emails, personal details or private material in the wiki.

## License

All rights reserved. Copyright (c) 2026 Infinity Enterprises. The code is published for reference only and is not open source. No one may copy, modify, distribute or republish any part of it without prior written permission from Infinity Enterprises (from [LICENSE](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/LICENSE)).

---

_Last checked against studio at fcb7a33 on 2026-09-28 01:11 PT_
