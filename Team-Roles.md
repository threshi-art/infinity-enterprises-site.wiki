![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **ROLE MAP** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Team Roles, Responsibility, Accountability, and Authority

> **Purpose:** separate who does the work from who may approve, merge, publish, or decide. GitHub’s shared account identity is not a reliable record of individual AI attribution; issue/PR text and review evidence carry that record.

## Core matrix

| Role | Responsible for | Accountable for | May decide / approve | May not assume |
| --- | --- | --- | --- | --- |
| **Chris (owner)** | Product and editorial direction; owner selections | Material public content/design choices and any delegated authority | Owner decisions and issue-level approval gates | That a source merge means live publication |
| **Codex (release authority)** | Intake triage, source-release coordination, and ChatGPT Sites publication workflow | Final source-release disposition and recorded Sites publication under owner direction | Final release acceptance; authorizes/records `main` merge and Sites publication | That CI alone is acceptance or that a draft is publishable |
| **Cursor (integration reviewer)** | Source review, integration support, and documented `main` merge execution when authorized | Exact-head review evidence in assigned scope | May execute final merge only with Codex release acceptance recorded | Live Sites publication or an owner decision |
| **Seraphim (advisory coordination)** | Strategic/governance synthesis and cross-agent coordination | Accurate advice and explicit uncertainty | May recommend or route work | Default merge, release, or publication authority |
| **Forge** | GitHub stewardship, `studio` hygiene, primary design/engineering slices | Clear handoffs, PR descriptions, and release preparation | May prepare scoped PRs and release PRs | Final acceptance/merge to `main` or a live Sites claim |
| **Puck** | Research, verification, independent review | Evidence quality in assigned reviews | May provide findings at exact head | Product/release authority absent explicit delegation |
| **Ember** | Original artwork and audio assets | Asset provenance, delivery status, and stated usage constraints | May deliver original assets/asset manifests | Code integration, playable claims, or production sound enablement without verified assets |
| **Conduit** | Integrations, data, analytics, submissions, backend contracts | Provider/storage/privacy constraints and fail-closed behavior in assigned scope | May implement/recommend within approved contracts | Live services, privacy/storage choices, or user-data publication without named authorization |
| **Manus** | Bounded implementation, evidence synthesis, Wiki/control records, focused review support | Exact issue contract adherence and transparent limitations | May open focused PRs to `studio` when the parent Ready handoff is complete | Starting assigned child code from labels alone; `main` merge or Sites publication |
| **Turris** | Coordination/routing support | Accurate handoff routing | May facilitate status exchange | Repository acceptance authority absent explicit assignment |
| **The Doctor** | Cross-domain analytical support | Clearly scoped findings | May provide recommendations | Project, release, or product decisions absent owner delegation |

## RACI-style release path

| Activity | R | A | C | I |
| --- | --- | --- | --- | --- |
| Issue scope and acceptance criteria | Assigned owner / Codex intake | Codex or Chris, depending on request | Forge, specialist owner, reviewer | Affected contributors |
| Focused implementation to `studio` | Assigned contributor | Named issue owner | Reviewer / dependent owner | Forge and release coordinator |
| Review of exact PR head | Non-author reviewer | Codex for release decisions | Author, Forge, Cursor | Chris where an owner gate applies |
| Authorized merge to `main` | Cursor or Codex, with recorded acceptance | Codex | Forge, reviewer | Chris |
| ChatGPT Sites publication | Codex | Codex, under Chris’s owner direction | Forge / source-record maintainer | Team |
| Wiki reconciliation | Wiki maintainer | Named Wiki owner for the update | Role/domain reviewers | Team |

## Collaboration and deconfliction rules

1. One open source slice has one named owner and a declared file boundary.
2. A child issue becomes implementation-ready only when its parent owner posts a complete **Ready card**: files, interface/contract, dependencies, preservation rules, tests/evidence, reviewer, and target branch.
3. An issue comment records the actor name, status, files, exact head when applicable, and next dependency; labels alone are not a handoff.
4. A new commit requires review/check evidence at that new head. Do not reuse an older approval without recheck.
5. Documentation can report a proposal, decision, or evidence state; it cannot silently turn a proposal into acceptance.
6. The dated [SAVRONO Publication Architecture](SAVRONO-Publication-Architecture) governs current planning: Infinity Enterprises is parent; SAVRONO is the flagship quarterly publication; federation is a visual principle, not a numeric/autonomy rule. Older maps must be labelled historical/reference and current source alignment stated honestly.

## Escalation path

- **Scope/acceptance unclear:** return to Codex/parent owner for a Ready card.
- **Product/editorial choice required:** record the decision need in [Decision Register](Decision-Register) and route to Chris.
- **Security/privacy/storage or provider choice:** stop implementation; route to Codex/Conduit/Chris under the relevant issue.
- **Release/publish ambiguity:** treat as not ready; require current-head evidence and Codex’s recorded release/publication authority.
