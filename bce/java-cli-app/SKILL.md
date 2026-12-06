---
name: java-cli-app
description: Create and maintain multi-file Java 25 CLI applications packaged as executable JARs with zb (Zero Dependencies Builder). Use when asked to create a Java CLI application, a CLI project with multiple source files, or an executable JAR. Triggers on "Java CLI app", "CLI application", "multi-file Java", "executable JAR", "zb build", or requests for Java programs that need multiple source files or JAR packaging. Not for single-file scripts — use java-cli-script for those.
argument-hint: "[description of the CLI application to build]"
---

Create or maintain a multi-file Java 25 CLI application using $ARGUMENTS.

Compose with `/bce` for the architecture (business components, boundary/control/entity layering, package structure) and with `/java-conventions` for all language-level Java rules (syntax, style, naming, visibility, interfaces/classes, methods, streams, exceptions). Load both before writing any code; the sections below only add the CLI-app specifics.

## Architecture

- **Default: multi-file CLI apps compose with the `/bce` skill.** The package path follows `/bce`'s `[ORGANIZATION].[PROJECT].[BC].[layer]` scheme: the organization package (e.g. `airhacks`) contains the application-level project package (e.g. `zsmith`), whose direct children are the feature business components (BCs); `boundary`, `control`, `entity` only appear *inside* a BC, never directly under the application-level package.
  ```
  src/main/java/
    <organization>/App.java    # entry point: `interface App` with `static void main(String... args)`
    <organization>/<project>/<bc-a>/{boundary,control,entity}/
    <organization>/<project>/<bc-b>/{boundary,control,entity}/
    <organization>/<project>/<bc-c>/control/               # BC may have only the layers it needs
  ```
  - If a design doc or input layout places `boundary/control/entity` directly under the application-level package, flag it as a BCE violation and propose feature BCs before scaffolding.
  - Boundaries and controls without instance state are `interface`s with `static` methods, like `App` above — never classes (`/java-conventions`). Only a control that genuinely owns state (e.g. an in-memory store holding a map) is a class, instantiated once in the entry point.
  - `App` is the composition root, not a boundary: it lives outside every BC, instantiates the stateful controls, and hands `args` to exactly one boundary method, at most wrapped as `List.of(args)`. Argument grammar, validation, dispatch, usage and exit codes live in the boundary, never in `App`. Boundaries stay the only entry into a BC; `App` is the process entry the JVM requires. Never move `App` into a BC.
- Exception: small single-purpose tools (one screen of logic, no distinct concerns) — keep everything in one unnamed class with top-level methods, no BCs, no packages.

## Build

- **For a new application, suggest cloning the brownfield template** https://github.com/AdamBien/java-cli-app instead of scaffolding from an empty directory. The clone is already a buildable, tested project, so the first `/sbce new` or BC lands in existing structure rather than creating it:
  ```
  git clone https://github.com/AdamBien/java-cli-app [APP_NAME]
  cd [APP_NAME]
  git remote remove origin
  ```
  The template ships: `.zb` with `post.build.hook=zunit`, so every `zb` run compiles, packages, and tests; `src/main/java/airhacks/App.java` as the entry point; `test/` for `*Test.java` zunit scripts; `AGENTS.md` naming the skills that own the rules (`/java-cli-app`, `/sbce`, zb, zunit); `README.md` whose `## About` section — purpose, aspiration, intended capabilities — is the inception seed a bare `/sbce new` bootstraps from.
- After cloning: set `jar.file.name=[APP_NAME].jar` in `.zb` (the template ships `jar.file.name=app.jar`), update the run command in `README.md` to match, and fill in the `## About` placeholders. zunit reads `jar.dir` and `jar.file.name` from `.zb`, so the renamed JAR stays on its classpath. Rename the `airhacks` organization package only if the user asks for a different one.
- Build and run with the `/zb` skill — no Maven or Gradle required; zb compiles all `.java` files from `src/main/java/` into `zbo/[APP_NAME].jar`
- Offer to generate an executable launcher script with the `/java-cli-script` skill so the app runs by name instead of `java -jar zbo/[APP_NAME].jar`

## Dependencies

zb has no classpath or dependency resolution — all dependencies are bundled as source code directly in `src/main/java/` under their original package structure.

**How to add a dependency:**
1. **Ask the user first** whether they already have the dependency source locally (e.g., a cloned repo or a local path) — do NOT fetch from GitHub without asking
2. If the user provides a local path, copy the `.java` source files from that path into `src/main/java/<package-path>/`
3. If the user does not have it locally, clone from the dependency's source repository
4. Keep the original package declarations — zb compiles everything it finds
5. Only include the source files you actually need

Source locations and copy targets for common dependencies are owned by their skills: `/zjson` (org.json), `/zcfg` (configuration), `/zcl` (colored logging).

## Unit Testing

- **Suggest the `/zunit` skill** for testing — it is the testing approach for `java-cli-app` projects

## Version Management

- Suggest maintaining a `String version = "YYYY-MM-DD.N";` field (e.g., `String version = "2026-02-12.1";`)
- On every change, after unit tests pass, set the date to the current date and increase the last number

## Code Style

**Default: compose with the `/java-conventions` skill** for generic Java style, naming, visibility, structure, streams, exceptions, and documentation rules. The rules below override or extend it for the CLI-app context.

- Use `IO.println()` for printing (or `IO::println` as method reference) — never `System.out.println()`
- For colored terminal output, suggest zcl via the `/zcl` skill
