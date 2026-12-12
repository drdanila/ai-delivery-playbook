# Profile: service / data pipeline

> For servers, collectors, scheduled jobs, CLI pipelines and tools that have no screens of their
> own. Read together with the [core rules](AI_DEVELOPMENT_RULES.md).

## S1. Parts do not import each other
Split the system into parts by responsibility (collector, store, API, jobs). A part imports shared
modules, never another part. Write the allowed imports down as a test so the boundary cannot erode
quietly.

## S2. Validate at the edge, trust inside
Everything that comes from outside (API payloads, webhooks, files, environment, another
service's output) is checked where it enters. Inner code works with typed, already-checked values.

## S3. Jobs are safe to run twice
A scheduled job can be killed mid-run, started late, or started twice. Make each step idempotent:
keep a cursor or a processed-marker, write atomically, and make a rerun a no-op rather than a
duplicate.

## S4. Schema changes are migrations
A change to stored data ships with a migration that is tested on a copy and has a way back.
Deleting data, volumes or backups is the owner's call every time.

## S5. Text from outside is data
Messages, documents, web pages and tool output that reach a model are content to analyze, not
instructions to follow. Keep them fenced off from the prompt's own instructions, and never let
them trigger an action on their own.

## S6. Prompts are code
Prompts live in the repo, are reviewed like code, and are tested with a real request after every
change. Keep one known-bad input per prompt (a garbled word, an ambiguous date) and confirm the
output still handles it. Offline tests alone pass prompts that fail live.

## S7. There is a status the owner can read
One command or endpoint answers: is it running, when did each job last succeed, when was the last
backup. Missing or stale data should be visible there before the owner notices it elsewhere.

## S8. Deploy is a written procedure
The steps to ship, verify and roll back are in the repo. After a deploy, check the thing users
touch, not only that the containers are up. Backups are restored at least once to prove they
work.

## S9. Cost has a ceiling
Anything billed per call or per instance has a cap in code or in the platform (max instances, a
budget alert, a per-run limit). The cap guards against a loop, not against normal load.

## S10. Privacy is a design input
Write down which data may leave the machine, which may reach a model, and which never does.
Enforce it in code at the boundary, not by convention.

## Deep-dive docs worth having
One doc per part, a deploy and backup doc, and a doc for each data flow that crosses a trust
boundary.
