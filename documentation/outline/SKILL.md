---
name: outline
description: Write text outlines of architecture and component structure — one line per component stating its responsibility and its outgoing dependencies, nested for groups, subsystems, and layers. Use when asked to describe, summarize, or list the components of a system and their relations as text instead of a drawing, e.g. for AGENTS.md, llms.txt, a README section, or a terminal answer. Triggers on "architecture outline", "component outline", "text overview", "textual overview", "describe the architecture", "describe the components", "list the BCs", or requests to state system structure in words. Not for diagrams — use `mermaid` or `drawio`; not for outlining articles, talks, or agendas; not for class or sequence descriptions.
argument-hint: "[components to outline]"
---

# Architecture Outlines

Outline $ARGUMENTS as a nested Markdown list: one line per node, stating its responsibility and its outgoing dependencies. Apply all rules below strictly.

## Rules

- nested Markdown list, two-space indentation, emitted as is — no code fence, no table
- one line per node: `- <name> — <responsibility> → <target>, <target>`
- a node that is not a business component states its kind in parentheses after the name: `(RP)`, `(group)`, `(subsystem)`, `(external)`
- responsibility: kept verbatim when the caller supplies it or a source states it; otherwise one phrase of at most ten words, lowercase start, no closing period
- a node without a known responsibility is written without the ` — ` part — never fill the gap with a restatement of the name
- dependencies follow ` → `, comma-separated; each is stated once, on the line of the node that depends — never mirrored as "used by" on the target
- label a dependency in parentheses only when the interaction type is not obvious: `Payment Gateway (REST)`
- mark an asynchronous dependency `(async)`; with a label: `(events, async)`
- group by nesting: the members of a group are its child lines
- a nested node is referenced from another line as `<parent>.<name>`: `Payments.control`
- every dependency target has its own line; a target with nothing to add is a name-only line
- order: nodes along the main flow, external nodes last — except an inbound caller, which starts the flow
- state only high-level concepts — omit classes, methods, fields, implementation details; the layer members a caller names as nodes are the one exception, stated by name only
- the list is the whole output — no introduction, legend, or summary around it
- write the outline into the target file (e.g. AGENTS.md, README.md) when context is clear; otherwise return it in the answer

## BCE Mapping

| Element | Outline syntax |
|---|---|
| Business Component (BC) | `- Orders — accepts and tracks customer orders` |
| Realization Package (RP) | `- Payments (RP) — charges and refunds` |
| BC or RP with its layers shown | the component line with one child line per layer; an RP keeps its `(RP)` marker, since the outline has no shape to carry it |
| Group of related components | `- Billing (group)` with one child line per component |
| Subsystem | `- zdb (subsystem) — stores relational data`; one child line per component only when the caller asks for its components |
| External service | `- Payment Gateway (external)` |
| Inbound caller (shell, client, UI) | `- shell (external) → Orders.boundary` — the first line, ahead of the nodes it calls |
| Boundary layer | `  - boundary — places and queries orders` |
| Control layer | `  - control — prices and checks out` |
| Entity layer | `  - entity — order, order line` |
| Layer with its members shown | `  - control` — name only, with one child line per member |
| Layer member | `    - Checkout — turns a cart into a paid order` |

- layers are the child lines of their component in the order boundary, control, entity
- that order states the dependencies inside a component; they are not written out
- a dependency between components with layers shown is stated on the layer that depends and names the target layer: `→ Payments.control`
- with members shown, every dependency is written out on the member that depends; a member of the same component is referenced as `<layer>.<name>`: `→ entity.Order`

## Example — Between Components

The fences delimit the examples; the output carries none.

```markdown
- Billing (group)
  - Orders — accepts and tracks customer orders → Payments (charges), Notifications (async)
  - Payments (RP) — charges and refunds → Payment Gateway (REST)
- Notifications — informs customers about order status
- Payment Gateway (external)
```

## Example — Within Components

```markdown
- Orders — accepts and tracks customer orders
  - boundary — places and queries orders
  - control — prices and checks out → Payments.control (charges)
  - entity — order, order line
- Payments (RP) — charges and refunds
  - control — authorizes and captures payments → Payment Gateway (REST)
  - entity — payment, refund
- Payment Gateway (external)
```

## Composition

- This skill owns the text notation: line shape, nesting, dependency and async marking.
- The caller owns the content: which nodes and dependencies exist, and each node's responsibility. `bce-diagrams` decides both for BCE applications and delegates here as it does to `mermaid` and `drawio`.
- `bce` defines business component, realization package, subsystem, boundary, control, and entity.
