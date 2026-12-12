# Stage contract — <STAGE NAME>

> Written before any code, by the lead. Agents read it and nothing else needs to be agreed in
> chat. See [DELIVERY_CYCLE.md](../methodology/DELIVERY_CYCLE.md), step 2.

- **Branch:** `<prefix>/<stage>` from `main`  ·  **Pull request:** one, opened by the lead
- **Date:** YYYY-MM-DD

## Goal
<One or two sentences: what exists after this stage that did not exist before.>

## Done means
- [ ] <a check someone can run, e.g. "`pytest tests/test_x.py` passes">
- [ ] <a behavior someone can observe, e.g. "the status command shows the last backup time">
- [ ] Docs updated: <which files>

## Fixed for the whole stage
Nobody changes these without going back to the lead.

| Interface | Definition |
|---|---|
| `<function / endpoint / table / file format>` | <signature, schema, or the exact meaning of each value> |

## Who owns what
No file appears twice.

| Agent | Model | Files | Task |
|---|---|---|---|
| lead | strong | `<contract files, shared modules>` | interfaces, joining, review |
| a | cheaper | `<paths>` | <task, fully specified> |
| b | strong | `<paths>` | <task that needs design> |

## Out of scope
- <what this stage deliberately does not do>

## Order
1. Lead fixes the interfaces and commits them.
2. Agents a and b work in parallel, each in its own worktree.
3. Lead joins, runs the full test suite and the linter, checks live what tests cannot see.
4. Review pass. Pull request. Worktrees and branches removed after merge.

## Owner gates in this stage
- <e.g. "migration on live data: needs the owner's word before running">
