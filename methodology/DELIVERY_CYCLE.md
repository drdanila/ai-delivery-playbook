# DELIVERY_CYCLE.md

> How a task goes from a request to a merged, cleaned-up change. Six steps. The short form fits in
> a dozen lines and belongs in the always-loaded instructions file; this is the long form to open
> when planning a stage or setting up a new project.

```
Start → Plan → Build → Verify → Close
                 ▲                 │
                 └── owner gates ──┘   (merge, deploy, delete: only on the owner's word)
```

## When the full cycle applies

A one-line fix or a question does not need a contract and three agents. Use the cycle for anything
that touches three or more files, adds behavior, changes stored data, or will be split between
agents. Below that threshold keep steps 1, 4 and 5 and skip the rest.

## 1. Start

- Read `PROJECT_CONTEXT.md` and `TECH_DEBT.md`.
- For each open debt item the task touches, decide: fix it now or leave it. Write the decision
  into the item's log line with the date. Items the task does not touch are left alone.
- Run the tests and the linter once before changing anything, so a red result later is known to
  be yours.

## 2. Plan

**One stage is one branch and one pull request.** A stage is a piece of work that can be reviewed
and merged on its own. If the plan needs several, order them and say which can run in parallel.

For a stage with more than one agent, write the **stage contract** before any code
([template](../templates/STAGE_CONTRACT.md)):

- the goal and what "done" means, as checks someone can run;
- the interfaces that are fixed for the whole stage: function signatures, schemas, file formats,
  the meaning of shared values;
- which files each agent owns. No file has two owners;
- what is out of scope.

Fixing the interfaces first is a sequential step done by one agent with the strongest model. The
fan-out starts only after it. Skipping this is how two agents end up with signatures that match
and meanings that do not.

## 3. Build

- **Each writing agent gets its own worktree**, cut from the stage branch. Two agents in one
  checkout will sweep each other's uncommitted edits into their commits.
- **Agents edit only the files the contract gives them.** A needed change in someone else's file
  goes back to the lead as a request, not into the diff.
- **Match the model to the work.** Mechanical or fully specified work (moving code without logic
  changes, lint fixes, test splits, strings, CI config) goes to a cheaper model. Design, schema
  and migrations, concurrency, auth, anything that can lose data, and all review go to the
  strongest one. If the cheaper model fails the same task twice, rerun that task on the stronger
  one instead of a third attempt.
- Do not launch everything with one command and walk away. Read what comes back between rounds and
  decide the next step.
- Plan time for the seams. After a fan-out the work is in joining the pieces, and that is where
  the real mismatches show up.

## 4. Verify

- Tests and linter green, the same commands CI runs.
- **A report is not proof.** When an agent says "done", read the diff, check `git status` and
  `git log`, and run the tests yourself. Red tests or uncommitted work mean not done.
- **Check live what tests cannot see.** A screen, a notification, a deployed endpoint, a prompt:
  exercise the real thing once. See U5 in the [UI profile](PROFILE_UI_APP.md) and S6 in the
  [service profile](PROFILE_SERVICE.md).
- Review with a second pass that is told to find problems, not to confirm. Give it the code, not
  your conclusion.
- Say plainly what was not verified.

## 5. Close

- Docs in the same pull request: `PROJECT_CONTEXT.md` for changed state, `TECH_DEBT.md` for new or
  closed debt, the part's own doc for new behavior. When stages run in parallel, append new lines
  at the end of a section so the merges do not collide.
- Open the pull request. The description says what changed, how it was checked, and what the
  reviewer should look at first.
- **After the merge, remove the stage's worktrees and branches.** Worktrees carry their own
  dependency folders and build output, and a few dozen forgotten ones take tens of gigabytes.
  Turn on "delete branch on merge" in the host so remote branches clean themselves.

## 6. Owner gates

Some actions wait for the owner's explicit word, each time:

- merging to the main branch;
- deploying, and any command on a server;
- deleting data, volumes, backups, branches with unmerged work, repositories;
- rewriting published history;
- anything that spends money or sends a message on the owner's behalf.

Approval for one action does not carry over to the next. An agent that hits a gate stops, says
what it would do and why, and waits.

## Hygiene that keeps the cycle cheap

- Group dependency-update pull requests per ecosystem, or they pile up faster than they get read.
- Keep the always-loaded instructions file short. Every line there is paid for in every session.
- Remove tools, hooks and agent definitions nobody uses. Unused automation still loads, still
  prints, and still costs context.
- Prompts, agent configs and scheduled-task definitions live in git. Anything kept only in an
  app's settings folder is lost the day the app changes.
