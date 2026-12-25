# Narration: the spoken version of the evolution

The page and the Markdown document are for reading and scanning. The narration is for the ear — a script a person reads into a microphone, or a transcript draft for an episode. It is written by the agent from the scanner's report and the project's specs; the scanner stays unchanged.

Entered as the skill's `narrate` mode — `/bce-evolution [repository] [scanner options] narrate` — or by intent: a podcast script, a spoken retrospective, episode input. The scanner runs first as in the ordinary workflow; this file governs what is written from its report.

Deliver it as a Markdown file next to the other output (never into `src/`), one `## ` heading per chapter, plain prose below it.

## Sources, in order of trust

1. **The scanner's report** (stdout, or `-json`) — what changed and when: components, kinds, dependencies, dates, commit subjects. Facts only.
2. **The specs, as they were in the frame's commit** — why it changed, where the project keeps intent (`/sbce`):
   - the `>` responsibility line of a BC's or RP's package doc — the sentence the scan cannot know;
   - `## Decisions` entries (`Dn`, with `_(why: …; rejected: …)_`) — what was decided and what was turned down; a `superseded by Dm` marker is a reversal worth a sentence;
   - the system doc's mission and vision, `## Components` (the intended wiring) and `## System invariants`.
3. **The README and commit subjects** — the fallback where no package docs exist.

Read a spec with `git show <sha>:<path>/package-info.java` (or `package-info.md` for web) at the commit that introduced the component or the decision, not at HEAD: a spec edited later may describe a different component. Read only the commits that matter — a new component, a promotion or demotion, a new decision — not every frame.

Where the project has no package docs (plain `/bce`, no `/sbce`), say once, early, that the narration rests on commit subjects and names only; do not invent purposes.

## Chapters, not frames

A frame per structural commit is a ledger; read aloud it is a list. Group frames into **chapters**, three to seven for a typical history:

- cut where the shape changes: a count jumps, a component is promoted or demoted, a removal clears several components, a dependency lands in a boundary;
- cut at tags and at gaps in the dates when they line up with those changes;
- a run of commits that each add one component in the same direction is one chapter, narrated as a run — "over the next six weeks, five more BCs follow the same pattern" — not six sentences.

Give each chapter a heading in plain words — "Orders first", "The pricing split", "Where it stands" — not a commit subject or a date range.

## Shape

1. **Opening** — what the system is for, from the mission or the README, then the first component and when it appeared. One short paragraph.
2. **Chapters** — each states what changed, the intent where a spec gives one, and what it did to the shape. Chronological; a later chapter may recall an earlier one by name, never refer forward.
3. **Findings** — worth their own chapter or closing section when present: an RP that gained a boundary, a dependency reported as a `/bce` violation, a subsystem embedded or removed, dependency growth concentrated in one component, a decision reversed. These are the beats a listener remembers; state each plainly and say where the evidence is.
4. **Closing** — the structure at HEAD in a few sentences: how many BCs and RPs, which component depends on most others, which depends on none. Then one line on what the history shows.

## Spoken forms

| Report says | Say |
|---|---|
| `+ pricing (RP)` | "pricing appears as a realization package — it has no boundary, only other components call it" |
| `↑ pricing` | "pricing gains a boundary and becomes a business component" |
| `↓ pricing` | "pricing loses its last outside caller and drops its boundary" |
| `− legacy` | "legacy is removed" |
| `checkout → inventory` | "checkout starts depending on inventory" |
| `… (into the boundary)` | "and it reaches into inventory's boundary, which the BCE rules forbid" |
| `+ zdb (subsystem)` | "zdb arrives as a subsystem — a complete system embedded beside the application" |
| `… (past the boundary)` | "and it bypasses zdb's boundary, which the BCE rules forbid" |
| `… (not from a control)` | "and the call does not come from a control, where the BCE rules want it" |
| `… (into the host)` | "and zdb reaches back into its host, which the BCE rules forbid" |
| `12 files` | "a dozen files" |
| `2025-03-14` | "in mid-March" — the year once per chapter, and only when it changes |
| `a3f91c2` | leave out; say the commit subject only when it carries the point |

Rules for the ear:

- one idea per sentence, short sentences, active voice;
- name a component by its name and kind on first mention in a chapter, by name alone afterward;
- round every number; use exact counts only for the closing and for findings;
- no tables, no symbols, no code formatting in the spoken text — component names in plain words are fine;
- no forward references and no "see above"; a listener cannot scroll;
- do not list; if there are more than three items, group them or give the count and the two that matter.

## Intent without overclaiming

- Quote the project's own words as the project's words: "the decision log says the team chose X over Y because Z". Never turn a logged rationale into a fact about what happened.
- A decision is narrated in the chapter of the commit that logged it, not earlier.
- Without a spec or decision for a change, narrate the change and its timing and stop there. A commit subject may be quoted as the subject, not as the motive.
- Mark the gaps the scan cannot see, once, where they would mislead: a rename shows as a removal plus an addition (narrate it as a rename only when the specs or subjects say so); a component outside the BCE layout is absent; references through strings, messaging or HTTP are not dependencies here; branches merged into the first-parent line do not appear.

## Asking for the missing part

The history cannot say why. When a chapter turns on a change with no stated reason — a large removal, a reversed direction — ask the user one question for it before writing the final script, and weave the answer in as theirs ("Adam recalls…" only if the user wants to be named; otherwise "the reason given was…"). Do not ask for every chapter.

## Length

Aim for one to two minutes of speech per chapter at about 150 words per minute. Offer a shorter cut — opening, findings, closing — for a short; do not shorten by dropping the closing.

## Not this

- Not a changelog: no per-commit list; that is the `-md` document.
- Not an evaluation of the architecture: report what the history shows and which `/bce` rules it touches; recommendations are the user's call, or `/bce-reviewer`'s.
- Not a transcript of a recording: the transcript draft and episode files belong to `/bce-episode` or `/io-episode`; this file is an input to those.
