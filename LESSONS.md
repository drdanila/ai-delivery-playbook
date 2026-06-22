# LESSONS.md

The hard-won, product-neutral lessons that motivate the rules in
[`methodology/AI_DEVELOPMENT_RULES.md`](methodology/AI_DEVELOPMENT_RULES.md). Each is written as
**Lesson → Why → How to apply.** Carrying a list like this *between* projects is the cheapest way
to stop relearning the same thing.

---

## 1. Extract deterministic logic as *pure* functions, early
- **Why:** Logic tangled with framework, DB, or network can't be unit-tested cheaply and regresses
  silently. The moment a calculation or a server-response normalizer is pulled out as a pure,
  I/O-free function, it becomes trivially testable.
- **How to apply:** Keep your core math / scoring / parsing in a package with **zero** framework or
  platform imports. It should run as plain unit tests — no device, no DB, no SDK.

## 2. Test the deterministic core — it guards real user data
- **Why:** A regression in the locked logic silently corrupts what's written to production.
- **How to apply:** Unit-test the pure core including boundaries and invariants, and make it a CI
  merge gate. Change that behavior **tests-first**.

## 3. Verify on the real target, not on a green build
- **Why:** Things compile and pass tests yet don't actually work in the UI / on the device. Some
  questions (does this notification even arrive? does this picker appear?) can *only* be answered on
  real hardware.
- **How to apply:** For any user-facing change, launch the real app and walk the flow before
  reporting done. Unit tests prove the logic; they prove nothing about the integration surface.

## 4. The LLM explains; it never invents numbers
- **Why:** An LLM asked for a figure will produce a plausible, wrong one. Users trust numbers.
- **How to apply:** Every metric comes from the deterministic layer. The model may summarize,
  personalize, or simplify — never originate — values.

## 5. Separate stage from production, always
- **Why:** Experiments leak into real users' data when environments share a backend.
- **How to apply:** Separate projects, endpoints, analytics, and config. PR → staging; main → prod.
  Never point experimental work at production.

## 6. Treat documentation as part of the change
- **Why:** Stale docs are worse than none — they actively mislead the next session.
- **How to apply:** Update `PROJECT_CONTEXT.md` and the relevant deep-dive doc *in the same change*
  that alters behavior. A ≤1000-word context file is the highest-leverage doc you maintain.

## 7. Track debt with dated decisions, not vibes
- **Why:** Untracked shortcuts become invisible risk; "we'll fix it later" without a record never
  happens.
- **How to apply:** Keep a living `TECH_DEBT.md`. Review it every session and write down
  *address-now or defer, and why, with a date* for each open item.

## 8. Reuse before you build
- **Why:** Duplicated buttons / services / utilities diverge over time and multiply maintenance.
- **How to apply:** Search the design system and service layer first. If it exists, use it. Prefer
  extension over replacement.

## 9. Keep secrets and identifiers out of the repo (and out of public docs)
- **Why:** Project ids, signing certs, key ids, and account/team ids are operational metadata that
  doesn't belong in public artifacts, even when they aren't "secret."
- **How to apply:** Environment variables / CI secret stores for values; **names only** in docs;
  back up signing keys outside the repo. When publishing anything, run a denylist grep first.

## 10. Carry lessons across projects on purpose
- **Why:** Each new project re-makes the last one's mistakes unless the conclusions travel.
- **How to apply:** Maintain a file exactly like this one. When you start a new project, read it
  before writing code.
