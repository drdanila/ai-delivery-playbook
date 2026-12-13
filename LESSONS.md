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

## 11. A sub-agent's "done" is a claim, not a result
- **Why:** A side session reported a task finished while two tests were red, and another was still
  committing in the same checkout. The report read fine. The repository disagreed.
- **How to apply:** Before passing "done" on, read the diff, check `git status` and `git log`, and
  run the tests yourself. Red tests or uncommitted work mean not done.

## 12. One checkout, one writer
- **Why:** Two sessions edited the same file in a shared working tree. `git add <file>` took the
  whole file, so one commit carried the other session's unfinished change. Nothing was lost, but
  the history was wrong and the main branch was briefly inconsistent.
- **How to apply:** Give every writing agent its own worktree. If a checkout must be shared, diff
  each file right before committing and stage only what is yours.

## 13. Fix the interfaces before the fan-out
- **Why:** Parallel agents produced modules whose signatures matched and whose meanings did not:
  a different vocabulary for alert levels, a different idea of who owns the shared cursor.
- **How to apply:** One agent defines the contracts first (domain types, storage, interfaces) and
  nobody edits them afterwards. Then fan out. Budget time for joining the pieces.

## 14. Clean up after the merge, or pay for it later
- **Why:** Thirty worktrees from merged branches sat on disk for weeks, each with its own
  dependencies and build output. Together they took 25 GB, most of the project folder.
- **How to apply:** Removing the worktree and the branch is the last step of a stage, not an
  optional one. Turn on "delete branch on merge" on the host.

## 15. Test a prompt with a live request
- **Why:** Two prompt bugs passed offline tests and failed on the first real input. The model
  could not count weekdays (asked on a Saturday for "Monday", it returned Tuesday), and a merged
  "correct and classify" prompt silently stopped correcting.
- **How to apply:** After every prompt change, send a real request with a known-bad input and read
  the output. Give the model a ready answer to pick from (a calendar for the week) instead of
  asking it to compute one.

## 16. Automation nobody uses still costs
- **Why:** An agent framework installed "just in case" ran a hook on every tool call and loaded
  about a hundred agent definitions and as many commands into every session. Its output was noise,
  and the real work never used it.
- **How to apply:** Review the always-loaded surface every few months: instructions, hooks, agent
  and command definitions, connected tools. Remove what the last month of work did not touch.

## 17. What lives only in an app's settings will be lost
- **Why:** The prompts of four scheduled routines existed only in an application folder. When the
  project was shut down the folder was empty and the text could not be recovered.
- **How to apply:** Prompts, agent configs and schedules go in the repository, next to the code
  they drive.

## 18. Check what the agent settings really do
- **Why:** Three settings behaved differently from what their names suggest. In auto mode a
  sub-agent's `permissionMode` is ignored, so the "read-only" reviewer was read-only by its prompt
  alone. A sub-agent's worktree was cut from the default branch, not from the stage branch, so it
  could not see contracts committed there. New worktrees started without the gitignored env files.
- **How to apply:** Commit the contracts before the fan-out and set `worktree.baseRef` to `head`.
  List the env files in `.worktreeinclude`. Restrict a sub-agent through its `tools` list and deny
  rules, not through its mode. `ask` rules prompt in every mode: keep them for owner gates only.
