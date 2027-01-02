---
name: java-cli-script
description: Create zero-dependency, single-file executable Java scripts for system-wide use via PATH. Use when asked to create a single-file Java shell script, system utility, PATH-installed Java tool, or shebang-launched Java program without the .java extension. Triggers on "Java script", "Java utility", "PATH script", "system script", or requests for single-file Java programs installed in /usr/local/bin or similar PATH directories. Not for multi-file Java applications — use java-cli-app for those.
---

Create or maintain a zero-dependency, single-file executable Java script using $ARGUMENTS. Apply all rules below strictly.

## Purpose

These are self-contained, single-file Java scripts installed in a PATH directory (e.g., `/usr/local/bin`) and invoked like any shell command — no project structure, no build tool, no `.java` extension.

## Composition

- Follow `/java-conventions` for all generic Java 25 style, syntax, naming, methods, streams, exceptions, and comments
- The rules below specialize `/java-conventions` for single-file source-mode scripts; when this skill is silent on a topic, `/java-conventions` applies

## Single-File Constraint

- Everything lives in one file — all logic, records, enums, sealed types, and helper methods
- When a script grows, apply [BCE Layer Grouping](#bce-layer-grouping-for-longer-or-more-complex-scripts) first; past roughly 1000 lines even a grouped single file fights the medium — suggest switching to the `java-cli-app` skill, unless single-file deployment (copy one file to PATH, edit in place, no build) is the binding constraint

## Build

- Use Java 25 source-file mode — no build tool, no compilation step
- Never use the `.java` extension — scripts are executable files with a lowercase filename and a shebang
- The shebang line is by default:

```
#!/usr/bin/env -S java --source 25
```

- When the shebang references an environment variable, replace every blank after `-S` with `\_`. macOS splits the shebang at blanks, so with blanks `env -S` receives only `java` and the variable is never expanded:

```
#!/usr/bin/env -Sjava\_-Dname=${USER}\_--source\_25
```

- Use only the `${NAME}` form: `env` rejects `$NAME`, and `~` reaches `java` as plain text. An unset variable silently expands to an empty string
- Save with a short, descriptive, lowercase command name (e.g., `jsonformat`, `portcheck`, `sysinfo`)
- Never use dashes in filenames (e.g., `hello-world`) — Java source-file mode does not support them. Use camelCase instead (e.g., `helloWorld`)

## BCE Layer Grouping (for Longer or More Complex Scripts)

Composes with `/bce`. Short scripts stay flat: top-level methods, records, and enums ordered Boundary → Control → Entity, `main` last. When a script grows beyond roughly two screens (~150–250 lines) or accumulates several records and many methods, group its members into three interfaces named after the BCE layers:

- `interface Boundary` — the coarse-grained facade: for a single-purpose script, named after its responsibility (e.g. `listBusinessComponents`); for a script dispatching subcommands, named `run` — no single responsibility verb covers all commands, and an invented one (`manageDatabase`) is a filler verb restating context; a script that handles `-help` and `-version` also names its facade `run`: it prints the banner, handles both flags and the exit code, and calls the method named after the responsibility. Plus output adapters (e.g. a `Log` enum) and the `NAME`/`VERSION` constants as bare interface fields (`String NAME = ...` — `public static final` is implicit, never write it)
- `interface Control` — stateless static functions owning all I/O and traversal, coarsest function first; the one exception: checking that a path argument exists is validation and may stay in the `Boundary`
- `interface Entity` — records and enums maintaining state and behavior on that state, no I/O; records keep their own explicit `static final` fields (records are classes, not interfaces)

Rules:

- The interfaces are namespaces for developer experience (IDE outline, per-layer folding, layer-labeled call sites) — never add enforcement ceremony: no constructors, no `final`, no explicit visibility modifiers
- Interfaces beat grouping classes and grouping enums — both pollute code completion with generated members
- Interface methods with bodies require the explicit `static` modifier
- Inside a nested type, derive the script name with `MethodHandles.lookup().lookupClass().getEnclosingClass().getName()` — plain `lookupClass()` reports the nested type, not the script
- Cross-layer references are qualified (`Entity.Layer` in `Control` signatures) — the qualifier labels the layer at every call site
- A subcommand-dispatching Boundary receives raw argv and parses it once into a record (e.g. `record Invocation(String command, List<String> parameters)`), so command methods index their parameters from zero instead of re-skipping the leading words; the record is born in the Boundary — where the grammar, validation, and failure policy live — never in `main`
- A script with options parses them into a record in the Boundary too. Control never receives that record, since dependencies point downward: pass it single values, or an Entity record when there are several
- `main` cannot move into an interface — it stays top-level at the very bottom and contains exactly one statement, the invocation of the boundary facade:

```
void main(String... args) throws Exception {
    Boundary.listBusinessComponents(List.of(args));
}
```

- The layer names `Boundary`, `Control`, `Entity` are the sanctioned exception to the `/bce` rule that no type name may end with `Control` — they are layer namespaces, not domain types
- Reference implementation: https://github.com/AdamBien/zeeds/blob/main/zlsbc

## Naming Convention

- The script's filename is its application name — derive it at startup with `MethodHandles.lookup().lookupClass().getName()` (in source-file mode the class name matches the filename) and use it consistently in version strings, help text, usage lines, and error messages

## Version Management

- Suggest maintaining a `String version = "YYYY-MM-DD.N";` instance variable (e.g., `String version = "2026-02-20.1";`)
- On every change, update the date to the current date and increase the last number
- Print the script name and version on startup as the first line of output (e.g., `IO.println(name + " " + version);`)

## Argument Handling

- Use `void main(String... args) throws Exception` — PATH-installed scripts always accept arguments; declaring `throws Exception` avoids try-catch boilerplate for checked exceptions like `IOException`
- Scripts with no additional arguments: do not introduce `-help` or `-version` flags — the script should just do its work
- Scripts with additional arguments: support both `-help` and `-version` flags
- Parse arguments manually up to four options, not counting `-help` and `-version`; beyond that, or when options depend on each other, use the `/zargs` skill to generate an enum-based argument parser — it remains zero-dependency and single-file
- Error messages for invalid input name the rejected argument and what is accepted instead (e.g., `unknown option --foo, see -help`)
- Exit with code 0 on success, non-zero on failure

Script with additional arguments — include `-help` and `-version`:

```
String name = MethodHandles.lookup().lookupClass().getName();
String version = "2026-02-20.1";

void main(String... args) throws Exception {
    IO.println(name + " " + version);
    if (args.length == 0 || args[0].equals("-help")) {
        IO.println("""
                Usage: %s <input> [options]
                  -help     Show this help
                  -version  Show version
                """.formatted(name));
        return;
    }
    if (args[0].equals("-version")) {
        return;
    }
    // ...
}
```

## Convenience Scripts for an Existing java-cli-app or JAR

When asked for an executable convenience script for a `/java-cli-app` project or an existing JAR, never copy or paraphrase the application's logic into the script. The script stays a single-file source script whose `main` calls into the JAR's classes:

- Keep source-file mode and add the JAR to the classpath in the same shebang (the only exception to the no-classpath rule under [Zero Dependencies](#zero-dependencies)):

```
#!/usr/bin/env -Sjava\_--source\_25\_-cp\_${HOME}/.[APP_NAME]/[APP_NAME].jar

import airhacks.App;

void main(String... args) throws Exception {
    App.main(args);
}
```

- Locate the JAR via `${HOME}` so the script works for every user, with `\_` instead of blanks (see [Build](#build)); use an absolute path only for a JAR in a fixed system-wide location
- A launcher that starts the whole application under its name calls `App.main(args)`, as above: `App` loads the configuration and wires the components, which a direct boundary call skips. It prints no name or version of its own and parses no arguments, the application does both
- A script that offers only a part of the functionality calls the app's public API. Only fall back to invoking its `main(String[])` when no other entry point exists — calling `main` directly re-runs the app's startup banner and argument parsing
- `package ... does not exist` at startup means that the JAR is missing at the path in the shebang
- `/java-cli-app` owns the installation: the JAR and the launcher in `~/.[APP_NAME]/`, and a symlink on the PATH. The name of the symlink cannot contain dashes either
- If the existing code is not callable from a single-file launcher (e.g., no accessible entry point, tightly coupled logic), recommend refactoring the `java-cli-app` to expose a public API or executable entry point rather than duplicating its behavior in the script

## Zero Dependencies

- Only use the `java.base` module and standard JDK modules
- Never add external JARs or classpath entries to the shebang
- Use `javax.crypto` for crypto
- Use Java's clipboard (`Toolkit.getDefaultToolkit().getSystemClipboard()` with `StringSelection` / `DataFlavor.stringFlavor`) instead of OS clipboard commands (`pbcopy`, `pbpaste`, `xclip`, `clip.exe`) — portable across operating systems, no process spawning
- If a task genuinely requires external libraries, suggest using the `java-cli-app` skill with zb instead

## Code Style

- Do not create classes — use unnamed classes with top-level methods, records, enums, and sealed types; the only sanctioned named interfaces are the `Boundary`/`Control`/`Entity` layer namespaces from [BCE Layer Grouping](#bce-layer-grouping-for-longer-or-more-complex-scripts) in longer or more complex scripts
- No package declaration
- Use `IO.println()` for printing (or `IO::println` as method reference) — never `System.out.println()` and never `System.Logger` (scripts use stdout directly)
- For multi-line output, use a single `IO.println` with a text block — never multiple `IO.println` calls for consecutive lines

## stdin / stdout / stderr

- Read from stdin when no file argument is given — support piping (e.g., `cat file | scriptname`)
- Write normal output to stdout
- Write errors and diagnostics to stderr using `System.err.println()`
- For colored terminal output (status messages, errors, warnings), use the `/zcl` skill — it adds ANSI color support with zero dependencies. Warnings are diagnostics: in a script, its `WARNING` level writes to `System.err`, not to `System.out`

## Configuration (Optional)

- For scripts that need external configuration (properties files, environment overrides), use the `/zcfg` skill to add zero-dependency configuration loading
- Most scripts should prefer command-line arguments over configuration files — only use `/zcfg` when persistent settings are genuinely needed

## AWS Access (Optional)

- For scripts that call an AWS service, use the `/zsigv4` skill — it signs `java.net.http` requests with AWS Signature Version 4 from one pasted class, without the AWS SDK
- Never write a request signer inline and never add the AWS SDK to the shebang classpath; a task outside what `/zsigv4` covers (Amazon S3, presigned URLs) is the external-library case of [Zero Dependencies](#zero-dependencies)

## Installation Guidance

When presenting the finished script, always include installation instructions:

```
# Make executable
chmod +x scriptname

# Install system-wide (pick one)
sudo cp scriptname /usr/local/bin/
# or symlink for development
sudo ln -s $(pwd)/scriptname /usr/local/bin/scriptname
```
