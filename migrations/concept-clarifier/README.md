# concept-clarifier

An [AIrails.dev](https://airails.dev) skill that **resolves the open questions and glossary hypotheses from concept-extractor and bc-carver together with a human domain expert** — or, in auto mode, derives the answers from the evidence in the code base.

## Scope

- Builds one work queue from `migration/CONCEPTS.md` and `migration/CARVING.md` open questions plus every hypothesis-marked glossary entry.
- Two modes: a **live interview** (`AskUserQuestion`, evidence in the options) and an **async questionnaire** (`migration/INTERVIEW.md`) for a remote expert, folded back on a later run.
- **Auto mode** (`Mode: auto` in `migration/PLAN.md`, or `/concept-clarifier auto`): no questions — answers are derived from the system brief (language, capabilities, decisions; the vision breaks ties) and the evidence pointers, stamped `derived: <evidence>, <date>`, and logged in `migration/DERIVED.md`, lowest confidence first. Undecided evidence takes the least-change default and stays open.
- Folds answers into `migration/GLOSSARY.md` with provenance (`confirmed: <name>, <date>`) and consequences — merge aliases, split homonyms, fix the canonical term; non-entry decisions go to `## Decisions`.

Outside auto mode it never answers a question itself. A derived answer is never recorded as confirmed; a later live or async run upgrades or overturns it.

## Composition

- [`concept-extractor`](../concept-extractor) and [`bc-carver`](../bc-carver) — produce the questions and the Q-ids this skill resolves against.
- Distinct from [`clarify`](https://airails.dev) — that scopes a task before work; this resolves domain ambiguities in mined artifacts.

## Usage

Invoke explicitly as `/concept-clarifier` in the analyzed project. A filled-in `migration/INTERVIEW.md` triggers fold-back instead of a new interview. The questionnaire format lives in [references/interview-template.md](references/interview-template.md).
