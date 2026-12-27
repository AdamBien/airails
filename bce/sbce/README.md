# sbce

An [AIrails.dev](https://airails.dev) skill for **[SBCE](https://sbce.space)** (pronounced *"space"*) — Spec-driven
BCE — the workflow where one capability spec equals one business component (same name) and the
spec is the boundary contract. One slash-invocable skill, two modes: `new → apply`
(declare → converge).

## Scope

- One skill, two modes — invoke as `/sbce new|apply <capability-or-feature>` (or by intent):
  - **new** (declare) — author the spec into the BC's package doc (`package-info.java` / `package-info.md`) and scaffold the BC's empty `boundary/control/entity` dirs. Accepts a BC name (one precise spec) **or** a natural-language feature description that decomposes into one or several BCs — coining new ones or extending existing specs, after you confirm the carving
  - **apply** (converge) — close the gap between spec and BC, then loop the stack's test suite until green (the kubectl/terraform "make it so" step)
- The identity is the **BC name** (`checkout`); the spec **is** the BC's package doc, co-located with the code — Java: `package-info.java` (`///` Markdown, [JEP 467](https://openjdk.org/jeps/467)), web: `package-info.md`, single-file script: the leading `///` doc comment. No separate `specs/` tree
- **Specification vs. realization** — a BC is specification plus realization: a spec covers what is reachable from outside the system: boundary operations, EARS requirements, entities. Everything behind the boundary — `control` and `entity` in any BC, and realization packages (control and/or entity without a boundary, called only by other components) — is realization: no spec and no requirement ids of its own; how it is tested is the stack skill's call
- **Parallel by construction** — spec, code, and tests live in the BC's own package, and the task list is *read* as the spec↔code gap, never persisted. Teams converge distinct BCs concurrently with no central spec tree, tasks file, or merge-back step to serialize on; coordination concentrates in the one shared artifact — the system doc — exactly where cross-BC coupling is declared
- An **optional system doc** one altitude up — the base package's `package-info` — holds cross-BC concerns that have no other home: a one-line mission, an optional aspirational vision, the concrete BC-to-BC wiring and integration events, system-wide invariants, the **ubiquitous language** (shared domain nouns defined once — name plus one-line intent, no fields, no types — so each BC's `## Entities` stays terse), an append-only **decision log** (`Dn` — confirmed choices with their rejected alternatives, so later runs never re-litigate them), and the composed stack. Add it only when a real cross-cutting concern appears; a one-BC system needs none. Template: [references/system-doc-template.md](references/system-doc-template.md)
- An **optional top-level `README.md`** — a human on-ramp that *projects* the specs: a generated block (mission, vision, BC map) regenerated on `apply` inside `<!-- sbce:generated -->` markers, plus hand-maintained sections no spec covers (`## Conventions` for project-local standards, build/run via the stack skill). Never a source of truth. It also **doubles as the optional inception seed** `/sbce new` (no argument) reads to bootstrap the vision and specs. Template: [references/readme-template.md](references/readme-template.md)
- An embedded **subsystem** ([`bce`](../bce)) keeps its own specs and system doc; the host's system doc declares only which component calls it through which BC, and why it is embedded; the origin and version it was copied from are stated on its top-level package, in Java with `@Origin`. Its BCs are addressed as `/sbce apply <bc-name> in <subsystem>`
- Stack-neutral — owns only the workflow and the spec↔BC mapping; no transport, types, or framework verbs in a spec
- No binary required: the **stack's own test loop is the oracle for "done"**.
## Composition

`sbce` is technology-agnostic: the only architecture it relies on are the [`bce`](../bce)
principles. It owns the workflow and the spec↔BC mapping; it delegates everything else, so
install these alongside it (all ship via airails `installSkills`):

- [`bce`](../bce) — the technology-neutral architecture contract (BCE layering, naming) every
  spec and BC is held against.
- [`ears-tests`](../ears-tests) — the EARS→table-driven test transform; turns each `Rn.m` into one labeled row, preserving the spec↔test trace.
- [`capability-brief`](../capability-brief) *(optional, upstream)* — a use case or user story
  completed with the domain owner, so `new` authors the spec in one shot instead of interviewing.
- [`system-brief`](../system-brief) *(optional, further upstream)* — the mission, actors and the
  carving into capabilities, confirmed with the stakeholders once; each capability line feeds
  `capability-brief`, the rest seeds the system doc; technology choices the stakeholders stated
  arrive as notes and are offered as `Dn`s.
- [`code-to-sbce`](../code-to-sbce) *(optional, reverse direction)* — proposes the spec delta for
  code that changed first and writes it after one confirmation.
- [`sbce-to-briefs`](../sbce-to-briefs) *(optional, projection)* — regenerates use cases and the
  system brief from the package docs, for analysts and their tools.
- a **stack skill** — a technology-specific *implementation* of the `bce` principles, adding
  code idioms *and* verification: [`java-cli-script`](../../java/java-cli-script)
  (single-file Boundary/Control/Entity layer grouping), [`java-cli-app`](../java-cli-app)
  (`zunit`/`zb`), [`microprofile-server`](../microprofile-server) (integration + system tests),
  [`aws-cdk`](../aws-cdk) (synthesis tests + parameterized JUnit 5 rows),
  [`web-components`](../../web/web-components) (system tests + Playwright), or
  [`web-static`](../../web/web-static) / [`web-sprinkles`](../../web/web-sprinkles)
  (`checks.md` manifest + Chrome DevTools / Lighthouse).

Read as a whole, the composition is a stepwise refinement from one system down to its code: each
skill adds one kind of decision and specializes, never contradicts, the ones above it. All but the
last are stack-neutral, so the stack skill is interchangeable. `bce` and the stack skill together
are the realization of a spec: `bce` owns its structure, the stack skill its implementation.

| Skill | Term | Question | Commits to | Neutral to |
|---|---|---|---|---|
| [`system-brief`](../system-brief) | Purpose | Why this system, for which actors, which capabilities | mission, vision, actors, scope boundary, capability list, success measures | a capability's inside, structure and stack |
| [`capability-brief`](../capability-brief) | Intent | Why, for whom | actors, outcome, failures | structure and stack |
| `sbce` | Contract | What is promised | EARS statements, operations, entities; one capability is one BC | structure rules and stack |
| [`bce`](../bce) | Structure | Where it lives, and what makes the cut good | BC per responsibility, layer semantics, cohesion and coupling rules, entity requirements, naming | stack |
| stack skill, e.g. [`microprofile-server`](../microprofile-server), [`web-components`](../../web/web-components), [`java-cli-app`](../java-cli-app), [`aws-cdk`](../aws-cdk) | Implementation | How it is built | runtime, layout, build, test loop | nothing |

`sbce` never names a runner or a test kind; it asks the stack skill "are you green?". The spec
format and rules live in [SKILL.md](SKILL.md).

```mermaid
graph TD
    SBCE([sbce<br>workflow + spec↔BC mapping])
    BCE([bce<br>architecture contract])
    EARS([ears-tests<br>EARS→table-driven tests])
    Brief([capability-brief<br>use case / user story])
    System([system-brief<br>mission + carving])

    subgraph StackSkills[stack skills]
        JavaScript([java-cli-script])
        JavaCli([java-cli-app])
        MicroProfile([microprofile-server])
        AwsCdk([aws-cdk])
        WebComponents([web-components])
        WebStatic([web-static])
        WebSprinkles([web-sprinkles])
    end

    System -->|one line per capability| Brief
    System -->|mission, language, decisions| SBCE
    Brief -->|one-shot input to new| SBCE
    SBCE -->|relies on| BCE
    SBCE -->|delegates spec→test| EARS
    SBCE -->|"are you green?"| StackSkills
    JavaScript -->|implements| BCE
    JavaCli -->|implements| BCE
    MicroProfile -->|implements| BCE
    AwsCdk -->|implements| BCE
    WebComponents -->|implements| BCE
    WebStatic -->|implements| BCE
    WebSprinkles -->|implements| BCE

    classDef workflow fill:#dae8fc,stroke:#6c8ebf,color:#000
    classDef contract fill:#d5e8d4,stroke:#82b366,color:#000
    classDef transform fill:#e1d5e7,stroke:#9673a6,color:#000
    classDef stack fill:#fff2cc,stroke:#d6b656,color:#000
    classDef intent fill:#ffe6cc,stroke:#d79b00,color:#000
    classDef purpose fill:#f8cecc,stroke:#b85450,color:#000
    class SBCE workflow
    class Brief intent
    class System purpose
    class BCE contract
    class EARS transform
    class JavaScript,JavaCli,MicroProfile,AwsCdk,WebComponents,WebStatic,WebSprinkles stack
```

## Usage

Invoke `/sbce <mode> <bc-name>` (or just describe the intent — "declare a checkout
capability", "converge this BC to its spec"). Run the lifecycle in order:

1. **Declare** — `/sbce new checkout` *(BC name)* or
   `/sbce new "let a customer check out a cart"` *(feature description)*.
   The two forms differ by altitude, not workflow: the feature description is **intent-level** —
   domain language, no architecture presumed, so a PM/BA *or* a dev can drive it and the skill
   proposes the carving — while the BC name is **structure-level** — a developer entry point
   where the carving is already decided. Both land on the same artifact: one spec per BC.
   If the input is vague, `new` first **loops clarifying questions until no boundary op or EARS
   requirement has to be guessed** — the spec is the test oracle, so it's never invented from
   ambiguity. A **brief** — a use case or user story authored with
   [capability-brief](../capability-brief) — is that loop already run with the domain owner:
   `new` treats its `## Capability` as the confirmed carving and asks only what its `## Open issues`
   lists. A BC name then writes the spec into the BC's package doc
   (`package-info.java` as `///` Markdown, or `package-info.md` in web) and asks the stack skill to
   scaffold the BC's `boundary/control/entity` dirs. A feature description scans existing BCs,
   proposes a set (new ones + existing to extend) for you to confirm, then authors/extends one
   package doc per BC. Fill in the spec: boundary operations, requirements as EARS statements.
   Format: [references/spec-template.md](references/spec-template.md).
2. **Converge** — `/sbce apply checkout`
   Reads the gap **both directions** and closes it, bounded to ≤3 passes: *spec→code* adds the
   missing boundary methods, a traceable test per EARS id, and the code to pass them; *code→spec*
   surfaces drift — an undeclared method, an orphan trace id, an `entity` type absent from the spec
   — for you to declare, delete, or adopt with one confirmation through
   [`code-to-sbce`](../code-to-sbce); never silently absorbed into the spec. Loops the stack's tests
   until green. Idempotent — re-run any time; an in-sync, green BC is a no-op.

Omit the mode and the skill infers it: a BC name or a feature description with no spec yet →
`new`; spec exists but not green → `apply`.

## Example Prompts

Each line below is a **complete prompt**: mode + BC name (or feature description) plus optional
free-form instructions that steer how the skill runs the mode — within its rules (confirm-first,
spec as source of truth, the stack's test loop as oracle).

- `/sbce new [BC name] — author the spec from the existing code as ground truth; flag anything that looks like a bug rather than intent instead of speccing it.`

  Brownfield adoption (structure-level — dev): reverse-engineer the spec for a BC that already has code but no package
  doc. The steering text grounds the clarify loop in the code instead of Q&A, and suspected bugs
  are surfaced for the user to decide — never silently codified as requirements.

- `/sbce new "let a customer check out a cart"`

  Feature declaration (intent-level — PM/BA or dev): decompose the description into BCs (new +
  existing to extend), confirm the carving, then author one package-doc spec per BC.

- `/sbce new shop-brief.md`

  One-shot declaration from a brief (intent-level — PM/BA): the use case or user story was
  completed with [capability-brief](../capability-brief) — `/capability-brief uc "…"` or
  `/capability-brief story "…"` — and read by its author, so the clarify loop is skipped and only
  the brief's `## Open issues` are asked. Two commands on purpose: the pause between them is the
  domain owner's sign-off.

- `/sbce new`

  Inception: bootstrap the vision and initial specs from the hand-written prose in the top-level
  `README.md` seed.

- `/sbce apply [BC name]`

  Converge: read the spec↔code gap in both directions, close it, and loop the stack's tests until
  green.

- `/sbce apply [BC name] — report the gap only; list undeclared methods, orphan trace ids, and untested requirements without changing anything.`

  Dry run: the steering text limits `apply` to the gap report, deferring the converge step.

## Test

```
/sbce new checkout
```

Edit the generated spec, then converge:

```
/sbce apply checkout
```
