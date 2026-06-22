# AI_DEVELOPMENT_RULES.md

> Generic, product-agnostic development methodology. Project-specific rules, practices, and
> features belong in a per-project `CLAUDE.md` (auto-loaded each session). Current state lives in
> [`PROJECT_CONTEXT.md`](../templates/PROJECT_CONTEXT.md); the debt backlog in
> [`TECH_DEBT.md`](../templates/TECH_DEBT.md).

## Project Mission

Every project that adopts this methodology optimizes for long-term growth, maintainability, and
scalability. Primary objectives:

1. Fast, predictable feature delivery.
2. Predictable architecture.
3. Minimal technical debt.
4. Easy onboarding for future sessions (human or AI).
5. Deterministic business logic.
6. Efficient token / context usage.

Every new development session must start by reading and following this document.

---

# Development Principles

## Rule 1: Think Before Coding
Before implementing any feature: analyze the existing architecture, search for reusable
components / services / business logic, and avoid creating duplicates. **Always prefer extension
over replacement.**

## Rule 2: Preserve Architecture
Never rewrite working modules without a request, replace patterns without justification, reshuffle
folders arbitrarily, or introduce new frameworks on a whim. Every architectural change must state:
*why it's needed, the benefits, the risks, and the migration impact.*

## Rule 3: Component-Driven Development
UI is built from reusable components. Before creating a Button, Input, Modal, Card, Form, Loader,
Notification, Dialog, Badge, or Select — **search for an existing implementation. If it exists, use
it.** Do not create duplicates.

## Rule 4: Feature-Based Structure
Organize code by business domain, not by file kind:

```
/features
  /auth
  /<domain-a>
  /<domain-b>
/shared
  /ui
  /api
  /hooks
  /utils
  /types
```

Avoid dumping logic into generic `components/`, `pages/`, or `utils/` buckets.

## Rule 5: Business Logic Never Lives In UI
Components display data only. They must never contain calculation formulas, API logic, or database
logic. All calculations belong to services.

## Rule 6: Service Layer
All business logic lives in services (`<domain>Service`). The dependency direction is always:

```
UI → Service → Database / API        (never UI → Database)
```

## Rule 7: LLM Safety Rules
The LLM must **never invent** numerical or factual values — calculated metrics, statistics, money,
quantities. **All numbers come from deterministic calculations.** The LLM may only *explain,
summarize, personalize, or simplify* values that the deterministic layer produced.

## Rule 8: Type Safety
Always create interfaces and types; avoid `any`. Every API response is typed; every service has a
typed input and output.

## Rule 9: Error Handling
Every feature handles all four states: **loading, success, empty, error.** Never leave users with a
silent failure.

## Rule 10: Logging
Log important operations — authentication, onboarding, payments/subscriptions, core calculations,
API failures. Prefer structured logs.

## Rule 11: Security
Never expose API keys, secrets, or environment values; never hardcode credentials. Always use
environment variables, separated per environment.

## Rule 12: Stage and Production Separation
Maintain distinct **stage** and **production** environments — separate backend projects, API
endpoints, analytics, and configuration. Never deploy experimental work directly to production.

## Rule 13: Database Discipline
Before creating a collection / table / field, check the existing schema. Don't introduce synonyms
(`userName` / `username` / `name` / `fullName`) for the same meaning. Use consistent naming.

## Rule 14: Documentation First
Whenever architecture changes, update the docs in the same change. Minimum doc set:

* `ARCHITECTURE.md`
* `DATA_MODEL.md`
* `DEPLOYMENT.md`
* `<DOMAIN>_LOGIC.md` (one per locked/critical business-logic area)

Documentation must stay synchronized with the implementation.

## Rule 15: Open Source Before Custom Training
Prefer, in order: existing APIs → existing datasets → existing models. Only then consider
fine-tuning or custom training — and explain why the existing solutions are insufficient.

---

# Deterministic Business Logic (the pattern Rule 7 protects)

Most products have a small core of **deterministic logic** that must produce the same output every
time and must never be "improvised" by an LLM — pricing, scoring, eligibility, tax/VAT, unit
conversions, a domain formula. Treat that core as **locked**:

- Implement it as a **pure function** — no I/O, no framework, no network, no DB — so it is trivially
  unit-testable and can't regress silently.
- **Unit-test it directly**, including boundaries and invariants. It guards what gets written to
  production data.
- **Do not change a locked formula without an explicit request.** The LLM may present, explain, or
  personalize the result, but the numbers come only from this function.

*(Example shape: a `calculateTargets(input)` selector that takes typed user input and returns typed
outputs via a fixed formula with fixed coefficients — extracted, locked, and tested.)*

---

# Token / Context Optimization

At the start of every session:

1. Read this document.
2. Read the architecture documentation.
3. Summarize project state in **< 300 words**.
4. Identify only the affected modules.
5. Avoid scanning unrelated code.
6. Reuse existing code wherever possible.
7. Minimize generated code.
8. Modify existing files before creating new ones.

---

# Development Workflow

For every task:

1. Understand the request.
2. Analyze the existing implementation.
3. Identify reusable components.
4. Create an implementation plan.
5. Implement.
6. **Validate.** For any UI-affecting change this includes **self-verification in a real
   browser/device** — launch the app, walk the changed flow, screenshot it, and confirm the
   loading / empty / error / success states render. *A green build/test run is not sufficient for
   visual features.*
7. Update documentation.
8. Provide a final report.

---

# Required Final Report Format

After every completed task: **(1) Summary · (2) Changed files · (3) Architecture impact ·
(4) Risks · (5) Manual testing steps · (6) Future improvements.**

---

# Project Memory

At the end of every major task, update `PROJECT_CONTEXT.md` (≤1000 words): current architecture,
main services, data model, completed features, pending features, known issues, technical debt,
environment configuration. This file is the primary context source for the next session.

---

# Golden Rule

Do not optimize for speed. Optimize for **predictability, maintainability, scalability,
reusability, low technical debt, and long-term product growth.**
