# Migrations

Skills for migrating legacy, overengineered enterprise systems — Java or web — onto a modern stack. Three entry paths (see below): rehost the system unchanged, replatform it by simplifying in place, or rearchitect it toward BCE by recovering the domain vocabulary from the system's names and carving business components. Every step is bracketed by recorded behavior; the analysis steps produce documentation for human review before any code changes — or, in [auto mode](#auto-mode), derive their answers from the code base and a system brief and collect them for one review afterwards.

```mermaid
graph TD
    Legacy([Legacy System]) --> Advisor([migration-advisor])
    Brief([system brief]) -.->|auto mode| Advisor
    Advisor -->|PLAN.md| Extractor([concept-extractor])
    Advisor -.->|rehost/replatform| Lift([1:1 lift — planned])
    Lift -.-> Extractor
    Extractor -->|CONCEPTS.md| Clarifier([concept-clarifier])
    Clarifier -->|GLOSSARY.md| Carver([bc-carver])
    Carver -->|CARVING.md| SBCE([sbce + stack skill])
    Carver -.-> Annotator([concept-annotator])
    Annotator -.->|package-info notes| SBCE
    Legacy -.->|record| Charact([characterization-tests])
    Lift -.->|replay| Charact
    SBCE -.->|replay| Charact
    Lift -.-> Simplifier([simplifier])
    Simplifier -.->|replay per pass| Charact
    Simplifier -.-> Extractor
    Clarifier -.->|DERIVED.md| Review([review afterwards — auto mode])
    Carver -.->|DERIVED.md| Review
    Charact -.->|DERIVED.md| Review

    classDef bc fill:#dae8fc,stroke:#6c8ebf,color:#000
    classDef ext fill:#fff2cc,stroke:#d6b656,color:#000,stroke-dasharray:5 5
    class Advisor,Extractor,Clarifier,Carver,Annotator,Charact,Simplifier bc
    class Legacy,Lift,SBCE,Brief,Review ext
```

## Skills

- [**migration-advisor**](migration-advisor/) — Front door: assesses the system from shallow read-only signals (repo probe, git history, a running instance) plus a short interview — or derived assumptions in auto mode — recommends an entry path and an ordered skill sequence in `migration/PLAN.md`; routes, never executes
- [**concept-extractor**](concept-extractor/) — Mines candidate domain concepts from every naming source (database schema, UI labels, external contracts, code); writes `migration/CONCEPTS.md`, seeds `migration/GLOSSARY.md`
- [**concept-clarifier**](concept-clarifier/) — Resolves open questions and glossary hypotheses with a domain expert, live or via `migration/INTERVIEW.md`, or derives them from the evidence in auto mode; records answers with provenance
- [**bc-carver**](bc-carver/) — Clusters confirmed concepts into candidate business components; documents the as-is → to-be diff in `migration/CARVING.md`
- [**concept-annotator**](concept-annotator/) — Projects concepts, target BC, and refactoring hints into per-package `package-info.java` migration notes
- [**characterization-tests**](characterization-tests/) — Pins observed behavior of the running legacy system as replayable golden masters in `migration/characterization/`; system tests with recorded expectations, records before, replays after the lift and each carving step; surface-dependent (HTTP bundled), composes with [system-tests](../bce/system-tests/) and the stack skill
- [**simplifier**](simplifier/) — Replatform mode: modernizes code and removes external dependencies on the lifted system, one pass at a time under the characterization green bar; structure preserved, transformation catalog and dependency ladder from the composed stack ecosystem (java-distiller, web-conventions/web-components)

## Conventions

- All skills are invoked explicitly (`/concept-extractor`, …) and produce candidates for human review — before the next step by default, afterwards in auto mode
- Pipeline artifacts live in the analyzed project's `migration/` folder; open questions carry stable Q-ids across artifacts
- `GLOSSARY.md` records confirmed terms and decisions; extractor and carver re-runs treat it as ground truth
- `migration/` is deleted after the migration; `GLOSSARY.md` is promoted into the new system

## Auto Mode

Most migrations share one goal: simplify, then port to a given target architecture. For these the questions can be derived from the code base instead of asked.

- `/migration-advisor auto [<target>]` skips the interview and writes `Mode: auto` and `Brief: <path>` (or `Brief: none`) into `migration/PLAN.md`; every downstream skill reads both lines and derives instead of asks
- A single step runs in auto mode with the `auto` argument: `/concept-clarifier auto`, `/bc-carver auto`, `/characterization-tests record auto`
- Deleting the `Mode:` line returns the pipeline to interviews

| Skill | Instead of asking |
|---|---|
| migration-advisor | Goal from the argument, else the brief's mission and vision, else full BCE on the stack skill matching the legacy platform; keep-running from liveness signals, deadline from the brief or the platform end-of-life in the build files, no domain expert assumed; listed under `## Assumptions` in the plan |
| concept-clarifier | Canonical terms, merges, splits, and BC assignments from the brief's language, capabilities, and decisions; abbreviations and legacy facts from the evidence pointers |
| bc-carver | The brief's capabilities are the cut, its interactions the expected `uses`, its out-of-scope lines go to `## Unmapped`; without a brief, ambiguous assignments follow the strongest co-occurrence; the cut is marked `Status: derived, unconfirmed` |
| characterization-tests | Starts the system locally from the repo, never a host named in configuration; the brief's capabilities order the flows; mutating stimuli only against a data store it started with resettable seed data; every diff is a regression |
| simplifier | A red replay reverts the pass, logs it as `reverted`, and continues with the next one |

concept-extractor and concept-annotator ask nothing in either mode; they carry the stamps through — the extractor keeps `derived:` entries as defaults, the annotator never annotates a derived term as confirmed.

- Two sources: a [system brief](../bce/system-brief/) says what the target system is for, the code says what the legacy system is — the brief wins on intent, and its vision breaks the ties neither decides; without a brief, auto mode runs on code alone
- The advisor looks for the brief as a path argument, `briefs/system-brief.md`, `system-brief.md` beside the README, an sbce system doc, or the README's inception prose; the vision also decides the entry path — replatform is terminal when the current structure can deliver it, rearchitect otherwise
- Brief and code contradict → the brief's reading applies with low confidence and the question stays open
- Derived answers are stamped `derived: <evidence>, <date>`, never `confirmed: <name>` — re-runs keep confirmed entries as ground truth and re-open derived ones on contradicting evidence
- Undecided evidence takes the least-change default (no merge, no rename, no move, no class-level split) and the question stays open without blocking
- `migration/DERIVED.md` lists every derived decision — Q-id or topic, decision, evidence, confidence, skill — lowest confidence first; one review afterwards replaces the interviews upfront, with the git bus-factor names as suggested reviewers; a later `/concept-clarifier` live or async run upgrades derived answers to confirmed or overturns them
- Safe because behavior is guarded separately: the characterization replay is the green bar, so a wrong derivation costs a name or a cut, never a behavior change
- Still human: a system that cannot be started from the repo — auto mode stops and reports what is missing — and accepting a deliberate behavior change

## Entry Paths

- **Lift-and-shift first** — 1:1 lift onto the target runtime, then the pipeline on the lifted tree; for systems that must keep running during a long migration or under platform EOL pressure
- **Replatform** — 1:1 lift, then [simplifier](simplifier/) passes under the characterization green bar; a valid terminal state, or preparation for the concept pipeline
- **Rearchitect directly** — the pipeline on the original tree; for small or well-understood systems

Steps are optional: on small systems the clarifier can be a single live round; the annotator can be skipped.

## Open Gaps

- **1:1 lift skill** — planned; a j2ee-migration PoC exists outside this repo
