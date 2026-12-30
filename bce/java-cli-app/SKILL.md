---
name: java-cli-app
description: Create and maintain multi-file Java 25 CLI applications packaged as executable JARs — with zb (Zero Dependencies Builder) by default, or with Maven when the application needs resolved dependencies. Use when asked to create a Java CLI application, a CLI project with multiple source files, an executable JAR, or a plain Maven Java application without a server. Triggers on "Java CLI app", "CLI application", "multi-file Java", "executable JAR", "zb build", "Maven Java app", "jar-with-dependencies", or requests for Java programs that need multiple source files or JAR packaging. Not for single-file scripts — use java-cli-script for those.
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

Two brownfield templates, chosen by one question: does the application need dependencies that Maven must resolve? Default to zb and the `java-cli-app` template; switch to Maven and the `java-plain` template only when a required dependency cannot be bundled as source (see Dependencies). Never scaffold from an empty directory — both clones are buildable, tested projects, so the first `/sbce new` or BC lands in existing structure rather than creating it.

### Default: zero dependencies, zb

- **Suggest cloning the brownfield template** https://github.com/AdamBien/java-cli-app:
  ```
  git clone https://github.com/AdamBien/java-cli-app [APP_NAME]
  cd [APP_NAME]
  git remote remove origin
  ```
  The template ships: `.zb` with `post.build.hook=zunit`, so every `zb` run compiles, packages, and tests; `src/main/java/airhacks/App.java` as the entry point; `test/` for `*Test.java` zunit scripts; `AGENTS.md` naming the skills that own the rules (`/java-cli-app`, `/sbce`, zb, zunit); `README.md` whose `## About` section — purpose, aspiration, intended capabilities — is the inception seed a bare `/sbce new` bootstraps from.
- After cloning: set `jar.file.name=[APP_NAME].jar` in `.zb` (the template ships `jar.file.name=app.jar`), update the run command in `README.md` to match, and fill in the `## About` placeholders. zunit reads `jar.dir` and `jar.file.name` from `.zb`, so the renamed JAR stays on its classpath. Rename the `airhacks` organization package only if the user asks for a different one.
- Build and run with the `/zb` skill — no Maven or Gradle required; zb compiles all `.java` files from `src/main/java/` into `zbo/[APP_NAME].jar`
- Offer to install the application so it runs by name instead of `java -jar zbo/[APP_NAME].jar` (see [Installation](#installation))

### With Maven-resolved dependencies

- **Suggest cloning the brownfield template** https://github.com/AdamBien/java-plain — the shortest Maven quickstarter following bce.design conventions:
  ```
  git clone https://github.com/AdamBien/java-plain [APP_NAME]
  cd [APP_NAME]
  git remote remove origin
  ```
  The template ships: `pom.xml` with Java 25, the `maven-assembly-plugin` (`jar-with-dependencies`, `mainClass` `airhacks.App`, `appendAssemblyId=false`), surefire, JUnit 5, and AssertJ; `src/main/java/airhacks/App.java` as the entry point; `src/test/java/airhacks/` with an `AppTest` and a throwaway `JavaTest`; `AGENTS.md` with the build, run, and test commands; `CreateJavaScript.sh`, which converts `App.java` into a Java shell script.
- After cloning: set `artifactId` and the assembly plugin's `finalName` in `pom.xml` to `[APP_NAME]` so `mvn package` produces `target/[APP_NAME].jar`, update the run command in `README.md` and `AGENTS.md` to match, delete `JavaTest.java`, and bring `App.java` in line with this skill (`IO.println`, `args` handed to one boundary). Rename the `airhacks` organization package only if the user asks for a different one.
- Add dependencies to `pom.xml` only after asking — a dependency is an architecture decision, and the template's point is that it has none beyond the test libraries.
- Build with `mvn package`, run with `java -jar target/[APP_NAME].jar`; the `/zb` and `/zunit` skills do not apply to this variant.

## Installation

An installed application lives in one directory, `~/.[APP_NAME]/` — the directory `/zcfg` reads the global configuration from:

```
~/.[APP_NAME]/
  [APP_NAME].jar      # copied from zbo/ or target/
  [LAUNCHER]          # script generated with /java-cli-script
  app.properties      # settings of the user, only with /zcfg
```

- Generate the launcher in the project root with the `/java-cli-script` skill (Convenience Scripts for an Existing java-cli-app or JAR). `[LAUNCHER]` is `[APP_NAME]` without dashes: `hub-time` is started with `hubtime`
- With `/zcfg`, the name passed to `ZCfg.load` is `[APP_NAME]`, so the JAR and its settings share the directory
- Copy the JAR and the launcher, then link the launcher once into a directory on the PATH:

```
mkdir -p ~/.[APP_NAME]
cp zbo/[APP_NAME].jar [LAUNCHER] ~/.[APP_NAME]/
sudo ln -s ~/.[APP_NAME]/[LAUNCHER] /usr/local/bin/[LAUNCHER]
```

- Repeat only the `cp` after a build. The installed copy is independent of the project: a failing build or a moved checkout does not break the command
- Never overwrite an existing `app.properties`, it belongs to the user
- Document these commands in the `README.md` of the application; run them only when the user asks for the installation

## Dependencies

**Default: bundle as source.** zb has no classpath or dependency resolution — all dependencies are bundled as source code directly in `src/main/java/` under their original package structure. This keeps the application on the zb template and is the right choice for the z-libraries and any small, dependency-free library.

**AWS access is not a reason for Maven.** Before the AWS SDK forces the switch below, check `/zsigv4`: it signs `java.net.http` requests with AWS Signature Version 4 from one bundled source file and names what it does not cover (Amazon S3, presigned URLs).

**Fallback: Maven.** When a required dependency cannot be bundled as source — it is binary-only, pulls transitive dependencies, or is too large to copy — switch to the `java-plain` template (see Build) and let Maven resolve it. Name the dependency that forces the switch when proposing it; one such dependency decides the template for the whole application, so prefer the switch at project start over a later migration.

**How to bundle a dependency as source (zb template):**
1. **Ask the user first** whether they already have the dependency source locally (e.g., a cloned repo or a local path) — do NOT fetch from GitHub without asking
2. If the user provides a local path, copy the `.java` source files from that path into `src/main/java/<package-path>/`
3. If the user does not have it locally, clone from the dependency's source repository
4. Keep the original package declarations — zb compiles everything it finds
5. Only include the source files you actually need

Source locations and copy targets for common dependencies are owned by their skills: `/zjson` (org.json), `/zcfg` (configuration), `/zcl` (colored logging), `/zsigv4` (AWS access without the AWS SDK).

## Unit Testing

- **zb template: suggest the `/zunit` skill** — `*Test.java` scripts in `test/`, run by the `post.build.hook` on every `zb` build
- **Maven template: JUnit 5 with AssertJ** in `src/test/java/`, mirroring the BC packages, run by surefire on every `mvn package`; test style follows the Testing section of `/java-conventions`

## Version Management

- Suggest maintaining a `String version = "YYYY-MM-DD.N";` field (e.g., `String version = "2026-02-12.1";`)
- On every change, after unit tests pass, set the date to the current date and increase the last number

## Code Style

**Default: compose with the `/java-conventions` skill** for generic Java style, naming, visibility, structure, streams, exceptions, and documentation rules. The rules below override or extend it for the CLI-app context.

- Use `IO.println()` for printing (or `IO::println` as method reference) — never `System.out.println()`
- For colored terminal output, suggest zcl via the `/zcl` skill
