---
name: bc-carver
description: Carve candidate business components from the confirmed domain concepts — cluster by CONCEPTS.md co-occurrence, name each BC with a canonical glossary term — and document the as-is → to-be diff in migration/CARVING.md without changing any code. Step between concept-clarifier and sbce in a legacy-to-BCE migration; the diff is the backlog for incremental (strangler) refactoring. Invoke explicitly as /bc-carver in the analyzed project. Never restructures code — /sbce and the composed stack skill execute the carving.
disable-model-invocation: true
---

# BC Carver

Decide the decomposition, don't perform it. Carving and executing are different acts: the carver produces a written, reviewable cut of the system into business components — the diff a human argues about *before* the first class moves. Candidates, not verdicts.

## Inputs

- `migration/GLOSSARY.md` — canonical terms and `## Decisions`: ground truth, never contradicted.
- `migration/CONCEPTS.md` — co-occurrence graph and evidence pointers.

No mining, no new concepts. Vocabulary missing here is an extractor defect — stop and re-run `/concept-extractor`, don't improvise.

## Carving Heuristics

- BCs are the dense clusters in the co-occurrence graph; cut along sparse edges.
- Homonym splits settled by the clarifier are the strongest boundary signals — a word that means two things marks two components.
- Name each BC with one canonical glossary term as a single lowercase token (`contracts`, `pricing`) — this is the future sbce BC name.
- Give each BC a one-line responsibility phrased in glossary language. If the line needs "and", reconsider the cut.
- Inter-BC references are directed (`uses`) and may run in both directions — `/bce` allows mutual dependencies, including entity-to-entity references. Record a mutual `uses` on both components; never bend the cut to make the graph acyclic.
- Coupling, not direction, is the carving signal: excessive references between two candidates mean merge, split, or rebalance (`/bce`) — raise it as an Open Question with the candidate cuts, not as a settled `uses`.

## CARVING.md Format

Write `migration/CARVING.md` — regenerable, diffable:

```markdown
# Carving: <system name>

## Components
### <bc-name>
- **Responsibility:** <one line, glossary language>
- **Concepts:** <canonical terms>
- **Uses:** <bc-name>, ...

## Diff
| Current | Target BC | Layer |
|---|---|---|
| com.legacy.contractmgmt | contracts | — |
| com.legacy.common.ContractValidator | contracts | control |

## Unmapped
<technical noise, dead-code candidates, shared utilities — with reasons>

## Open Questions
### Q<n> — <one-line question>
<evidence; candidate assignments>
```

- **Diff granularity:** package-level rows by default; class-level rows only where a package splits across BCs — that is where the information matters, and full class listings on large systems are enormous and instantly stale.
- **Layer** (boundary | control | entity) only where the evidence supports it; leave `—` otherwise.
- **Unmapped is mandatory** — silent omission reads as "covered".
- **Open Questions** continue the shared Q-id space from `CONCEPTS.md`: never reuse or renumber ids, continue counting. Ambiguous assignments ("Tariff → contracts or pricing?") are questions, not guesses — resolve via `/concept-clarifier`, or per Auto Mode below.

## Auto Mode

When `migration/PLAN.md` carries `Mode: auto`, or the skill is invoked as `/bc-carver auto`, nothing waits for a human:

- **With a system brief** (`Brief: <path>` in `PLAN.md`) its `## Capabilities` are the cut — stakeholders already carved, the co-occurrence graph only assigns. One BC per capability, named as the brief names it; map concepts by the capability one-liners first, co-occurrence second. `## Interactions` are the expected `uses`; legacy coupling the brief does not list is recorded as found and logged. Code realizing an `## Out of scope` line goes to `## Unmapped` with the reason `out of scope — system brief`. A dense cluster no capability covers is not dropped: keep it as its own candidate BC and raise the question.
- When capabilities and coupling leave an assignment undecided, the brief's vision breaks the tie: the candidate serving the future state wins, the rejected one is named, confidence at most medium.
- Without a brief, an ambiguous assignment goes to the candidate with the strongest co-occurrence. Still write the question under `## Open Questions`, followed by `→ derived: <bc-name> — <evidence>`, and apply the assignment in the diff.
- Coupling too close to call takes the least-change default: the package stays whole and goes to one BC, no class-level split; the question stays open.
- Write `Status: derived, unconfirmed` below the title. Downstream steps consume the cut without waiting for confirmation.
- Log each derived assignment in `migration/DERIVED.md`: one row per derived decision — Q-id or topic, decision, evidence, confidence, skill — rows ordered lowest confidence first.

## Rules

- Documentation only — zero code changes; `/sbce` + the stack skill execute the carving, one BC at a time.
- A human confirms the cut before anything downstream consumes it — except in auto mode, where the cut is marked unconfirmed and reviewed afterwards.
- Respect `GLOSSARY.md` `## Decisions` on re-runs: resolved assignments stay resolved.
- Never overwrite a human-edited `CARVING.md` — regenerate to `migration/CARVING.new.md` (same convention as `CONCEPTS.md`).
