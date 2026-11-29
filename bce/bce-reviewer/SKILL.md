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
- domain vocabulary comes from the project itself — the package doc, REST paths or routes, UI labels, test names, `GLOSSARY.md` — never from model knowledge of the domain; a BC name without a contradicting project source is not a finding
- fixing belongs to the stack skill or `/sbce apply`

## Modes

| Invocation | Scope |
|---|---|
| `full [path]` | findings located below `path` (default: project root) |
| `diff` | uncommitted changes: `git diff HEAD` plus untracked files (`git ls-files --others --exclude-standard`) |
| `diff <ref>` | `git diff <ref>...` plus the working tree — a branch or PR range |
| mode omitted | `diff` when the working tree is dirty, otherwise `full` |

Both modes build the same BC map first, always from the project's top-level package — `path` narrows what is reported, never where the map starts: direct children of the top-level package are BCs; record each BC's layers, the cross-BC dependency edges, and per BC two counts — internal references (file pairs inside the BC that reference each other) and outgoing cross-BC references (file pairs reaching another BC). A reference is one `import`, fully qualified use, or same-package simple-name use per referencing file, counted once per target file, whatever the target's layer.

- `full` reports every finding in the map; with `path`, every finding located below it
- `diff` reports only findings the change creates or worsens: new, moved, or renamed packages and files, added imports, added public control methods, added classes. Carving checks (fan-in/fan-out, cohesion ratio) use the full map as context but are reported only when the diff introduced the edge. Pre-existing findings in touched files collapse to one trailing line.

## Checks

Carving:
- layer-first layout: `boundary`, `control`, `entity` outside a BC (e.g. `app.boundary`)
- BC whose one-line responsibility joins two responsibilities with "and" → split candidate
- BC with a single small class consumed by exactly one other BC → merge candidate
- excessive cross-BC references or shared configuration → split, merge, or rebalance
- cohesion ratio below 1 in a BC with more than one class — more outgoing cross-BC references than internal ones (`0/0` is not a finding) → merge into the referenced BC, or move the reaching code there
- BC with no internal references and more than one class → a folder, not a component; split or merge
- non-trivial code in the root package → dedicated BC

Layering:
- direct child package of a BC other than `boundary`, `control`, `entity` (e.g. `orders/util`, `orders/adapter`) → move its classes into the layer they belong to
- external entry point (protocol handler, transport adapter, UI event handler, CLI entry) outside boundary — a composition root the stack skill declares outside the BCs (e.g. `App` in `java-cli-app`, `main` in `java-cli-script`) is not a finding as long as it only wires controls and calls one boundary; logic or argument parsing in it is
- upward dependency, inside a BC or across BCs: entity → control or boundary, control → boundary
- boundary using another BC's boundary → use that BC's control or entity
- outbound client to an external system (remote API, message producer, third-party service) in a boundary or in a top-level `adapter` / `infrastructure` package → own and wrap it in a control of the BC that needs it
- cross-cutting wrapper (transaction, authorization check, request/response mapping) in control or entity
- anemic entity: state only, its behavior lives in a control
- public control method used only inside its own control package → package-private

Naming, BCs:
- technical or generic name (`util`, `common`, `model`, `dto`, `services`, `helpers`, `api`, `impl`, `core`, `app`, `base`, `shared`, `domain`, `data`, `logic`) → name after the responsibility
- activity suffix (`-management`, `-processing`, `-handling`, `-service`) → the thing managed
- name contradicted by the project's own vocabulary in at least two sources → `?` rename to the project's term
- name narrower or broader than the BC's entities and public controls → `?` rename or split
- no stated responsibility (package doc missing or without one) → write it
- inconsistent form across BC names (singular/plural, case) → `?` one line for the set

Naming, classes:
- meaningless suffix: `*Impl`, `*Service`, `*Manager`, `*Creator`; any name with a `Control` suffix — a type that is the layer itself (`interface Control` in `java-cli-script`) is not a finding
- pattern suffix (`Resource`, `Factory`, `Builder`) on an element not fulfilling that role

## Output

Terminal only; no report file.

```
bce-reviewer diff (HEAD, 7 files): 2 findings
✗ carving  boundary/             layer-first layout → move classes into owning BCs
? layer    orders/entity/Order   anemic, logic in orders/control/Pricer → move into Order
pre-existing: 3 (run full)
```

- header: mode, baseline or path, file count (diff) or BC count (full), finding count
- one line per finding: severity, category (`carving|layer|naming`), location, defect → fix; ~100 characters max
- severity: `✗` rule violation, `?` judgment call (split/merge candidates, anemic entities, excessive coupling, cohesion ratio, vocabulary and name scope)
- order: carving, layer, naming (BCs before classes) — carving errors make layer findings moot
- `full` adds, after the header, one BC map line, `+` joining several targets: `BCs: billing→orders+customers, orders→customers, customers`
- `full` adds one cohesion line, per BC `internal/cross-BC` references, `?` marking a cohesion-ratio finding: `cohesion: orders 14/3 · customers 9/1 · billing 2/7 ?`
- `full` with `path`: BC count, map line, and cohesion line cover only the BCs `path` contains or lies in; edge targets outside them are still named
- clean is one line: `bce-reviewer full: clean (5 BCs)`

## Rules

- every finding names a location and a fix; no finding without evidence in the code
- no prose, no BCE explanations, no praise, no summaries, no restating of rules
- never present a judgment call as a violation
- do not review language style, tests, build or dependency files
- not a gate: never part of `/sbce`, `/continuous-testing`, or a stack verification loop
