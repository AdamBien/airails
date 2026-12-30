# java-cli-app

An [AIrails.dev](https://airails.dev) skill for creating and maintaining multi-file Java 25 CLI applications packaged as executable JARs — with zb by default, or with Maven when the application needs resolved dependencies.

## Scope

- Multi-file CLI app structure composing with the [`/bce`](https://bce.design) skill — feature business components (BCs) as direct children of the project package, with `boundary`, `control`, `entity` only inside a BC
- Build and packaging via [`zb`](https://github.com/AdamBien/zb) (Zero Dependencies Builder) by default — no Maven or Gradle
- New zero-dependency applications start by cloning the brownfield template https://github.com/AdamBien/java-cli-app — a buildable, tested project with `.zb`, `App.java`, `AGENTS.md`, and a `README.md` whose `## About` section seeds a bare `/sbce new`
- Applications needing Maven-resolved dependencies start from the brownfield template https://github.com/AdamBien/java-plain instead — the shortest Maven quickstarter with `App.java`, a `jar-with-dependencies` assembly, JUnit 5, and AssertJ
- Source-bundled dependencies (no classpath resolution) — common libraries like `org.json`, `zcfg`, `zcl`; Maven only as the fallback for dependencies that cannot be bundled as source
- Unit testing via the `zunit` skill on the zb template, JUnit 5 with AssertJ on the Maven template
- Installation in `~/.[APP_NAME]/`, the directory [`zcfg`](../../java/zcfg) reads the settings from: the JAR and a [`java-cli-script`](../../java/java-cli-script) launcher, symlinked into a directory on the PATH
- Version management using `YYYY-MM-DD.N` convention
- `App.java` in the organization package as the entry point; `IO.println()` instead of `System.out.println()`

Not intended for single-file scripts — use `java-cli-script` for those.

## Composition

This skill composes with [`java-conventions`](../../java/java-conventions), which provides all language-level Java 25 rules (modern syntax, code style, naming, visibility, structure, methods, streams, exceptions, and documentation). Builds and packaging are handled by the [`zb`](https://github.com/AdamBien/zb) skill on the default template and by Maven on the `java-plain` template. `java-cli-app` adds the CLI application architecture and conventions on top.

## Usage

This skill is activated automatically when creating, writing, or reviewing code in Java CLI application projects. The rules in [SKILL.md](SKILL.md) guide code generation and review decisions.

## Test

Clone the brownfield template — the zb default, or the Maven variant:

```
git clone https://github.com/AdamBien/java-cli-app coffeeshop
cd coffeeshop
```

```
git clone https://github.com/AdamBien/java-plain coffeeshop
cd coffeeshop
```

Then use the following prompt to test BC creation:

```
create coffee BC
```
