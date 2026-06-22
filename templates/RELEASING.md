# RELEASING.md — <PROJECT>

> The release runbook. The goal: releases are **boring and repeatable**. If a step needs a human
> decision or a credential, it's called out explicitly.

## Environments
| Env | Trigger | Target |
|---|---|---|
| **Staging** | open a PR | <staging project / URL> |
| **Production** | merge to `main` | <prod project / URL> |

## Versioning
- Semantic-ish `MAJOR.MINOR.PATCH`. Bump in `<single source of truth, e.g. package.json>`.
- Tag releases `v<X.Y.Z>`; the tag drives the release pipeline.

## Pre-release checklist
- [ ] `CHANGELOG.md` `[Unreleased]` renamed to `<version> — <date>`.
- [ ] Build + lint + tests green locally.
- [ ] UI-affecting changes self-verified in a real browser/device (Rule 6 of the workflow).
- [ ] Docs synced (`PROJECT_CONTEXT.md`, `TECH_DEBT.md`).
- [ ] Secrets/config present in the target environment (no hardcoded values).

## Release steps
1. Merge to `main` → CI deploys <prod>.
2. <If mobile> tag `v<X.Y.Z>` → CI builds & uploads to <store track(s)>.
3. Watch the pipeline to green; smoke-test the live target.
4. Move any newly-discovered issues into `TECH_DEBT.md`.

## Store / external release notes (if applicable)
- **<Store A>:** <track, signing, review notes>
- **<Store B>:** <track, signing, review notes>
- **Owner-only steps** (can't be scripted): <account agreements, app records, review submission…>

## Rollback
- Web: redeploy the previous green build / revert the merge.
- Mobile: halt the rollout / promote the previous build; keep N recent builds for headroom.

## Secrets & credentials (names only — never values here)
- List the **names** of the CI secrets/vars each step needs. Values live in the CI secret store.
- Back up signing keys/keystores + passwords **out of the repo** (loss can mean you can't update
  the app).
