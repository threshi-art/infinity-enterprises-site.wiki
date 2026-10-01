![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **OPERATING MODEL** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# How We Work

> **Working name:** SAVRONO is a working name pending trademark clearance. See [Risk-Register](Risk-Register) R-16 and [Decision-Register](Decision-Register).

This page is the compact operating agreement. Repository files, the linked issue/PR record, and the current [Status Dashboard](Status-Dashboard) remain authoritative over any historical Wiki wording.

## The working sequence

1. **Intake:** Chris/Codex routes a request; the issue states problem, scope, acceptance criteria, known/unknown root cause, evidence, and owner.
2. **Handoff:** the owner declares exact files/interface/dependencies/preservation rules/tests/reviewer. A child feature without this Ready card is blocked.
3. **Implementation:** one focused slice, separate local checkout, current `studio` awareness, no force-push/reset/unsafe cleanup.
4. **Evidence:** run clean build and relevant tests; collect phone/desktop and accessibility evidence when visual; state limitations truthfully.
5. **Review:** a non-author checks the exact head; a new push needs a new check/review.
6. **Integration:** work reaches `studio` through the agreed PR flow; release candidate scope is declared deliberately.
7. **Release:** The principal architect (Codex) provides final `main` acceptance. Echo (deputy solutions architect) may merge when CI passes, an exact-head review is current, no unresolved review comments exist, no conflicts remain, and no open architecture, security, privacy, rights, or owner-decision issue blocks the work. The exact-head sign-off must come from a bot that did not launch, write, or push to the PR, and must quote the full 40-character head SHA. The merge is pinned to that SHA. Codex and Cursor may still merge where assigned.
8. **Publication:** The principal architect (Codex) separately publishes ChatGPT Sites and verifies/reconciles source provenance.

## Collaboration rules

- Use `owner:` and `status:` labels as routing aids, not as complete contracts.
- A comment names the actor, current status, expected files, dependencies, and next action.
- Preserve source pages, assets, and history unless the scoped issue says otherwise.
- Do not take work merely because it is unassigned, labelled, or adjacent to an assigned issue.
- Record a decision as a decision, a proposal as a proposal, and an observed result as evidence.
- Use the authoritative [SAVRONO Publication Architecture](SAVRONO-Publication-Architecture) in new public-navigation planning. The former fixed ten-section map, fourteen-entry source model, and literal ten-world count are historical/reference material; no runtime/navigation work follows from this Wiki control record alone.

## Essential links

- [Team Roles](Team-Roles)
- [Workstream Ownership](Workstream-Ownership)
- [SAVRONO Publication Architecture](SAVRONO-Publication-Architecture)
- [Operating Rhythm](Operating-Rhythm)
- [Detailed Action Plan](Detailed-Action-Plan)
- [Quality and Evidence](Quality-and-Evidence)
- [Release and Production Readiness](Release-and-Production-Readiness)
- [Change Log and Records](Change-Log-and-Records)
