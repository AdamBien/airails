---
name: drawio
description: Create draw.io overview diagrams with consistent visual style. Use when asked to create, generate, or edit draw.io diagrams, architecture diagrams, component diagrams, or visual overviews of systems and modules. Triggers on "draw.io", "drawio", "create a diagram", "architecture diagram", "component diagram", or requests to visualize high-level system structure. Not for sequence diagrams or class diagrams.
---

# Draw.io Overview Diagrams

Generate valid draw.io XML and save as `<name>.drawio` using the Write tool.

## Lines

- rounded routing: `edgeStyle=orthogonalEdgeStyle;rounded=1;`
- black stroke: `strokeColor=#000000;`
- arrow at target: `endArrow=block;endFill=1;`
- solid line for dependencies, dashed for optional/async dependencies: `dashed=1;dashPattern=8 4;`
- label without shadow: `shadow=0;` on the label cell
- when an edge crosses container boundaries (source or target is nested in a container), pin explicit `exitX`/`exitY` on the source and `entryX`/`entryY` on the target so the orthogonal router does not take ugly paths; when multiple edges share a target, give each a distinct entry point to prevent overlap

## Style

- all nodes: `rounded=1;whiteSpace=wrap;html=1;shadow=1;` — except a realization package, `rounded=0;`
- corner radius: `arcSize=10;`
- font: `fontColor=#000000;fontSize=13;fontStyle=0;`
- container title: top and centred, `verticalAlign=top;spacingTop=8;` — a centred title sits where an edge from above enters, so when an edge enters any container from above, left-align the titles of all containers in the diagram: add `align=left;spacingLeft=12;`

## BCE Shape Mapping

| Element | Shape | Fill | Border |
|---|---|---|---|
| Business Component (BC) | rounded rectangle | `#dae8fc` (light blue) | `#6c8ebf` |
| Realization Package (RP) | sharp-cornered rectangle (`rounded=0;`) | `#dae8fc` (light blue) | `#6c8ebf` |
| Group of related components | container with title bar | `#ffffff` (white) | `#666666` |
| Subsystem | rounded rectangle, labeled `«subsystem» zdb` | `#f5f5f5` (light gray) | `#666666` |
| Subsystem with its components shown | container with title bar, titled `«subsystem» zdb` | `#f5f5f5` (light gray) | `#666666` |
| External service | rounded rectangle, dashed | `#fff2cc` (light yellow) | `#d6b656` |
| Inbound caller (shell, client, UI) | as an external service — its place at the start of the flow tells it apart | `#fff2cc` (light yellow) | `#d6b656` |
| Boundary layer | rounded rectangle | `#d5e8d4` (light green) | `#82b366` |
| Control layer | rounded rectangle | `#e1d5e7` (light purple) | `#9673a6` |
| Entity layer | rounded rectangle | `#fff2cc` (light yellow) | `#d6b656` |
| Layer with its members shown | container, layer name as title, no icon | the layer's fill | the layer's border |
| Layer member | rounded rectangle | `#ffffff` (white) | its layer's border |

## Color Palette

- BC blue: fill `#dae8fc`, border `#6c8ebf` — RPs share it; the corners tell them apart
- Group white: fill `#ffffff`, border `#666666`
- Subsystem gray: fill `#f5f5f5`, border `#666666`
- External yellow: fill `#fff2cc`, border `#d6b656`
- Boundary green: fill `#d5e8d4`, border `#82b366`
- Control purple: fill `#e1d5e7`, border `#9673a6`
- Entity yellow: fill `#fff2cc`, border `#d6b656`

## BCE Robustness Icons (built-in)

Drawio ships with the Jacobson BCE icons. Use these — never reconstruct them from primitives (lines + ellipses + triangles).

- Boundary Object: `shape=umlBoundary;whiteSpace=wrap;html=1;`
- Control Object: `ellipse;shape=umlControl;whiteSpace=wrap;html=1;`
- Entity Object: `ellipse;shape=umlEntity;whiteSpace=wrap;html=1;`

Color them by adding `fillColor=#ffffff;strokeColor=<layer-border>;`. Typical icon size: `width=30;height=32`. Place the icon inside its layer node, left of the label: icon cell with `parent` set to the layer node and `connectable="0"`, `spacingLeft=30;` on the layer node.

## Content

- visualize only high-level concepts and modules
- show dependencies between components as directed arrows
- omit implementation details, classes, and methods; the layer members a caller names as nodes are the one exception, drawn by name only
- group related components visually
- limit diagram to essential relationships

## Layout

- arrange components in logical flow (top-to-bottom or left-to-right)
- consistent spacing: 40px between nodes, at least 120px where the edge between them carries a label, 20px padding inside containers
- avoid crossing lines where possible
- never route an edge through a node or along another edge — move the target into its own row or column, or pin the exit and entry points
- with layers shown: stack a component's layers top to bottom, place components left to right, and put the two ends of a cross-component edge in the same row; the container of an RP is rounded like a BC's — its missing boundary tells it apart
- with layer members shown: stack the layer containers top to bottom inside the component, place a layer's members left to right, put a member in the column of the member that uses it, and a used component or external node beside the component, in the row of the member that uses it
- a row of members has two free ends: the member at its left end reaches its externals left of the component, the member at its right end right of it; members without externals take the columns between. A further member with externals moves into a row of its own inside the layer container, in a column no other member of that layer occupies, its externals on the side that is free in that row
- several used components or externals of one member stack top to bottom, the first in the member's row; each edge leaves the member at its own exit point
- an inbound caller sits where the flow starts: above the boundary layer or boundary member it invokes, in the same column, its edge entering from the top
- when these rules collide, left-to-right placement gives way first, then the column rule; the row rule and the ban on edges through nodes hold, and a crossing of two edges is accepted where no placement avoids it
- use container shapes (`container=1;`) for groups, and for a subsystem with its components shown
- default node size: `width=160;height=60;`

## Labels

- use short, descriptive names
- avoid technical jargon unless domain-specific
- label arrows only when relationship type is ambiguous
- black font color for all labels
- do not use italic font
- connection labels must be without shadow
- connection labels must use `fontSize=16;`

## XML Structure

Minimal skeleton — every `.drawio` file must follow this hierarchy:

```xml
<mxfile>
  <diagram name="Overview" id="diag1">
    <mxGraphModel dx="1024" dy="768" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1169" pageHeight="827" math="0" shadow="0">
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>
        <!-- nodes and edges here, parent="1" -->
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

## Example — Minimal 2-Node Diagram

```xml
<mxfile>
  <diagram name="Overview" id="d1">
    <mxGraphModel dx="1024" dy="768" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1169" pageHeight="827" math="0" shadow="0">
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>
        <mxCell id="2" value="Orders" style="rounded=1;whiteSpace=wrap;html=1;shadow=1;arcSize=10;fillColor=#dae8fc;strokeColor=#6c8ebf;fontColor=#000000;fontSize=13;fontStyle=0;" vertex="1" parent="1">
          <mxGeometry x="100" y="200" width="160" height="60" as="geometry"/>
        </mxCell>
        <mxCell id="3" value="Payments" style="rounded=1;whiteSpace=wrap;html=1;shadow=1;arcSize=10;fillColor=#dae8fc;strokeColor=#6c8ebf;fontColor=#000000;fontSize=13;fontStyle=0;" vertex="1" parent="1">
          <mxGeometry x="380" y="200" width="160" height="60" as="geometry"/>
        </mxCell>
        <mxCell id="4" value="charges" style="edgeStyle=orthogonalEdgeStyle;rounded=1;orthogonalLoop=1;strokeColor=#000000;fontColor=#000000;fontSize=16;fontStyle=0;endArrow=block;endFill=1;shadow=0;" edge="1" source="2" target="3" parent="1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

## File Output

- save as `<name>.drawio` using the Write tool
- see `references/example.drawio` for a complete BCE example: page 1 between components, page 2 within components (layers and robustness icons)
