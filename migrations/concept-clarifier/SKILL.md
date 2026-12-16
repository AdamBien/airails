---
name: concept-clarifier
description: Resolve the open questions and hypothesis-marked glossary definitions produced by concept-extractor and bc-carver together with a human domain expert — via live interview or an async questionnaire (migration/INTERVIEW.md) — or, in auto mode, derive the answers from the evidence in the code base without asking; fold the answers into migration/GLOSSARY.md with provenance that keeps confirmed and derived apart. Second step of a legacy-to-BCE migration; composes with concept-extractor. Invoke explicitly as /concept-clarifier in the analyzed project. Not for scoping a task or gathering requirements for a request — use clarify for that.
disable-model-invocation: true
---

# Concept Clarifier

Turn the extractor's hypotheses into confirmed domain knowledge. Machines mined the candidates; only a human who knows the business can confirm them. Never invent an answer — an open question folded back wrong poisons every downstream step. Auto mode derives answers from evidence instead, and never calls them confirmed.

## Inputs

Build one work queue from:

1. `migration/CONCEPTS.md` → `## Open Questions`, by Q-id.
2. Every `migration/GLOSSARY.md` entry still carrying a `(hypothesis …)` marker.
3. `migration/CARVING.md` → `## Open Questions`, when present — BC-assignment questions share the same Q-id space and resolve through the same flow; their answers land in `GLOSSARY.md` `## Decisions` keyed by Q-id.
4. Every entry or decision stamped `derived:` — live and async runs only: a human answer upgrades it to `confirmed:` or overturns it.

Group the queue by theme: synonym merges, homonym splits, abbreviation expansions, canonical-term and language choices, BC assignments. Do not mine the codebase — evidence shown to the expert comes verbatim from the CONCEPTS.md pointers; if evidence is missing, that is an extractor defect, not a reason to search.

## Mode Selection

`migration/PLAN.md` carries `Mode: auto`, or the skill is invoked as `/concept-clarifier auto` → derive (below); ask nothing, not even who answers.

Otherwise first ask who answers:

- **The person in this session** → live interview.
- **A remote domain expert** → async questionnaire. This is the common case in real migrations.

If `migration/INTERVIEW.md` exists and contains filled-in answers, skip the question phase and fold back (below).

## Live Interview

Use `AskUserQuestion`, one theme per round, max 4 questions per call. Make options enumerable where possible — "Same concept / Different concepts / Depends" — with the evidence pointers in the option descriptions; free-form answers arrive via "Other". After each round, fold back immediately, then continue. Stop when the queue is empty or the user defers the remainder — deferred questions stay open.

## Async Questionnaire

Generate `migration/INTERVIEW.md` from [references/interview-template.md](references/interview-template.md): one block per question with Q-id, question, evidence, checkbox options, free-text line, and an "answered by" line. Tell the user to send it to the expert and re-run `/concept-clarifier` when it comes back filled in.

On fold-back, parse each answered block; leave unanswered blocks untouched. Partial answers are normal — fold what exists.

## Derive (Auto Mode)

Answer the queue from evidence instead of from a person. Follow the CONCEPTS.md evidence pointers into the code base and read what they point at — schema, mappings, labels, types. No new concepts; that stays the extractor's job.

Two sources, two kinds of question. The **system brief** named in `PLAN.md` (`Brief: <path>`) answers what the target system should be; the **code** answers what the legacy system is. Consult the brief first:

| Theme | From the system brief | Else from the code |
|---|---|---|
| Synonym merge | `## Language` defines one noun covering both names → same concept. | Both names bind to the same table, column, or type, or one labels the other in the UI → same concept. |
| Homonym split | `## Language` or `## Decisions` records a second meaning, or two capabilities each own the noun → different concepts. | One name binds to different tables or types with disjoint attributes → different concepts. |
| Abbreviation | — | Expansion found in a column comment, i18n label, or mapped entity name. |
| Canonical term | The noun as `## Language` spells it; language: the brief's. | The form from the highest-ranked naming source (extractor ranking); language: the dominant one in the code identifiers. |
| BC assignment | The capability whose one-liner names the concept. | The candidate with the strongest co-occurrence. |

- **The vision breaks ties.** When neither the brief's sections nor the code decide, choose the candidate that serves the vision's future state, name the rejected one, and cap the confidence at medium. The vision never overrides explicit evidence and never justifies dropping a concept — exclusions come only from `## Out of scope`.
- **Brief and code contradict** (the brief defines one noun, the legacy keeps two tables) → apply the brief's reading, since it is the target that is being built, with low confidence; the question stays open.
- A question parked under the brief's `## Open issues` is unanswered by definition: least-change default, stays open.

- **Confidence** — high: the brief states it, or two or more source kinds agree; medium: one source kind, or decided by the vision; low: evidence is missing or contradicts itself.
- **Low confidence takes the least-change default** — keep two concepts rather than merge, keep the current term, keep the package where it is — and the question stays open, unstruck. It no longer blocks; a later live or async run picks it up.
- **Stamp** `derived: <evidence pointer>, <YYYY-MM-DD>` — for the brief, the pointer is `system brief § <section>`; the stakeholders signed off the brief, not this question, so it is still derived — in place of the hypothesis marker; in `CONCEPTS.md`: `~~Q3: …~~ → derived, see GLOSSARY.md`. Never stamp `confirmed:` — that word is reserved for a named human.
- Apply the fold-back consequences below exactly as for a confirmed answer.
- Log in `migration/DERIVED.md`: one row per derived decision — Q-id or topic, decision, evidence, confidence, skill — rows ordered lowest confidence first. This file is the single review surface that replaces the interview.

Derived answers are defaults, not ground truth: a human answer or contradicting evidence on a re-run overturns them. Behavior is guarded separately by `/characterization-tests`, so a wrong derivation costs a name or a cut, never a behavior change.

## Fold-Back Rules

Every confirmed answer lands in `migration/GLOSSARY.md`:

- Remove the `(hypothesis …)` marker; stamp provenance: `confirmed: <name>, <YYYY-MM-DD>`.
- Apply consequences, not just the words: merge alias clusters into one entry, split a homonym into two entries, correct the canonical term, update `Related:` links.
- Decisions with no glossary entry of their own (e.g. "keep as two concepts", "German is the canonical language") go into a `## Decisions` section, one line per Q-id. The glossary is the single durable decision store that extractor re-runs consult.
- In `CONCEPTS.md`, mark the resolved question: `~~Q3: …~~ → answered, see GLOSSARY.md`. Annotate, never delete — the audit trail must survive.
- Edit only the affected entries. Never regenerate the glossary; it is human-owned.

## Rules

- Outside auto mode, never answer a question yourself, however obvious — plausible self-answers are how hypotheses masquerade as facts. In auto mode every answer carries its evidence and the `derived:` stamp; without evidence there is no answer, only the least-change default.
- Unanswered and deferred questions remain open; re-runs pick them up again.
- Record who answered, always — provenance is what separates a confirmed term from a guess with confidence. `confirmed:` names a person, `derived:` names evidence; never mix them.
