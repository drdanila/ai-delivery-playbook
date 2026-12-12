# AI Delivery Playbook

A small, opinionated **operating system for shipping software with AI assistance** — the set of
docs and conventions I drop into every project so that work stays predictable, low-drift, and easy
for the *next* session (human or AI) to pick up.

It's not a framework and there's nothing to install. It's a handful of Markdown files that answer,
for any project, five questions an AI coding session (or a new teammate) needs answered *before*
touching code:

1. **What are the rules here?** → [`methodology/AI_DEVELOPMENT_RULES.md`](methodology/AI_DEVELOPMENT_RULES.md)
   plus one profile: [UI app](methodology/PROFILE_UI_APP.md) or
   [service / data pipeline](methodology/PROFILE_SERVICE.md)
2. **How does a task get done?** → [`methodology/DELIVERY_CYCLE.md`](methodology/DELIVERY_CYCLE.md)
3. **What's the current state?** → [`templates/PROJECT_CONTEXT.md`](templates/PROJECT_CONTEXT.md)
4. **What shortcuts do we already know about?** → [`templates/TECH_DEBT.md`](templates/TECH_DEBT.md)
5. **How do we release?** → [`templates/RELEASING.md`](templates/RELEASING.md)

## Why this exists

AI coding agents are fast but **stateless** — every session starts cold and will happily re-derive
context, duplicate a component, or "simplify" a locked formula if nothing tells it not to. The cost
of that drift is real: rework, regressions, and silently corrupted data.

This playbook is the antidote. One auto-loaded entry file points at a few living documents, so a
session reliably starts by reading *the rules*, *the current state*, and *the known debt* — then
does the smallest correct change and updates the docs on the way out. I've used it across a
portfolio of shipped products (a cross-platform AI consumer app on the App Store + Google Play, an
on-device Android utility on Play) and it's the reason a solo, AI-assisted workflow can still hold
a low-debt, releasable codebase.

## How the pieces connect

```
CLAUDE.md  ──(auto-loaded each session)──►  AI_DEVELOPMENT_RULES.md   (core rules, any stack)
   │                                         PROFILE_*.md              (rules for this kind of project)
   │                                         DELIVERY_CYCLE.md         (start, plan, build, verify, close)
   │                                         PROJECT_CONTEXT.md        (≤1000-word current state)
   │                                         TECH_DEBT.md              (living, dated backlog)
   └──────────────────────────────────────► RELEASING.md / CHANGELOG  (how we ship)
```

- **`CLAUDE.md`** is the session entry point — project-specific rules + a session checklist, and it
  *imports* the debt backlog so every session reviews it.
- **`AI_DEVELOPMENT_RULES.md`** is the core: eleven rules that hold on any stack (reuse over
  rewrite, deterministic logic stays deterministic, the model explains and never invents, docs
  change with the code). Two **profiles** add the rules that only fit one kind of project, so a
  backend session does not read about buttons.
- **`DELIVERY_CYCLE.md`** is how a task moves: one stage, one branch, one pull request; a
  [stage contract](templates/STAGE_CONTRACT.md) before several agents start; a worktree per
  writing agent; verification that does not take a report on trust; cleanup after the merge; and
  the actions that always wait for the owner.
- **`PROJECT_CONTEXT.md`** is the ≤1000-word "what is this and where is it now" — the primary
  context source for the next session.
- **`TECH_DEBT.md`** is a living backlog where each item carries a **dated decision log** —
  *addressed now* or *deferred, and why*. Reviewed at the start of every session.
- **`RELEASING.md` / `CHANGELOG.md`** make releases boring and repeatable.

## Use it

Copy the files from [`templates/`](templates/) into a new repo, fill in the blanks, name the
profile in `CLAUDE.md`, and point your AI assistant's auto-loaded instructions file at them.

Put the short form of the delivery cycle (six lines, see the top of
[`DELIVERY_CYCLE.md`](methodology/DELIVERY_CYCLE.md)) into the instructions that load in every
session. The first version of this playbook asked each session to "read the rules first", and in
practice the rules were not read. What is not loaded is not followed.

## Lessons

The hard-won, product-neutral lessons that motivate these rules are in
[`LESSONS.md`](LESSONS.md) — written as **Lesson → Why → How to apply.**

---

*Author: Daniel Drynov — Technical Delivery / Project Manager. Genericized from my own project
playbooks; all product-specific detail and infrastructure identifiers removed.*  ·  MIT licensed.
