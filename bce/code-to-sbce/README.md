# code-to-sbce

An [AIrails.dev](https://airails.dev) skill for the opposite direction of [`sbce`](../sbce): the
code changed first, and the package docs follow. It reads what the code does that no spec
declares, proposes the matching spec delta, asks what the code cannot answer, and writes after one
confirmation.

`/sbce new` then `/sbce apply` stays the default path. This skill is the fast path for a developer
who built first.

## Scope

- One optional argument — `/code-to-sbce` for the whole system, `/code-to-sbce <bc-name>` for one component
- Reads the **code→spec drift** `/sbce apply` only reports: a boundary method with no declared op, an entity type absent from `## Entities`, a test without a statement, a call between components the system doc does not declare; plus a package with no package doc at all
- **Tests before code** — a test is an expectation somebody wrote down, a code path without a test is behaviour nobody has claimed; every proposal is tagged with its evidence: `test`, `code, untested` or `answer`
- **Asks what code cannot answer** — the unhappy paths the code does not handle, whether untested behaviour is intended, the responsibility line of a new spec
- **One diff, one confirmation** — grouped per doc, bottom-up: BC specs, realization package docs, the system doc. The developer may strike lines; a struck line stays drift. No flag skips the confirmation: a spec generated from code is circular until a person confirms it as intent
- **Conflicts are never adopted** — a test that contradicts its statement, a removed operation, a forbidden call, code that implements a rejected decision: both sides are shown and the developer picks
- **Never derived from code** — a `why`, a decision with its rejected alternatives, the vision, a system invariant: flagged as a candidate and asked, never authored
- **Docs only** — no production code changes and no test is written; the one edit outside the docs embeds each new statement id in the label of the test it was read from
- Regenerates the README projection where the `sbce:generated` markers exist

## Composition

- [`sbce`](../sbce) owns the spec format, the system doc, the prose rules and the definition of drift; its `apply` reports drift and never absorbs it — this skill is the explicit, confirmed act of absorbing it
- [`ears-tests`](../ears-tests) owns the trace form of the test label
- [`bce`](../bce) decides what a boundary, a business component and a realization package are
- a **stack skill** owns where the docs and tests live, and the verdict "green"
- [`sbce-to-briefs`](../sbce-to-briefs) is downstream: it projects the updated specs into briefs for analysts

```mermaid
graph LR
    Code([code changed first])
    C2S([code-to-sbce<br>confirmed spec delta])
    Apply([sbce apply<br>close the remaining gap])
    Briefs([sbce-to-briefs<br>briefs for analysts])

    Code --> C2S
    C2S -->|new statements without a test| Apply
    C2S -->|updated specs| Briefs

    classDef intent fill:#ffe6cc,stroke:#d79b00,color:#000
    classDef workflow fill:#dae8fc,stroke:#6c8ebf,color:#000
    class Code,Briefs intent
    class C2S,Apply workflow
```

## Usage

Change the code, keep the build green, then invoke `/code-to-sbce`. The skill stops on a red
build: a failing test is no evidence of behaviour. Answer its questions, read the diff, strike what
you do not want declared, confirm. It ends with the `/sbce apply` calls for the components that now
have a spec→code gap.

## Example Prompts

- `/code-to-sbce checkout`

  One component: a `refundOrder` boundary method and a `Refund` entity were added in code; the skill proposes the `refund-order` op, its statements and the entity name, asks what a second refund of the same order does, and writes on confirmation.

- `/code-to-sbce`

  Whole system: every component bottom-up, then the system doc — an undeclared call from `checkout` to `inventory` becomes a proposed `## Components` line.

- `the spec is stale, I changed the boundary first`

  Triggered by intent, scope asked or taken from the context.

## Test

```
/sbce new checkout
/sbce apply checkout
```

Add a boundary method and its test by hand, then:

```
/code-to-sbce checkout
```

The skill should propose one op and its statements, tagged `test`, ask for the unhappy paths, and
after confirmation `/sbce apply checkout` should report "already converged" without writing a
second test.
