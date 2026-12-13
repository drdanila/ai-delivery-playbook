# PROJECT_CONTEXT.md — <PROJECT>

> **The ≤1000-word "what is this and where is it now."** The primary context source for the next
> session. Keep it current: update at the end of every major task. Link out to deep-dive docs
> rather than growing this file.

## What it is
<2–3 sentences: the product, who it's for, the core value.>

## Architecture (current)
- **Frontend:** <stack — framework, language, build tool, platform(s)>
- **Backend:** <stack — runtime, host, key endpoints>
- **Data / auth:** <datastore, auth provider, hosting>
- **Topology:** <`UI → Service → Data/API` for an app; the parts and what flows between them for a
  service>. Deep dive: `ARCHITECTURE.md`.

## Main services
| Service | Responsibility |
|---|---|
| `<x>Service` | <what it owns> |
| `<y>Service` | <what it owns> |

## Data model
<Collections/tables + ownership rules, or link to `DATA_MODEL.md`.>

## Locked / deterministic logic
<Name the pure-function core(s) and where they live + that they're unit-tested. Link
`<DOMAIN>_LOGIC.md`.>

## Completed features
- <…>

## Pending / next
- <…>

## In flight
<Open branches and pull requests, and what each is waiting for. Remove lines as they merge.>

## Known issues & technical debt
<1–3 lines + pointer to `TECH_DEBT.md` for the full backlog.>

## Environments & config
- **Staging:** <project / URL>  ·  **Production:** <project / URL>
- **Secrets:** via env / CI secrets only. **CI/CD:** <pipeline — PR→staging, main→prod>.

---
*Deep-dive docs: `ARCHITECTURE.md` · `DATA_MODEL.md` · `DEPLOYMENT.md` · `<DOMAIN>_LOGIC.md`.*
