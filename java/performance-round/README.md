# performance-round

Makes a [zb](../zb) project faster or smaller in rounds of one change each. The [zround](https://github.com/AdamBien/zround) scripts profile the project, measure it before and after the change in turn, and keep a log of what was expected, measured and decided.

## How It Works

```mermaid
flowchart LR
    A[zround start:<br/>test and profile] --> B[write the<br/>expectation]
    B --> C[one change]
    C --> D{zround check:<br/>worse or unclear?}
    D -->|no| E[write the<br/>decision]
    D -->|yes| F{zround confirm:<br/>worse alone?}
    F -->|no, chance| E
    F -->|yes| C
    E --> G[user reviews<br/>and commits]
```

## Usage

```
/performance-round selects in a large table are too slow
/performance-round memory grows with every closed cursor
/performance-round release
```

The agent makes one change at a time and leaves the commit to you. A full check takes minutes, and the machine has to be left alone meanwhile.

## Requirements

- a project with a `.zb` file and [zunit](../zunit) tests
- sources in `src/main/java` or `src`, tests in `src/test/java` or `test`
- no test that starts the application with `-jar`: zround runs the tests with a folder of classes, not with the JAR
- a benchmark, a script with a name that ends with `Bench`; the agent creates one with you from the template of zround
- git, [zb](https://github.com/AdamBien/zb), [zunit](https://github.com/AdamBien/zunit) and [zround](https://github.com/AdamBien/zround#installation) on the PATH

For wrong results, use [bug-fix](../bug-fix).
