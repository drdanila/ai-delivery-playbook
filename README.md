# AI Delivery Playbook

A small, opinionated **operating system for shipping software with AI assistance** — the set of
docs and conventions I drop into every project so that work stays predictable, low-drift, and easy
for the *next* session (human or AI) to pick up.

It's not a framework and there's nothing to install. It's a handful of Markdown files that answer,
for any project, four questions an AI coding session (or a new teammate) needs answered *before*
touching code:

1. **What are the rules here?** → [`methodology/AI_DEVELOPMENT_RULES.md`](methodology/AI_DEVELOPMENT_RULES.md)
2. **What's the current state?** → [`templates/PROJECT_CONTEXT.md`](templates/PROJECT_CONTEXT.md)
3. **What shortcuts do we already know about?** → [`templates/TECH_DEBT.md`](templates/TECH_DEBT.md)
4. **How do we release?** → [`templates/RELEASING.md`](templates/RELEASING.md)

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
CLAUDE.md  ──(auto-loaded each session)──►  AI_DEVELOPMENT_RULES.md   (how we build)
   │                                         PROJECT_CONTEXT.md        (≤1000-word current state)
   │                                         TECH_DEBT.md              (living, dated backlog)
   └──────────────────────────────────────► RELEASING.md / CHANGELOG  (how we ship)
```

- **`CLAUDE.md`** is the session entry point — project-specific rules + a session checklist, and it
  *imports* the debt backlog so every session reviews it.
- **`AI_DEVELOPMENT_RULES.md`** is the generic, product-agnostic methodology (reuse over rewrite,
  business logic out of the UI, deterministic logic stays deterministic, docs-first…).
- **`PROJECT_CONTEXT.md`** is the ≤1000-word "what is this and where is it now" — the primary
  context source for the next session.
- **`TECH_DEBT.md`** is a living backlog where each item carries a **dated decision log** —
  *addressed now* or *deferred, and why*. Reviewed at the start of every session.
- **`RELEASING.md` / `CHANGELOG.md`** make releases boring and repeatable.

## Use it

Copy the files from [`templates/`](templates/) into a new repo, fill in the blanks, and point your
AI assistant's auto-loaded instructions file at them. Start every session by reading the rules, the
context, and the debt — then make the smallest correct change and update the docs.

## Lessons

The hard-won, product-neutral lessons that motivate these rules are in
[`LESSONS.md`](LESSONS.md) — written as **Lesson → Why → How to apply.**

---

*Author: Daniel Drynov — Technical Delivery / Project Manager. Genericized from my own project
playbooks; all product-specific detail and infrastructure identifiers removed.*  ·  MIT licensed.
