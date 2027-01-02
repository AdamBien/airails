# zb-release-pipeline

A Claude skill that generates a GitHub Actions workflow for [zb](https://github.com/AdamBien/zb) (Zero Dependencies Builder) projects. The generated pipeline builds the project against the latest `zb.jar`, runs its tests with [zunit](https://github.com/AdamBien/zunit), and publishes a GitHub Release with the produced JAR attached. A failing test stops the release.

## What It Generates

`.github/workflows/release.yml` — triggered on every push to `main` and via `workflow_dispatch`. Project-specific paths and names are auto-detected from the repository; nothing is hardcoded.

```mermaid
flowchart LR
    A[push to main /<br/>workflow_dispatch] --> B[checkout]
    B --> C[setup-java<br/>corretto]
    C --> D[read version.txt]
    D --> E[download latest<br/>zb.jar and zunit]
    E --> F[java -jar zb.jar]
    F --> T[zunit]
    T -->|all tests pass| G[gh release create<br/>v&lt;version&gt;.&lt;run_number&gt;]
```

## Detection

The skill inspects the repository to resolve five template placeholders:

| Resolved value | Source |
|----------------|--------|
| Build directory | Directory containing the `.zb` config alongside `src/` (inner module in multi-module layouts) |
| Artifact path | `<jar.dir><jar.file.name>` from `.zb` (`jar.dir` defaults to `zbo/`) |
| Artifact name | `jar.file.name` without the `.jar` suffix |
| Version file | `version.txt` in the build directory, else in `src/main/resources/`, else in the repo root |
| Java version | `25` by default, or the level pinned in the build config |

## Test Gate

zb runs `post.build.hook=zunit` after a build, but exits with `0` even when a test fails or zunit is missing. The pipeline therefore runs `zunit` as its own step, and a failing test ends the job before the release.

A project without zunit tests gets a workflow without the two zunit steps, because zunit fails when it finds no test. The skill reports that its releases are not gated.

## Release Output

| Element | Value | Example |
|---------|-------|---------|
| Asset (file) | `jar.file.name`, unversioned | `zsmith.jar` |
| Tag | `v<version>.<run_number>` | `v1.0.0.42` |
| Title | `<artifact name> <version> (build <run_number>)` | `zsmith 1.0.0 (build 42)` |

The stable asset name keeps `releases/latest/download/<artifact>.jar` working as a permanent download URL.

## Launcher and Installer

After the workflow, the skill offers two single-file Java scripts, so users run the application by name without cloning or building it:

- a launcher, generated with [`/java-cli-script`](../java-cli-script) and released together with the JAR
- an installer, copied from [`assets/install`](assets/install), which downloads both from the latest release into `~/.<artifact name>/`

## Usage

Invoke the skill on a zb project:

```
/zb-release-pipeline
```

A `version.txt` (single line, e.g. `1.0.0`) is required for the release tag. If absent, the skill offers to create one. An existing `release.yml` is diffed and confirmed before overwriting.

## Notes

- The JDK is Amazon Corretto, installed by `actions/setup-java`.
- No secrets required — the workflow uses the built-in `GITHUB_TOKEN` with `permissions: contents: write`.
- The pipeline always uses the latest `zb.jar` release and zunit from its `main` branch, so projects track improvements without manual bumps.
- No caching or matrices are added — zb projects are zero-dependency and build in seconds.
