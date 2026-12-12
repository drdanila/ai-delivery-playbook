# Profile: UI app

> For web and mobile apps with screens. Read together with the
> [core rules](AI_DEVELOPMENT_RULES.md).

## U1. Build screens from shared components
Before creating a Button, Input, Modal, Card, Form, Loader, Notification, Dialog, Badge or Select,
search the design system. If it exists, use it.

## U2. Organize by business domain
```
/features
  /auth
  /<domain-a>
  /<domain-b>
/shared
  /ui
  /api
  /hooks
  /utils
  /types
```
Avoid generic `components/`, `pages/` and `utils/` buckets that collect unrelated code.

## U3. No business logic in the UI
Components display data. Formulas, API calls and database access live in services.

```
UI → Service → Database / API        (never UI → Database)
```

## U4. Four states for every screen
Loading, success, empty, error. Each one is designed and reachable.

## U5. Verify on the real target
For any change a user can see, launch the app in a browser or on a device, walk the changed flow,
and check all four states. A green build proves the logic compiles. It says nothing about whether
the picker opens or the notification arrives.

## U6. Every user-facing string goes through i18n
In all supported languages, in the same change.

## U7. Log what matters
Authentication, onboarding, payments and subscriptions, core calculations, API failures.
Structured logs where the platform allows.

## U8. Stage and production are separate projects
Separate backend projects, endpoints, analytics and config. Pull requests deploy to staging, the
main branch to production.

## Deep-dive docs worth having
`ARCHITECTURE.md`, `DATA_MODEL.md`, `DEPLOYMENT.md`, and one `<DOMAIN>_LOGIC.md` per locked
business-logic area.
