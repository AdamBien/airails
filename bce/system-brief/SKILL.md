---
name: system-brief
argument-hint: new|review <description, notes, or brief file>
description: 'Capture one whole system as a system brief: mission, vision, actors, the carving into named capabilities with one-liners, interactions, shared language, cross-capability invariants, success measures, out of scope, decisions, open issues. Runs the stakeholder interview once, at inception, and emits the filled template so each capability line is a one-shot input to `/capability-brief` and the rest seeds the sbce system doc. Accepts any text naming a system to build: a sentence, a pitch, notes, a PRD. Modes new and review. Stack-neutral: why the system exists and which capabilities it needs, never how any is built. Use when starting a new system or product, scoping a greenfield project, carving a product into capabilities or business components, writing a mission or product brief, or asking "what capabilities does this need", "where does one BC end", "turn this PRD into capabilities". Not for one capability (`/capability-brief`), not for specs (`/sbce`), not for legacy code (`/migration-advisor`).'
---

Produce a **system brief**: one filled template that answers every question `/capability-brief`
and `/sbce new` would otherwise ask about the system as a whole — what it is for, who uses it,
which capabilities it consists of and where each one ends. The stakeholder conversation that
usually happens in fragments across the first ten capability interviews is moved here, to the one
moment all stakeholders are present, and its answers are recorded once.

The brief is stack-neutral: why the system exists and which capabilities it needs, never how any
capability works or how the system is built. No operations, inputs, screens, types, transports,
frameworks, or file names. A capability's inside belongs to its own brief; the stack belongs to the
stack skill. A system brief that names either binds the carving to a solution before the
capabilities exist. What the stakeholders say about either is not lost: it is carried forward as
notes after the brief, a capability's inside for `/capability-brief`, a technology choice for
`/sbce new`.

## Standards behind the sections

The brief speaks the product owner's language, but every section adopts the definition of one
established standard, recorded in [references/standards.md](references/standards.md). Reason with
those definitions; never show the terms to the stakeholders.

- **Mission and vision** are BMM's: the mission is what the system does on an ongoing basis, the vision the desired future state. A vision that names a feature is a mission line in the wrong place.
- **Actors** are UML Use Case actors against a **Subject**, the system; primary and supporting in Cockburn's sense. External systems are supporting actors.
- **A capability** is ArchiMate's Capability: an ability the system possesses, described by what it does, never how. The capability list is a capability map. In Cockburn's altitude a capability line is a kite- or cloud-level goal; a sea-level goal is a use case and belongs to `/capability-brief`.
- **Interactions and language** follow Evans: capabilities are bounded contexts, interactions are upstream/downstream dependencies with what crosses them, and the language is the ubiquitous language — one meaning per noun, a second meaning marks a context boundary.
- **Invariants** are ArchiMate Principles, **success measures** ArchiMate Outcomes.
- **Decisions** are ISO 42010 architecture decisions with rationale and rejected alternatives; **open issues** are unresolved stakeholder concerns in the same standard's sense; **out of scope** is the 29148 system boundary with exclusions. The brief as a whole is a Stakeholder Requirements Specification compressed to inception size.
- **Stakeholders** hold concerns and are interviewed; **actors** use the system. ArchiMate separates the two, and so does this skill.

## Two guarantees, one of them yours

- **Structural completeness is yours to enforce.** Every section filled, every capability one word with one sentence and a named actor, every actor in at least one capability, every shared noun defined once, no overlapping responsibilities left unacknowledged. The checklist below makes this mechanical; do not emit a brief that fails it.
- **Semantic completeness is the stakeholders'.** Where one capability ends and the next begins, what the system will never do, which capability comes first, what was rejected and why — these are business facts. You cannot invent them; you can only ask until they are answered or honestly parked under `## Open issues`. A guessed carving becomes a business component, then a package, then a team boundary that nobody chose.

## Invocation modes: new · review

Read the mode and the input from the invocation: `/system-brief new "<description>"`,
`/system-brief review <file-or-pasted-text>`. With the mode omitted, `review` when the input is
already a system brief (recognisable by its `## System` … `## Open issues` sections), else `new`.

| Mode | When |
|---|---|
| `new` | a system that does not exist yet, or an existing system with no system brief and no system doc |
| `review` | an existing system brief to check, or existing text — a pitch, notes, a product requirements document — to complete into a brief |

`review` runs the checklist over the given brief, asks only for the rows that fail, and returns the
completed brief in the same section order. It never reopens answered sections. Given text that is
not a brief, `review` fills the template from the text and continues the same way: only the
failing rows are asked.

## Input

Any text is accepted — a sentence, a pitch, meeting notes, a product requirements document,
pasted or as a file. The minimum is **one outcome the system should deliver for someone**:
"employees handle leave, expenses and onboarding without emailing HR" is enough. Actors, the
carving, the scope boundary and the language are what the interview is for; a missing one is a
question, never a reason to refuse.

| Input | Response |
|---|---|
| names only a solution — "we need a platform", "a portal with single sign-on", "a Kubernetes-based backend" | ask what someone should be able to do once it exists; continue from the answer; the named technology is a note for `/sbce new` |
| describes one capability — one actor reaching one goal, one responsibility | say it is one capability and hand it to `/capability-brief`; a one-capability system needs no system brief, exactly as a one-BC system needs no system doc |
| describes a bug, a refactoring, a migration of a running system, or a technical task | say it is not a system to carve, and stop; for a legacy system point to `/migration-advisor`, which recovers capabilities from code rather than from stakeholders |

Long text is the risk, not short text. A sentence is visibly incomplete and gets asked; a product
document looks complete and tempts you to read a carving into it — a chapter per capability, a
heading per actor. Chapters follow the author's outline, not the system's responsibilities. Fill
only what the text states, read it back, and let the stakeholders draw the lines.

## Interview

1. **Fill from the stakeholders' words first.** Place everything they said into the template before asking anything. Fill only what the text states: every entry is quoted or closely paraphrased from the input, or later confirmed in the interview. A value the text does not state is a proposed default to ask, never an entry. Vague wording — "all the usual HR stuff", "the standard integrations", "etc." — fills nothing; it is a gap. Two passages that contradict each other become one question quoting both.
2. **Scan the repository, read-only**, before the first question:
   - a system doc (base package `package-info.java` / `app/src/package-info.md`) → the system already has a mission, language and decisions; use `review` semantics against it and never propose what a `Dn` records as rejected;
   - existing package docs with `## Boundary` → the capabilities that already exist, with their one-line responsibilities; a package doc without `## Boundary` is a realization package (`/bce`), realization behind a capability, never a capability line; list the capabilities under `## Capabilities` tagged `existing`, so the brief shows the whole assembly and no new capability duplicates one; a capability the stakeholders decide to grow is retagged `extends` and gets a line of its own for the addition;
   - the README's hand-written prose → an inception seed may already state intent; take it as input text;
   - whether a stack is declared → not yours to decide; if none is declared, note "stack not declared" under `## Open issues` so `/sbce new` knows it must ask.
3. **Read back what was taken from the input** before the first question, grouped by template section, so a misreading is corrected before it counts as an answer.
4. **Report what the scan found**: existing capabilities and what they own, nouns already defined in the ubiquitous language, decisions already recorded. Each finding becomes a question with options — extend the existing capability / add a new one beside it; adopt the existing term / rename. With nothing found, say "greenfield, nothing existing" and continue.
5. **Propose the carving, do not announce it.** From the actors and outcomes, propose a capability set with one-liners and ask for confirmation, naming the alternative you rejected — "I'd carve `leave` and `expenses` apart because different people decide their rules; the alternative is one `requests` capability. Confirm or correct." Carving has no test oracle; the stakeholders' confirmation is the only one it gets.
6. **Carve by responsibility, not by outline.** A capability is one responsibility an actor would name, with one party who decides its rules — ArchiMate's Capability, what the system is able to do, never how. Signs of a cut too coarse: an "and" in the one-liner joining two outcomes, or two actors reaching different goals. Signs of a cut too fine: a capability whose one-liner is a single step of another, or that no actor would ask for by itself — that is a behaviour of an existing capability and belongs in a user story, not here. Signs of a wrong cut: two capabilities that cannot be described without each other.
7. **Ask one gap per question**, specific over generic, with enumerable options and an "other" escape. Skip what context already answers. No meta-questions about the process.
8. **Ask what only the stakeholders know**: who the actors are and what each achieves; where one capability ends and the next begins; which external systems the assembly relies on and which capability relies on each; which capability is built first and why; what the system will not do, even though someone asked; how the stakeholders will know the system delivers; which alternative a decision rejected.
9. **Answer yourself what is derivable**: capability names (one lowercase noun from the responsibility), the section a fact belongs to, the ordering of sections, which nouns appear in more than one line and so need a definition.
10. **Place non-functional requirements by what they span**, and only those the stakeholders raised — never walk through a checklist of quality attributes:
   - behaviour or a measurable limit that holds across two or more capabilities is an invariant: "every answer reaches the employee within 2 seconds, while 500 employees use the system". "Fast" is a gap: ask for the number, its unit and the load, and propose no number. When the README's `## Conventions` names no reference environment for a limit, put "reference environment not declared" under `## Open issues`;
   - behaviour or a limit of one capability is a note for that capability's brief;
   - a business outcome that shows only over time, such as fewer emails to HR, is a success measure, never a limit;
   - a property of the code, or a target only operations can observe such as monthly availability, stays out of the brief: say that it belongs in the README's `## Conventions`.
11. **Loop.** Each answer can expose the next gap; re-run the checklist after every round. Stop when it passes.
12. **Park, never guess.** A question the stakeholders cannot or will not answer goes under `## Open issues` in their words. That section is the only thing downstream will ask about the system, so it must hold every unanswered question and no answered one.
13. **Refuse the inside and the how.** If a stakeholder offers an operation, an input, a screen, a type, a transport, a framework or a product, keep it out of the brief. An operation or input is a note for that capability's brief — say so and carry it forward when `/capability-brief` runs. A technology choice that is really a business decision made against alternatives is recorded in domain terms under `## Decisions`. Any other technology choice — a platform, a cloud service, a product, a framework — is a note for `/sbce new`: say so and carry it forward in the stakeholders' words, with the reason and the rejected alternative where they stated one. Never ask for a technology choice or for its alternative; the interview is not a stack interview.

## Completeness checklist

Run this before emitting; every row maps to a question that would otherwise be asked downstream,
once per capability.

| Check | Standard term | Feeds |
|---|---|---|
| System name is one lowercase word; mission is one sentence from the system's side | BMM Mission | the system doc's title and `>` line |
| Vision is one aspirational sentence or `none`; it states an outcome, not a feature | BMM Vision | the system doc's `## Vision` |
| Every primary actor is named with what they achieve, and appears in at least one capability line | UML primary Actor | the `primary` actor of each capability brief |
| Every external system is named with what it is relied on for, and at least one capability relies on it | UML supporting Actor | `supporting … — external` in the capability briefs |
| Every capability is one lowercase word, unique, tagged `new`, `extends` or `existing`, with one sentence naming its primary actor and the outcome the system promises; `extends` and `existing` name a capability whose package doc with `## Boundary` exists | ArchiMate Capability | one `/capability-brief` input per `new` or `extends` line; `kind` and `name` of the resulting brief; `existing` lines only complete the assembly |
| No capability one-liner contains an operation, an input, a step, or a screen | Cockburn kite level, not sea level | the capability brief owns the inside |
| No two capabilities share a responsibility; every overlap is resolved by a merge or split recorded under Decisions, or parked under Open issues | one Capability, one bounded context | one capability ≡ one BC, no duplicate BC |
| No capability name clashes with an existing package doc unless tagged `extends` or `existing`, or the doc is a realization package's and the capability promotes it to a BC, recorded under Decisions; every noun matches the existing ubiquitous language or is new, and a second meaning is recorded under Decisions | DDD ubiquitous language | no overloaded term across specs |
| Capabilities are in build order; the first one has a stated reason for being first | skill's own rule | which brief to write first |
| Interactions name only listed capabilities and external systems, each with a direction and what crosses; or `none known yet` | DDD context map | the system doc's `## Components` wiring, proposed |
| Every shared noun — one used in two or more capability lines or actor lines — is defined once in one line, no fields, no types | DDD ubiquitous language | the system doc's `## Ubiquitous language` |
| Every invariant is a rule in domain terms that spans two or more capabilities; a rule owned by one capability is moved to that capability's notes; a limit has a number with its unit, and the load if one was stated | ArchiMate Principle | candidates for the system doc's `## System invariants`, authored as EARS by `/sbce new` |
| Success measures are observable outcomes the stakeholders can check, or `none`; none is a feature | ArchiMate Outcome | rationale for the carving and the build order, feeds Vision |
| Out of scope lists what was weighed and excluded, each with its reason | 29148 system boundary | closes scope questions in every capability brief |
| Every decision reads `record: <choice> _(rejected: …)_`; else `none` | 42010 decision with rationale | the system doc's `Dn` log |
| Every entry is stated in the input or confirmed in the interview; no value is inferred, and no vague wording ("the usual", "standard", "etc.") stands in for a value | skill's own rule | one-shot briefing downstream without guessed capabilities |
| Open issues holds only unanswered questions | 42010 unresolved concern | the only questions asked downstream about the system |
| No operation, type, transport, framework, product, or file name anywhere | ArchiMate: what, never how | stack neutrality; the capability briefs own the inside |

## Output

- Emit the filled body exactly in the template's section order ([references/system-brief-template.md](references/system-brief-template.md)), header comment removed, ending with the hand-off: one `/capability-brief "<capability line>"` per `new` or `extends` capability, in build order, then `/sbce new`; `existing` capabilities get no line, they are already specified. Say that the brief is read and signed off between the two steps — the pause is where the stakeholders confirm the carving before it becomes packages.
- Print it in the reply. Write it to a file only when asked, where the author says; the default is `briefs/system-brief.md`, in the folder beside the repository `README.md` that also holds the capability briefs. If the file exists and is not the one under review, ask before overwriting it. The brief's prose may also be pasted into the README outside the `sbce:generated` markers, where it is the inception seed `/sbce new` with no argument reads.
- Carry notes forward. Operations, inputs, rules and limits a stakeholder mentioned for one capability are not lost: list them after the brief as "notes for `/capability-brief <name>`", one block per capability, so the capability interview starts from them. Technology choices the stakeholders stated follow in one block, "notes for `/sbce new`": one line per choice, with its reason and rejected alternative where stated; omit the block when there are none. Notes are not part of the brief and are not checked by its checklist; when the brief is written to a file, they go below it in the same file.
- The brief is **inception input, not a source of truth** — the same status as a capability brief and the README seed. Once the system doc and the specs exist, they are authoritative and this skill never updates the brief; a hand-maintained capability list drifts, which is why the sbce README projection regenerates its BC map from the package docs instead, and why `/sbce-to-briefs` regenerates a current system brief from the docs for a project that wants one.

## Composition

- `/capability-brief` consumes one capability line at a time: the line's name becomes `name`, its tag `kind` — `new` stays `new`, `extends` becomes `kind: extends <name>`, `existing` is never handed off — its actor the `primary` actor, the system's external systems the `external` supporting actors, the carried notes the start of its interview. The system brief never contains a capability's main scenario, inputs, extensions or acceptance criteria.
- `/sbce new` consumes the whole: `## Capabilities` is the proposed carving, confirmed by the stakeholders' sign-off; `## System` seeds the system doc's mission and vision; `## Interactions`, `## Language` and `## Invariants` seed its `## Components`, `## Ubiquitous language` and `## System invariants`; each `record:` is a confirmed `Dn`; each line of the notes for `/sbce new` is a stated technology choice it offers as a `Dn`, never a confirmed one. The system doc is authored there, never here.
- [references/standards.md](references/standards.md) names the standard each section adopts and what the skill adds on its own; when a stakeholder asks why a section exists or where a definition comes from, answer from it in plain words.
- `/bce` is the judge of a cut, not its source: its cohesion and coupling rules decide whether a carving is legal; the stakeholders decide which carving is wanted. When a proposed cut would violate `/bce` — a capability that is only a layer, or two capabilities that would share every entity — say so and propose another.
- The stack skill is not consulted — the system brief is upstream of any stack; the only stack-related acts are the declaration check in the interview and carrying stated technology choices forward as notes.
- `/migration-advisor` and `/bc-carver` do the equivalent for a legacy system from its code; this skill does it for a greenfield system from its stakeholders. The two meet in the same system doc. A brief written for the target of a migration is their intent source in auto mode: the vision picks the entry path and breaks ties, the capabilities are the cut, the language the canonical terms.
