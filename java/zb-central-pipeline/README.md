# zb-central-pipeline

A Claude skill that generates a GitHub Actions workflow publishing a [zb](https://github.com/AdamBien/zb) (Zero Dependencies Builder) project to Maven Central. The workflow builds and tests the project, and uploads the tested JAR with [zcentral](https://github.com/AdamBien/zcentral) — without Maven and without a `pom.xml`.

## What It Generates

| File | Purpose |
|---|---|
| `.github/workflows/central.yml` | build, test, sign, upload, and wait for the validation |
| `.github/workflows/published` | stops the workflow when the version is already on Central |
| `.zb` | adds `groupId`, `description`, `license.name`, `license.url` |

```mermaid
flowchart LR
    A[workflow_dispatch] --> B{version already<br/>on Central?}
    B -->|no| C[java -jar zb.jar]
    C --> D[zunit]
    D -->|all tests pass| E[zcentral -publish]
    E --> F[validated<br/>deployment]
    F -->|by hand| G[Maven Central]
```

The workflow is only started by hand, and a human releases the upload in the [Central Portal](https://central.sonatype.com/publishing/deployments): a published version can [never be replaced or deleted](https://central.sonatype.org/faq/can-i-change-a-component/).

## Usage

```
/zb-central-pipeline
```

A project that already publishes with Maven is migrated: the metadata moves from the `pom.xml` to `.zb`.

## Requirements

- A [namespace](https://central.sonatype.org/register/namespace/) verified in the Central Portal
- The repository secrets `GPG_PRIVATE_KEY`, `GPG_PASSPHRASE`, `CENTRAL_TOKEN_USERNAME`, and `CENTRAL_TOKEN_PASSWORD`
- `version.txt` in the directory of `.zb`

## Limitations

- Projects with a `classpath` are not supported, because the generated POM declares no dependencies.
- zcentral hard-codes the developer in the POM. Other authors need their own copy.

## Companion Skills

- [`/zb-release-pipeline`](../zb-release-pipeline) — publish the JAR as a GitHub Release on every push
- [`/zb`](../zb) — build the project locally
