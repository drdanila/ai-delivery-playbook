# AI_DEVELOPMENT_RULES.md

> The core rules. They apply to any stack. Rules that only make sense for one kind of project
> live in a profile: [UI app](PROFILE_UI_APP.md) or [service / data pipeline](PROFILE_SERVICE.md).
> How a task moves from request to merged change is in [DELIVERY_CYCLE.md](DELIVERY_CYCLE.md).
>
> A project's `CLAUDE.md` names the profile it follows. A session reads the core and that one
> profile, not everything.

## What we optimize for

Predictable delivery, an architecture the next session can understand, and debt that is written
down instead of carried silently. Speed matters less than not having to redo the work.

## Core rules

### 1. Look before you build
Before adding a function, module or dependency, search for one that already does the job. Extend
what exists. Duplicates drift apart and double the maintenance.

### 2. Keep the architecture
Do not rewrite working modules, replace patterns, move folders or add a framework unless the task
asks for it. If a structural change is needed, say why, what it buys, what it risks and what has
to migrate, and get agreement first.

### 3. Deterministic logic stays deterministic
Most products have a small core that must give the same answer every time: pricing, scoring,
eligibility, tax, unit conversion, a parser, a matching rule.

- Write it as a pure function with no I/O, framework, network or database.
- Unit-test it directly, including boundaries and invariants. Make those tests a merge gate.
- Do not change it without an explicit request, and change it tests-first.

### 4. The model explains, it does not invent
Numbers and facts come from the deterministic layer or from data. A language model may summarize,
rephrase or personalize a value. It never originates one. When a model's output is stored or shown
as fact, there is a check between the model and the store.

### 5. Types at the boundaries
Typed inputs and outputs for every service and API response. No untyped escape hatch where the
type is known. Data from outside (network, files, user input, environment) is validated where it
enters.

### 6. No silent failure
Every operation that can fail reports it: to the user, to a log, or to a status the owner can
check. An empty result and a failed call must look different.

### 7. Secrets and identifiers stay out of the repo
Keys, tokens and credentials come from environment or a secret store, separated per environment.
Project ids, account ids and signing material stay out of public docs even when they are not
strictly secret.

### 8. Experiments do not touch production
Keep a place to try things that is not production: a separate backend project, a staging
deployment, or at minimum a dry-run mode and a copy of the data. Destructive operations on live
data need the owner's explicit word each time.

### 9. Names mean one thing
Before adding a table, collection or field, check the schema. One meaning, one name. No
`userName` / `username` / `fullName` for the same thing.

### 10. Docs change with the code
A change that alters behavior or structure updates the docs in the same pull request. The minimum
set is `PROJECT_CONTEXT.md` (current state, about 1000 words) and `TECH_DEBT.md` (dated backlog).
Deep-dive docs are added when a part of the system needs more than a paragraph.

### 11. Prefer what exists over training your own
In order: an existing API, an existing dataset, an existing model. Fine-tuning or custom training
only after writing down why those were not enough.

## Context discipline

Context is a budget. Spend it on the task.

- Read `PROJECT_CONTEXT.md` and `TECH_DEBT.md`, then only the modules the task touches.
- Do not restate the project back to the user. Do not scan unrelated code.
- Keep always-loaded instructions short. Anything loaded into every session costs every session,
  so reference material belongs in files that are opened on demand.
- Edit existing files before creating new ones.

## Reporting

After a task, say three things: what changed, what was verified and how, and what was not
verified. Add risks or follow-ups only when there are real ones. A fixed six-section report for
every change trains the reader to skip it.

## Golden rule

When speed and predictability pull in different directions, choose predictability.
