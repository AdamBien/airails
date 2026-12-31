---
name: performance-round
description: Make a zb project faster or smaller with proof - profile first, write down the expectation, make one change, measure before and after in turn, and decide, driven by the zround scripts. Use whenever a Java project with a `.zb` file and zunit tests is slow, uses too much memory, leaks, or has to be compared with an earlier release, and whenever a change touches a path that every operation takes. Triggers on "make it faster", "too slow", "optimize", "performance", "memory leak", "uses too much memory", "benchmark", "profile this", "did this get slower", "performance regression", "compare with the last release", "zround". Not for wrong results (use bug-fix), not for limits stated in a spec (use ears-tests), not for web pages (use web-performance-reviewer), and not for Maven-based or microprofile-server projects.
argument-hint: "[what is too slow or too large, or: release]"
---

Improve $ARGUMENTS in rounds. Apply all rules below strictly.

A round is one change, measured before and after in turn on the same machine. [zround](https://github.com/AdamBien/zround) leads through it and keeps the log. Without it, a slower phase of the machine looks like a slower program, and a lucky run like an improvement.

## Composition

- `/bug-fix` — when the result is wrong and not only slow
- `/java-conventions` and `/bce` — how the change looks
- `/sbce` — when a change needs another behavior: the spec comes first, with the approval of the user
- The project's own `README.md` and `AGENTS.md` win over this skill

## Before the First Round

1. Check that `zunit`, `zround`, `zcompare` and `zprofile` are on the PATH. If they are missing, point the user to the [installation](https://github.com/AdamBien/zround#installation) and ask before you install them.
2. Look for the benchmark, a script in the folder of the project with a name that ends with `Bench`. If there is none, agree with the user on the workloads: what do the users of this project wait for? Then copy [`templateBench`](https://github.com/AdamBien/zround/blob/main/templateBench), fill it in, and stop, so the user can commit it before the first round.
3. Check that a workload covers the complaint. If none does, add one first, as a change of its own.
4. Run `git status` and name uncommitted changes. They would be part of both sides, and of the next commit.
5. Read `benchmarks/rounds.md`, if it exists. A discarded idea does not get a second round without a new reason.

## The Round

1. **Open it:** `zround start "<title>" "<workload>"`. It runs all tests and profiles the workload.
2. **Read the profile, then choose the change.** The method with the largest share decides, not the code that looks slow. A method with a share of 5 % cannot give more than 5 %.
3. **Write the expectation** into the log, behind `Expectation:`, before any code changes: which metrics improve, by how much and why, and which stay as they are.
4. **Make one change,** the smallest that removes the cost. Two ideas are two rounds.
5. **Try it:** `zround check --trial` finds a failing test or a wrong idea quickly. It proves nothing, so never report its numbers as a result.
6. **Measure:** `zround check`. It takes minutes. Do nothing else on the machine meanwhile: no build, no test, no search, no other agent.
7. **Resolve every doubt,** see below.
8. **Write the decision** behind `Decision:`, kept or discarded, and why. Compare with the expectation and name what you did not expect.
9. **Stop and report.** The user reviews and commits the change together with the log. Then the next round starts.

If the idea does not hold, take your change back, and write discarded with the reason: that saves the next one from trying it again. `zround` keeps the change as `change.patch` in the folder of the round.

## Reading zround check

| Exit code | Meaning | What to do |
|---|---|---|
| 0 | nothing got worse | compare with the expectation; without an improvement, discard a change that was meant to bring one |
| 1 | something got worse | `zround confirm "<workload>"` measures it alone |
| 2 | it cannot go on | remove the reason first; a failing test is a wrong change |
| 3 | a trial | never a result |

- `confirm` says `no difference`: it was chance. Say so in the decision, with both numbers.
- `confirm` says `worse`: the loss is real. Change the code, or show the user what is won and what is lost. The user decides, not you.
- A metric without a workload of its own, such as a size, cannot be confirmed alone. Run `zround check` again: it adds measurements to the first ones.
- Many metrics are measured at once, so one in a round beyond the limit by chance is normal. A surprising improvement gets the same doubt as a surprising loss.

## Rules

- Never measure before and after at different times or on different machines, and never compare with a number from an older log.
- Never repeat a measurement until it passes, and never leave out one that does not fit.
- Never change the benchmark, a test, or a limit within a round. The round uses the benchmark as it was at the start.
- All tests pass before anything is measured. Speed never pays for a wrong answer.
- Whatever the change remembers, such as a cache, needs an answer to two questions: when does it become wrong, and when is it released?
- A size that grows with every operation is a leak. Look for what still refers to the data, not for a smaller representation.
- A fix or a new feature on a path that every operation takes is a round too, with the expectation that no metric changes. Open it before you write the new test, because `start` needs all tests to pass.
- Do not commit or push unless the user asks for it.

## Before a Release

1. Set the version in `version.txt`, as the project does it, and have it committed.
2. Run `zround release`. It compares with the last release and with the anchor, and writes `benchmarks/<version>.tsv` for the user to commit. Run it on the machine that measured the earlier versions.
3. If the project has no anchor yet, `zround anchor` takes the newest release.
4. Run `zround anchor` again when `release` suggests it, after the new release is published. Show the user the small losses that this accepts.

## Report

- **Gain:** the metrics that improved, before and after, with the factor
- **Change:** what costs less now, in one or two sentences
- **Doubts:** what `check` called worse or unclear, and what became of it
- **Decision:** kept or discarded, and whether the expectation was right
- **Next:** the largest share in the new profile
