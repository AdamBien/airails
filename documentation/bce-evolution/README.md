# bce-evolution

An [AIrails.dev](https://airails.dev) skill animating how the business components (BCs) and realization packages (RPs) of a [Boundary-Control-Entity (BCE/ECB)](https://bce.design) application evolved over the project's git history. A bundled single-file Java 25 script walks the commits, detects the components in each one and writes a self-contained HTML timeline, optionally with the same frames as a Markdown document; the skill narrates the milestones.

## Scope

- One frame per structural change on the first-parent line: a component added, removed, promoted from RP to BC or demoted, a cross-component dependency added or removed. Commits that only change code inside components produce no frame
- Components are detected from the BCE directory layout (`[COMPONENT]/boundary|control|entity`), dependencies from Java/Kotlin imports and relative JavaScript/TypeScript imports into another component; a dependency the `bce` rules forbid is flagged with its reason
- An embedded subsystem — a sibling of the application's top-level package with components of its own — is one opaque node; a control calling its boundary is legitimate, any other access is flagged
- Test, system-test (`-st`), build and dependency trees are ignored
- The page keeps a fixed layout across frames, so nodes never jump; it offers play, a slider, keyboard navigation, a per-commit change list, dark mode, and draggable nodes, with no external resources
- `-md` writes the frames as a Markdown document — index table, one section per frame with its changes and the component graph after the commit in [outline](../outline) line shape — the text equivalent of the page for a README, an ADR, or an agent without a browser
- A text report on stdout lists every frame and its changes — the agent's source for the narration, and useful on its own in a terminal
- In `narrate` mode the agent also writes a spoken version — chapters instead of frames, plain prose instead of symbols, intent read from the [`sbce`](../../bce/sbce) package docs as they were in each commit — as input for a podcast-style recording or a course episode; see [references/narration.md](references/narration.md). The mode is the skill's, not the scanner's

Not for a diagram of the current state — that is [bce-diagrams](../bce-diagrams).

## Composition

- [`bce`](../../bce/bce) defines BC, RP and the layers; the detection is its directory layout applied to history
- [`bce-diagrams`](../bce-diagrams) draws the current state; the same shapes and colours are used here, so both fit one README
- [`java-cli-script`](../../java/java-cli-script) shaped the bundled scanner, [`web-conventions`](../../web/web-conventions) the generated page, [`outline`](../outline) the component lines of the Markdown document

## Usage

```
/bce-evolution                                  # the current repository
/bce-evolution ~/work/orders -out docs/bce-evolution.html
/bce-evolution -tags                            # one frame per release
/bce-evolution -md docs/bce-evolution.md         # the same history as text
/bce-evolution narrate                          # plus the spoken script, bce-evolution-narration.md
/bce-evolution ~/work/orders narrate -out docs/bce-evolution.html
```

Or by intent: `how did the BCs of this project evolve?`, `animate the architecture over time`, `when was the pricing RP introduced?`, `describe the architecture changes as text`, `write the podcast script of how the architecture evolved`, `narrate the BC history for the next episode`

The scanner can be run directly:

```
scripts/zbcevolution <repository> [-out <file>] [-md <file>] [-json <file>] [-max <n>] [-tags]
```

It knows no `narrate`; the narration is written by the agent from the scanner's report.

Requires JDK 25+ and git.
