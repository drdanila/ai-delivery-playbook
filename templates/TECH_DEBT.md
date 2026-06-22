# TECH_DEBT.md — <PROJECT>

> Living backlog of known shortcuts / nuances we may want to fix later.
> **Reviewed at the start of every session** (imported by `CLAUDE.md`). For each **Open** item,
> decide whether to address it now or defer — and **record the decision in its Log line with a
> date.** Close items when done; don't delete the history.

**Status legend:** `Open` · `Deferred` (decided not now) · `Done` (resolved)
**Priority:** `low` / `med` / `high`

---

### Entry template (copy for new debt)
```
### TD-NN: <short title>
- **What:** <the shortcut / nuance>
- **Why it's debt:** <cost / risk if left>
- **Trigger to address:** <the condition that should make us fix it>
- **Priority:** low | med | high
- **Status:** Open
- **Log:** YYYY-MM-DD created.
```

---

### TD-01: <example — no automated tests for the deterministic core>
- **What:** The locked business-logic function has no unit tests.
- **Why it's debt:** Deterministic logic can regress silently and corrupt production data.
- **Trigger to address:** Before changing the formula, or before adding non-trivial logic nearby.
  Start with the pure function — it's cheap to cover.
- **Priority:** med
- **Status:** Done
- **Log:** YYYY-MM-DD created. YYYY-MM-DD **deferred** — touched an adjacent area only; the core
  was unchanged, so left it. YYYY-MM-DD **closed** — extracted the logic as a pure function and
  added a unit suite (boundaries + invariants); wired it into CI as a merge gate.

### TD-02: <example — a still-open item, showing a defer decision>
- **What:** <the shortcut>
- **Why it's debt:** <cost / risk>
- **Trigger to address:** <condition>
- **Priority:** low
- **Status:** Open
- **Log:** YYYY-MM-DD created. YYYY-MM-DD **deferred** — no trigger yet (<reason>); revisit when
  <condition>.

---

> **The discipline, not the format, is the point:** every session walks the open items and writes
> down *address-now or defer, and why, with a date*. Debt is tracked and decided, never silently
> carried.
