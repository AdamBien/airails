---
name: sbce-to-briefs
argument-hint: '[bc-name]'
description: 'Project the sbce package docs into briefs an analyst reads. Writes one use case per business component and one system brief, regenerated from the specs and the system doc, so the copies in Confluence, Jira or a wiki stay current. One way, from docs to briefs; reads no code, runs no interview, and keeps the parts only stakeholders can write. One optional argument, a BC name; without it every capability and the system brief. Use after `/sbce new`, `/sbce apply` or `/code-to-sbce` changed a spec, or when analysts need the current state of the system in their own format. Triggers on "update the briefs", "sync the briefs", "regenerate the use cases", "briefs from the specs", "use case from the spec", "publish the specs for analysts", "Confluence", "Jira". Not for a new capability or a change request (`/capability-brief`, `/system-brief`), not for specs (`/sbce`), not for the README (`/sbce apply` regenerates it).'
---

Project the package docs into briefs: one use case per business component, one system brief for
the assembly. The specs stay the source of truth; a projected brief is their rendering in the
analyst's format, regenerated whenever a spec changed. Invoke as `/sbce-to-briefs` for every
capability and the system brief, or `/sbce-to-briefs <bc-name>` for one capability. Apply every
rule strictly.

## Guiding principles

- **A projection, never a source of truth.** The package docs are authoritative. A projected part is overwritten on the next run and is never read back into a spec.
- **One way.** A change an analyst wants is a change request: `/capability-brief` writes it up, `/sbce new` declares it, and the next run projects the result. Never merge an edited brief into a spec.
- **Docs only.** Read the package docs and the system doc, never code or tests. Whether the code matches the spec is the verdict of `/sbce apply`; a brief states what is declared.
- **Never invent.** A part the docs do not record reads `not recorded`. It is never filled with a guess.
- **Stakeholder words stay.** The parts only people can write are kept verbatim from the existing file.
- **Files, not pages.** The skill writes Markdown files with stable names. Sending them to Confluence, Jira or a wiki is a connector's work, and no product name appears in a brief.

## Files

- **Names**: `<bc-name>-brief.md` per capability, `system-brief.md` for the assembly.
- **Location**: the directory that already holds projected briefs; with none, `briefs/` beside the repository `README.md`.
- **Marker**: a projected file starts with this line, which is how the next run recognises it:

  ```markdown
  <!-- sbce-to-briefs: projected from the package docs; projected parts are overwritten on the next run, change the spec instead -->
  ```

| Existing file | Action |
|---|---|
| none | create it |
| carries the marker | regenerate the projected parts, keep the kept parts |
| a use case or system brief without the marker, written at inception | ask once whether to take it over; yes: add the marker, keep the kept parts, replace the rest; no: skip it and report |
| a user story | never touched: it records one addition, which `/sbce new` already absorbed |
| carries the marker, but its BC has no spec anymore | report it; never delete |

Write a file only when its content changes, so a second run with unchanged docs writes nothing.

## Capability brief

Use the use case template of `/capability-brief`, sections in its order, without the hand-off
line. A projected brief shows the whole capability as it is declared now.

| Part | Source | |
|---|---|---|
| `name` | the BC name | projected |
| `kind` | always `extends` the BC itself: its package doc exists, so the brief fed back to `/sbce new` is an extension | projected |
| `responsibility` | the `>` line | projected |
| `goal` | no source in the spec | kept |
| primary actor | the actor the `When…` triggers name | projected |
| supporting actors | `capability`: each component this BC calls in the system doc's `## Components`; `external`: each outside party a statement names, with what the statement relies on it for | projected |
| `## Main scenario` | the ops in `## Boundary` order; per op one step naming the op with the trigger of its `When…shall` statement, then one step "The system …" with the response | projected |
| `## Inputs` | the `If…then` statements about an invalid or missing input: the input and what makes it invalid | projected |
| `## Extensions` | every other `If…then` statement, keyed to the step of its op; a `Where…` statement marked `(optional)` | projected |
| `## Lifecycle` | the `While…` statements without a measurable limit; else `none` | projected |
| `## Measurable limits` | every statement whose response carries a limit on time, throughput or capacity: its op, the limit, and the load; it appears in no other part; else `none` | projected |
| `## Entities` | `## Entities`; else `none` | projected |
| `## Out of scope` | `## Out of scope` | projected |
| `## Decisions` | each `Dn` of the BC's doc that is not superseded, as `record: <choice> _(rejected: …)_`; else `none` | projected |
| `## Open issues` | no source in the spec | kept |

- **Keep the id.** Every projected step, input, extension and limit ends with the id of its statement in parentheses, `(R1.2)`, so an analyst's comment points at one statement and its test.
- **Keep the nouns.** Rewrite "the BC shall" as "the system" in the present tense and change nothing else; a noun keeps the name it has in the spec.
- **Drop the rationale.** A `_(why: …)_` and a `## References` entry have no place in the template and are left out.

## System brief

Written only when a system doc exists and the run covers the whole system. Use the template of
`/system-brief`, sections in its order, without the hand-off lines.

| Part | Source | |
|---|---|---|
| `name`, `mission`, `vision` | the system doc's title as one lowercase word, its `>` line, its `## Vision` or `none` | projected |
| primary actors | the primary actors of the capability briefs | projected |
| what each primary actor achieves | no source in the docs | kept |
| external actors | the outside parties the capability briefs name, each with what it is relied on for | projected |
| `## Capabilities` | one line per package doc with `## Boundary`, tagged `existing`: the primary actor and the `>` responsibility; an RP gets no line | projected |
| order of the capabilities, `_(first: …)_` | the order of the existing file, new capabilities appended | kept |
| `## Interactions` | `## Components` | projected |
| `## Language` | `## Ubiquitous language` | projected |
| `## Invariants` | each `Sn` as one sentence in domain terms, ending with its id | projected |
| `## Decisions` | each `Dn` of the system doc that is not superseded | projected |
| `## Success measures`, `## Out of scope`, `## Open issues` | no source in the docs | kept |

## Kept parts

- In an existing file a kept part is copied character for character, in its place.
- In a new file a kept part reads `not recorded`, and `## Open issues` reads `none`.
- The report lists every `not recorded` part per file. An analyst completes it in the file; it then stays, because it is kept.

## Steps

1. **Locate the docs.** Read the system doc's `Stack` line, or ask the stack skill where the package docs live. Change nothing there.
2. **Collect the capabilities**: every package doc with `## Boundary`. A doc without it is an RP and is skipped. A named BC without a spec: stop and point to `/sbce new` or `/code-to-sbce`.
3. **Classify the brief files** by the table under "Files" and ask the take-over question, once for all files it concerns.
4. **Project** each capability brief, then the system brief, by the tables above.
5. **Write** the files whose content changed.
6. **Report**: written, unchanged, skipped and stale files, and the `not recorded` parts per file.

## Composition

- `/capability-brief` and `/system-brief` own the templates and the meaning of every section; this skill fills them and never changes their shape. They stay the way a change enters: a brief written there is inception input, a brief written here is a projection.
- `/sbce` owns the package docs and the system doc; this skill never writes one.
- `/code-to-sbce` is upstream when the code changed first: it brings the specs up to date, this skill then projects them.
- The stack skill is asked only where the docs live.
