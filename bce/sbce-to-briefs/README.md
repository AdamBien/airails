# sbce-to-briefs

An [AIrails.dev](https://airails.dev) skill that projects the [`sbce`](../sbce) package docs into
briefs an analyst reads: one use case per business component and one system brief, regenerated
from the specs and the system doc. The specs stay the source of truth; the briefs are their
rendering in the analyst's format, ready to be sent to Confluence, Jira or a wiki.

## Scope

- One optional argument — `/sbce-to-briefs` for every capability and the system brief, `/sbce-to-briefs <bc-name>` for one capability
- **One way** — from docs to briefs. A change an analyst wants enters as a change request through [`capability-brief`](../capability-brief) and `/sbce new`; an edited brief is never merged into a spec
- **Docs only** — reads the package docs and the system doc, never code or tests, and runs no interview
- **Projected and kept parts** — what the docs record is regenerated on every run: operations, scenario, inputs, extensions, lifecycle, entities, out of scope, decisions; capabilities, interactions, language, invariants. What only stakeholders can write is kept verbatim: the actor's goal, success measures, the system's out of scope, the build order, open issues
- **Never invents** — a part the docs do not record reads `not recorded` and is listed in the report
- **Statement ids stay visible** — every projected step, input and extension ends with its id, `(R1.2)`, so a comment in the analyst's tool points at one statement and its test
- **Files, not pages** — `<bc-name>-brief.md` and `system-brief.md` in `briefs/` beside the repository `README.md`, or where projected briefs already live. Publishing them is a connector's work
- **Opt-in per file** — a projected file starts with a marker comment. A hand-written inception brief without it is taken over only after one question; a user story is never touched, it is the record of one addition
- Idempotent — a run with unchanged docs writes nothing

## Composition

- [`capability-brief`](../capability-brief) and [`system-brief`](../system-brief) own the templates; this skill fills them. A brief written there is inception input, a brief written here is a projection
- [`sbce`](../sbce) owns the package docs and the system doc; this skill never writes one
- [`code-to-sbce`](../code-to-sbce) is upstream when the code changed first

```mermaid
graph LR
    Specs([sbce<br>package docs + system doc])
    S2B([sbce-to-briefs<br>use cases + system brief])
    Tools([Confluence / Jira / wiki<br>via a connector])
    Brief([capability-brief<br>change request])

    Specs -->|projected| S2B
    S2B -->|files| Tools
    Tools -.->|an analyst's change| Brief
    Brief -.->|sbce new| Specs

    classDef intent fill:#ffe6cc,stroke:#d79b00,color:#000
    classDef workflow fill:#dae8fc,stroke:#6c8ebf,color:#000
    class S2B,Tools,Brief intent
    class Specs workflow
```

## Usage

Invoke `/sbce-to-briefs` after a spec changed. The first run creates the files and reports the
parts the docs do not record; an analyst completes those in the file, and later runs keep them.
From then on a run rewrites only what the specs changed.

## Example Prompts

- `/sbce-to-briefs`

  Whole system: one use case per business component and the system brief; unchanged files are not written.

- `/sbce-to-briefs checkout`

  One capability, e.g. right after `/sbce apply checkout` or `/code-to-sbce checkout`.

- `update the briefs for the analysts`

  Triggered by intent.

## Test

```
/sbce new checkout
/sbce-to-briefs checkout
```

`briefs/checkout-brief.md` should start with the marker, list every boundary operation as a step
with its statement id, and read `not recorded` for the goal. Edit the goal, add a statement to the
spec, run again: the new statement appears and the goal is unchanged.
