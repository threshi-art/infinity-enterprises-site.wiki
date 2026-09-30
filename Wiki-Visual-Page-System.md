![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **SYSTEM STANDARD** · Infinity control record · [Wiki Visual Page System](Wiki-Visual-Page-System)

# Wiki Visual Page System

> **Adopted system:** every substantive Infinity Engineering Wiki page—including the asset-provenance index—uses the same control-record frame, field label, heading order, evidence-first body, and shared footer. The system is based on the owner-approved control-center layout concept and the command-tower/emblem direction.

## What the system accomplishes

The Wiki should read like one place—not a folder of unrelated documents. Each page opens as a **control record**: an editorial field with a recognizable horizon, a clear subject, and evidence that can be checked.

![Infinity control record frame](assets/wiki-control-record-header.jpg)

## Platform boundary

GitHub Wiki controls its own global page chrome, typography, responsive behavior, and white reading canvas. It does **not** permit a repository-controlled CSS theme or JavaScript application shell.

This system therefore standardizes everything GitHub Wiki **does** permit:

1. a shared full-width editorial header image on every substantive page and asset index;
2. a concise field label placed before the page title;
3. a page-specific H1 and evidence-first lead;
4. structured panels through headings, tables, blockquotes, and deterministic diagrams;
5. a shared emblem-bearing sidebar and footer; and
6. original, correctly attributed visual assets.

This is deliberate—not a fake dashboard. The visual layer establishes **identity and orientation**; GitHub’s native reading surface preserves accessibility, stable links, and usable tables.

## Required page frame

```markdown
![Infinity control record frame](assets/wiki-control-record-header.jpg)

> **FIELD LABEL** · Infinity control record · [Visual Page System](Wiki-Visual-Page-System)

# Page title

> Page-specific purpose, status, or evidence boundary.
```

| Frame element | Job | Rule |
| --- | --- | --- |
| **Shared header** | Creates a consistent horizon across every page | Use without overlaid generated text; page text stays native and accessible |
| **Field label** | Tells the reader what kind of record they entered | Use a short, specific category such as `RELEASE GATE` or `RISK RADAR` |
| **H1** | States the record’s exact subject | Preserve a clear, stable, searchable title |
| **Lead blockquote** | Sets status, scope, or evidence limitation | Avoid generic marketing language or unsupported claims |
| **Sections/tables** | Turn the record into an operating surface | Prefer labelled evidence to decorative density |
| **Footer** | Repeats source, dashboard, and publication boundary | Keep concise and shared across pages |

## Page field taxonomy

| Field type | Used for | Visual attitude |
| --- | --- | --- |
| **Entry / command** | Home, Control Tower, Status Dashboard | Orientation, routing, next action |
| **Evidence / release** | Quality, QA, release readiness, change records | Precision, hierarchy, traceability |
| **Governance / decision** | Roles, ownership, decisions, workstreams | Calm authority, explicit responsibility |
| **Design / brand** | Editorial Charter, Design System, brand narrative, visual system | Atmospheric but legible; provenance first |
| **Federated editorial direction** | Federated Editorial Worlds | One accountable parent/publication structure; intentional desk-specific visual journeys without a fixed count or autonomous-operations claim |
| **Archive / reference** | Historical releases, redesign plan, stable predecessor links | Clearly historical, never mistaken for current state |
| **Future / operations** | Watchtower, automation, maintenance, parking lot | Honest about proposals and activation state |

## Visual rules

- **One shared header on every substantive page and the asset index.** It is the common visual horizon.
- **No embedded text in generated art.** Titles, statuses, and claims remain accessible native Wiki text.
- **No false dashboards.** Concept art, layout studies, and diagrams must be labelled by evidence level.
- **Use the infinity/compass mark sparingly.** It belongs in the header and navigation identity—not as decoration on every paragraph.
- **Use warm ivory for reading and dark navy for orientation.** The real GitHub Wiki canvas remains the readable field.
- **Keep images purposeful.** Orientation art frames entry; deterministic diagrams explain systems; neither replaces content.
- **Preserve the public boundary.** This Wiki identity is approved for Wiki use. A public-site implementation requires its own source scope, accessibility evidence, and review.

## Accessibility and evidence rules

- Every image needs meaningful alt text.
- All critical material must remain readable when images fail to load.
- Tables and diagrams need adjacent text that states their operative conclusion.
- Generated imagery is always labelled original conceptual art—not reportage, a UI screenshot, a real person, or a live system.
- A coherent visual system does not convert a GitHub commit into a public-site release claim.

## Maintenance

When adding a new Wiki page:

1. Begin from the required page frame above.
2. Choose a specific field label from the taxonomy.
3. Add the page to `_Sidebar.md` and, where appropriate, Home.
4. Use only assets listed in [Wiki visual assets](assets/README.md) or add their provenance first.
5. Validate links, asset paths, alt text, formatting, and the latest GitHub source facts before publishing.
