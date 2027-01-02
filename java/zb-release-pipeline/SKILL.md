---
name: zb-release-pipeline
description: Generate a GitHub Actions pipeline that builds a zb (Zero Dependencies Builder) project, runs its zunit tests, and publishes a GitHub Release with the produced JAR only when they pass. Use whenever the user wants CI/CD, a build pipeline, a release workflow, or GitHub Actions for a zb-based Java project — phrases like "set up GitHub Actions for this zb project", "add a zb release pipeline", "create a build workflow", "automate the zb build/release", or when a project has a .zb config and needs continuous builds/releases. Trigger even if the user doesn't say "zb" explicitly, as long as the project is a zb project (a .zb file is present and there is no Maven/Gradle build). Not for Maven Central — use zb-central-pipeline for that.
---

# zb GitHub Actions Pipeline

Generate `.github/workflows/release.yml` for a zb project. The pipeline checks out the
repo, installs Java (Amazon Corretto), reads the project version, downloads the latest
`zb.jar`, builds the project, runs its tests with [zunit](https://github.com/AdamBien/zunit),
and creates a GitHub Release with the produced JAR attached and tagged
`v<version>.<run_number>`. A failing test stops the pipeline before the release.

This skill produces a workflow equivalent to the reference below — only with the
project-specific paths and names auto-detected, nothing hardcoded:

```yaml
- uses: actions/setup-java@v6
  with:
    distribution: corretto
    java-version: '25'
- name: Build
  run: java -jar zb.jar
- name: Test
  run: zunit
- name: Create Release
  run: gh release create "v${{ steps.version.outputs.version }}.${{ github.run_number }}" ...
```

## Procedure

### 1. Locate the build directory

The build directory is where zb runs from — the directory that contains the project's
`.zb` config alongside the sources (`src/main/java` or `src/`).

- Glob for `.zb` files in the repository.
- If a repo has both a root `.zb` and a `.zb` in a module subdirectory, the **build
  directory is the one that also contains `version.txt` and the actual `src/` tree**.
  A multi-module-style layout (e.g. `zsmith/zsmith/`) builds from the inner module.
- Record `BUILD_DIR` as the path relative to the repository root. If the build directory
  *is* the repo root, `BUILD_DIR` is `.`.

The workflow runs every command in `BUILD_DIR`, so all other paths are relative to it.

### 2. Read the `.zb` config in the build directory

From the build directory's `.zb`, extract:

- `jar.file.name` (e.g. `zsmith.jar`) → this is the artifact file name.
- `jar.dir` (e.g. `zbo/`) → defaults to `zbo/` if absent.

Derive:

- `ARTIFACT_NAME` = `jar.file.name` without the `.jar` suffix (used in the release title).
- `ARTIFACT_PATH` = `<jar.dir><jar.file.name>`. Example: `zbo/zsmith.jar`.

### 3. Resolve the version file

Look for `version.txt` in this order; the first match is `VERSION_FILE`:

1. the build directory → `version.txt`
2. its resources → `src/main/resources/version.txt`
3. the repo root → `../version.txt`, with one `../` per level of `BUILD_DIR`

If there is none, tell the user one is required for the release tag and offer to create one
(single line, e.g. `1.0.0`) in the build directory. Do not invent a different versioning
scheme.

### 4. Java version

Default to `25` (matches the zb / Java 21+ requirement and the reference workflow). If the
project's `.zb` or build config pins a different release/source level, use that instead.
If unsure, ask the user; do not silently downgrade.

The JDK is Amazon Corretto, installed by `actions/setup-java` with
`distribution: corretto`. Keep that distribution unless the user asks for another.

### 5. Detect the tests

zunit searches one directory only: the first of `src/test/java`, `test` and `.` that exists
in the build directory. Look there, including subdirectories, for `*Test.java` and `*IT.java`
files.

- **zunit tests found** — keep the steps `Fetch zunit` and `Test`, whether or not `.zb`
  configures a `post.build.hook`.
- **None found** — remove both steps with their comments. zunit exits with code `2` when it
  finds no test, so the step would block every release.
- **Files found, but written for another framework** (JUnit imports, no `void main()`) —
  zunit cannot run them. Remove both steps and tell the user that the release is not gated.

Integration tests (`*IT.java`) run in the pipeline too. If they need something a GitHub
runner does not have, such as a database, credentials or a local service, tell the user and
offer `run: zunit -skip-it`.

### 6. Generate the workflow

Read `assets/release.yml` (the template) and substitute:

| Placeholder         | Value                                              |
|---------------------|----------------------------------------------------|
| `__JAVA_VERSION__`  | resolved Java version (e.g. `25`)                  |
| `__VERSION_FILE__`  | `VERSION_FILE`                                      |
| `__BUILD_DIR__`     | `BUILD_DIR`, also when it is `.`                    |
| `__ARTIFACT_PATH__` | `ARTIFACT_PATH`                                     |
| `__ARTIFACT_NAME__` | `ARTIFACT_NAME`                                     |

Write the result to `.github/workflows/release.yml` in the repository root. Create
`.github/workflows/` if it does not exist. If `release.yml` already exists, show the diff
and confirm before overwriting.

### 7. Report

Summarize for the user:

- Detected build directory, artifact path, version file, Java version.
- Whether tests gate the release: the number of test files found, or that the project has
  none and every push is released untested.
- The trigger: every push to `main` and manual `workflow_dispatch`.
- The release tag scheme: `v<version>.<github.run_number>`.
- Reminder that the workflow needs no extra secrets — it uses the built-in
  `GITHUB_TOKEN`, and `permissions: contents: write` (already in the template) is what
  lets it create releases.

### 8. Offer launcher and installer

Once the workflow is in place, offer two follow-ups. Both use the installation directory
`~/.<ARTIFACT_NAME>/` defined by `/java-cli-app`:

- **Launcher** — a single-file script in the build directory that runs the app by name instead
  of `java -jar <artifact>`. Generate it with `/java-cli-script` (Convenience Scripts for an
  Existing java-cli-app or JAR), and add its file name after the artifact path in the step
  `Create Release`, so it is released together with the JAR.
- **Installer** — a script that downloads the JAR and the launcher of the latest release. Copy
  `assets/install` to the repository root as `<short-prefix>install` (e.g. `zsinstall` for
  zsmith), make it executable with `chmod +x`, and substitute:

| Placeholder         | Value                                                            |
|---------------------|------------------------------------------------------------------|
| `__REPOSITORY__`    | `<owner>/<repo>` on GitHub                                       |
| `__ARTIFACT_NAME__` | `ARTIFACT_NAME`                                                  |
| `__LAUNCHER__`      | file name of the launcher; without one, remove it from `FILES`   |

Change nothing else in the installer, with one exception: if scripts of the project already
expect the JAR elsewhere, such as `-cp zbo/zsmith.jar` in a shebang, set `DIRECTORY` to that
location.

With an installer, add an Installation section to the application's README: download and run the
installer, then link the launcher once into a directory on the PATH. It requires Java 25, but no
build and no `git clone`. Keep build-from-source as the alternative for contributors.

## Notes

- Keep the workflow minimal. Do not add caching or matrices unless the user asks — zb
  projects are zero-dependency and build in seconds, so the overhead is not worth it.
- Never drop the `Test` step as redundant, even when `.zb` has `post.build.hook=zunit`. zb
  exits with `0` when the hook fails or is missing, so the hook alone releases a red suite.
  With the hook the tests run twice; that is the price of the gate.
- Fetch zunit before the build. Otherwise the hook logs `zunit: command not found`, a warning
  that is easily mistaken for green.
- The pipeline always uses the latest `zb.jar` release and zunit from its `main` branch on
  purpose, so projects track improvements without manual bumps. Do not pin a version unless
  asked.
- This skill only generates the workflow; it does not run the build locally. To verify a
  zb build locally, use the `zb` skill.
