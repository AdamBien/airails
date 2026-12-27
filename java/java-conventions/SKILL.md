---
name: java-conventions
description: Generic, composable Java 25 code conventions that apply across all Java contexts (single-file scripts, CLI apps, MicroProfile/Jakarta EE servers, libraries). Technology-neutral within the Java world; meant to be composed with context-specific skills (e.g. `java-cli-script`, `java-cli-app`, `microprofile-server`, `bce`). Use when writing, generating, or reviewing Java code anywhere the composed skill does not already specify style. Triggers on "Java conventions", "Java style", "Java code style", "modern Java", "Java 25", "idiomatic Java", or any request to write or review Java code where context-specific skills do not already cover style.
---

## Scope

- Language-level rules for Java 25 only — syntax, style, naming, visibility, structure, methods, streams, exceptions, comments, the marking of copied source.
- Architecture (BCE, layering, packaging) is **not** in this skill — see `bce`. Build, packaging, framework, and protocol rules are **not** in this skill — see `java-cli-script`, `java-cli-app`, `microprofile-server`, `zb`, etc.
- A composed skill specializes these rules (e.g. "use `IO.println` not `System.out.println`"); where it specifies a rule, the composed skill wins. Where it is silent, these rules apply.

## Java Version & Syntax

- target Java 25; assume all features are GA — never use `--enable-preview`
- use `var` for local variable declarations where the type is obvious from the right-hand side
- use module imports (e.g. `import module java.net.http;`) over individual type imports
- in compact source files (no class declaration) do not import `java.base` — it is automatically available
- use switch expressions with arrow syntax (`case X -> ...`) over old `case X:` statements with `break`
- use pattern matching for `instanceof` — `if (o instanceof String s)` over cast-and-assign
- use pattern matching in `switch` for type-based dispatch
- use the diamond operator `<>` for generic type inference
- never use raw generic types — always parameterize
- prefer `void main()` / `void main(String... args)` over `public static void main(String[] args)`; instance main, not static

## Java SE APIs

- use Java SE APIs over writing custom code — the standard library has it, usually in `java.util`, `java.nio.file`, `java.net.http`, or `java.time`
- prefer the most specific Java SE type for the domain — `Path` over `String`, `URI` over `String`, `Duration` over `long millis`, `Instant`/`LocalDate` over `Date`/`long`
- prefer the synchronous `java.net.http.HttpClient` APIs; use `HttpClient.sendAsync` only when explicitly requested

## Visibility & Modifiers

- avoid `private` methods (including `private static` helpers) — prefer package-private (default) so same-package unit tests can exercise them directly, including edge cases, without round-tripping through the public API
- avoid `private` fields — prefer package-private so same-package tests can read or seed state without reflection or extra accessors
- reserve `private` for genuinely sensitive state (credentials, security tokens, invariants that must never be observed externally); the burden of justification is on `private`, not on package-private
- do not use `final` on fields — exception: `static final` for constants like `LOGGER`
- do not use `final` on local variables or parameters
- avoid mutable static fields

## Interfaces & Classes

- only use interfaces with multiple implementations or for the strategy pattern; never create an interface whose only purpose is to be implemented by one class
- a type without instance state is an `interface` with `static` methods, never a `class` — this covers utility helpers as well as BCE boundaries and controls that hold no fields; a class with a private constructor, or a class whose methods are all `static`, is the shape to avoid. Frameworks that require instances (e.g. CDI beans) are the composed skill's exception
- in utility interfaces, prefer `static` over `default` methods
- avoid anonymous inner classes — extract them into named, testable top-level classes instead of instantiating an interface inline
- use records by default for value types and data carriers
- a value with an invariant, a unit, or behavior of its own is a record that guards it in the compact constructor — `Iban`, `Money`, not `String`, `BigDecimal`; never wrap a value that has none of the three
- use sealed interfaces or sealed classes for closed type hierarchies (pairs well with pattern matching)
- prefer factory methods (static `of`, `from`, etc.) in records over passing `null` to constructors
- prefer composition over inheritance
- create multiple classes only if it decreases complexity and increases readability

## Naming

- name classes, modules, and files after their responsibilities, not technical concerns
- avoid meaningless suffixes: `*Impl`, `*Service`, `*Manager`, `*Creator`
- reserve pattern-specific suffixes for elements that actually fulfill that role: `Factory` for actual GoF factories, `Builder` for classes with method chaining
- avoid the `get` prefix; use the record-style convention — `configuration()` not `getConfiguration()`

## Methods & Lambdas

- never use multi-statement lambdas — extract them into well-named helper methods
- prefer method references over equivalent lambdas (`String::strip` over `s -> s.strip()`, `this::isSkillFile` over `p -> p.endsWith("SKILL.md")`)
- extract complex boolean conditions into named predicate methods — write `boolean isEligible()` instead of inlining `age >= 18 && status.equals("active") && !banned`; the same applies to `.filter()` predicates
- extract non-trivial calculations into named methods so call sites read as intent, not arithmetic
- do not create empty delegate methods that only forward without added value

## Stream & Collections

- prefer `java.util.stream.Stream` API over `for` loops
- avoid `forEach`; prefer terminal operations that return values
- prefer `Stream.of` over `Arrays.stream` for known elements
- prefer `.toList()` over `.collect(Collectors.toList())`
- prefer `List.of` / `Set.of` / `Map.of` over `new ArrayList<>()` and array literals for small immutable collections
- prefer `Stream.gather(...)` with a `Gatherer` over custom `Spliterator` or stateful `forEach` for stream transformations that need to keep state across elements or flush a remainder at end-of-stream
- return empty collections (`List.of()`, `Set.of()`, `Map.of()`), never `null`
- do not put `null` values in collections

## Code Style

- KISS and YAGNI — implement the simplest solution that works; ask before adding an optional feature
- regenerate, don't extend: no extension point, optional parameter, flag, configuration option, or abstraction for a case no requirement states; when a requirement changes, rewrite the code to state the new behavior instead of adding a parameter, flag, or hook that serves the old and the new — rewriting is cheaper than carrying an unused variation point
- prefer multiple simpler lines to one complex line
- use text blocks (`"""`) for all multiline string content (JSON, SQL, HTML, help/usage text, templates) — never `+`-concatenation or embedded `\n` escapes
- prefer `String.formatted()` (instance) over `String.format(...)` (static) for readability at the call site
- prefer imports over fully qualified class names; remove unused imports
- prefer `Files.readString` / `Files.writeString` / `Files.lines` over `BufferedReader`/`BufferedWriter` ceremony
- no blank lines between imports
- use `this` to reference instance fields when it improves clarity
- prefer enums over plain strings for finite, well-defined values; reuse existing enum constants as values where possible
- prefer try-with-resources over manual `.close()` on any `AutoCloseable`
- extract repeated string literals into named constants — define once, change once
- prefer character literals and named constants over raw numeric literals — write `'\n'` not `10`, define `int ESC = '\033'` instead of inlining `27`
- name a business value after the rule it states and give it the type that carries its unit — `PAYMENT_TERM = Duration.ofDays(30)`, never an inlined `30` or `int DAYS = 30`
- inline single-use variables — if assigned and used only once on the next line, pass the expression directly; name an intermediate only when a nested method chain becomes hard to read, or when the name states a domain concept the expression does not (`netPrice`)
- bind behavior to data with functional fields — store a `Runnable`, `Consumer`, or lambda in a record instead of switching on type externally
- separate side effects from conditions — do the work first, then branch on the result; keep the `if` a pure decision
- use guard clauses (early returns) over deeply nested `if`/`else`
- avoid `Optional` as a parameter type; use `Optional` as a return type only when absence is a meaningful part of the contract

## Exceptions

- prefer unchecked over checked exceptions
- never throw raw `java.lang.Exception` or `RuntimeException` directly — throw a specific subclass
- do not re-throw with `throw e` adding no value
- do not catch and silently ignore exceptions — at minimum, log with context or rethrow wrapped
- use the underscore `_` for unused catch parameters (`catch (IOException _)`) instead of named variables like `e` or `ignored`
- create custom exceptions only when they significantly improve robustness or maintainability

## Logging

- use `java.lang.System.Logger` instead of `System.out` statements; never use `java.util.logging.Logger`
- `Logger` fields must be named `LOGGER` (uppercase) and marked as `static final`

## Testing

- use AssertJ assertions instead of JUnit assertions
- unit test methods must not start with `test` or `should`
- name a test after the rule it verifies, in the project's terms — `overdueInvoiceAccruesInterest`, not `calculateWithFlag`
- every test must be able to fail for a plausible bug no other test would catch — delete tests that only re-verify what another test already covers, and do not test what cannot fail (enums, records, getters/setters, pure delegation)
- express variations of the same behavior (inputs, boundaries, edge cases) as one parameterized test, not as separate methods
- assert the exact expected value or state (`isEqualTo`, `containsExactly`); `isNotNull`, `isNotEmpty`, `startsWith`, or "no exception thrown" alone do not verify behavior
- prefer one behavior per test with as many assertions as that behavior needs, over many tests each asserting one field

## Copied Source

Source copied from another repository is marked with `@Origin`. The application declares the annotation once, in its base package:

```java
package <base-package>;

/// Marks source copied from another repository.
public @interface Origin {
    String url();
    String version();
}
```

- declare no `@Retention`: the default, `CLASS`, stores the annotation in the class file, so a copy is found in a deployed JAR as well
- a class adapted to the application: `@Origin` on the class
- a package copied unchanged: `@Origin` on the package, in a `package-info.java` added next to the copied files; the files themselves stay identical to their source
- an embedded subsystem (`/bce`): `@Origin` once, on its top-level package, in `package-info.java`; this annotation is the only reference from a subsystem to its host
- `url` is the repository, `version` the release or the abbreviated commit the copy was taken from
- apply an upstream fix only where the affected code still exists, then set `version` to the release or commit the copy now corresponds to
- remove the features the application does not use, then review and test the remaining code; a copy that has to stay unchanged is not trimmed and relies on its upstream tests
- without a base package (single-file script, classes in the unnamed package) the annotation cannot be imported: write `/// Copied from <url>, <version>` above the class, or above the `package` declaration in the `package-info.java` of a package copied unchanged
- code written from a documented pattern (e.g. `/zargs`) is not a copy and gets no `@Origin`

## Comments & JavaDoc

- default to no comments; only comment when the *why* is non-obvious: hidden constraint, subtle invariant, workaround for a specific bug, behavior that would surprise a reader
- never explain *what* the code does, in comments or JavaDoc — well-named identifiers do that
- when JavaDoc is written, always use Markdown JavaDoc (`///`, JEP 467); never use HTML-tagged `/** */` blocks
