# bce

An [AIrails.dev](https://airails.dev) skill defining the generic, composable [Boundary-Control-Entity (BCE/ECB)](https://bce.design) architecture pattern.

## Scope

- Core BCE/ECB layering rules
- Business component (BC) and realization package (RP) concepts and composition — a BC is specification plus realization in UML's sense of the two terms, an RP realization alone
- Subsystems — a complete BCE system inside another application, with its own top-level package, reached only through its boundaries
- Package / directory structure
- Cross-component relationships and refactoring signals
- Responsibility assignment grounded in Craig Larman's GRASP: Information Expert places an operation, High Cohesion and Low Coupling judge a cut, the GRASP Controller is pinned to the boundary; Indirection, Protected Variations, and Pure Fabrication do not override the naming and no-adapter rules
- Regenerate, don't extend: no variation point for a case no requirement states; a changed requirement rewrites the realization, while the boundary's contract, persisted data, and published formats change deliberately
- Naming conventions for BCs and classes, including the list of forbidden generic BC names (`util`, `common`, `core`, …)

Technology-neutral. No language, framework, build, testing, persistence, or protocol rules — those come from composed skills.

## Composition

This skill is designed to be combined with stack-specific skills, e.g.:

- `microprofile-server` — MicroProfile / Jakarta EE servers
- `java-cli-app` — Java CLI applications
- `web-components` — frontend single-page applications
- `aws-cdk` — AWS CDK infrastructure stacks

Composed skills specialize BCE rules; they never contradict them.

## Usage

Activated automatically when scaffolding, writing, or reviewing code organized as business components with boundary, control, and entity layers. The rules in [SKILL.md](SKILL.md) guide structural decisions.
