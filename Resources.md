![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **SOURCE SHELF** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Resources

## Primary project sources

| Resource | Purpose |
| --- | --- |
| [Repository](https://github.com/threshi-art/infinity-enterprises-site) | Source mirror, issues, pull requests, Actions, and review records |
| [AGENTS.md](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/AGENTS.md) | Current contributor, branch, review, release, and publication guidance |
| [README.md](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/README.md) | Product summary, local build instructions, server features, and publishing boundary |
| [site-source.json](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/site-source.json) | Recorded Sites source/version record; reconcile before relying on it as provenance |
| [Open issues](https://github.com/threshi-art/infinity-enterprises-site/issues) | Canonical work items and current handoffs |
| [Open pull requests](https://github.com/threshi-art/infinity-enterprises-site/pulls) | Integration/review queue |
| [GitHub Actions](https://github.com/threshi-art/infinity-enterprises-site/actions) | Workflow runs and report artifacts |
| [Live site](https://infinity-enterprises.infinity-ent-8507.chatgpt.site/) | Public observation surface—not source-of-truth for unverified build provenance |

## Change-control templates

| Resource | Use |
| --- | --- |
| [Bug report template](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/.github/ISSUE_TEMPLATE/bug_report.md) | Problem Report / defect intake |
| [Feature request template](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/.github/ISSUE_TEMPLATE/feature_request.md) | Feature/problem intake |
| [Pull request template](https://github.com/threshi-art/infinity-enterprises-site/blob/studio/.github/PULL_REQUEST_TEMPLATE.md) | Focused Change Package evidence and reviewer handoff |
| [Change Log and Records](Change-Log-and-Records) | Wiki-side PR → CR → CN traceability convention |

## Quality and engineering references

- [WCAG 2.2 Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/)
- [GitHub Actions documentation](https://docs.github.com/actions)
- [GitHub rulesets documentation](https://docs.github.com/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)
- [GitHub issue labels and milestones](https://docs.github.com/issues/using-labels-and-milestones-to-track-work/managing-labels)
- [GitHub task lists and sub-issues](https://docs.github.com/issues/tracking-your-work-with-issues/about-tasklists)

## Repository tools documented by source

- `npm ci`, `npm run build`, and `npm test`
- `.github/workflows/ci.yml` and `.github/workflows/a11y.yml`
- `tools/a11y-gate.mjs`
- `tools/take-screenshots.mjs`
- `scripts/suspect-days.mjs`
- A restricted local sync helper exists in source, but this Wiki deliberately does not reproduce its machine, installation, storage, or operation details.

See [Automation and Operations Register](Automation-and-Operations-Register) for verified behavior, triggers, and boundaries.
