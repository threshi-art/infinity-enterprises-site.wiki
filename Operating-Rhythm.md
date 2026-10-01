![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **OPERATING RHYTHM** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Operating Rhythm — SAVRONO quarterly issues, gates, and sprints

> **Working name:** SAVRONO is a working name pending trademark clearance. See [Risk-Register](Risk-Register) R-16 and [Decision-Register](Decision-Register).

> **Owner direction captured 2026-09-30:** Infinity Enterprises does not automate taste. It automates the machinery surrounding taste. The fleet researches, organizes, prepares, assembles, tests, publishes, monitors, and learns. **The Publisher chooses what SAVRONO is.**

![Quarterly issue rhythm: three 30-day production gates leading to launch, followed by three sustaining months that overlap the next issue’s production](assets/quarterly-issue-rhythm.png)

> **Diagram reading:** each issue runs through three 30-day production gates. Each gate contains four seven-day sprints and a fixed two-day closeout. G3’s closeout is the final source/publication-readiness handoff before the intended launch day; source release and ChatGPT Sites publication remain separately controlled. After launch, the issue sustains for three months while the next issue is being built.

## Purpose and boundary

**SAVRONO** is Infinity Enterprises’ **digital-first quarterly publication**. An issue is a recognizable editorial edition: its Cover Story posture, primary visual language, major package, and desk-level journeys remain substantially stable for the quarter. Approved corrections, defects, dynamic data, feeds, operational improvements, and secondary material may still change when the evidence and release rules permit.

This record creates the **publication clock**. It does **not** replace the existing [Project Master Phasing Plan](Project-Master-Phasing-Plan), which remains the separate engineering/source-release clock. It does not enable a scheduled bot, a public calendar, a new route, a contributor relationship, rights clearance, or a ChatGPT Sites publication.

| The publication clock governs | The engineering clock continues to govern |
| --- | --- |
| Editorial intake, curation, source packages, issue selection, production, editorial lock, launch, sustain, and retrospective learning | Source alignment, foundations, interface/Ready cards, focused PRs, integration candidates, `main` release, Sites publication, provenance, and live verification |
| The question: **What should this issue become?** | The question: **Can this source change safely ship and be truthfully evidenced?** |
| Publisher/editorial decision gates | Named repository/release authority gates |

> A green check, a merged PR, a completed gate, and a live publication are four different states. None silently substitutes for another.

## The annual cadence

The intended planning rhythm is **four principal issues per year**. The following dates are an **internal working cadence**, not a public promise or announced publication calendar. A public date only becomes a commitment when Chris records it as an owner decision and the corresponding release path is credible.

| Issue key | Working launch target | Production window | Sustain window | Concurrent next-cycle work |
| --- | --- | --- | --- | --- |
| `I27Q1` | 2027-01-01 | 2026-10-03 to 2026-12-31 | 2027-01-01 to 2027-03-31 | `I27Q2` production |
| `I27Q2` | 2027-04-01 | 2027-01-01 to 2027-03-31 | 2027-04-01 to 2027-06-30 | `I27Q3` production |
| `I27Q3` | 2027-07-01 | 2027-04-02 to 2027-06-30 | 2027-07-01 to 2027-09-30 | `I27Q4` production |
| `I27Q4` | 2027-10-01 | 2027-07-03 to 2027-09-30 | 2027-10-01 to 2027-12-31 | `I28Q1` production, if authorized |

Each production window runs from **T−90 through T−1**, where **T** is the working launch date. Calendar quarters vary between 90, 91, and 92 days, so any calendar slack belongs to the preceding sustain/runway period; it is not a hidden fourth gate or an excuse to extend production. The final two days of G3 are always `G3C`.

### The two-clock model

```text
DEVELOPMENT TRAIN                         PUBLICATION TRAIN

0–7 engineering lifecycle                90-day issue production cycle
source / interfaces / code / QA           G1 intake → G2 shaping → G3 candidate
        │                                         │
        └─────────────── studio / release ───────┘
                                                  │
                                  separate source release + Sites publication
                                                  │
                                            launched issue
                                                  │
                           sustain / learn / correct / selectively refresh
                                                  │
                                      next issue begins in parallel
```

The publication train may request engineering work; it never bypasses the engineering train. A beautiful issue concept still needs a Ready handoff, source boundary, evidence, review, source release, and separately verified Sites publication.

## The 3 × 30 × 4 model

Each issue has three **30-day gates**. Every gate uses four 7-day sprints (28 days) plus two protected closeout days (days 29–30). Those two days are deliberately not “extra sprint time.” They exist to make decisions, record evidence, expose blockers, and either authorize or stop the next gate.

| Gate | Timebox | Work answer | Four weekly sprints | Closeout | Required human decision |
| --- | ---: | --- | --- | --- | --- |
| **G1 — Intake & Raw Material** | 30 days | What is worth considering for this issue? | `S1` Ingest · `S2` Classify · `S3` Enrich · `S4` Editorial triage | `G1C` | Select, defer, redirect, or kill candidate work |
| **G2 — Editorial Shaping** | 30 days | What is the selected work actually going to say, show, and prove? | `S1` Story architecture · `S2` Research & rights · `S3` Treatment & visual direction · `S4` Slate review | `G2C` | Approve, revise, defer, or kill the issue slate and production briefs |
| **G3 — Agentic Production & Candidate** | 30 days | Can the approved work become a credible, reviewable issue candidate? | `S1` Produce · `S2` Integrate · `S3` Verify · `S4` Editorial lock | `G3C` | Accept the candidate, require correction, or hold; source/publication authority remains separate |

### Gate 1 — Intake & Raw Material

| Sprint | Objective | Fleet prepares | Publisher / human checkpoint | Exit artifact |
| --- | --- | --- | --- | --- |
| `G1S1` — Ingest | Capture raw signals without laundering their origin | Links, saved stories, papers, music discoveries, images, public data, pitches, field notes, candidate places, objects, technologies, and source metadata | None required beyond scope/priority correction | Dated intake ledger with original source and status |
| `G1S2` — Classify | Determine the potential editorial home and risk posture | SAVRONO destination or legacy-source-material placement, content mode, source type, freshness, initial claim/right/safety flags, duplication check | Resolve obvious routing conflicts | Candidate map; no claim that work is commissioned or publishable |
| `G1S3` — Enrich | Give promising signals enough context to be judged | Source trail, counterpoint, history, public evidence, alternatives, early visual/audio/rights notes, possible external references | Identify what must be verified or obtained by a human | Research packet with gaps and limits visible |
| `G1S4` — Editorial triage | Turn abundance into a deliberate shortlist | Candidate cards, effort/risk estimate, desk fit, possible format, story question, “why now,” and defer/kill rationale | **Publisher selects, defers, redirects, or kills** | Provisional issue shortlist and next-gate briefs |
| `G1C` — Gate closeout | Record the decision and create clean inputs for G2 | Decision list, unresolved questions, ownership and evidence gaps | Confirm only approved candidates advance | Gate-close memo and G2 entry list |

### Gate 2 — Editorial Shaping

| Sprint | Objective | Fleet prepares | Publisher / human checkpoint | Exit artifact |
| --- | --- | --- | --- | --- |
| `G2S1` — Story architecture | Define the editorial promise before drafting at scale | Thesis/question, angle options, reader promise, SAVRONO desk treatment, source plan, named editor/accountability need | Correct the premise before production begins | Approved working brief or explicit hold |
| `G2S2` — Research & rights | Separate what is known, inferable, desired, and unavailable | Citation/source packet, factual uncertainty, rights/provenance plan, disclosure needs, named-human work needed, external-link rationale, and a per-asset clearance/disposition draft | Decide whether the material has an honest path to publication | Evidence and rights readiness status |
| `G2S3` — Treatment & visual direction | Design the experience appropriate to the desk—not a generic site template | Draft outlines, titles, visual concepts, crop/alt/credit plan, responsive treatment, sound/video conditions, cross-links and “Elsewhere” candidates | Approve the treatment direction or return it for revision | Desk-specific production treatment |
| `G2S4` — Slate review | Convert treatments into a coherent issue slate | Cover Story options, desk packages, dependencies, production capacity, risk register, explicit tradeoffs | **Publisher approves, revises, defers, or kills** | Authorized production slate; no publication claim |
| `G2C` — Gate closeout | Freeze what is allowed to enter production and make exceptions visible | Scope ledger, decision record, source/rights exceptions, Ready-card needs | Confirm G3 entry conditions | Production handoff package |

### Gate 3 — Agentic Production & Candidate

| Sprint | Objective | Fleet prepares | Publisher / human checkpoint | Exit artifact |
| --- | --- | --- | --- | --- |
| `G3S1` — Produce | Make the approved work, not an unbounded replacement | Draft refinement, citations, art preparation with per-asset owner/creator, license or permission basis, attribution/disclosure, restrictions, and named human disposition; metadata, accessibility text, and source-ready implementation tasks | Resolve material editorial, rights, or claim changes | Reviewable work packages and focused contracts |
| `G3S2` — Integrate | Assemble approved material into the intended issue experience | Layout integration, image optimization, responsive implementation, link/reference treatment, issue manifest and release notes | Inspect representative desk journeys | Exact-source candidate in the correct repository flow |
| `G3S3` — Verify | Find failures before the issue is represented as ready | Source/claim checks, link checks, focused tests, build, accessibility, performance, desktop/phone evidence, limitations | Review exceptions and decide whether correction is required | Evidence packet tied to the exact head/version |
| `G3S4` — Editorial lock | Decide whether the issue is credible enough to request release | Final package, known limitations, release inclusion list, publication checklist, hold/defer options | **Publisher accepts candidate, orders correction, or holds** | Candidate disposition; still not a source release or live publication |
| `G3C` — Gate closeout | Route the candidate to the separate release authority or reopen work | Exact SHA/version, issue/PR set, review state, release blockers, source/publication prerequisites, and explicit exclusion or hold for every rights-unclear release-inclusion asset | Release authority receives a bounded candidate; Publisher retains final editorial acceptance | Candidate handoff or explicit reset/hold |

## G3C: the final two-day launch handoff

The final two days of G3 are **not extra production time**. They are the `G3C` closeout: the bounded handoff from an editorial candidate into the separate source-release and publication paths. This keeps the model exactly three 30-day gates in every calendar quarter.

1. **G3C day 1 — Source-release readiness:** required checks/reviews, included scope, and release authority disposition are explicit. A PR merge to `main` remains a source state only.
2. **G3C day 2 — Publication readiness:** after any authorized source release, Codex controls whether to publish through ChatGPT Sites; the prospective version, provenance target, public checks, and rollback/hold posture are explicit.
3. **Launch day — Public verification:** verify the public site, record the Sites version/source relationship, log material limitations/corrections, and begin sustain. A calendar date never compels publication over unresolved evidence.

If a working launch date moves, the gate sequence **re-anchors**. The order and exit standards do not compress merely to protect a date.

## Sprint and gate identifiers

The logging system is designed to be readable in an issue comment, a meeting note, a GitHub issue title prefix, or a future dashboard—without pretending to replace GitHub’s durable issue/PR keys.

| Element | Pattern | Meaning | Example |
| --- | --- | --- | --- |
| Issue cycle | `I<YY>Q<1–4>` | The issue’s intended launch quarter | `I27Q1` |
| Active sprint | `I<YY>Q<1–4>-G<1–3>S<1–4>` | A specific weekly sprint inside a gate | `I27Q1-G2S3` |
| Gate closeout | `I<YY>Q<1–4>-G<1–3>C` | The two-day decision/evidence closeout | `I27Q1-G1C` |
| Sustain period | `I<YY>Q<1–4>-M<1–3>` | Launch Month 1, 2, or 3 | `I27Q1-M2` |
| Status suffix | `/planned`, `/active`, `/review`, `/blocked`, `/complete`, `/reset` | A truthful state, not an approval substitute | `I27Q1-G3S3/review` |

### Required sprint-log header

```markdown
## I27Q1-G2S3/active

**Issue:** I27Q1 — January 2027 working issue
**Gate / sprint:** G2 — Editorial Shaping / S3 — Treatment & visual direction
**Timebox:** YYYY-MM-DD to YYYY-MM-DD
**Purpose:** [one sentence]
**Owner / decision authority:** [name or role]
**Inputs:** [linked issues, source packets, decisions]
**Deliverables:** [specific, reviewable outputs]
**Decisions due:** [approve / revise / defer / kill, with date]
**Evidence / constraints:** [rights, sources, tests, accessibility, risk]
**Exit state:** planned | active | review | blocked | complete | reset
**Next checkpoint:** I27Q1-G2S4
```

> **Traceability rule:** `I27Q1-G2S3` tells readers where the work sits in the publication rhythm. It does not replace `#109`, `PR #77`, a source commit SHA, a Ready card, an asset license, a human editor, a release approval, or a live verification record.

## The Publisher’s decision interface

The rhythm is designed so the Publisher reviews **options and exceptions**, not raw production chores. At each gate, the fleet should bring a bounded decision packet.

| Gate | Publisher sees | Publisher decides | The fleet may do without replacing the decision |
| --- | --- | --- | --- |
| G1 | Candidate cards across desks, source trails, early fit/risk notes | Select, defer, redirect, kill | Ingest, classify, research, group, summarize, surface connections |
| G2 | Story/treatment options, source/rights conditions, layout/visual directions, capacity tradeoffs | Approve, revise, defer, kill | Draft, fact-check support, citation gathering, visual concepts, alternative treatments |
| G3 | Issue candidate, exact evidence, unresolved limits, release/publication readiness | Accept, correct, hold | Produce, optimize, integrate, test, document, package, monitor |

Human judgment remains required for:

- editorial taste, cover and major-feature selection, point of view, and what not to publish;
- source adequacy, consequential factual claims, named human accountability, corrections, and attribution;
- rights, licenses, creator relationships, music/video use, disclosures, and field-reporting claims;
- legal, privacy, security, moderation, and publication decisions; and
- source release and actual ChatGPT Sites publication under the named release authority.

## Sustain: the issue after launch

A launched issue remains recognizable for its quarter. Sustain improves the lived edition rather than redesigning it every month.

| Sustain period | Intent | Allowed work with normal controls | Do not do without a new decision/scope |
| --- | --- | --- | --- |
| `M1` — Launch stabilization | Establish trust and an analytics baseline | Defect fixes, correction notices, verified minor activation, source/provenance reconciliation | Replace the issue identity, silently alter major editorial claims, or treat early traffic as durable evidence |
| `M2` — Selective refresh | Improve what readers can use and understand | Approved feature refreshes, dynamic content under contract, accessibility/performance improvements | Introduce unapproved products, reporting claims, autoplay media, or rights-unclear material |
| `M3` — Close and learn | Preserve learning and seed the next issue | Technical-debt cleanup, analytics capture, retrospective, archive, and next-cycle intake preparation | Redesign the edition because a new issue is approaching |

At launch, the current issue begins `M1`. The next issue begins `G1S1` at **T−90** during the preceding issue’s sustain/runway; it coincides with launch only where the dated cadence aligns. This overlap is how quarterly publication stays deliberate without stopping the machinery.

## Weekly operating loop

Each weekly sprint uses a small, repeatable loop:

1. **Declare** — post the sprint header, intended outcome, inputs, owner, decision due, and constraints.
2. **Prepare** — agents and contributors perform bounded research, synthesis, design, implementation, or verification within the stated contract.
3. **Surface** — present results, exceptions, rights/source gaps, and choices in a decision-ready packet.
4. **Decide** — the designated human authority approves, revises, defers, kills, or holds.
5. **Record** — add the outcome, exact evidence, remaining limitation, and next checkpoint. Escalate material source work through the normal issue/Ready-card/PR path.

The desired overnight pattern is therefore **decision-led**, not unsupervised:

```text
PUBLISHER REVIEW → decisions recorded → bounded overnight preparation
       → evidence + exceptions + candidate packet → morning decision
```

No recurring job, event trigger, background service, publishing bot, or autonomous public-posting capability is enabled by this Wiki page. Any automation must be separately designed, authorized, risk-assessed, and implemented under its own contract.

## Maturity model

Automation is a progressive capability target—not a promise, a launch criterion, or a reason to eliminate judgment. The rows below are **illustrative successive cycles**, not a claim that an `I27Q1`–`I27Q4` schedule automatically earns a capability level and not an authorization to enable any automation.

If Infinity later measures the percentage, the denominator must be a named inventory of eligible, repeatable production steps; the numerator is the subset with a documented reusable workflow, passed evidence, and preserved human exception gate. Editorial taste, rights clearance, release authority, and public publication are not “automated” merely because a system prepares material for a human decision.

| Period | Working automation range | What improves first | Human control remains explicit |
| --- | ---: | --- | --- |
| Cycle 1 | 35–50% of repeatable production | Intake normalization, source packets, metadata, QA checklists, asset optimization | Issue selection, source/rights, editorial voice, release and publication |
| Cycle 2 | 55–70% | Reusable treatment and production workflows, stronger evidence packages | Publisher slate and exception decisions |
| Cycle 3 | 70–80% | More reliable integration, testing, manifests, analytics/reconciliation | Human truth/taste/rights gates |
| Cycle 4 | 80–90% | Repeatable end-to-end machinery surrounding approved work | The Publisher still chooses what Infinity is |
| Mature operation | ~90% repeatable work where earned | Measured removal of manual production overhead | Original reporting, field work, creative direction, accountability, and authority |

## Related records

- [Project Master Phasing Plan](Project-Master-Phasing-Plan) — the separate engineering lifecycle that this publication clock does not replace.
- [Integrated Milestone Schedule](Integrated-Milestone-Schedule) — evidence gates for current source/release work.
- [How We Work](How-We-Work) — issue, Ready-card, PR, review, release, and publication controls.
- [Change Log and Records](Change-Log-and-Records) — durable issue/Ready-card/PR/change-notice traceability.
- [Editorial Charter](Editorial-Charter) — SAVRONO’s editorial promise, integrity standard, and named publication structure.
- [Federated Editorial Worlds](Federated-Editorial-Worlds) — distinct desk journeys inside shared publisher standards, without a fixed count or autonomy requirement.
- [Decision Register](Decision-Register) — authoritative owner decisions and unresolved decision items.
