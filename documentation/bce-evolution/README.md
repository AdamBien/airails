# bce-evolution

An [AIrails.dev](https://airails.dev) skill animating how the business components (BCs) and realization packages (RPs) of a [Boundary-Control-Entity (BCE/ECB)](https://bce.design) application evolved over the project's git history. A bundled single-file Java 25 script walks the commits, detects the components in each one and writes a self-contained HTML timeline; the skill narrates the milestones.

## Scope

- One frame per structural change on the first-parent line: a component added, removed, promoted from RP to BC or demoted, a cross-component dependency added or removed. Commits that only change code inside components produce no frame
- Components are detected from the BCE directory layout (`[COMPONENT]/boundary|control|entity`), dependencies from Java/Kotlin imports and relative JavaScript/TypeScript imports into another component; a dependency into another component's boundary is flagged
- Test, system-test (`-st`), build and dependency trees are ignored
- The page keeps a fixed layout across frames, so nodes never jump; it offers play, a slider, keyboard navigation, a per-commit change list, dark mode, and draggable nodes, with no external resources
- A text report on stdout lists every frame and its changes — the agent's source for the narration, and useful on its own in a terminal

Not for a diagram of the current state — that is [bce-diagrams](../bce-diagrams).

## Composition

- [`bce`](../../bce/bce) defines BC, RP and the layers; the detection is its directory layout applied to history
- [`bce-diagrams`](../bce-diagrams) draws the current state; the same shapes and colours are used here, so both fit one README
- [`java-cli-script`](../../java/java-cli-script) shaped the bundled scanner, [`web-conventions`](../../web/web-conventions) the generated page

## Usage

```
/bce-evolution                                  # the current repository
/bce-evolution ~/work/orders -out docs/bce-evolution.html
/bce-evolution -tags                            # one frame per release
```

Or by intent: `how did the BCs of this project evolve?`, `animate the architecture over time`, `when was the pricing RP introduced?`

The scanner can be run directly:

```
java scripts/zbcevolution <repository> [-out <file>] [-json <file>] [-max <n>] [-tags]
```

Requires JDK 25+ and git.
