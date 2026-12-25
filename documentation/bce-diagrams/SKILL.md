---
name: bce-diagrams
description: Create high-level overview diagrams of a BCE-structured application, showing the interactions between its business components (BCs), realization packages (RPs), subsystems, and external services — between components, within them at the boundary/control/entity layer level, or within the layers of one component or single-file script at the member level. Decides what the diagram shows and delegates the notation to the `mermaid` or `drawio` skill, or to `outline` for a text rendering. Use when asked for an architecture overview, a BC interaction diagram, a subsystem diagram, a view of the layers inside BCs, of what is inside one BC or script, or a text overview of the BCs. Triggers on "overview diagram", "BC diagram", "BC interaction", "business component diagram", "subsystem diagram", "component interaction", "architecture overview", "visualize this script", "what is inside this BC", or requests to visualize how BCs or subsystems communicate. Not for class diagrams or sequence diagrams.
argument-hint: "[BCs, subsystems, or a script to visualize]"
---

# BCE Overview Diagrams

Create diagrams that show interactions and dependencies between business components (BCs), realization packages (RPs), subsystems, and external services at a high level of abstraction. For one component — a BC, an RP, or a single-file script — the view goes one level deeper, to the members of its layers. Based on BCE architecture (see [bce.design](https://bce.design)).

## BCE Terminology

- **Business Component (BC)**, **Realization Package (RP)**, **boundary**, **control**, **entity** — as defined by `/bce`: a BC has a boundary because an actor outside the system calls it, an RP has none because only other components do; the stack skill names what fulfills each layer. "Component" below means a BC or an RP.
- **Subsystem** — as defined by `/bce`: a complete BCE system with its own top-level package beside the host's, reached only through its boundaries.
- **Group** — a visual grouping of related components of one system; it has no package and no contract of its own, so edges connect its members, never the group.
- **Member** — what the stack skill places directly in a layer: a type or module in a package- or directory-structured component, a function or nested type in a single-file script.

## Workflow

1. **Gather information** - Identify BCs, RPs, groups, subsystems, and external services to visualize, from the first applicable source in "Information Gathering".
2. **Choose detail level and format** - Settle each from the request and its target first; ask only what remains open, in a single AskUserQuestion call, and skip the call when nothing does:
   - **Detail level**: settled when the request names it (e.g. "BC overview", "show the layers", "what is inside Orders"), or when the target is a single-file script (within layers — a script is one component, so the other two levels show nothing a reader needs). Otherwise ask: "Between components (Recommended)" (each component is a single opaque node), "Within components" (show the layers inside each component), or "Within layers" (show the members inside the layers of one component). Within layers takes one component: the one the request names, otherwise asked for in the same call
   - **Format**: settled when the request names Mermaid, draw.io, or a text outline (e.g. "describe the BCs"), when the diagram is destined for a README.md in a GitHub project (Mermaid), or when the overview is destined for an agent context file such as AGENTS.md or llms.txt (outline). Otherwise ask: "Mermaid (Recommended)" (text-based, version-control friendly, renders natively in GitHub/GitLab), "draw.io" (visual editor, richer styling, exportable to PNG/SVG), or "Outline" (plain text: one line per component with its responsibility and dependencies)
3. **Invoke the chosen skill** - Use the Skill tool to invoke `mermaid`, `drawio`, or `outline` with the identified BCs, RPs, groups, subsystems, members, interactions, and chosen detail level.

## Diagram Content Guidelines

These guidelines decide what is shown; the invoked `mermaid`, `drawio`, or `outline` skill owns the notation. All three formats show the same nodes and edges.

Only the edges `/bce` allows are drawn. An edge the code has and `/bce` forbids — a boundary reaching an external dependency, a reference upward, into the boundary of another component of the same system, or into a subsystem's control or entity — stays out of the diagram; name it in one line next to the diagram instead.

`outline` additionally states the one-line responsibility of each BC, each layer, and each member; with members shown, the layer line carries none. Quote a BC's responsibility verbatim from its package doc where one exists; otherwise derive it from the BC's boundary, a layer's from what the layer holds, and a member's from what it does.

### Between components

- Show BCs, RPs, subsystems, and external services — not classes, methods, or fields
- Represent each BC and each RP as a single node labeled by its responsibility: `Orders`, `Payments`, `Pricing`. The format skill draws the two kinds apart, since nothing else in this view shows who calls a component
- Put components that share a domain into a group: the group `Billing` contains `Orders`, `Payments`, `Invoicing`
- Represent a subsystem as a single opaque node at every detail level; show its components inside it only when the request asks for them
- Focus on interactions between components: which BC or RP uses which, what data flows where
- Label arrows with the interaction type when not obvious: `REST`, `events`
- Distinguish asynchronous interactions from synchronous calls: with the format skill's async notation where it has one, otherwise with the label `async`
- Show external dependencies (third-party APIs, databases, message brokers) as separate nodes

### Within components

- Represent each BC and each RP as a group containing only the layers it has — an RP has no boundary, a control-only RP shows a single control node; never draw a placeholder for a missing layer. The missing boundary tells an RP apart; the group itself takes no marker
- Show internal interactions: boundary → control → entity
- Show cross-component interactions between the layers involved: a boundary or control uses another component's control or entity, an entity only another component's entity; never draw an edge into a BC's boundary from another component of the same system
- An edge into a subsystem starts at the host's control and ends at the subsystem's node, or at the boundary of the BC it calls when the subsystem's components are shown; never draw an edge from a subsystem to its host
- External dependencies connect to the control that calls them, never to a boundary; inbound callers from outside the system (clients, UI, other systems) connect to a boundary

### Within layers

- One component only — a BC, an RP, or a single-file script; any other component it uses is a single opaque node, as in "between components"
- Represent the component as a group, each layer it has as a group inside it, and each member as a node inside its layer; never a member's own fields, methods, signatures, visibility, or inheritance — that is a class diagram
- A type or module is always a node. A function is a node only when an outside caller or another layer calls it: in the boundary the facade — or each subcommand behind a dispatching facade — and in the control the functions the boundary calls; a function called only from its own layer folds into its caller, and its edges — to members, components, and external dependencies — become the caller's
- Show which member uses which: boundary → control → entity, and between the members of one layer; label an edge into an entity with what the caller does with it when not obvious: `creates`, `cancels`
- "Uses" is any reference in code: a call, a creation, a type in a signature, a constant read. One edge per pair of members, however many references connect them
- Omit the edges into a member nearly every other member uses — a `Log` every function writes to; the node stays. The count decides, not the name: a `Log` only the facade uses keeps its edge
- External dependencies — for a script also the files, directories, environment, and processes it reads or writes — connect to the control member that touches them; inbound callers (a shell, a client) connect to the boundary member they invoke
- What an invocation carries — arguments, standard input and output, the exit code — is the inbound caller's edge, not an external dependency: a `Log` in the boundary printing to the terminal reaches nothing external

## Information Gathering

Take the components and their interactions from the first source that applies:

1. **User's description** — the components and interactions named in the request.
2. **Declared wiring** — a `## Components` section in the base package's doc (the `/sbce` system doc). Draw exactly the declared edges; never add an edge inferred from code. In "within components" mode, read from code only which layers a declared edge connects. In "within layers" mode, read the members and their interactions from code; the declared edges still decide which other components appear.
3. **Code scan** — only when neither exists:
   - Scan the package or directory structure (`[ORGANIZATION].[PROJECT].[COMPONENT].[boundary|control|entity]`, see `/bce`) for components: direct children of the top-level package that contain a `boundary`, `control`, or `entity` package or directory — with a `boundary` it is a BC, without one an RP
   - Identify subsystems: a sibling of the application's top-level package, in the same source tree and build, whose direct children are components
   - Identify cross-component interactions: references from one component's code to another component's control or entity, and messaging between components; the stack skill names how a reference appears in code
   - Determine external dependencies (third-party APIs, cloud services, databases)
   - A single-file script is one component, a BC called from the shell: its layers are the layer namespaces the stack skill prescribes (`/java-cli-script`: the interfaces `Boundary`, `Control`, `Entity`), its members their functions and nested types. A script without that grouping has no layers to draw — say so, never assign its members to layers yourself
   - For "within layers", read the members of each layer the component has and the references between them
