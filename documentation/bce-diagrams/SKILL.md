---
name: bce-diagrams
description: Create high-level overview diagrams of a BCE-structured application, showing the interactions between its business components (BCs), realization packages (RPs), subsystems, and external services — between components, or within them at the boundary/control/entity layer level. Decides what the diagram shows and delegates the notation to the `mermaid` or `drawio` skill, or to `outline` for a text rendering. Use when asked for an architecture overview, a BC interaction diagram, a subsystem diagram, a view of the layers inside BCs, or a text overview of the BCs. Triggers on "overview diagram", "BC diagram", "BC interaction", "business component diagram", "subsystem diagram", "component interaction", "architecture overview", or requests to visualize how BCs or subsystems communicate. Not for class diagrams or sequence diagrams.
argument-hint: "[BCs or subsystems to visualize]"
---

# BCE Overview Diagrams

Create diagrams that show interactions and dependencies between business components (BCs), realization packages (RPs), subsystems, and external services at a high level of abstraction. Based on BCE architecture (see [bce.design](https://bce.design)).

## BCE Terminology

- **Business Component (BC)**, **Realization Package (RP)**, **boundary**, **control**, **entity** — as defined by `/bce`: a BC has a boundary because an actor outside the system calls it, an RP has none because only other components do; the stack skill names what fulfills each layer. "Component" below means a BC or an RP.
- **Subsystem** — a grouping of related components at a higher level of abstraction.

## Workflow

1. **Gather information** - Identify BCs, RPs, subsystems, and external services to visualize, from the first applicable source in "Information Gathering".
2. **Choose detail level and format** - Settle each from the request and its target first; ask only what remains open, in a single AskUserQuestion call, and skip the call when nothing does:
   - **Detail level**: settled when the request names it (e.g. "BC overview", "show the layers"). Otherwise ask: "Between components (Recommended)" (each component is a single opaque node) or "Within components" (show the layers inside each component)
   - **Format**: settled when the request names Mermaid, draw.io, or a text outline (e.g. "describe the BCs"), when the diagram is destined for a README.md in a GitHub project (Mermaid), or when the overview is destined for an agent context file such as AGENTS.md or llms.txt (outline). Otherwise ask: "Mermaid (Recommended)" (text-based, version-control friendly, renders natively in GitHub/GitLab), "draw.io" (visual editor, richer styling, exportable to PNG/SVG), or "Outline" (plain text: one line per component with its responsibility and dependencies)
3. **Invoke the chosen skill** - Use the Skill tool to invoke `mermaid`, `drawio`, or `outline` with the identified BCs, subsystems, interactions, and chosen detail level.

## Diagram Content Guidelines

These guidelines decide what is shown; the invoked `mermaid`, `drawio`, or `outline` skill owns the notation. All three formats show the same nodes and edges.

`outline` additionally states the one-line responsibility of each BC and each layer. Quote a BC's responsibility verbatim from its package doc where one exists; otherwise derive it from the BC's boundary, and a layer's from what the layer holds.

### Between components

- Show BCs, RPs, subsystems, and external services — not classes, methods, or fields
- Represent each BC and each RP as a single node labeled by its responsibility: `Orders`, `Payments`, `Pricing`. The format skill draws the two kinds apart, since nothing else in this view shows who calls a component
- Group components into subsystems when they share a domain: the subsystem `Billing` contains `Orders`, `Payments`, `Invoicing`
- Focus on interactions between components: which BC or RP uses which, what data flows where
- Label arrows with the interaction type when not obvious: `REST`, `events`
- Distinguish asynchronous interactions from synchronous calls: with the format skill's async notation where it has one, otherwise with the label `async`
- Show external dependencies (third-party APIs, databases, message brokers) as separate nodes

### Within components

- Represent each BC and each RP as a group containing only the layers it has — an RP has no boundary, a control-only RP shows a single control node; never draw a placeholder for a missing layer. The missing boundary tells an RP apart; the group itself takes no marker
- Show internal interactions: boundary → control → entity
- Show cross-component interactions between the layers involved: a boundary or control uses another component's control or entity, an entity only another component's entity; never draw an edge into a BC's boundary from another component
- External dependencies connect to the control that calls them, never to a boundary; inbound callers from outside the system (clients, UI, other systems) connect to a boundary

## Information Gathering

Take the components and their interactions from the first source that applies:

1. **User's description** — the components and interactions named in the request.
2. **Declared wiring** — a `## Components` section in the base package's doc (the `/sbce` system doc). Draw exactly the declared edges; never add an edge inferred from code. In "within components" mode, read from code only which layers a declared edge connects.
3. **Code scan** — only when neither exists:
   - Scan the package or directory structure (`[ORGANIZATION].[PROJECT].[COMPONENT].[boundary|control|entity]`, see `/bce`) for components: direct children of the top-level package that contain a `boundary`, `control`, or `entity` package or directory — with a `boundary` it is a BC, without one an RP
   - Identify cross-component interactions: references from one component's code to another component's control or entity, and messaging between components; the stack skill names how a reference appears in code
   - Determine external dependencies (third-party APIs, cloud services, databases)
