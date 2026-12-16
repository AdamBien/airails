---
name: code-to-sbce
argument-hint: '[bc-name]'
description: 'Propose the spec changes that code written first implies, and write them after one confirmation. Reads the code→spec drift `/sbce apply` only reports (an undeclared boundary method, an entity type the spec lacks, a test without a statement, an undeclared call between components), turns it into a proposed delta for the package docs and the system doc, asks what code cannot answer, shows one diff, writes on confirmation, then regenerates the README projection. One optional argument, a BC name; without it the whole system. The opposite direction of `/sbce new` then `/sbce apply`. Use when the code is ahead of the spec. Triggers on "code first", "spec from code", "update the spec from the code", "working backwards", "adopt the drift", "the spec is stale", "document what I built". Not for briefs (`/sbce-to-briefs`), not for converging code to a spec (`/sbce apply`), not for legacy code without BCE structure (`/migration-advisor`).'
---

Work in the opposite direction of `/sbce`: the code changed first, and the package docs follow.
Read what the code does that no spec declares, propose the matching spec delta, ask what the code
cannot answer, and write after one confirmation. Invoke as `/code-to-sbce` for the whole system or
`/code-to-sbce <bc-name>` for one component. `/sbce new` then `/sbce apply` stays the default
path; this is the fast path for a developer who built first. Apply every rule strictly.

## Guiding principles

- **Code is evidence, not intent.** A spec generated from code and tested against that code proves only that the code does what it does. The developer's confirmation is the one oracle this direction has: nothing is written without it, and no flag skips it.
- **A test outranks a code path.** A test is an expectation somebody wrote down; a code path without a test is behaviour nobody has claimed. Read the tests first, and mark every proposal read from untested code as such.
- **Code shows what was built, never what was forgotten.** A missing unhappy path leaves no trace in the code. Ask for it.
- **Only what is reachable from outside.** The spec covers boundary ops, their statements and the entity names (`/sbce`). `control`, the types behind an entity name and every RP stay realization: never a statement for them.
- **Existing ids never move.** No statement is renumbered and no retired id is reused; a new statement takes the next free id. Code that contradicts a statement is a conflict the developer resolves, never an adoption.
- **Rationale is never read out of code.** A `_(why: …)_`, a `Dn`, a `## Vision`, an `Sn` and a `## Conventions` line record what somebody decided, and code holds no rejected alternative. Flag a candidate and ask; never author one.
- **Docs only.** No production code changes, no test is written, no assertion changes. The single edit outside the docs is the trace label in step 7.

## What the code can and cannot supply

Each row is one finding. `/sbce` defines the first three as drift; the rest are the cases `apply`
has no answer for.

| Found | Target | Treatment |
|---|---|---|
| a `boundary` method with no declared op | the BC's `## Boundary` and a new `### Rn` | propose the op and its statements |
| a boundary test with no id, for a declared op | a new `Rn.m` in the op's group | propose the statement |
| an `entity` type absent from `## Entities` | `## Entities` | propose the name, nothing else |
| a test tracing an id no statement carries | the statement under that id | propose it when the id was never used; a retired id makes the test the orphan, report it |
| a package with a `boundary` layer and no spec | a new spec, named after the package | propose the whole spec; the responsibility line is a carving and is confirmed as one |
| a package without `boundary` and without a package doc | an RP doc | propose the title and the responsibility line, `## Entities` where it has an `entity` layer |
| a call between components the system doc does not declare | `## Components` | propose the line |
| the README generated slice | the slice | regenerate, no question |
| a noun that names an entity in two or more components | `## Ubiquitous language` | flag; ask for the meaning and the owner |
| the same rule enforced in two or more boundaries | `## System invariants` | flag as a candidate `Sn`; written only when confirmed |
| an unhappy path the code does not handle | an `If…then` statement | ask; never assume the code is complete |
| why a rule exists, which alternative was rejected | `_(why: …)_`, `Dn` | ask or leave out; never derived |

## Conflicts

A conflict is never adopted. Show both sides and let the developer pick.

- **A test asserts something else than the statement its label names.** The code is right: reword the statement in place and keep its id, the trace still holds. The spec is right: write nothing, `/sbce apply` converges the code back.
- **A declared op has no boundary method, or a statement lost its test.** Removed on purpose: retire the op and its ids, never reuse them. Not on purpose: it is a spec→code gap, leave it to `/sbce apply`.
- **A call the system doc forbids.** The developer changes the `## Components` line or removes the call; this skill writes the line only on their word.
- **Code that implements an alternative a `Dn` records as rejected.** The decision is superseded by a new `Dn` in the developer's words, or the code is reverted. Never edit the old entry.
- **A boundary method only other components call.** It answers no actor outside the system, so it is no op: report it as realization in the wrong layer (`/bce`) and adopt nothing.

## Steps

1. **Resolve the stack** as `/sbce` does, and read the `## Decisions` of the system doc and of each BC in scope. Ask the stack skill where the package docs, the `boundary` layers and the tests live.
2. **Run the stack's test loop.** Red: report and stop. A failing build is no evidence of behaviour.
3. **Read the findings** of the table above, tests before code. With a BC name the scope is that package and the system doc lines that name it; without one, every component, bottom-up.
4. **Draft the delta in the spec's language.** An op is verb-noun and transport-neutral, read from the method's name and not from its route; a statement is one EARS pattern written to the prose rules of `/sbce`; a noun the `## Ubiquitous language` defines is reused, never renamed. No type, transport or framework verb crosses from the code into a doc.
5. **Ask what the code cannot answer**, one gap per question, with enumerable options and a named default:
   - per adopted op, the unhappy paths the code does not handle: invalid input, nothing to act on, an absent target, an external system unavailable, a repeated request;
   - per proposal read from untested code: intended, or an accident to remove;
   - per new spec: the responsibility line and what is out of scope;
   - per conflict: which side is right.

   An answer that names behaviour the code lacks is written as a statement and becomes a spec→code gap. "Not decided" writes nothing and is listed in the report.
6. **Show one diff**, grouped per doc: BC specs, RP docs, then the system doc. Tag every line with its evidence: `test`, `code, untested` or `answer`. Ask once for the whole; the developer may strike lines. A struck line stays drift.
7. **Write** what was confirmed, asking the stack skill to place a new doc. Then embed each new id in the label of the test it was read from, in the trace form `/ears-tests` defines, so `/sbce apply` writes no second test for it. Where the README carries `sbce:generated` markers, regenerate that slice.
8. **Report and hand off**: what was adopted, what was struck and remains drift, which statements have no test yet, which candidates stayed unanswered. End with `/sbce apply <bc-name>` for each BC that now has a gap, and `/sbce-to-briefs` where the project keeps projected briefs.

## Composition

- `/sbce` owns the spec format, the system doc, the prose rules, the definition of drift and the README projection. This skill writes into those formats and restates none of them. Its `apply` reports drift and never absorbs it; this skill is the explicit, confirmed act of absorbing it.
- `/ears-tests` owns the trace form of the label in step 7. `/bce` decides what a boundary, a BC and an RP are. The stack skill owns the locations and the verdict "green".
- `/sbce-to-briefs` is downstream. A brief is never read or written here.
- A system without BCE structure has no boundary to read: point to `/migration-advisor`.
