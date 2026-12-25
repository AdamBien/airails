# bce-diagrams

An [AIrails.dev](https://airails.dev) skill creating high-level overview diagrams of a [Boundary-Control-Entity (BCE/ECB)](https://bce.design) application: the interactions between its business components (BCs), realization packages (RPs), subsystems, and external services — and, for one component or one single-file script, between the members inside its layers. It decides what the diagram shows; [mermaid](../mermaid) or [drawio](../drawio) draws it, [outline](../outline) writes it as text.

## Scope

- Three detail levels:
  - **between components** — each BC and each RP is one opaque node, drawn apart by kind since nothing else in this view shows who calls a component; a group frames related components, a subsystem — a BCE system with its own top-level package — is one opaque node; external dependencies are separate nodes
  - **within components** — each component is a group holding only the layers it has, so an RP shows no boundary; a cross-component edge ends at another component's control or entity, never at a boundary, except that of a subsystem whose components are shown; an external dependency hangs off the control that calls it
  - **within layers** — one component, or one single-file script, with each layer as a group and each member as a node: types and modules, and the functions an outside caller or another layer calls; helpers fold into their caller and hand it their edges. Other components it uses stay opaque; an external dependency, or a file a script reads or writes, hangs off the control member that touches it
- Content from the first source that applies: the user's description, the declared wiring (`## Components` in the [sbce](../../bce/sbce) system doc — drawn exactly, never extended from code), a scan of the package or directory structure. A single-file script grouped into `Boundary`, `Control`, and `Entity` namespaces counts as one BC
- Detail level and format are taken from the request and its target; only what remains open is asked. A single-file script as the target settles within layers. A diagram destined for a `README.md` in a GitHub project is Mermaid; an overview destined for an agent context file (`AGENTS.md`, `llms.txt`) is an outline
- All formats show the same nodes and edges; the outline adds the one-line responsibility of each component, layer, and member, a component's quoted from the package doc where one exists
- Asynchronous interactions are distinguished from synchronous calls

No class diagrams — within layers stops at member names, without fields, signatures, or inheritance — no sequence diagrams, and no history — [bce-evolution](../bce-evolution) animates how the components changed over the git log.

## Composition

- [`bce`](../../bce/bce) defines BC, RP, subsystem, boundary, control, entity and the allowed dependencies; only edges those rules allow are drawn, an edge the code has beyond them is named next to the diagram
- [`mermaid`](../mermaid) and [`drawio`](../drawio) own the notation: shapes, colours, layout, the async edge style, the BC and RP shapes, the layer groups and their members. Both carry an example for the first two detail levels; within layers is drawn from the shape mapping alone
- [`outline`](../outline) owns the text notation: one line per node with its responsibility and outgoing dependencies, members nested under their layer. It carries an example for the first two detail levels
- [`sbce`](../../bce/sbce) declares the wiring this skill projects, and delegates the style of its generated README diagram here
- The stack skill names what fulfills each layer, what its members are, and how a cross-component reference appears in code — for a script, [`java-cli-script`](../../java/java-cli-script) and its layer namespaces

```mermaid
graph LR
    Sources([description<br>declared wiring<br>code scan]) -->|components and interactions| Diagrams([bce-diagrams<br>content])
    BCE([bce<br>allowed edges]) --> Diagrams
    Diagrams -->|README, text| Mermaid([mermaid<br>notation])
    Diagrams -->|visual editor| Drawio([drawio<br>notation])
    Diagrams -->|agent context, terminal| Outline([outline<br>notation])
```

## Usage

```
/bce-diagrams                                   # BCs of the current project
/bce-diagrams orders, payments and the payment gateway
/bce-diagrams show the layers of orders and payments as draw.io
/bce-diagrams describe the BCs for AGENTS.md
/bce-diagrams what is inside orders             # within layers: the members of one BC
/bce-diagrams ./zindex                          # a single-file script: within layers, nothing asked about the level
```

Or by intent:

- `add a BC overview to the README` — nothing is asked: "BC overview" settles between components, the README target settles Mermaid
- `draw the architecture of this project` — asks for detail level and format in one question, then delegates
- `explain this script as a diagram` — the script settles within layers; only the format is asked
