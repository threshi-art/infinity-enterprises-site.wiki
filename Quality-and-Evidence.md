# Quality and Evidence

This page describes the required checks, the accessibility baseline, the review rules, and what counts as objective evidence.

## CI checks

Two workflows run on every push to `studio` and every pull request to `main` or `studio`. Both are in [.github/workflows/](https://github.com/threshi-art/infinity-enterprises-site/tree/studio/.github/workflows).

### Build (CI)

From [.github/workflows/ci.yml](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/.github/workflows/ci.yml):

- Checks out the code
- Sets up Node.js LTS with npm cache
- Runs `npm ci` (clean install)
- Runs `npm run build` (generates `dist/server/index.js`)
- Runs `npm test`
- Verifies `dist/server/index.js` exists and is not empty
- Fails if `dist/` or `.env` files are tracked in git (see AGENTS.md)

The only package scripts are `build` (`node build.mjs`) and `db:generate` (`drizzle-kit generate`).

### Accessibility and Performance (A11y gate, report-only)

From [.github/workflows/a11y.yml](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/.github/workflows/a11y.yml):

- Checks out the code
- Sets up Node.js LTS with npm cache
- Runs `npm ci` and `npm run build`
- Installs Playwright Chromium
- Runs `node tools/a11y-gate.mjs`
- Uploads `a11y-report.json` and `a11y-report.md` as artifacts
- The check is `continue-on-error: true`, so it reports but does not block merges

The gate tests 47 routes at two viewports (1440x900 and 390x844) using Playwright and axe-core. It measures accessibility violations, page weight, CLS, and contrast over images and gradients.

## Accessibility baseline

From [docs/a11y/BASELINE.md](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/docs/a11y/BASELINE.md), recorded at commit 878861fd3b4b0bf2ede17fcafad3da852f8e0838 on 2026-09-28:

**Before fixes:** 220 serious color-contrast violations at commit 00c8b74.  
**After fixes:** 0 serious violations.

### Current state

- **Routes tested:** 47
- **Viewports:** 1440x900, 390x844
- **Critical violations:** 0
- **Serious violations:** 0
- **Moderate violations:** 0
- **Minor violations:** 0
- **Maximum CLS:** 0.000 across all routes and viewports
- **Reduced motion compliance:** No animations continued running with `prefers-reduced-motion: reduce` enabled

### Pages over 1 MB budget

Nine routes exceed the 1 MB transferred budget on first load with sound off:

- `/` at 1440x900: 1278 KB
- `/development` at both viewports: 1091 KB
- `/development/atlas` at both viewports: 1479 KB
- `/enigmas` at 1440x900: 1086 KB
- `/ether` at both viewports: 1080 KB
- `/form` at both viewports: 1267 KB
- `/foundation` at both viewports: 1001 KB
- `/issues` at both viewports: 1269 KB (1440x900) and 1123 KB (390x844)

### Measured contrast over images

The gate automatically measures text over images, gradients, and overlapping backgrounds. 432 pass, 9 fail, 72 could not measure.

**Failures** (9 total):

- 4 on `/ether` [1440x900]: "Play this movement ↗" buttons over scene backgrounds (contrast ratio 1.09–1.1 vs threshold 4.5)
- 2 on `/food` [390x844]: hub meta and "Explore the departments ↓" link (contrast ratio 1.16–3.44 vs threshold 4.5)
- 1 on `/motor` [390x844]: feature copy text (contrast ratio 1.35 vs threshold 4.5)
- 2 on `/music` [390x844]: hub meta and "Enter the Ether Room ↗" link (contrast ratio 1.16–3.47 vs threshold 4.5)

These are tracked for future fixes.

## WCAG AA floor

WCAG 2.2 AA is the minimum for every page and every room. In practice:

- **Contrast:** Every text and background pair passes AA, including text over covers and textures. AA requires 4.5:1 for normal text and 3.0:1 for large text (≥24px or ≥18.66px @ 700+).
- **Focus states:** A visible focus ring everywhere, a skip link, and a keyboard path through the menu, a room and an article.
- **Alt text:** Meaningful images carry alt text. Color is never the only signal.
- **Reduced motion:** `prefers-reduced-motion` removes movement, and doors (transitions) become a short cross-fade or nothing.
- **Sound:** Nothing plays until the visitor turns sound on.

## Review rule

From [AGENTS.md](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/AGENTS.md):

- A PR may be merged into `studio` only when every required check is green on the exact head commit, and the latest non-author review covers that exact commit with no open blocker or major findings.
- If the review has any, the author fixes them on the same branch and the reviewer re-checks at the new head. A new push means a new review is needed.
- After the merge conditions are met, the author's cloud agent merges into `studio` with a normal merge commit (no squash on `studio`, so release slices keep their history).
- The merge comment links the review comment it relied on and names the head commit that was built.
- Minor findings may be deferred when the merge comment lists them.
- Puck is the default reviewer. Forge reviews Ember's and Conduit's code PRs and all art PRs.

## What counts as objective evidence

From the issue and PR templates:

- Exact head SHA
- CI build results with run links
- Pages and viewports checked
- Screenshots at stated widths (typically 1440px and 390px)
- Console output or measurements
- Note on what each item proves
- Remove passwords and visitor data before attaching

Evidence must be at the exact head commit. Never describe a check you did not run as passing.
