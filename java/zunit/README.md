# zunit

Zero-dependency test runner for zb-based [java-cli-app](../../bce/java-cli-app) projects. Discovers `*Test.java` and `*IT.java` files and runs each directly via `java --source 25` — no compilation step, no JUnit, no framework.

## How It Works

```mermaid
graph LR
    zunit -->|1. unit tests| T["test/*Test.java"]
    zunit -->|2. integration tests| I["test/*IT.java"]
    zunit -->|classpath| J["zbo/app.jar"]
    T -->|java --source 25| JVM1["JVM 1"]
    T -->|java --source 25| JVM2["JVM 2"]
    I -->|java --source 25| JVMN["JVM N"]
```

Each test file runs in a separate JVM: first all unit tests concurrently, then all integration tests concurrently. `zunit -skip-it` leaves the integration tests out. A thrown exception or non-zero exit means failure; clean exit means success.

## Test Convention

Test files live in `test/`, use unnamed class style, and assert with `assert` or `Objects.equals`:

```java
void main() {
    var result = Converter.toFahrenheit(0);
    assert result == 32 : "expected 32 but got " + result;

    var name = Greeter.greet("Duke");
    assert Objects.equals(name, "Hello, Duke") : "unexpected: " + name;
}
```

No package declarations, no assertion libraries, no imports needed for `java.base` types. Run with `-ea` enabled by default. The one exception: tests derived from EARS requirements use [zears](https://github.com/AdamBien/zears), a single source file copied into the test tree.

## Usage

```
zb && zunit
```

Build with [zb](../zb) first to produce `zbo/app.jar`, then run `zunit` to discover and execute all tests. Use `zunit -verbose` to debug classpath or discovery issues.
