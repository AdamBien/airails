---
name: sbce
argument-hint: new|apply <capability-or-feature>
description: Spec-driven BCE workflow where one capability spec equals one business component (same name) and the spec is the boundary contract. Invoked as `/sbce new|apply <capability-or-feature>` (or by intent), it drives declare → converge; the stack's own test loop is the oracle for "done". `new` accepts a BC name or a natural-language feature description that may decompose into one or several BCs (new or existing). Stack-neutral — composes with `/bce` and a stack skill (`/java-cli-app`, `/microprofile-server`, `/web-components`, …) for code shape and verification. Use when authoring or converging a capability spec, declaring a feature as one or more BCs, mapping a spec to a BC, or running `/sbce new`, `/sbce apply`. Triggers on "SBCE", "capability spec", "spec-driven BCE", "declare a feature", "spec to BC", "converge to spec", "/sbce new", "/sbce apply".
---

Drive the spec-driven BCE workflow — one skill owns both the rules and the steps. Invoke as
`/sbce <mode> <capability>` (`new` or `apply`), or let it trigger from intent. Apply every rule
strictly.

## Guiding principles

- The spec **is** the boundary contract — *what the boundary promises*, never *how*.
- **Specification vs. realization.** A BC is specification plus realization (`/bce`). The spec covers what is reachable from outside the system: boundary ops, their EARS statements, the entities named. Everything behind the boundary is realization — `control` and `entity` in this or another BC, and realization packages (RP, `/bce`): no spec, no drift, no `Rn.m` of its own; how it is tested is the stack skill's call.
- The spec **lives in the BC's package doc** (`package-info.java` with `///` Markdown, `package-info.md` for web, or the leading `///` doc comment of a single-file script), co-located with the code it governs — no separate `specs/` tree. In Java `javadoc` renders it, so one file is source-of-truth *and* published contract.
- One capability spec ≡ one business component, named the same — capability, spec and BC are one thing; an RP has none of the three. No translation between "what" and "where".
- The task list is the **gap**, read off `spec` vs `BC` on demand — never a hand-maintained tasks file.
- One spec per capability, the single source of truth — never diff or merge two specs.
- Split by determinism: tooling runs tests and places the BC; this skill writes the spec, the code, and closes the gap.
- "Done" is a green run of the stack's test loop — never your own opinion.

## Spec ↔ BC mapping

The **BC name** is the only identity — a single lowercase noun (`checkout`), valid as a package
segment: never a dotted path, never a `bc`/`capability` field, never verb-noun (that is the shape of
a boundary *op*). The stack skill owns where it lands:

```
checkout                                      # BC name == the only identity
  spec = package doc, co-located with code:
    Java: src/main/java/<base>/checkout/package-info.java   # `///` Markdown (JEP 467)
    web:  app/src/checkout/package-info.md                  # Markdown
    single-file Java (`/java-cli-script`): the leading `///` doc comment of checkout.java
  code = same folder, {boundary,control,entity}/            # stack skill places it
```

- `## Boundary` op ↔ one `boundary` entry-point method.
- `## Requirements` (EARS) ↔ behaviour **and** the tests covering it.
- `## Entities` ↔ the `entity` layer: the entities of this BC's own `entity` layer, names only — the names are specification, the types behind them realization. Exposed or not does not matter; a BC without an `entity` layer omits the section. An RP's entities are defined by the RP, not listed by the BCs that use them; a noun that spans components or has no single owner is defined once in the system doc's `## Ubiquitous language`.
- Every BC has a boundary and every boundary a spec: `new` declares use cases — all-or-nothing functionality reachable from outside the system.
- An RP (`/bce`) is realization without specification — control and/or entity, no boundary, called only by BCs and other RPs — and carries no spec. Its package doc is `# Title` plus the `>` one-line responsibility, optionally `## Entities` (one bullet per entity of its own `entity` layer: name plus a one-line meaning; omitted when it has none) and `## Decisions` — never `## Boundary` or `## Requirements`; a package doc without `## Boundary` is not a spec. An RP that gains an outside caller becomes a BC through `/sbce new <name>`; package and name stay.

## System doc (base package)

An **optional** doc one altitude up — the base package's `package-info.java` /
`app/src/package-info.md` — for concerns that **span** BCs and have no other home. Add a section
only when a real cross-BC concern appears; a one-BC system needs none beyond the `Stack` line
(see "Resolving the stack"). Author from
`references/system-doc-template.md`, which carries the per-section rules. Sections:

- **Mission** — the `>` one-liner under the title, the only mandatory line.
- **Vision** *(optional)* — one aspirational sentence. Rationale, not contract: no `Sn`, no test, the single non-verifiable line in the doc. May be proposed by `/sbce new` from a README seed; the human accepts or edits.
- **Components** — this system's concrete wiring: which BC may call which, which integration events cross boundaries (`/bce` owns the generic layering), which BC or RP may call which subsystem and through which of its BCs.
- **System invariants** — cross-cutting EARS `shall` statements, id `Sn`, each tested.
- **Ubiquitous language** — shared domain nouns defined once, so each BC's `## Entities` stays terse.
- **Decisions** *(optional)* — append-only `Dn — <choice>. _(why: …; rejected: …)_`, superseded never edited; rationale, no test. Litmus: testable behaviour → EARS statement; standing project rule → README `## Conventions`; point-in-time choice with rejected alternatives → `Dn`. A one-BC decision lives in that BC's doc under the same rules.
- **References** *(optional)* — external specs several BCs conform to; same rules as a BC's `## References`.
- **Stack** — the composed stack skill + package base, so neither mode re-infers it.

Never duplicate a BC's one-liner — a hand-typed BC index drifts; the gap is read, not stored. A BC
map is **generated** from the per-BC docs.

## Subsystems

A subsystem (`/bce`) is a system of its own inside the host and keeps its own docs: a spec per BC and
a system doc in its base package, with its own `## Components`, `Sn`, `Dn`, language, and `Stack`.
Neither system doc repeats the other. The host's holds two things, the call and the reason for the embedding:

- **The call** — one `## Components` line naming the calling component, the subsystem, and the BC it is called through: "`memory` may call the subsystem `zdb` through `jdbc`; never the reverse". The line is required even where the code shows no reference, such as a call through a platform API (a JDBC address).
- **The embedding** — one `Dn` naming the subsystem and why it is embedded.

The origin and the copied version are stated once, on the subsystem's top-level package: in Java with
`@Origin` in its `package-info.java` (`/java-conventions`), below the system doc. The `Dn` does not
repeat them, so a later copy or an applied upstream fix changes the annotation only. In a stack
without such an annotation the `Dn` names both, and a later copy is a new `Dn` that supersedes it.

**Names.** A BC name is unique within one system. `/sbce apply schema` means the host's BC; a
subsystem's BC is named with its subsystem: `/sbce apply schema in zdb`. Both modes then
work with the subsystem's system doc, base package, and stack.

**Host as actor.** To a subsystem, the host is an actor outside the system, so an op only the host
calls is a valid op.

**Shrinking.** Removing functionality the host does not need starts at the spec: the user removes the
op and its statements there, their ids retire, and `apply` reports the methods and tests left behind
as drift to delete.

## Top-level README (optional projection)

An **optional** repo-root `README.md` — a human on-ramp that is a **projection of the specs, not a
source of truth**. Author from `references/readme-template.md`. Two slices, handled oppositely:

- **Generated** (never hand-edited), fenced by `<!-- sbce:generated:start -->` / `<!-- sbce:generated:end -->`: Mission + Vision, a BC map of the BCs (name, `>` one-liner, link to its `package-info`; an RP is omitted), one line per subsystem (name, mission, link to its system doc; its BCs are omitted), and a Mermaid `flowchart` of the **declared** `## Components` wiring — projection, never inference from code; no `## Components` → omit the diagram. `apply` regenerates this slice; no markers → README untouched.
- **Hand-maintained** (outside the markers, so it can't drift): `## Conventions` — project-specific, **non-behavioral** standards ("money is always cents"), declared not verified, no `Sn`, distinct from a tested system invariant and from a `Dn` — plus build/run/test delegated to the stack skill and free-form meta. This prose is also the **inception seed** `/sbce new` (no argument) reads, never rewrites.

## Determinism boundary

| Concern | Owner | Deterministic? |
|---|---|---|
| Run tests / "is it green" | the **stack's verification loop** (the composed stack skill) | yes — existing tooling, no LLM |
| Decompose a feature into BCs | this skill, over a read-only scan of the package docs, **user-confirmed** | no — semantic |
| Record a confirmed choice as a `Dn` | this skill offers, **user-confirmed** — never recorded silently | no — semantic |
| Author the spec content | this skill's judgment | no — semantic |
| Place the BC — package doc + layer dirs | the stack skill (owns the source root) | yes — stack-defined |
| Structural sync, **both directions** (spec→code: op→method, `Rn.m`→test · code→spec: method→op, trace id→statement, entity→`## Entities`) | this skill, checkable via the `Rn.m` trace form `/ears-tests` defines | grep-level |
| "Does this code satisfy the requirement" | this skill, **grounded by the statement's passing test** | no — semantic |
| Regenerate the README generated block from the package docs | this skill | yes — mechanical projection |

- Ask the stack skill "are you green?" — never name a runner or test kind, and never self-certify convergence.

## Resolving the stack

Both modes need the composed stack skill and the package base before touching a file. Resolve in
order: the system doc's `Stack` line if present, else `AGENTS.md`/`README`, else ask once (a brief
may have parked "stack not declared" under `## Open issues`; where a system brief's notes for
`/sbce new` name a stack, propose the matching stack skill instead of asking open) and record the
answer as the system
doc's `Stack` line — creating a minimal system doc (title, mission, `Stack`) if none exists — so no
later run re-asks. Read the system doc's `## Decisions`
if present — never propose or implement an alternative a `Dn` records as rejected. The stack skill
owns the source root: ask it where the package doc lives and to place the doc and layer dirs.

## Invocation modes: new · apply

Read mode + capability from the invocation (`/sbce apply checkout`). If mode is missing, infer: a
feature description, a brief, or a BC name with no spec yet → `new`; a BC name whose spec exists →
`apply` (a converged BC is a no-op).

### new — declare

Declare a new feature from a **BC name** (one precise BC), a **natural-language feature
description** (which may decompose into one *or several* BCs, new or existing), the **repo README
seed** (`/sbce new` with no argument), or a **brief**. The novelty is the *intent*, not the
artifact — coining a BC and extending one are both "new".

**Clarify first (every path).** Resolve every ambiguity the contract needs before authoring — a
guessed spec makes the oracle verify assumptions, not intent.

- **Loop, don't stop at one.** Each answer exposes new gaps; re-derive and re-ask until resolved. Never proceed on partial answers.
- **Never assume silently.** Lean on a default only by naming it — "I'd assume create-only; confirm or correct".
- **One ambiguity per question, specific over generic.** Offer enumerable options with an "other" escape; skip what context already answers; no meta-questions.
- **Interrogate per boundary op** — trigger/response (event-driven), invalid/edge triggers (`If…then`), state constraints (`While…`) — and across the BC: scope (create-only vs full lifecycle), entities and fields (required/optional, identity, validation), and what "done" means.
- **Stop only when** every boundary op and EARS statement, happy *and* unhappy, is answerable from the user's words such that another engineer would author the same spec. If in doubt, ask one more.

**Brief input — the loop already ran.** A use case or user story authored with `/capability-brief`
(recognisable by its `## Capability` … `## Open issues` sections) is the clarify loop run upstream
with the domain owner, so its answers are the user's confirmed word: `## Capability` is the
confirmed carving (name, `new`/`extends`, responsibility) — it replaces the carving confirmation
below; each `record:` line under `## Decisions` is a confirmed `Dn` to log without offering it
again; a supporting actor tagged `capability` is declared cross-BC wiring for the system doc;
`## Out of scope` closes the scope questions. Ask exactly what `## Open issues` lists plus any
section left blank — nothing else — then author from the brief's own section→spec mapping: named
operations → `## Boundary`; `Inputs`, `Extensions` and failing `Acceptance criteria` scenarios →
`If…then` (an invalid input is rejected naming every invalid part unless an extension or scenario
states another response); optional paths → `Where…`; `Lifecycle` → `While…`;
`Measurable limits` → one `Rn.m` per limit in its operation's group (see "Non-functional
requirements"; a brief without the section has none, so do not ask); `Entities` → `## Entities`.
The brief is inception input, not a source of truth: once the spec exists, the spec is
authoritative.

**System brief input — the carving already ran.** A system brief authored with `/system-brief`
(recognisable by its `## System` … `## Open issues` sections) is the stakeholder conversation
about the whole assembly, signed off upstream: `## Capabilities` is the confirmed carving — it
replaces the carving confirmation below, each line tagged `new`, `extends` or `existing`;
`## System` is the proposed mission and vision for the system doc (the human accepts or edits the
vision, `## Success measures` is its rationale); `## Interactions`, `## Language` and
`## Invariants` seed `## Components`, `## Ubiquitous language` and `## System invariants` —
invariants arrive in domain terms and are authored here as EARS `Sn` statements; each `record:`
under `## Decisions` is a confirmed `Dn`. A "notes for `/sbce new`" block after the brief holds
technology choices the stakeholders stated — a platform, a cloud service, a product. They are
stated, not confirmed: offer each as a `Dn` in the system doc, or in the one BC's doc it concerns,
asking once for the rejected alternative where the note names none; a choice with no alternative
is a standing rule for the README's `## Conventions`, which the user maintains — say so, never
write it. The system brief carries no capability's inside, so each
`new` or `extends` capability still needs its clarify loop: prefer the capability briefs the system
brief hands off to, and run the feature-description interview only for one without. Like every
brief it is inception input, not a source of truth.

**BC name** (`/sbce new checkout`):

1. Validate the name — a single lowercase noun, no dots/hyphens/spaces/uppercase. Reject otherwise.
2. Ask the stack skill where the package doc lives. If it exists, never overwrite: when the intent is an extension (feature path step 4, or the user says so), run the clarify loop and append ops / requirements to that single doc; otherwise report and stop unless the user confirms a rewrite.
3. Author the spec into the package doc from `references/spec-template.md`: one-line responsibility, boundary ops, EARS requirements, optional entities, out-of-scope.
4. Ask the stack skill to place the doc and scaffold empty `boundary`/`control`/`entity` dirs where missing. Write **no** BC source.
5. Report the open gap (counts of ops / requirements) and point to `/sbce apply <bc-name>`.

**Feature description** (`/sbce new "let a customer check out a cart"`):

1. Scan existing BCs — read their package docs for responsibilities (and the system doc's `## Decisions`, see above). Read a subsystem's specs too: functionality one of its BCs declares is called, never specified again in the host.
2. **Propose** a BC set — each tagged **new** (coin a single lowercase noun) or **extend-existing**, each with the one-line responsibility it owns. Never propose a subsystem, and extend a subsystem's BC only when the user names it.
3. **Confirm the carving before any write** — decomposition has no test oracle, so the human approves the BC set (a brief's `## Capability` / `## Capabilities` is that approval).
4. Realise each entry via the BC-name steps: **new** → fresh doc + dirs; **extend-existing** → add ops / requirements to its **single** existing doc, never a second spec.
5. If the carving introduces cross-BC wiring (a call, a call to a subsystem, a shared noun, a system invariant), record it in the system doc — user-confirmed.
6. A carving or stack choice the user confirmed **against** a proposed alternative is a decision — offer to record it as a `Dn`; never record one silently (a brief's `record:` lines are already confirmed; a system brief's notes for `/sbce new` are not).

**README seed** (`/sbce new`, no argument):

1. Read only the hand-written prose **outside** the `sbce:generated` markers and treat it as the feature description: scan → propose carving → confirm → author, with the clarify loop filling every gap the prose leaves.
2. Additionally **propose a `## Vision` line** distilled from the seed; the human accepts or edits it — never author it silently.
3. The seed is inception input, not a source of truth: once specs exist they are authoritative; the seed stays human-owned and is not kept in sync. Re-running `/sbce new` re-reads it and re-proposes through the same confirm-first path.

Guard: one capability ≡ one BC — output is 1..N package-doc specs, never a persisted feature artifact.

Guard: every spec, and every op added to one, answers an actor outside the system — a person, an
external system, a schedule, for a subsystem also its host. Functionality only other components call is an RP: on any path, a brief
included, write no spec and no op for it, say so, and leave it to `apply`.

### apply — converge

Make reality match the declared spec — the "make it so" step. Idempotent.

1. Locate the package doc; if missing, tell the user to run `/sbce new <bc-name>` first and stop. With `## Boundary` it is the spec — continue. Without it:
   - a `boundary` layer exists, or the doc carries `## Requirements` → a BC not yet declared; point to `/sbce new <bc-name>` and stop.
   - otherwise it is an RP → nothing to converge; report it, name a doc that lacks the title-plus-responsibility shape, and stop.
2. Resolve the stack (see above).
3. Run the stack's test loop. Green **and** no structural gap **in either direction** → report "already converged" and go to 6.
4. Else read the gap — both directions — and close it:
   - **spec → code** (this skill closes it): each undeclared boundary op → a `boundary` method; each untested statement id `Rn.m` → a traceable test via `/ears-tests` (it owns the test shape); then write code to pass them. Invoke `/bce` (invariants) + the stack skill (idioms).
   - **code → spec** (surface, never auto-author): a `boundary` method with no declared op, a test tracing an id no statement carries, an `entity` type absent from `## Entities` — report each as drift and keep closing the spec → code gap; drift blocks the converged verdict, nothing else. The user decides: declare it (`/sbce new` / extend the doc), adopt it from the code with one confirmation (`/code-to-sbce`), or delete the orphan. Never edit the spec to match code.
   - **other components**: closing the gap may add or change `control` or `entity` in another BC or RP — never a spec or `boundary` — and a new RP is proposed before it is created, named after the concern the BCs use it for, then gets its package doc (shape: "Spec ↔ BC mapping"). Where the system doc declares `## Components`: never add a call it forbids; a call it does not declare is reported like drift — the user declares it there or removes the call. Never edit the system doc to match code. Green covers every component's tests.
   - **subsystems**: converging a host BC never changes a subsystem — call the BC the host's `## Components` names; where its ops do not suffice, stop and report the missing op, the user declares it with `/sbce new <bc-name> in <subsystem>`. An undeclared call to a subsystem is reported like any other undeclared call. Green covers the subsystem's tests as well.
5. Re-run. Repeat 3–5, bounded to **≤3 passes**, then surface remaining failures/drift to the user.
6. If the README carries `sbce:generated` markers, regenerate that slice from the system doc + package docs; touch nothing outside the markers.

Green build + no structural gap or drift is the only definition of done.

## Composition

- Own the **workflow** and the **spec↔BC mapping**; delegate everything else.
- BCE layering + naming bans (`*Impl`/`*Service`) → `/bce`. EARS→test transform and the `Rn.m` trace form → `/ears-tests`. Code idioms, placement + verification → the stack skill.
- Never duplicate or contradict `/bce`, `/ears-tests` or the stack skill; if any conflicts with a spec, surface it, don't guess.
- **No agent memory entry for knowledge the source can state**: testable behaviour → an EARS statement, its reason → `why`, a standing project rule → README `## Conventions`, a choice with rejected alternatives → an offered `Dn`, the meaning of a value or a term → a name in the code or the `## Ubiquitous language`. Memory keeps personal preferences and the setup of the local machine.
- Two optional skills work on the docs this skill owns, in its formats: `/code-to-sbce` proposes the spec delta for code that changed first and writes it on confirmation; `/sbce-to-briefs` projects the package docs into briefs for analysts. Neither runs from `new` or `apply`.

## Spec format rules

- Sections in order: `# Title` + one-line responsibility, `## Boundary`, `## Requirements`, optional `## Entities`, optional `## Decisions` (BC-local, same rules as the system doc's), optional `## References`, `## Out of scope`.
- Boundary operations are verb-noun and transport-neutral (`place-order`, not `POST /orders`).
- Requirements are [EARS](https://alistairmavin.com/ears/) statements — one of six patterns, the system always **the BC** — grouped under a titled `### Rn`, each statement carrying a stable id `Rn.m` (group `n`, statement `m`). Reach for `If…then` and `While…` to capture error and edge cases.

  | Pattern | Template |
  |---|---|
  | Ubiquitous | `The BC shall <response>.` |
  | State-driven | `While <precondition>, the BC shall <response>.` |
  | Event-driven | `When <trigger>, the BC shall <response>.` |
  | Optional-feature | `Where <feature is included>, the BC shall <response>.` |
  | Unwanted-behaviour | `If <trigger>, then the BC shall <response>.` |
  | Complex | `While <precondition>, when <trigger>, the BC shall <response>.` |

- Every statement uses `shall` and is mandatory **and** tested — no `SHOULD`/`MAY` gradation (the oracle is binary); express optionality with the `Where` pattern.
- Ids are **stable**: never renumber on reorder; a removed id is retired, not reused.
- Every boundary op traces to a group `Rn`; every statement `Rn.m` traces to ≥1 test that **embeds its id**, checked in both directions: a new `Rn.m` with no test is a gap; a method, trace id, or `entity` type with no spec counterpart is drift (surfaced, never absorbed into the spec). `/ears-tests` defines the trace form per stack; SBCE only requires the id be grep-visible in the test's label — an id that appears only in a comment is no trace.
- **Optional `why`.** Any `Rn.m` statement (or boundary op) may carry a trailing `_(why: …)_` — terse *origin/intent*. Rationale, not contract: non-verified, not a trace target, bound to its id (retires with it; the `Rn.m` prefix stays first). Capture *why the rule exists*, never *how it currently works*.
- **Optional `## References`.** External specifications the BC implements (RFC, Jakarta/MicroProfile chapter, regulation) — format and rules in the spec template. Rationale, not contract: a reference **informs** requirements, never replaces them — behaviour is still a tested `Rn.m`, never an untested "shall conform to X". The stack skill may read the linked document while closing the gap.
- The `control` layer and every RP are realization — pure *how* — so they have **no spec section**; only `## Boundary`, `## Requirements`, and `## Entities` map to code.
- Stack-neutral throughout: no types, transports, framework verbs, or *how*.

## Non-functional requirements

Testability decides where a non-functional requirement goes, never its label. The spec has no section
for them:

- **Observable behaviour** — security, audit, idempotency, recovery — is an ordinary `Rn.m` or `Sn`: "If the caller is not authenticated, then the BC shall reject the request."
- **A measurable limit** — response time, throughput, capacity — is an `Rn.m` or `Sn` that follows the limit rules below.
- **Everything else is no statement.** A choice of means, such as caching, is a `Dn`. A property of the code, or a target only operations can observe such as monthly availability, is a standing rule for the README's `## Conventions`, which the user maintains. An aspiration is `## Vision`.

Ask only about what the user raised — never walk through a checklist of quality attributes.

### Measurable limits

- **Own id.** A limit is never appended to a functional statement: a wrong answer and a slow answer are two `Rn.m` with two verdicts.
- **Limit in the response, load in the precondition.** "R1.3 — While the BC receives 200 carts per second, the BC shall confirm 99 % of the orders within 500 ms." A limit without a stated load holds for a single request.
- **Observed at the boundary.** The statement limits what the actor experiences, never a step behind the boundary: no query time, no cache hit rate. The cache is realization.
- **Placement.** A limit on one op joins that op's group `Rn`; a limit that spans BCs is a system invariant `Sn`.
- **The number is the user's.** A stated wish such as "fast" is a gap for the clarify loop. Never propose a number as a default.
- **Repeatable, or not a statement.** Every statement blocks the converged verdict, so the stack's test loop must be able to measure it.
- **One reference environment.** Limits hold in the environment the README's `## Conventions` names. If none is named, ask the user to add it — never write it.
- **A missed limit is a gap in the realization.** `apply` closes it in the code or reports the measured value. It never relaxes the limit, reduces the load, or repeats a run until it passes.

## Prose rules

Every free-text slot is prose this skill writes: the `>` responsibility line, a boundary op's
description, the `<trigger>` and `<response>` inside an EARS statement, `_(why: …)_`, `Dn`,
`## Vision`, `## Out of scope`, a ubiquitous-language meaning, the README generated slice. Write
it to these rules — after ASD-STE100 Simplified Technical English, except `shall`, which EARS
owns and STE would replace with `must`:

- **One meaning per word.** The same thing has the same name in every statement, the `## Entities` list and the system doc's `## Ubiquitous language`; never a synonym for variety. A noun that needs a second meaning is a decision, not a synonym.
- **Active voice, present tense.** The response names the BC as the actor: "the BC shall reject the cart", never "the cart shall be rejected". A trigger names its actor when one is known ("when a shopper submits a cart"); passive only where no actor matters. No `-ing` form as a verb.
- **One response per sentence.** A statement that needs "and also" is two `Rn.m`. A sentence stays under 25 words; a paragraph holds one topic, named in its first sentence, in at most six sentences.
- **Noun clusters of at most three nouns.** "order confirmation number", never "customer order confirmation number format" — split or rephrase.
- **Concrete words only.** "a few", "fast", "appropriate", "as needed", "etc." are gaps for the clarify loop, never values; a quantity is a digit with its unit.
- **Full words.** Articles stay ("the cart", not "cart"); no abbreviation beyond a noun the `## Ubiquitous language` defines.
- **Style is not drift.** A sentence that breaks a rule is fixed the next time its statement is touched; it is never a gap, never blocks the converged verdict, and never changes an id.

## Reference spec

The worked example — a `checkout` BC — lives in `references/spec-template.md`: no frontmatter, the
name comes from the folder; `place-order` → `placeOrder`; `R1.1` → a test whose trace embeds it.
