---
name: bce-evolution
description: Animate how the business components (BCs) and realization packages (RPs) of a BCE-structured project evolved over its git history — one frame per commit that adds, removes, promotes, or demotes a component or changes a cross-component dependency, rendered as a self-contained HTML timeline with play, slider, and per-commit change list, plus a text summary for the terminal. Bundled scanner `scripts/zbcevolution` (single-file Java 25, needs git). Use when asked how the architecture, the BCs, or the dependencies between them changed over time, for an architecture timeline, an animated or time-lapse BC diagram, a history or retrospective of a project's structure, or when a BC was introduced or removed. Triggers on "BC evolution", "architecture evolution", "how did the BCs evolve", "BC history", "component timeline", "animate the architecture", "architecture over time", "time-lapse of the BCs", "when was this BC added". Not for a diagram of the current state — use `bce-diagrams`.
argument-hint: "[repository path] [options]"
---

# BCE Evolution

Show how the components of a [BCE](https://bce.design) application came to be: which commits introduced, removed, promoted, or demoted a BC or RP, and when cross-component dependencies appeared. The bundled scanner walks the git history, the page it writes animates the result, and this skill narrates it.

## BCE Terminology

- **Business Component (BC)**, **Realization Package (RP)**, **boundary**, **control**, **entity** — as defined by `/bce`: a BC has a boundary, an RP has none; the kind is a property that can change over time, which is exactly what this skill makes visible.
- **Frame** — the component graph at one commit: components with their kind and layers, and the dependencies between them.
- **Structural change** — a commit whose graph differs from the previous frame's. Commits that only change code inside components produce no frame.

## Workflow

1. **Locate the repository** — the project root the user names, or the current working tree. The scanner reads git objects only; it never checks anything out and works on a dirty tree.
2. **Run the scanner** — `java <this skill's directory>/scripts/zbcevolution <repository> -out <file>`. Write the page next to the project's other documentation or into a scratch location when the user only wants to look; never into `src/`. Add `-json <file>` when the frames are needed as data, e.g. for a custom rendering.
3. **Read the report** — stdout lists every frame with its date, commit, subject, component counts, and the changes it introduced. This is the agent's source for the narration; it needs no second scan.
4. **Deliver** — open the page for the user (or publish it as an artifact where the host supports that) and narrate the milestones in a few sentences: the first components, each addition and removal, promotions and demotions, the commits where dependencies arrived, and the shape at HEAD. Point out an RP that gained a boundary, a dependency drawn into another component's boundary (a violation of `/bce`), and dependency growth concentrated in one component — these are the findings worth the user's attention.

### Options

| Option | Effect |
|---|---|
| `<repository>` | git working tree to analyze; default is the current directory |
| `-out <file>` | HTML animation to write; default `bce-evolution.html` in the current directory |
| `-json <file>` | also write the frames as JSON (title, commit count, frames with components, edges, changes) |
| `-max <n>` | keep at most `n` frames, evenly sampled, first and last always kept; the changes are recomputed between the kept frames |
| `-tags` | sample only tagged commits and HEAD — the release-to-release view |
| `-help`, `-version` | usage, version |

Requires JDK 25+ and `git` on the PATH. A run over a few hundred commits takes seconds: file contents are read once per blob through a single `git cat-file --batch` process.

## What the Scanner Sees

- **Components** — a directory whose child is `boundary`, `control`, or `entity` holding source files, per `/bce`'s `[ORGANIZATION].[PROJECT].[COMPONENT].[layer]` layout. With a `boundary` it is a BC, otherwise an RP. The component is named after its directory; in a repository with several modules the module path is prefixed (`service/orders`), in a single-module repository it is dropped.
- **Dependencies** — a Java or Kotlin `import` of another component's package, or a relative `import` in JavaScript or TypeScript that resolves into another component's directory. The target layer is recorded: a dependency into another component's `boundary` is drawn dotted and reported as "into the boundary", because `/bce` forbids it.
- **History** — the first-parent line of `HEAD`, oldest first; merge commits count once, the branches merged into them do not appear. Commits before the first component are skipped.
- **Ignored** — anything under `test`, `tests`, `node_modules`, `target`, `build`, `dist`, and every module whose directory name ends in `-st` (system tests, see `/system-tests`).

### Reading the Page

- Rounded node: BC. Sharp-cornered node: RP. Same blue as `/mermaid` and `/drawio`, so the frames line up with the project's overview diagram.
- Green border: added in this frame. Red dashed, faded: removed in this frame (shown once, then gone). Amber border: kind changed — hover the node for its layers and file count.
- Edges: grey current, green added, red dashed removed, dotted when they end in a boundary.
- Layout is computed once over every component that ever existed, so nodes keep their place across frames; a node that is dragged stays where it is dropped. Callers sit above the components they depend on.
- Play, slider, arrow keys, Home/End, space; the frame number is in the URL hash, so a link can point to one frame.

## Limits

- The scan is structural, not semantic: a renamed component shows as a removal plus an addition, and a component whose directory does not follow the BCE layout is invisible. Say so when the narration would otherwise mislead.
- Dependencies come from imports; references through strings, reflection, configuration, messaging topics, or HTTP are not seen. Where the project has declared wiring (`## Components` in the `/sbce` system doc), use `/bce-diagrams` for the authoritative current state and this skill for the history.
- Wildcard imports resolve to the package, which is enough to find the component and its layer.

## Composition

- `/bce` defines BC, RP, and the layers; the detection rules above are its directory layout applied to history.
- `/bce-diagrams` draws the current state in Mermaid or draw.io — for a README, deliver that for "now" and this skill's page for "how we got here". Both use the same shapes and colours.
- `/java-cli-script` shaped the scanner: a single-file Java 25 script in BCE layer grouping, zero dependencies, editable in place.
- `/web-conventions` shaped the page: semantic HTML, design tokens on `:root` with a dark scheme, reduced-motion respected, no external resources.
