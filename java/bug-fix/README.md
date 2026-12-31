# bug-fix

Fixes a bug in a [zb](../zb) project with proof: first a test that fails because of the bug, then the smallest change that removes the cause. The [zfix](https://github.com/AdamBien/zfix) script checks both, so "fixed" is an exit code and not the opinion of the agent.

## How It Works

```mermaid
flowchart LR
    A[find the cause] --> B[write the test]
    B --> C{zfix: does it fail<br/>with the last commit?}
    C -->|no| B
    C -->|yes| D[fix the cause]
    D --> E{zfix: do all tests<br/>pass with the fix?}
    E -->|no, undo the fix| A
    E -->|yes, exit code 0| F[user reviews<br/>and commits]
```

## Usage

```
/bug-fix insert fails when the default locale is Turkish
/bug-fix <pasted stack trace>
```

The agent starts from the last commit, so commit or put aside other changes first. It fixes one bug at a time and leaves the commit to you.

## Requirements

- a project with a `.zb` file and committed [zunit](../zunit) tests
- sources in `src/main/java` or `src`, tests in `src/test/java` or `test`
- no test that starts the application with `-jar`: zfix runs the tests with a folder of classes, not with the JAR
- git, [zunit](https://github.com/AdamBien/zunit) and [zfix](https://github.com/AdamBien/zfix#installation) on the PATH

In a project with an [SBCE](../../bce/sbce) spec, the test carries the id of the requirement that the bug breaks. If no requirement covers the bug, the agent proposes one and waits for your approval.
