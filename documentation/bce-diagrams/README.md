# bce-diagrams

An [AIrails.dev](https://airails.dev) skill creating high-level overview diagrams of a [Boundary-Control-Entity (BCE/ECB)](https://bce.design) application: the interactions between its business components (BCs), realization packages (RPs), subsystems, and external services. It decides what the diagram shows; [mermaid](../mermaid) or [drawio](../drawio) draws it, [outline](../outline) writes it as text.

## Scope

- Two detail levels:
  - **between components** — each BC and each RP is one opaque node, drawn apart by kind since nothing else in this view shows who calls a component; subsystems group related components; external dependencies are separate nodes
  - **within components** — each component is a group holding only the layers it has, so an RP shows no boundary; a cross-component edge ends at another component's control or entity, never at a boundary; an external dependency hangs off the control that calls it
- Content from the first source that applies: the user's description, the declared wiring (`## Components` in the [sbce](../../bce/sbce) system doc — drawn exactly, never extended from code), a scan of the package or directory structure
- Detail level and format are taken from the request and its target; only what remains open is asked. A diagram destined for a `README.md` in a GitHub project is Mermaid; an overview destined for an agent context file (`AGENTS.md`, `llms.txt`) is an outline
- All formats show the same nodes and edges; the outline adds the one-line responsibility of each component and layer, quoted from the package doc where one exists
- Asynchronous interactions are distinguished from synchronous calls

No class diagrams, no sequence diagrams, and no history — [bce-evolution](../bce-evolution) animates how the components changed over the git log.

## Composition

- [`bce`](../../bce/bce) defines BC, RP, boundary, control, entity and the allowed dependencies; only edges those rules allow are drawn
- [`mermaid`](../mermaid) and [`drawio`](../drawio) own the notation: shapes, colours, layout, the async edge style, the BC and RP shapes. Both carry an example per detail level
- [`outline`](../outline) owns the text notation: one line per node with its responsibility and outgoing dependencies. It carries an example per detail level
- [`sbce`](../../bce/sbce) declares the wiring this skill projects, and delegates the style of its generated README diagram here
- The stack skill names what fulfills each layer and how a cross-component reference appears in code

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
```

Or by intent:

- `add a BC overview to the README` — nothing is asked: "BC overview" settles between components, the README target settles Mermaid
- `draw the architecture of this project` — asks for detail level and format in one question, then delegates
