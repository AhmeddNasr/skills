# Front-End Platforms — Legacy (`Medical` / `BackOffice`) & New Angular Shell (`HMIS.UI.*`)

## Don't repeat (past corrections — always read this section)

- (none yet)

## Current Front-End Platform (`23-current-front-end.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Technology:** Two live browser apps — **`HMIS.UI.Medical.Migrated`** (AngularJS 1.3.11 on .NET Framework 4.5/4.5.2) and **`HMIS.UI.BackOffice.Migrated`** (Vue 2.6.11, Vue Router 3.1.5, Vuex 3.1.2, Node 10.21.0 CI). Both are out of upstream support. Health: Red (`2/5`).
- **Architecture & integrations:** Browser calls clinical REST/OData APIs using `UI.Utilities` `ServerMapping` for service URLs; BackOffice embeds legacy screens via cross-frame session/menu serialization; Medical handles NPHIES clinical portal SSO handoff and Clinical Notes SSE streaming.
- **Known live risks:** Passwords passed in login URLs; browser session exchange gaps; banner depends on multiple sequential service requests (slow downstream delays allergy/diagnosis display); separate order-entry paths interpret rejection statuses differently; clinical decision logic embedded directly in UI JavaScript.

## New Front-End Platform (`24-new-front-end-platform.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Technology:** **`HMIS.UI.shell`** (Angular 21) loads domain micro-frontends ("remotes": Billing, CPG, LabRad, Physician Portal, Nurse Portal, eMAR, CPOE, Medical Setup, Milk Bank, etc.) via **Module Federation**, sharing `@hmis-nxt` packages (`auth`, `core`, `UI`) plus a standalone Developer Guide. Health: Red for go-live readiness (`2.8/5` — not live in production).
- **Integrations & data:** Calls Security (login/language), `UI.Utilities` (runtime config/service discovery), Supply Chain (`IsSaudiEntity` flag), and domain APIs directly via `api-gateway.service.ts`. Owns no database or backend logic; REP/SDL rules must stay in backend services.
- **Known go-live blockers:** Sign-in request still places credentials in URL; shared auth attaches tokens without destination boundary; mixed Angular versions across remotes (shell Angular 21 vs Billing/NursePortal/eMAR Angular 22); uneven remote readiness (e.g. Dental checkout has README only, Milk Bank missing shell router entry); browser load timings and hospital-level parity unverified.
