# CLAUDE.md — <PROJECT> playbook

> **Read this at the start of every session.** It is auto-loaded into context.
> This file holds the **<PROJECT>-specific rules, practices, and features**. Generic methodology:
> [AI_DEVELOPMENT_RULES.md](docs/AI_DEVELOPMENT_RULES.md). Current state:
> [PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md). Debt backlog: imported at the bottom from
> [TECH_DEBT.md](docs/TECH_DEBT.md).

## Session-start checklist
1. Read this file and skim `PROJECT_CONTEXT.md` (current state).
2. **Review the tech-debt backlog** (imported below). For **each open item**, decide:
   - **Address now** if you're already touching that area, or it's cheap and reduces risk.
   - **Defer** otherwise — and record the decision + date in `TECH_DEBT.md`.
3. Only then start the task. After a major task, update `PROJECT_CONTEXT.md` and log any new debt.

## Project rules (<PROJECT>-specific)
- **Business logic lives in services only.** Screens/components display data — no formulas, no DB
  calls in UI. <list your services, e.g. authService, …Service>
- **<Locked logic> is LOCKED.** <Name the deterministic core — formula + constants — and where it
  lives as a pure function.> Do **not** change without an explicit request.
- **Reuse the design system** in `<path/to/shared/ui>`. Check the index before building any new
  primitive.
- **i18n is mandatory.** Every user-facing string goes through the dictionaries, in **all**
  supported languages. Default language: <lang>.
- **Auth flow is intentional.** <Describe the chosen flow; note what not to "simplify".>
- **Environment separation.** Never deploy experimental work to prod. <stage> → staging;
  merge to `main` → <prod>. Secrets only via env / CI secrets — never hardcoded.
- **Datastore discipline.** Collections/tables and ownership rules: <…>. Reuse field names from the
  typed interfaces; don't invent synonyms.
- **Backend.** <One-line description of the server + the model/services it calls.>
- **Keep docs in sync.** Update `PROJECT_CONTEXT.md` and `TECH_DEBT.md` when architecture or debt
  changes.

## Practices
- Think before coding: search for an existing component/service/util before adding one.
- Typed inputs/outputs; avoid `any`. Every feature handles loading / empty / error / success.
- **Self-verify visual features in a real browser/device before reporting done.**
- Log important operations (auth, onboarding, core calc, API failures).
- Final report after a major task: summary, changed files, architecture impact, risks, manual test
  steps, future improvements.
- **Record big developments in `CHANGELOG.md`** under **[Unreleased]**; rename to a version + date
  when the work merges.

## Features (today)
- <bullet list of shipped, user-facing features>

Full detail: [PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md).

---

## Tech-debt backlog (review every session — see step 2)
@docs/TECH_DEBT.md
