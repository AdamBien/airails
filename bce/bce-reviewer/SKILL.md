---
name: bce-reviewer
argument-hint: full|diff [path-or-git-ref]
description: Review business component (BC) carving and Boundary-Control-Entity layering against the `/bce` rules and answer with the shortest possible feedback — one line per finding, one line when clean. Two modes, `full` for the whole codebase and `diff` for an incremental review of uncommitted changes or a git range. Stack-neutral; composes with `/bce` as rule source and the stack skill (microprofile-server, java-cli-app, web-components, aws-cdk) for stack layer rules. Use whenever BCE structure must be checked — triggers on "BCE review", "review the architecture", "review BC carving", "check the BC layout", "check layering", "is this BCE compliant", "review my changes for BCE", "/bce-reviewer". Not for code style or conventions (the stack and conventions skills own those), not for tests or build files, and never for fixing.
---

Verify the BCE structure of $ARGUMENTS and report as briefly as possible. Review only; never modify code.

## Composition

- the pattern derives from Ivar Jacobson's Boundary-Control-Entity (OOSE, 1992)
- rules come from `/bce`; this skill owns only the procedure, the output format, and the `?` heuristics that apply those rules
- the composed stack skill supplies the stack layer rules (e.g. "JAX-RS resources are boundary classes") and what counts as an external entry point; what it explicitly allows is not a finding
- dependencies are read from the source as the stack expresses them: Java `import`, ES module `import … from`, fully qualified references, and same-package types, which Java uses by simple name without an `import`
- the package doc is the file the stack skill names for a BC's responsibility — `package-info.java` in Java, `package-info.md` in web; an SBCE spec lives in it
- domain vocabulary comes from the project itself — the package doc, REST paths or routes, UI labels, test names, `GLOSSARY.md` — never from model knowledge of the domain; a name without a contradicting project source is not a finding
- fixing belongs to the stack skill or `/sbce apply`

## Modes

| Invocation | Scope |
|---|---|
| `full [path]` | findings located below `path` (default: project root) |
| `diff` | uncommitted changes: `git diff HEAD` plus untracked files (`git ls-files --others --exclude-standard`) |
| `diff <ref>` | `git diff <ref>...` plus the working tree — a branch or PR range |
| mode omitted | `diff` when the working tree is dirty, otherwise `full` |

Both modes build the same BC map first, always from the top-level package of the reviewed system, by default the project's — `path` narrows what is reported, never where the map starts: direct children of the top-level package are components — a BC when it has a `boundary` layer, otherwise a realization package (RP, `/bce`); the checks below say BC for both kinds unless one names the RP; record each component's layers, the cross-BC dependency edges, and per BC two counts — internal references (both files in the BC) and outgoing cross-BC references (the target file in another BC). A reference is a directed pair of files, one using the other by `import`, fully qualified name, or same-package simple name: it counts once however often the use occurs and whatever the target's layer, and A→B and B→A are two references. Files in the top-level package belong to no BC; references to or from them count in neither.

A sibling of the project's top-level package, in the same source tree and build, whose direct children are components is a subsystem (`/bce`); the project — the package the build starts or is named after — is its host. A sibling without components is vendored source and is not reviewed. Each system has a map of its own:

- the host's map records which host component uses which BC of the subsystem; these references count in neither of the two counts
- the inside of a subsystem is not reported, only a missing origin and the edges between it and its host, with two exceptions:
  - `path` lies in the subsystem → the map starts at the subsystem's top-level package, and it is reviewed as a system of its own
  - `diff` changes a subsystem that exists at the baseline → findings the change creates or worsens inside it are reported; a `diff` that adds the whole subsystem reports a missing origin and its edges only

What each mode reports:

- `full` reports every finding in the map; with `path`, every finding located below it
- `diff` reports only findings the change creates or worsens: new, moved, renamed, or deleted packages and files, added imports, added public control methods, added classes and interfaces, added or renamed operations, parameters, and fields. Carving checks that count references use the full map as context and are reported only when the change added or removed a reference they count. Pre-existing findings in touched files collapse to one trailing line.

## Checks

A check is `✗` unless marked `?`.

Carving:
- layer-first layout: `boundary`, `control`, `entity` outside a BC (e.g. `app.boundary`)
- BC whose one-line responsibility joins two responsibilities with "and" → `?` split candidate
- BC with a single small class consumed by exactly one other BC → `?` merge candidate
- excessive cross-BC references: a BC with internal references but more outgoing cross-BC ones (cohesion ratio below 1) → `?` merge into the most referenced BC, or move the reaching code there
- BC with more than one class and no internal references → `?` a folder, not a component; split or merge
- configuration shared by several BCs → `?` merge them, or move it to the BC that owns it
- code in the top-level package beyond trivial single-class plumbing (domain or protocol semantics, more than one operation) → dedicated component
- `boundary` layer no entry point from outside the system reaches — the stack skill says what counts as one — only other components → `?` drop the boundary, it is an RP; for a subsystem, its host counts as outside the system
- subsystem nested in the host: a direct child of the top-level package whose own children are components → move it beside the host's top-level package
- subsystem without a stated origin and version — in Java `@Origin` on its top-level package (`/java-conventions`), elsewhere a decision in the host's system doc → `?` state both
- class with a comment naming the repository it was copied from, but no version → `?` add the version, in Java with `@Origin`

Layering:
- direct child package of a BC other than `boundary`, `control`, `entity` (e.g. `orders/util`, `orders/adapter`), unless the nested-subsystem check reports it → move its classes into the layer they belong to
- external entry point (protocol handler, transport adapter, UI event handler, CLI entry) outside boundary — a composition root the stack skill declares outside the BCs (e.g. `App` in `java-cli-app`, `main` in `java-cli-script`) is not a finding as long as it only wires controls and calls one boundary; logic or argument parsing in it is
- upward dependency, inside a BC or across BCs of the same system: entity → control or boundary, control → boundary
- boundary using the boundary of another BC of the same system → use that BC's control or entity
- host using a subsystem's control or entity → call one of the subsystem's boundaries
- host boundary or entity calling a subsystem → call it from a control
- subsystem using its host → remove the reference; the host passes in what the subsystem needs. The host's `@Origin` on the subsystem's top-level package is not a finding
- outbound client to an external system (remote API, message producer, third-party service) in a boundary or in a top-level `adapter` / `infrastructure` package → own and wrap it in a control of the BC that needs it
- cross-cutting wrapper (transaction, authorization check, request/response mapping) in control or entity
- anemic entity: state only, its behavior lives in a control → `?` move the behavior into the entity
- public control method used only inside its own control package → package-private, or the language equivalent

Naming, components:
- technical or generic name (`util`, `common`, `model`, `dto`, `services`, `helpers`, `api`, `impl`, `core`, `app`, `base`, `shared`, `domain`, `data`, `logic`) → name after the responsibility
- activity suffix (`-management`, `-processing`, `-handling`, `-service`) → the thing managed
- name contradicted by the project's own vocabulary in at least two sources → `?` rename to the project's term
- name narrower or broader than the BC's entities and public controls → `?` rename or split
- no stated responsibility (package doc missing or without one) → write it
- inconsistent form across BC names (singular/plural, case) → `?` one line for the set

Naming, classes:
- meaningless suffix: `*Impl`, `*Service`, `*Manager`, `*Creator`; any name with a `Control` suffix — a type that is the layer itself (`interface Control` in `java-cli-script`) is not a finding
- pattern suffix (`Resource`, `Factory`, `Builder`) on an element not fulfilling that role

Naming, members — operations visible outside their type, their parameters, and entity fields; locals and private members are not reviewed:
- name contradicted by the project's own vocabulary in at least two sources, as a synonym or an abbreviation of the project's term → `?` rename to the project's term
- placeholder name (`data`, `info`, `item`, `result`, `value`, `process`, `handle`, `execute`) where the project's vocabulary has a term for the concept → `?` rename to that term
- one concept under two names across components (`customer` in one, `client` in another) → `?` one line for the set, the project's term

Extension — variation points no requirement states (`/bce`: regenerate, don't extend):
- abstraction with exactly one realization outside the tests — an interface with one implementation, an abstract type with one subtype → `?` fold it into the realization; a type the runtime implements (a declarative client or repository the stack skill requires as an interface) is not a finding
- host type that only forwards to a subsystem's boundary → `?` call the boundary directly
- parameter of an operation visible outside its type for which every caller passes the same value → `?` inline the value and drop the parameter

## Output

Terminal only; no report file.

```
bce-reviewer diff (HEAD, 7 files): 2 findings
✗ carving  boundary/             layer-first layout → move classes into owning BCs
? layer    orders/entity/Order   anemic, logic in orders/control/Pricer → move into Order
pre-existing: 3 (run full)
```

- header: mode, baseline or path, file count (diff) or BC count (full), finding count
- one line per finding: severity, category (`carving|layer|naming|extension`), location, defect → fix; ~100 characters max
- severity: `✗` rule violation, `?` judgment call, as marked in Checks
- location: path below the top-level package without file extension, a directory for a package, `Type.member` for a member; `:line` appended when the defect is one reference; a location inside a subsystem is prefixed with its name: `zdb:recovery/boundary/Databases`
- fix: one, chosen from the alternatives a check offers
- order: carving, layer, naming (BCs, then classes, then members), extension — carving errors make layer findings moot
- `full` adds, after the header, one BC map line, `+` joining several targets: `BCs: billing→orders+customers, orders→customers, customers`
- `full` adds one cohesion line, per BC `internal/cross-BC` references, `?` marking a BC with a ratio or folder finding: `cohesion: orders 14/3 · customers 9/1 · billing 2/7 ?`
- `full` adds, only when there is a subsystem, one line naming the edges from the host: `subsystems: zdb (memory→sessions)`; the BC count, map line, and cohesion line cover the host only
- `full` with `path`: BC count, map line, and cohesion line cover only the BCs `path` contains or lies in; edge targets outside them are still named
- clean is one line: `bce-reviewer full: clean (5 BCs)`

## Rules

- every finding names a location and a fix; no finding without evidence in the code
- no prose, no BCE explanations, no praise, no summaries, no restating of rules
- never present a judgment call as a violation
- do not review language style, tests, build or dependency files
- not a gate: never part of `/sbce`, `/continuous-testing`, or a stack verification loop
