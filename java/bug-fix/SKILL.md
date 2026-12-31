---
name: bug-fix
description: Fix a bug in a zb project with proof - a test that fails without the fix, the smallest change that removes the cause, and all tests green with it, checked by the zfix script. Use whenever a defect in a Java project with a `.zb` file and zunit tests has to be fixed, even when nobody asks for a test. Triggers on "fix this bug", "fix the bug", "this is broken", "wrong result", "it fails when", "regression", "reproduce this issue", "prove the fix", "zfix", or a pasted stack trace or issue report about such a project. Not for new features (use sbce or java-cli-app), not for refactoring, not for speed or memory improvements, and not for Maven-based or microprofile-server projects (use continuous-testing).
argument-hint: "[bug, issue, or stack trace]"
---

Fix the bug described in $ARGUMENTS. Apply all rules below strictly.

A test that only ever ran together with the fix may pass without the fix too. Then it guards against nothing. So the test comes first, and [zfix](https://github.com/AdamBien/zfix) proves both halves: the test fails with the code of the last commit, and all tests pass with the fix.

## Composition

- `/zunit` — how a test looks
- `/sbce` and `/ears-tests` — the requirement a bug breaks, when the project has a spec
- `/java-conventions` and `/bce` — how the fix looks
- `/performance-round` — when the fix touches a path that every operation takes
- The project's own `README.md` and `AGENTS.md` win over this skill

## Before the First Change

1. Check that `zb`, `zunit` and `zfix` are on the PATH. If `zfix` is missing, point the user to its [installation](https://github.com/AdamBien/zfix#installation) and ask before you install it.
2. Run `git status`. `zfix` compares with the last commit, so other uncommitted changes in the sources or tests become part of the proof. If there are any, name them and ask the user to commit them or put them aside. Never stash, revert, or commit them yourself.
3. If the tests include `*IT.java` files, look at what they call before anything runs them. `zunit` and `zfix` run them, and so does `zb` when `.zb` contains `post.build.hook=zunit`. Ask first when they reach a paid or shared system.
4. Check that `zfix` can handle the project, see [Limits of zfix](#limits-of-zfix). If it cannot, name the reason and ask the user how to go on.
5. Run `zb && zunit`. Report a test that already fails, and do not fix it on the side. `zfix` exits with 0 only when all tests pass, so ask the user how to go on.

## The Loop

1. **Find the cause.** Reproduce the bug, then follow it to the line that causes it. The place where the error shows is often not the place where it starts.
2. **Name the broken promise.** With an SBCE spec, find the statement `Rn.m` that the bug breaks. If no statement covers it, propose one and wait for the approval of the user: without a statement, the behavior may be intended.
3. **Respect the hot path.** If the project measures its performance, with `/performance-round` or a process of its own, and the fix will touch a path that every operation takes, open a round now, with the expectation that no metric changes: it measures the code before the change, and may start only while all tests pass, so it comes before the new test.
4. **Write the test.** Add the smallest case that shows the bug, to the existing test file of that concern where there is one. Label it with `Rn.m` if there is a spec. Keep the assertion style the project already has, a bug fix does not introduce `Ears`. Other inputs that go wrong for the same cause get their own case, as far as the spec defines their result. Report the rest as open questions.
5. **Run `zfix`.** It exits with 1 and reports that the test catches the bug. Read the reason it prints: it has to be the reported bug, not a typing error in the test or a missing file. With several new cases, prove each one, see [Several Cases](#several-cases).
6. **Fix the cause** with the smallest change. No cleanup, no renaming, no second bug. If you find another input with the same cause now, add its case and prove it the same way: `zfix` runs the test with the last commit also when the fix is there.
7. **Run `zfix` again.** Only exit code 0 means fixed. Then run `zb`: `zfix` leaves the JAR of the project alone, so it still holds the bug.
8. **End the round**, if step 3 opened one: measure the fix and write the decision, as `/performance-round` or the project describes it.
9. **Stop and report.** The user reviews and commits the fix together with its test. Then the next bug starts.

If a test fails in step 7, the cause was probably a different one. Undo your own change of the code, keep the test, and go back to step 1, so that failed attempts do not pile up in the fix. After three attempts, stop and report what you tried and learned.

### Several Cases

`zfix` judges a test file as a whole: one case that fails is enough, and the others may never have failed. So prove each new case:

- With plain `assert`, the first failure ends the file. Add one case at a time, before the other new ones, and run `zfix` after each: the reason has to name the case you just added.
- With `Ears`, the reason counts the failed checks. The count has to match the number of new cases.

## Reading zfix

| Output | Exit code | What to do |
|---|---|---|
| `no test differs from the last commit` | 1 | write the test; if the test is committed already, see below |
| `passes without the fix`, `no test catches the bug` | 1 | the test misses the bug: correct the test, not the code |
| `does not compile with the last commit` | 1 | the test uses new API: go through a method that already exists |
| `the test catches the bug, now fix it` | 1 | expected after step 5, go on with step 6 |
| `a test fails with the fix` | 1 | the fix is wrong or breaks something else: undo the fix and go back to step 1, do not touch the test. First rule out a test that starts the JAR, see [Limits of zfix](#limits-of-zfix) |
| `the bug is caught without the fix, and all tests pass with it` | 0 | proven, report it |
| `the fix does not compile` | 2 | correct the fix |
| anything else | 2 | nothing is proven: remove the reason, or see [Limits of zfix](#limits-of-zfix) |

- Several tests may have changed. One of them has to fail without the fix; `zfix` names those that do not, and each of these needs a reason to be there.
- A changed `package-info.java` or `Requirement.java` counts as spec, not as fix. So a test can name a new statement before the fix exists.

## Limits of zfix

- **Uncommitted test and fix.** If the test is in the last commit already, `zfix` cannot prove the fix.
- **Tests in the last commit.** Without a test folder in the last commit, `zfix` stops with `no tests in src/test/java or test`, even when the new test exists. Propose a first test that passes, and ask the user to commit it before you go on.
- **Standard folders.** Sources are in `src/main/java` or `src`, tests in `src/test/java` or `test`. Other folders in `.zb` and sources in the project root are not supported. Never move files to satisfy `zfix`.
- **No `-jar`.** `zfix` puts a folder with classes on the classpath, not a JAR. A test that starts the application with `-jar` fails there, or checks the old JAR in `zbo`. A new test uses `-cp` with `System.getProperty("java.class.path")` and the main class. If existing tests use `-jar`, do not rewrite them on the side, ask the user.

If the user wants the fix without `zfix`, run `zb`, then `zunit`, before and after the fix: the new test has to fail before, and all tests have to pass after. Say in the report that `zfix` did not check it.

## Rules

- Never change code before `zfix` has confirmed that the test catches the bug, or `zunit`, where `zfix` cannot check it.
- Never delete, weaken, or skip an existing test to get to 0. If an existing test expects the faulty behavior, show it to the user and ask which one is right.
- Never catch and swallow the exception, or special-case the reported input: that hides the symptom.
- A bug that depends on the environment, such as the locale, the time zone, or a full disk, gets a test that creates this environment itself and restores it. A test that only fails on one machine proves nothing on another.
- A bug that hangs gets a test with its own timeout: neither `zunit` nor `zfix` has one.
- A race condition gets a test that forces the order of the threads. `zfix` runs the test only once with the last commit and once with the fix, so a test that fails now and then proves nothing.
- Report other bugs you find on the way. Do not fix them in the same change.
- If the bug cannot be reproduced, say so and stop. Never fix on suspicion.
- Do not commit or push unless the user asks for it.

## Report

- **Cause:** one or two sentences, with file and line
- **Proof:** the test, the reason it failed without the fix, and the exit code of the last `zfix` run, or why `zfix` could not check it
- **Change:** what the fix does, and what it does not cover
- **Found on the way:** other bugs and tests that already failed, if any
