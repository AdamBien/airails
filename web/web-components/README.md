# web-components

Architecture and coding rules for building single-page applications with web components, BCE architecture, and zero frameworks.

## Stack

- **Custom Elements** via `BElement` base class with automatic Redux integration
- **lit-html** for templating and efficient DOM rendering
- **Redux Toolkit** for predictable state management
- **Navigation API + URLPattern** for standards-based client-side routing — no router dependency
- **BCE layering** (Boundary / Control / Entity) organized by feature module

## Principles

- Web standards and web platform first
- Minimal external dependencies — only lit-html and Redux Toolkit
- No frameworks, no build step for development, no Shadow DOM by default
- Plain ES modules with import maps

## Composition

Composes with [web-conventions](../web-conventions) — the shared baseline for semantic HTML, accessibility, design tokens, and the Baseline browser-support policy — and with [javascript-conventions](../javascript-conventions) — the language baseline for ES modules, syntax, collections, asynchrony, errors, and JSDoc types. Rules in this skill override both. For static content sites without client-side state, use [web-static](../web-static). Browser-driven system tests come from [web-system-tests](../web-system-tests).

## Project Setup

New applications start by cloning the brownfield template https://github.com/AdamBien/bce.design — a runnable, Playwright-tested application with `BElement.js`, the `reduction.js` store, the standards-based router, a `bookmarks` sample BC to replace, and an `AGENTS.md` with the serve and test commands.

## Project Structure

```
app/src/
├── BElement.js          # base class for all custom elements
├── store.js             # Redux store configuration
├── router.js            # standards-based router (Navigation API + URLPattern)
├── app.js               # entry point, route configuration, persistence
├── index.html           # single HTML entry point
├── libs/                # bundled third-party ESM modules
└── [feature]/
    ├── boundary/        # UI web components
    ├── control/         # actions and dispatchers
    └── entity/          # reducers and state shape
```

## Data Flow

```
User Event → Boundary → Control (dispatcher) → Redux Action
→ Entity (reducer) → Store → BElement → view() → lit-html → DOM
```

## Usage

`SKILL.md` contains the full architectural reference. It can be used as a coding guide for developers or as a skill file for AI coding assistants.

## Test

Clone the brownfield template:

```
git clone https://github.com/AdamBien/bce.design coffeeshop
cd coffeeshop
```

Then use the following prompt to test BC creation:

```
create coffee BC
```
