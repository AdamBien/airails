---
name: bce
description: Generic, composable architecture rules for the Boundary-Control-Entity (BCE/ECB) pattern — business components, layer responsibilities, package structure, and cross-component relationships. Technology-neutral; meant to be composed with language- or framework-specific skills (e.g. microprofile-server, web-components, aws-cdk, java-cli-app). Use when creating, generating, scaffolding, writing, or reviewing code organized as business components with boundary/control/entity layers. Triggers on "BCE", "ECB", "Boundary-Control-Entity", "business component", "realization package", "subsystem", "BC layout", "BC structure", "boundary layer", "control layer", "entity layer", or requests to organize, package, refactor, or review code along BCE lines.
---

## Principles

- every package, type, identifier, and line carries either domain meaning or mechanics the stack cannot do without; whatever carries neither is removed or renamed — the rules below are instances of this principle, and it decides the cases they do not list
- regenerate, don't extend: a realization states the requirements it has and nothing else — no extension point, optional parameter, flag, or configuration option for a case no requirement states; when a requirement changes, the realization is rewritten to state the new behavior, never generalized to serve the old and the new side by side — unlike design for extension, where variation points are paid for before the change; an agent rewrites a realization faster than an unused variation point is read, tested, and maintained
- the rewrite stops at what the system does not own alone: the boundary's contract, persisted data, and published formats change deliberately, never as a side effect, and the composed skill's tests pin the behavior a rewrite has to keep; variation a requirement states — per tenant, per deployment — is a requirement, not an extension point

## Pattern

- derived from Ivar Jacobson's Boundary-Control-Entity (OOSE, 1992), also written Entity-Control-Boundary (ECB)
- Jacobson's stereotypes classify the analysis objects of a single use case; here they are the layers of a business component and map to packages — the reading documented at bce.design
- the unit of organization is the business component (BC): it owns one responsibility and is specification plus realization — the boundary is its specification, control and entity its realization; the boundary is always present, of control and entity only those it needs
- a realization package (RP) is realization without specification: control and/or entity, never a boundary, because nothing outside the system calls it — only BCs and other RPs do; it follows the same layer, dependency, naming, and documentation rules; "component" below means a BC or an RP
- specification and realization are UML's terms: a realization fulfils the contract its specification states, and callers depend on the specification alone; the idea is borrowed, not the notation — the boundary is a layer, not an interface, and neither a BC nor an RP gets an interface per class
- dependencies point downward only: boundary may use control and entity, control may use entity; never upward
- the direction holds across components: boundary and control may use another component's control and entity, an entity only another component's entity; a BC's boundary is never used by another component of the same system — it is the entry point from outside the system, not an inter-component API

## Package / Directory Structure

- path: `[ORGANIZATION].[PROJECT].[COMPONENT].[boundary|control|entity]` — the component a BC or an RP, an RP without `boundary`; the top-level package reflects the application's name or responsibility
- components are direct children of their system's top-level package; `boundary`, `control`, `entity` appear only inside a component — unlike package-by-layer, where technical packages (`controllers`, `services`, `repositories`, `components`) form the top level and one responsibility is spread across them
- reserve the top-level package for trivial single-class plumbing; anything with domain or protocol semantics, more than one operation, or expected growth is a component

## Business Components (BC) and Realization Packages (RP)

- every component is named after a domain concept: a BC after the one it exposes, an RP after the shared concern under the name the BCs use for it; the naming rules below bind both
- who calls decides the kind: an actor outside the system — a person, an external system, a schedule — makes it a BC with a boundary; only other components make it an RP. A BC may have no control when its realization lives in RPs; an RP may be an entity alone (`currency` holding `Money`) — unlike a layered stack, where every feature gets every layer and a missing one is filled with a pass-through
- the kind is a property, not an identity: an RP that gains an outside caller gains a boundary and is a BC; a BC whose last outside caller goes away drops the boundary and is an RP; path and name stay
- components may depend on each other in both directions, including entity-to-entity references (unlike a strictly acyclic module graph, or DDD aggregates that reference each other by id only); aim for maximal cohesion and minimal coupling — GRASP High Cohesion and Low Coupling (Craig Larman, Applying UML and Patterns) — excessive cross-component references or shared configuration are a signal to split, merge, or rebalance
- place an operation by GRASP Information Expert: it belongs to the component, and within it the layer, that holds the data it needs — behavior on one entity's state in that entity, orchestration across entities or components in control, protocol adaptation in the boundary; never in a layer that has to fetch everything first
- the other GRASP patterns do not override the rules here: Indirection and Protected Variations do not license interfaces, ports, or adapter packages (see Naming and Control Layer); Pure Fabrication is admitted only as an RP, and the RP is still named after the domain concern, never after the fabrication
- create new components with minimal logic and essential fields only

## Subsystems

- a subsystem is a complete BCE system inside another application, the host: its own top-level package beside the host's (`[ORGANIZATION].[SUBSYSTEM]` next to `[ORGANIZATION].[PROJECT]`), never nested in it, with its own components, specs, and tests
- the term is UML's, the meaning narrower: UML's `«subsystem»` is any larger part of a system, at any level of nesting; here it is always a complete system of its own, and the boundaries of its BCs are its provided interfaces — no interface, facade, or adapter is added for the host
- to a subsystem, the host is an actor outside the system: a control of the host calls the subsystem's boundaries, never its control or entity; the subsystem never calls the host
- a set of related components is not a subsystem; without a top-level package of its own it is only a grouping, and no rule depends on it
- most applications have none: a new responsibility is a component, not a subsystem

## Boundary Layer

- boundary classes are coarse-grained facades that adapt external protocols, transports, or UI events to internal operations
- they are the only entry points from outside the system; UI, protocols, transports, and system tests never reach control or entity directly
- the GRASP Controller — the first object beyond the UI that receives a system operation — is the boundary, not the control layer; Larman derived it from Jacobson's control object, so the names collide while the roles do not
- cross-cutting concerns that wrap an operation (transactions, authorization checks, request/response mapping) live here, never in control or entity — unlike a service layer, which declares them on the services

## Control Layer

- procedural business logic in stateless, function-like units
- callable by its own BC's boundary and directly by other components — unlike a modular monolith, where a module is reached only through its facade or API package
- a control method is public when called from outside the control package, package-private (or the language equivalent) otherwise; visibility does not express a cross-component contract
- outbound integration is a control concern: a client to an external system (remote API, message producer, third-party service) is owned and wrapped by a control in the component that needs it; the boundary remains the inbound perimeter and never calls out itself; unlike ports-and-adapters, the client is not a driven adapter behind a port in a separate `adapter` or `infrastructure` package; the stack skill names the client technology

## Entity Layer

- domain objects that hold state and the behavior on that state; never anemic data holders — unlike the transaction-script style, where entities are getters and setters and their logic sits in services
- a state change is an operation named after the domain action — `order.cancel()`, never `order.setStatus(CANCELLED)`; no setters, and no caller assembles a transition from field writes
- model enumerable value objects as enums or the language's closed-set equivalent

## Naming

- name packages, classes, modules, and files after their responsibilities, never after technical concerns
- every identifier uses the project's own term for the concept — operations, parameters, fields, constants, and tests, not only components and types; the term comes from the project's package docs, specs, and user-facing wording, never from general knowledge of the domain
- one concept has one name everywhere — spec, package doc, code, and tests; never a synonym for variety, and no abbreviation the project does not use
- no placeholder names where a domain term exists: `data`, `info`, `item`, `result`, `value`, `process`, `handle`, `execute`
- no generic or technical component names, BC or RP: `util`, `common`, `model`, `dto`, `services`, `helpers`, `api`, `impl`, `core`, `app`, `base`, `shared`, `domain`, `data`, `logic`; a shared concern becomes an RP only under the name the BCs use for it (e.g. `pricing`, not `common`) — an RP is never the home for what is left over
- no activity suffixes on component names (`-management`, `-processing`, `-handling`, `-service`): name the component after the thing managed (e.g. `orders`, not `order-management`)
- no meaningless suffixes: `*Impl`, `*Service`, `*Manager`, `*Creator`, `*Control`
- protocol or pattern suffixes (`Resource`, `Factory`, `Builder`) only on elements that fulfill that role

## Documentation

- every component, BC or RP, has a package doc; it states the component's responsibility and design decisions, never its contents; the stack skill names the file and format
- never restate the BCE pattern in generated documentation

## Composition with Other Skills

- this skill defines only the pattern; language, framework, build, testing, persistence, and protocol rules come from the composed skill (e.g. `microprofile-server`, `web-components`, `aws-cdk`, `java-cli-app`)
- a composed skill specializes these rules (e.g. "JAX-RS resources are boundary classes"), never contradicts them
