---
name: zunit
description: Generate and run zunit tests for zb-based java-cli-app projects. Use when asked to create tests, write tests, add tests, or generate test files for a java-cli-app project built with zb (a `.zb` file is present). Triggers on "zunit", "write tests", "create tests", "add tests", "test this", "generate tests", or requests to test a java-cli-app application. Also trigger when the user asks to verify or validate behavior of a java-cli-app project. Not for JUnit tests, Maven-based java-cli-app projects (the `java-plain` template), or microprofile-server projects — use continuous-testing for those.
argument-hint: "[project, class, or behavior to test]"
---

Generate and run zunit tests for a java-cli-app project using $ARGUMENTS. Apply all rules below strictly.

## What is zunit

zunit is a zero-dependency test runner. It discovers `*Test.java` and `*IT.java` source files and runs each directly via `java --source 25`. No compilation step, no JUnit, no framework.

## Test Convention

- **Unit tests**: name ends with `Test.java`, placed in `test/` directory
- **Integration tests**: name ends with `IT.java`, same directory — for tests that start the application, need an external system, or measure time
- Each test file is a **self-contained Java source script** with `void main()`
- Tests run via `java --source 25 --class-path <classpath>`
- Failure: any thrown exception or non-zero exit = failed
- Success: clean exit with code 0
- Every test file runs in a separate JVM, in two phases: all `*Test.java` files **concurrently**, then all `*IT.java` files **concurrently**
- zunit has no timeout: a test that can hang sets its own
- The output of a test is printed only when it fails

## Test File Structure

Every test file follows this pattern:

```java
void main() {
    // arrange
    var input = ...;

    // act
    var result = SomeClass.someMethod(input);

    // assert
    assert expected.equals(result) : "expected %s but got %s".formatted(expected, result);
}
```

## Assertion Style

- No assertion libraries — use the built-in `assert` statement; zunit runs every test with `-ea`. The one exception is `Ears`, see [Requirement-Based Tests](#requirement-based-tests)
- Always attach a descriptive message including expected and actual values: `assert condition : message`
- One test file can contain multiple assertions — the first failure stops the file
- For testing exceptions, use try/catch and throw `AssertionError` explicitly:

```java
void main() {
    try {
        SomeClass.methodThatShouldFail(badInput);
        throw new AssertionError("expected exception was not thrown");
    } catch (IllegalArgumentException expected) {
        // success
    }
}
```

Caveat: `assert` only executes with assertions enabled. Running a test file directly requires the flag: `java -ea FooTest.java`.

## Requirement-Based Tests

When the tests come from EARS statements with ids (`R1.2`, e.g. an `/sbce` spec), use [zears](https://github.com/AdamBien/zears) — a single source file copied to `test/airhacks/zears/Ears.java` that reports a verdict per id, so one failure does not hide the next. `/ears-tests` owns the mapping, the copy command, and the test shape. Keep plain `assert` for all other tests.

## Tests That Measure Time

- Put every measurement of the project into one file, `LimitsIT.java`. Concurrent test files compete for the CPU and distort the values; within one file the measurements run one after the other
- Never measure in a `*Test.java`
- For a limit from an EARS statement (`R1.3`), `/ears-tests` has the rules and an example

## Test Discovery for java-cli-app Projects

### Directory Layout

```
project-root/
├── src/main/java/          # main source (compiled by zb)
├── test/                   # zunit test sources
│   ├── SomethingTest.java
│   ├── AnotherTest.java
│   └── LimitsIT.java       # integration test, runs after the unit tests
├── zbo/[APP_NAME].jar      # zb output, name set by jar.file.name in .zb (classpath)
└── .zb                     # zb config
```

### Classpath

zunit resolves the classpath from `.zb` (`jar.dir` + `jar.file.name`), falling back to `zbo/app.jar` when no `.zb` is present — a JAR renamed in `.zb` is picked up automatically. Tests import main classes directly — zb packages everything into that JAR.

## How to Generate Tests

1. **Read the main source code** in `src/main/java/` to understand what to test
2. Create test files in `test/` directory — one test file per logical concern
3. Name test files descriptively: `ParserTest.java`, `ValidationTest.java`, `OutputTest.java`
4. Test public behavior, not internal implementation
5. Include both happy path and error/edge cases
6. Keep each test file focused — prefer multiple small test files over one large file (they run concurrently) — except measurements, see [Tests That Measure Time](#tests-that-measure-time)

## Test File Rules

- No package declaration
- No imports from `java.base` — it is automatically available
- Use module imports for non-base modules (e.g., `import module java.net.http;`)
- Use `var` for local variables
- Use unnamed class style — `void main()` at top level, helper methods as needed
- Do not use `IO.println()` for assertions — use `assert`
- Printing to stdout is fine for debugging but not required

## HTTP Client Timeouts

When tests make network calls using `java.net.http.HttpClient`, always set explicit timeouts to prevent tests from hanging:

- Set `.connectTimeout(Duration.ofSeconds(2))` on the `HttpClient`
- Set `.timeout(Duration.ofSeconds(2))` on each `HttpRequest`

## Running Tests

After generating test files:

1. **Build first**: `zb` (compiles main sources into `zbo/[APP_NAME].jar`, per `jar.file.name` in `.zb`)
2. **Run tests**: `zunit` (discovers `test/*Test.java` and `test/*IT.java`, runs against the JAR resolved from `.zb`)
3. Alternatively: `zb && zunit`

Use `zunit -skip-it` to run the unit tests only, for example as `post.build.hook=zunit -skip-it` in `.zb`. Run the full `zunit` before you report the tests as green.

Use `zunit -verbose` to debug classpath or discovery issues.

## Example

Given a main class in `src/main/java/Converter.java`:

```java
class Converter {
    static int toFahrenheit(int celsius) {
        return celsius * 9 / 5 + 32;
    }
}
```

Generate `test/ConverterTest.java`:

```java
void main() {
    // freezing point
    var freezing = Converter.toFahrenheit(0);
    assert freezing == 32 : "expected 32 but got " + freezing;

    // boiling point
    var boiling = Converter.toFahrenheit(100);
    assert boiling == 212 : "expected 212 but got " + boiling;

    // negative
    var negative = Converter.toFahrenheit(-40);
    assert negative == -40 : "expected -40 but got " + negative;
}
```
