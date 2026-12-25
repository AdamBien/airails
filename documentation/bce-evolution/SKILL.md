---
name: bce-evolution
description: Animate how the business components (BCs) and realization packages (RPs) of a BCE project evolved over its git history — one frame per commit that adds, removes, promotes, or demotes a component or changes a cross-component dependency. Produces a self-contained HTML timeline, optionally Markdown, plus a text report; on request a spoken narration script for a podcast or course episode. Bundled scanner `scripts/zbcevolution` (Java 25, git). Use when asked how the architecture, the BCs, or their dependencies changed over time, for an architecture timeline, an animated BC diagram, a retrospective, or when a BC was introduced or removed. Triggers on "BC evolution", "architecture evolution", "how did the BCs evolve", "BC history", "component timeline", "animate the architecture", "architecture over time", "when was this BC added", "architecture changelog", "narrate the architecture history", "podcast script of the evolution", "spoken retrospective". Not for a diagram of the current state — use `bce-diagrams`.
argument-hint: "[repository path] [scanner options] [narrate]"
---

# BCE Evolution

Show how the components of a [BCE](https://bce.design) application came to be: which commits introduced, removed, promoted, or demoted a BC or RP, and when cross-component dependencies appeared. The bundled scanner walks the git history and writes the result as an animated page, as a Markdown document, or as both; this skill narrates it — in a few sentences by default, or as a full spoken script in `narrate` mode.

## BCE Terminology

- **Business Component (BC)**, **Realization Package (RP)**, **boundary**, **control**, **entity** — as defined by `/bce`: a BC has a boundary, an RP has none; the kind is a property that can change over time, which is exactly what this skill makes visible.
- **Subsystem** — as defined by `/bce`: a complete BCE system with its own top-level package beside the host's. It is one opaque node here; its own components and their history belong to its own repository.
- **Frame** — the component graph at one commit: components with their kind and layers, and the dependencies between them.
- **Structural change** — a commit whose graph differs from the previous frame's. Commits that only change code inside components produce no frame.

## Workflow

1. **Locate the repository** — the project root the user names, or the current working tree. The scanner reads git objects only; it never checks anything out and works on a dirty tree.
2. **Run the scanner** — `<this skill's directory>/scripts/zbcevolution <repository> -out <file>` (the script is executable; `java --source 25 <script> …` is the same). Write the page next to the project's other documentation or into a scratch location when the user only wants to look; never into `src/`. Add `-md <file>` when the history is wanted as text — the Markdown document carries every frame with its changes and its component graph, so it can be committed next to the README, quoted in an ADR, or read by an agent without a browser. Add `-json <file>` when the frames are needed as data, e.g. for a custom rendering.
3. **Read the report** — stdout lists every frame with its date, commit, subject, component counts, and the changes it introduced. This is the agent's source for the narration; it needs no second scan.
4. **Deliver** — open the page for the user (or publish it as an artifact where the host supports that), or hand over the Markdown document when text was asked for, and narrate the milestones in a few sentences: the first components, each addition and removal, promotions and demotions, the commits where dependencies arrived, and the shape at HEAD. Point out an RP that gained a boundary, a dependency marked as a violation of `/bce` (see "What the Scanner Sees"), the commit that embedded or removed a subsystem, and dependency growth concentrated in one component — these are the findings worth the user's attention.

5. **Narrate for the ear in `narrate` mode** — entered with the word `narrate` among the arguments (`/bce-evolution narrate`, `/bce-evolution ~/work/orders narrate`) or by intent: a spoken version, a podcast script, a spoken retrospective, input for a `/bce-episode` or `/io-episode`. Run steps 1–3 as usual, then follow `references/narration.md`: chapters instead of frames, spoken forms instead of symbols, and the intent read from the package docs as they were in each frame's commit where the project uses `/sbce`. Write the script as a Markdown file next to the other output (`bce-evolution-narration.md` unless the user names one); the page and document are still produced. `narrate` is a mode of this skill, not a scanner option — the scanner rejects it.

### Arguments

The skill's arguments are the scanner's options plus one mode word; everything except `narrate` is passed to the scanner unchanged.

| Mode | Effect |
|---|---|
| `narrate` | also write the spoken narration script per `references/narration.md` (step 5); handled by the skill, never passed to the scanner |

| Scanner option | Effect |
|---|---|
| `<repository>` | git working tree to analyze; default is the current directory |
| `-out <file>` | HTML animation to write; default `bce-evolution.html` in the current directory |
| `-md <file>` | also write the frames as a Markdown document — the text equivalent of the page, see below |
| `-json <file>` | also write the frames as JSON (title, commit count, frames with components, edges, changes) |
| `-max <n>` | keep at most `n` frames, evenly sampled, first and last always kept; the changes are recomputed between the kept frames |
| `-tags` | sample only tagged commits and HEAD — the release-to-release view |
| `-help`, `-version` | usage, version |

Requires JDK 25+ and `git` on the PATH. A run over a few hundred commits takes seconds: file contents are read once per blob through a single `git cat-file --batch` process.

## What the Scanner Sees

- **Components** — a directory whose child is `boundary`, `control`, or `entity` holding source files, per `/bce`'s `[ORGANIZATION].[PROJECT].[COMPONENT].[layer]` layout. With a `boundary` it is a BC, otherwise an RP. The component is named after its directory; in a repository with several modules the module path is prefixed (`service/orders`), in a single-module repository it is dropped.
- **Dependencies** — a Java or Kotlin `import` of another component's package, or a relative `import` in JavaScript or TypeScript that resolves into another component's directory. The layers at both ends are recorded. A dependency `/bce` forbids is drawn dotted and reported with its reason:
  - "into the boundary" — into the `boundary` of another component of the same system
  - "past the boundary" — into a subsystem's `control` or `entity`
  - "not from a control" — into a subsystem from the host's `boundary` or `entity`
  - "into the host" — from a subsystem into its host
- **Subsystems** — in Java and Kotlin, a sibling of the application's top-level package in the same source root whose children are components. The host is the sibling present at `HEAD` that is named after the repository or its module; without such a name the one that came first, then the largest. The roles are decided once for the whole history. A control calling a subsystem's `boundary` is no violation. A change inside a subsystem produces no frame.
- **History** — the first-parent line of `HEAD`, oldest first; merge commits count once, the branches merged into them do not appear. Commits before the first component are skipped.
- **Ignored** — anything under `test`, `tests`, `node_modules`, `target`, `build`, `dist`, and every module whose directory name ends in `-st` (system tests, see `/system-tests`).

### Reading the Page

- Rounded node: BC. Sharp-cornered node: RP. Same blue as `/mermaid` and `/drawio`, so the frames line up with the project's overview diagram.
- Green border: added in this frame. Red dashed, faded: removed in this frame (shown once, then gone). Amber border: kind changed — hover the node for its layers and file count.
- Grey node labeled `«subsystem»`: a subsystem — hover it for its components.
- Edges: grey current, green added, red dashed removed, dotted when `/bce` forbids them.
- Layout is computed once over every component that ever existed, so nodes keep their place across frames; a node that is dragged stays where it is dropped. Callers sit above the components they depend on.
- Play, slider, arrow keys, Home/End, space; the frame number is in the URL hash, so a link can point to one frame.

### Reading the Document

- Header: repository, commit count, number of frames, then an index table with one row per frame — date, short commit, subject, and the BC, RP, and dependency counts after the commit, with a subsystem column when the history has one. The table is the slider: scan it for the commit where a count jumps.
- One `## Frame n — date — subject` section per frame: the commit line (short sha, author, tags), the change list with the same symbols as the terminal report (`+` added, `−` removed, `↑` promoted, `↓` demoted, dependencies as `from → to`), and the component graph after the commit.
- Components are written in `/outline` line shape, one line per component: `- orders — boundary, control, entity; 12 files → pricing, billing (into the boundary)`. An RP is marked `(RP)`; the layers and file count stand where the outline would put the responsibility, which the scan cannot know. Dependencies follow `→` on the line of the component that depends; a reason in parentheses, such as `(into the boundary)`, marks a `/bce` violation the page draws dotted. A subsystem is marked `(subsystem)` and lists its components instead of layers.
- A removed component appears in the change list of the frame that removed it and is absent from that frame's component list — the same as the page after the fade.
- The last section is the structure at HEAD, even when HEAD itself changed no structure.

## Limits

- Two packages that coexist while an application moves from one top-level package to another look like a host and a subsystem in those commits; a move in one commit does not.
- A subsystem reached only through a platform API, such as a JDBC address, has a node but no edge.
- The scan is structural, not semantic: a renamed component shows as a removal plus an addition, and a component whose directory does not follow the BCE layout is invisible. Say so when the narration would otherwise mislead.
- Dependencies come from imports; references through strings, reflection, configuration, messaging topics, or HTTP are not seen. Where the project has declared wiring (`## Components` in the `/sbce` system doc), use `/bce-diagrams` for the authoritative current state and this skill for the history.
- Wildcard imports resolve to the package, which is enough to find the component and its layer.

## Composition

- `references/narration.md` — the spoken version: sources, chaptering, spoken forms, and how to state intent without overclaiming. Read in `narrate` mode, i.e. when the argument `narrate` is given or the user asks for a podcast script, a spoken retrospective, or episode input.
- `/sbce` keeps the intent the narration draws on: responsibility lines, `## Decisions`, the system doc's mission and `## Components`.
- `/bce-episode` and `/io-episode` take the narration as input for a transcript draft; this skill never writes episode files.
- `/bce` defines BC, RP, and the layers; the detection rules above are its directory layout applied to history.
- `/bce-diagrams` draws the current state in Mermaid or draw.io — for a README, deliver that for "now" and this skill's page for "how we got here". Both use the same shapes and colours.
- `/java-cli-script` shaped the scanner: a single-file Java 25 script in BCE layer grouping, zero dependencies, editable in place.
- `/web-conventions` shaped the page: semantic HTML, design tokens on `:root` with a dark scheme, reduced-motion respected, no external resources.
- `/outline` owns the line shape the Markdown document uses for each frame's components; the responsibility slot carries the layers and file count because the scan has no responsibilities to state.
