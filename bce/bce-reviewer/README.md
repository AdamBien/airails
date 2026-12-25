# bce-reviewer

An [AIrails.dev](https://airails.dev) skill reviewing business component carving and [Boundary-Control-Entity (BCE/ECB)](https://bce.design) layering against the [bce](../bce) rules, with one line per finding and one line when clean.

## Scope

- BC carving: layer-first layouts, split and merge candidates, coupling, and the per-BC cohesion ratio (internal vs. cross-BC references)
- Layering: non-layer packages inside a BC, entry points outside boundary, upward dependencies, cross-BC boundary use, outbound clients outside control, misplaced cross-cutting concerns, anemic entities, control visibility
- Subsystems: nesting in the host, host access past the boundary or from outside a control, references back to the host; the inside of a subsystem is reviewed only when the path points into it or the diff changes it
- Naming: BC names against the project's own vocabulary and responsibility statements, technical, generic, and activity names, suffix bans from `bce`
- Extension: abstractions with a single realization, parameters every caller passes the same value for
- Full review of a codebase, or incremental review of uncommitted changes or a git range

Review only — no code changes, no report file, not part of any verification loop.

## Composition

Composes `bce` as rule source with a stack skill (`microprofile-server`, `java-cli-app`, `web-components`, `aws-cdk`) supplying stack layer rules. Stack conventions, tests, and build files are out of scope.

## Usage

```
/bce-reviewer              # diff if the working tree is dirty, full otherwise
/bce-reviewer full
/bce-reviewer full src/main/java/airhacks/orders   # findings below the path only
/bce-reviewer full src/main/java/airhacks/zdb      # an embedded subsystem as a system of its own
/bce-reviewer diff         # uncommitted changes
/bce-reviewer diff main    # branch range
```
