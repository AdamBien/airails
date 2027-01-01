---
name: zb-central-pipeline
description: Generate a manually started GitHub Actions workflow that publishes the JAR of a zb (Zero Dependencies Builder) project to Maven Central with zcentral, without Maven and without a pom.xml. Also migrates a zb project that still publishes to Central with Maven and a pom.xml. Use whenever a zb-based Java project (a .zb file is present) should be published, deployed, or released to Maven Central or Sonatype, needs a groupId/artifactId/version, or wants to get rid of its pom.xml or central-publishing-maven-plugin — phrases like "publish this to Maven Central", "make this library available as a Maven dependency", "replace the pom.xml with zcentral", "set up central.yml". Not for GitHub Releases — use zb-release-pipeline for those. Not for projects built with Maven or Gradle.
---

# zb Maven Central Pipeline

Generate `.github/workflows/central.yml` for a zb project. The workflow builds the project
with the latest `zb.jar`, runs its tests with [zunit](https://github.com/AdamBien/zunit), and
uploads the tested JAR with [zcentral](https://github.com/AdamBien/zcentral), which generates
the POM, the sources and javadoc JARs, the checksums, and the signatures.

A version on Maven Central can never be replaced or deleted. That is why the workflow is only
started by hand, stops after the validation, and leaves the release to a human. Do not add
another trigger and do not call it from `release.yml`.

## Procedure

### 1. Locate the build directory

`BUILD_DIR` is the directory with the `.zb` config next to `version.txt` and the sources,
relative to the repository root. It is `.` for most projects, and the inner module in a layout
such as `zsmith/zsmith/`.

### 2. Check the prerequisites

Check these in the repository, and ask the user only about what it does not answer:

- **Dependencies** — `classpath` in `.zb` has to be absent or `<none>`. The generated POM
  declares no dependencies, so the published artifact would not work. Stop otherwise.
- **Developer** — zcentral hard-codes Adam Bien as the developer in the POM. Another author
  needs an own copy of zcentral with the entry changed, and its URL in the step
  `Fetch zcentral`.
- **Version** — `version.txt` has to be in the build directory, without a `-SNAPSHOT` suffix.
  zcentral reads no other file for it.
- **Sources** — zcentral finds `src/main/java`, `src`, or the `sources.dir` from `.zb`.

### 3. Compare with the Maven setup (only if the project has a `pom.xml`)

The POM decides what goes into `.zb`, so read it first:

- **Coordinates** — keep the groupId and the artifactId, otherwise existing users get no more
  updates. `https://repo1.maven.org/maven2/<group/path>/<artifactId>/` answers `404` when the
  artifact is not on Central yet.
- **JAR content** — zcentral uploads the JAR exactly as zb built it: the classes, all resources,
  `LICENSE`, and a manifest with `Main-Class` and the `Implementation-Version` from
  `version.txt`. Report whatever the POM adds beyond that, such as other manifest entries or
  resources from other directories.
- **Sources JAR** — contains the source directory only, without `LICENSE` and resources.
- **Existing workflow** — report the steps of an old `central.yml` that the template does not
  have, before it is overwritten.

### 4. Add the metadata to `.zb`

Append these properties to the `.zb` in the build directory; zb ignores them. Start on a new
line, because the file often ends without a line break:

```properties
groupId=com.airhacks
description=An Amazon S3 bucket as a java.util.concurrent.ConcurrentMap
license.name=MIT
license.url=https://opensource.org/license/mit
```

- `groupId` — a namespace verified in the Central Portal. Take it from an existing `pom.xml`,
  otherwise ask; a guessed namespace is rejected.
- `description` — from the `pom.xml`, with its line breaks joined, or the first sentence of the
  README.
- `license.name` — the SPDX identifier matching the project's `LICENSE`.
- The artifactId is `jar.file.name` without `.jar`. Ask for a better name when it is still the
  default `app.jar`: the coordinates stay on Central forever.

zb packages the `LICENSE` of the build directory into the JAR. If it exists only in the
repository root, copy it into the build directory.

### 5. Generate the files

Read `assets/central.yml` and substitute:

| Placeholder | Value |
|---|---|
| `__JAVA_VERSION__` | `25`, or the level the project pins |
| `__BUILD_DIR__` | `BUILD_DIR`; for `.`, drop all `working-directory:` lines instead |
| `__ZB_JAR_REF__` | path from the build directory to `zb.jar` in the repository root: `zb.jar`, `../zb.jar`, … |

zunit searches the first of `src/test/java`, `test` and `.` that exists in the build directory
for `*Test.java` and `*IT.java`. If there are none, or only tests for another framework, remove
the steps `Fetch zunit` and `Test`, because zunit fails without tests. Warn the user that an
untested JAR would become permanent.

Write the result to `.github/workflows/central.yml`, then:

- Copy `assets/published` unchanged to `.github/workflows/published` and make it executable
  with `chmod +x`. It stops the workflow when the version is already on Central.
- Add `zcentral-bundle/` to `.gitignore`.

If a file exists, show the diff and confirm before overwriting.

After a migration from Maven, also update the documentation that mentions Maven or the
`pom.xml`, such as the README or `AGENTS.md`. The `pom.xml` is obsolete when nothing else uses
it. Leave the deletion to the user, and say so if it is not committed, because then it cannot
be restored.

### 6. Verify

None of these steps needs a key or uploads anything:

- Build with zb and run `zunit` in the build directory.
- Run `.github/workflows/published` from there: exit code `1` means that the version is free.

With a signing key at hand, the user can also run `zcentral -bundle` after the build. It
requires `GITHUB_REPOSITORY=<owner>/<repository>` and `GPG_PASSPHRASE` in the environment.

### 7. Report

List the secrets the workflow needs. They are created in the GitHub repository under **Settings →
Secrets and variables → Actions**; an older `central.yml` may already use the same names:

| Secret | Value |
|---|---|
| `GPG_PRIVATE_KEY` | output of `gpg --armor --export-secret-keys <key id>`; the public key has to be on a keyserver |
| `GPG_PASSPHRASE` | passphrase of the key |
| `CENTRAL_TOKEN_USERNAME`, `CENTRAL_TOKEN_PASSWORD` | the pair generated at <https://central.sonatype.com/usertoken>, not the Portal login; shown only once, and it expires |

Then explain the release:

1. Commit and push, then start **Publish to Maven Central** under **Actions**. Mention it when the
   push triggers another workflow, such as a GitHub Release.
2. Review the validated deployment at <https://central.sonatype.com/publishing/deployments>, and
   publish or drop it.
3. It takes a while until Maven can download a published version.

Remind the user to export the private key outside the repository, where `git add` cannot pick
it up. Never ask for a secret in the conversation, and do not open key files.

## Notes

- Keep the `Test` step even when `.zb` has `post.build.hook=zunit`: zb only warns when the hook
  fails, so this step is the only test gate.
- zb, zunit, and zcentral are always fetched in their latest version on purpose. Do not pin a
  version unless asked.
