---
name: performance-round
description: Make a zb project faster or smaller with proof - profile first, write down the expectation, make one change, measure before and after in turn, and decide, driven by the zround scripts. Use whenever a Java project with a `.zb` file and zunit tests is slow, uses too much memory, leaks, or has to be compared with an earlier release, and whenever a change touches a path that every operation takes. Triggers on "make it faster", "too slow", "optimize", "performance", "memory leak", "uses too much memory", "benchmark", "profile this", "did this get slower", "performance regression", "compare with the last release", "zround". Not for wrong results (use bug-fix), not for limits stated in a spec (use ears-tests), not for web pages (use web-performance-reviewer), and not for Maven-based or microprofile-server projects.
argument-hint: "[what is too slow or too large, or: release]"
---

Improve $ARGUMENTS in rounds. If the argument is `release`, go to [Before a Release](#before-a-release) instead. Apply all rules below strictly.

A round is one change, measured before and after in turn on the same machine. [zround](https://github.com/AdamBien/zround) leads through it and keeps the log. Without it, a slower phase of the machine looks like a slower program, and a lucky run like an improvement.

## Composition

- `/bug-fix` — when the result is wrong and not only slow
- `/java-conventions` and `/bce` — how the change looks
- `/sbce` — when a change needs another behavior: the spec comes first, with the approval of the user
- The project's own `README.md` and `AGENTS.md` win over this skill

## Before the First Round

1. Check that `zb`, `zunit`, `zround`, `zcompare` and `zprofile` are on the PATH. If they are missing, point the user to the [installation](https://github.com/AdamBien/zround#installation) and ask before you install them.
2. Look for the benchmark, a script in the folder of the project with a name that ends with `Bench`. If there is none, agree with the user on the workloads: what do the users of this project wait for? Then copy [`templateBench`](https://raw.githubusercontent.com/AdamBien/zround/main/templateBench), fill it in, and stop, so the user can commit it before the first round.
3. Check that a workload covers the complaint. If none does, add one first, as a change of its own. The template measures only speed: for memory or a leak, the benchmark also needs a metric in `bytes`, see [`zdbBench`](https://github.com/AdamBien/zdb/blob/main/zdbBench) for an example.
4. Run `git status` and name uncommitted changes. They would be part of both sides, and of the next commit.
5. If the tests include `*IT.java` files, look at what they call before anything runs them. `start`, every `check` and `release` run them, and so does `zb` when `.zb` contains `post.build.hook=zunit`. Ask first when they reach a paid or shared system.
6. Check that `zround` can handle the project, see [Limits of zround](#limits-of-zround). If it cannot, name the reason and ask the user how to go on.
7. Read `benchmarks/rounds.md`, if it exists. A discarded idea does not get a second round without a new reason. If the last round has no decision yet, ask the user what to do with it: `start` refuses to open another one.

## The Round

1. **Open it:** `zround start "<title>" "<workload>"`. It runs all tests and profiles the workload. The title names what costs too much, such as "slow search", because the idea comes after the profile. The files of the round are in `target/rounds/<number>-<title>`. If a test fails here, the project was broken before: tell the user, and do not fix it on the side.
2. **Read the profile, then choose the change.** The method with the largest share decides, not the code that looks slow. A method with a share of 5 % cannot give more than about 5 %, and `zround` counts a rate only beyond 10 % and a size only from 64 KB on. If no idea can save that much, look for a workload that shows the cost more directly. `zprofile` counts the time in the JDK for the method that called it. When one method has nearly everything, `jfr view hot-methods <folder of the round>/before.jfr` shows which part of the JDK it is. The profile leaves out waiting and native calls, such as writing to disk. For a workload that waits for the disk or the network, look at `jfr view native-methods` with the same file before you choose.
3. **Write the expectation** into the log, behind `Expectation:`, before any code changes: which metrics improve, by how much and why, and which stay as they are.
4. **Make one change,** the smallest that removes the cost. Two ideas are two rounds.
5. **Try it:** `zround check --trial` finds a failing test or a wrong idea quickly. It proves nothing, so never report its numbers as a result, and never adapt the expectation to them.
6. **Measure:** `zround check`. It can take minutes, so give the command enough time, or run it in the background and wait: a check that is cut off leaves uneven measurements behind. Do nothing else on the machine meanwhile: no build, no test, no search, no other agent.
7. **Resolve every doubt,** see [Reading zround check](#reading-zround-check).
8. **Write the decision** behind `Decision:`, kept or discarded, and why. Compare with the expectation and name what you did not expect. `check` shows only what changed. To see the metrics that were to stay as they are too, name all files of each side, joined with commas: `zcompare before1.tsv,before2.tsv after1.tsv,after2.tsv --all`.
9. **Run `zb`** after a kept change. `zround` leaves the JAR of the project alone, so it still holds the old code.
10. **Stop and report.** The user reviews and commits the change together with the log, or the log alone when the change is discarded. Then the next round starts.

If the idea does not hold, take your change back, and write discarded with the reason: that saves the next one from trying it again. `zround` keeps the change as `change.patch` in the folder of the round.

## Reading zround check

| Exit code | Meaning | What to do |
|---|---|---|
| 0 | nothing got worse for certain | look for `unclear` first, see below; compare with the expectation; without an improvement, discard a change that was meant to bring one; when the gain is far larger than expected, `zround confirm` it |
| 1 | something got worse | `zround confirm "<workload>"` measures it alone |
| 2 | it cannot go on | remove the reason first; a test that passed at `start` and fails now is a wrong change |
| 3 | a trial | never a result |

- A metric is `unclear`: it changed beyond the limit, but the ranges of both sides overlap. The exit code is still 0. Run `zround check` again or `zround confirm` the workload, and never report it as unchanged.
- `confirm` says `no difference`: the change is not confirmed. That is often chance, but a steady loss below 10 % looks the same. Put both numbers into the decision.
- `confirm` says `better`: the gain is real. Say in the decision why the expectation was wrong, or that you do not know.
- `confirm` says `worse`: the loss is real. Change the code and go back to step 5, because `confirm` always measures the last build. Or show the user what is won and what is lost. The user decides, not you.
- A metric without a workload of its own, such as a size, cannot be confirmed alone. Run `zround check` again: it adds measurements to the first ones.
- Another `check` replaces the result in the log and deletes what `confirm` added. So run `check` again first and `confirm` last, and copy earlier numbers that matter into the decision.
- Many metrics are measured at once, so one in a round beyond the limit by chance is normal.

## Limits of zround

- **Standard folders.** Sources are in `src/main/java` or `src`, tests in `src/test/java` or `test`. Other folders in `.zb` and sources in the project root are not supported. Never move files to satisfy `zround`.
- **No `-jar`.** `zround` runs the tests with a folder of classes, not with a JAR. A test that starts the application with `-jar` fails there, or checks the old JAR in `zbo`. Do not rewrite such tests on the side, ask the user.
- **One benchmark.** The folder of the project holds exactly one script with a name that ends with `Bench`.
- **No clean repeat.** Another `check` of the same change is compared together with the earlier measurements, also with disturbed ones.

## Rules

- Never measure before and after at different times or on different machines, and never compare with a number from an older log.
- Never repeat a measurement until it passes, and never leave out one that does not fit. Only a known disturbance, such as a build at the same time, is a reason to repeat it. Name it in the decision, together with the numbers of the first result, because the log keeps only the last one.
- Never change the benchmark, an existing test, or a limit within a round. New tests for the change are fine. The round uses the benchmark as it was at the start.
- All tests pass before anything is measured. Speed never pays for a wrong answer.
- Whatever the change remembers, such as a cache, needs an answer to two questions: when does it become wrong, and when is it released?
- A size that grows with every operation is a leak. Look for what still refers to the data, not for a smaller representation.
- A fix or a new feature on a path that every operation takes is a round too, with the expectation that no metric changes. Open it before you write the new test, because `start` needs all tests to pass.
- Do not commit or push unless the user asks for it.

## Before a Release

1. Set the version in `version.txt`, as the project does it, and have it committed.
2. If `benchmarks/anchor.txt` does not exist, run `zround anchor`: it takes the newest release. Without a release on GitHub, there is nothing to compare with yet.
3. Run `zround release`. It compares with the last release and with the anchor, and writes `benchmarks/<version>.tsv` for the user to commit. Run it on the machine that measured the earlier versions. It takes minutes too, so give it enough time and leave the machine alone.
4. If it exits with 1 or calls a metric `unclear`, show the user what changed, and since which version. `confirm` works only within a round, so propose a round for the workload in doubt. The user decides whether the release waits for it.
5. Run `zround anchor` again when `release` suggests it, after the new release is published. Show the user the small losses that this accepts.

To compare with other versions, for example to find out since when something is slower, name two JARs, the newer one first: `zround release <last.jar> <anchor.jar>`. This also writes `benchmarks/<version>.tsv`.

## Report

- **Gain:** the metrics that improved, before and after, with the factor
- **Change:** what costs less now, in one or two sentences
- **Doubts:** what `check` called worse or unclear, and what became of it
- **Decision:** kept or discarded, and whether the expectation was right
- **Next:** the largest share in the new profile, and what in it could be saved
