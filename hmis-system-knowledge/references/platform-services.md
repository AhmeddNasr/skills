# Platform & Shared Services (`MedStp`, `MPI`, `NS`, `MobileGateway`, `Security`, `HR`)

## Don't repeat (past corrections — always read this section)

- (none yet)

## Medical Setup (`MedStp` schema, `14-medical-setup.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Runtime & data:** `MS.Services` runs on **.NET Framework** (Web API 2 + OData, 11 controllers, EF6 `HCMS_MS_Entities`, schema `MedStp`, 13 tables, 23 migrations). Angular revamp (`HMIS.UI.MedicalSetup`) covers physicians list/create/edit only. Health: Red (`2/5`).
- **Integrations & DTC:** Publishes `MS_UpdatePhysicianModel` / `MS_DeactivatedDeletedPhysician` (RabbitMQ to OutPatient; **new doctors are not announced**). Read by CPOE, LabRad, PHD, NPHIES Gateway, SSRS reports. Since Nov 2026 (PBI `56349`), doctor creation opens a **DTC scope** (`NewHRTransactionScope`) calling HR to stamp `PhysicianID` — an HR outage blocks doctor registration.
- **Known live risks:** `PhysicianDummyOData` returns all hospitals' doctors without login; edits to licence number and Health ID are silently lost on update; duplicate NPHIES practitioner codes in live data (54 groups at AHJ); specialties cannot be removed on edit; no admin screens for specialties/grades/settings; `IsExternal` flag is meaningless (1,249/1,283 at AHJ).

## Master Patient Index (`MPI` schema, `15-master-patient-index.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Runtime & data:** `MPI.Service` + `YaqeenIntegration.Service` run on **.NET Framework 4.5.1/4.6.1** (26 active controllers, EF6, schema `MPI`, 183 migrations, Hangfire, Lucene quick search). Health: Red (`1.5/5` — ANC server-error rate prioritized in W0).
- **Integrations & DTC:** Publishes `MPI_PatientAdded` (Finance), `MPI_PatientUpdated` (VM, OutPatient, Finance), `MPI_PatientMerged` (15 subscribers). Participates in CPOE death-discharge DTC (`SetPatientDeathDateTime`) and Blood Bank blood-group updates (response ignored). `dev` PR `6325` adds a message outbox (not live); Lucene index still updates post-commit outside transaction.
- **KSA specifics:** Elm Yaqeen identity verification (avg 1.5 s, p99 6–10.5 s; can return fixed sample fallback data if `EnableDataFallback=true` and can mask parse failures as success); NHIC Health ID lookup; KSA newborn MRN ID type (`ID = 10`, valid <= 30 days, value = patient code).

## Notification Centre (`NS` schema, `16-notification.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Runtime & data:** `NS.Service` (`BONotificationService`) runs on **ASP.NET Core 2.2** (end-of-life, EF Core, schema `NS`, WebSocket live push + REST/OData; does **not** send email, SMS, or mobile push). `NS.Notification` has 13.3M rows / 6.3 GB at AHJ with PK index only. Switched on at all KSA sites + ANC; **off at AMH since Mar 2024**. Health: Red (`1.5/5`).
- **Integrations & DTC:** Called by CPOE, LabRad, VM, Billing (and QMS) via Service Locator. Does **not** join caller DTC (filter commented out), yet callers invoke it inside open `TransactionScope` → causes ghost alerts (caller rolls back), lost alerts (callers ignore validation/errors), or blocking alerts (discharge push re-throws and rolls back nurse confirmation).
- **Known live risks:** Severe alert fatigue at AHJ (7.31M rows/90d, 99.7% Clinical Discharge high alerts = ~1,290 rows/patient, 99.98% unread; 186/301 panic alerts unread); High Alerts cannot be cleared from bell ("99+" badge permanently); no acknowledgement or escalation; 30-char title limit rejects real messages; ANC inbox cap = 15 hides newest items; 13 app-pool stalls/30d at AHJ (ticket call 5–8 min).

## Mobile Gateway (`18-mobile-gateway.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Runtime & data:** `MobileGateway.Service` runs on **.NET 8** (10 controllers, `Service → DataRouting → DataFlow`, 0 test projects). Owns **no business data/tables** (only reads `SerLoc.*` and `Security.*` in `HCMS`). Health: Red (`2/5`).
- **Integrations & risks:** Connects patient app & booking platform to VM, MPI, Billing, CPOE, Clinical Sheet, and OutPatient; VM calls Gateway for Loyalty Points & service approvals. Loyalty calls run fire-and-forget without awaiting delivery (and before Finance confirms payment in VM); SQL/OAuth credentials committed in source.

## Security (`Security` schema, `19-security.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Runtime & data:** `HMIS.Security.sln` runs on **.NET Framework 4.5** (Web API 2 + OData, 20–22 controllers, EF6, schema `Security`, 36 DbSets, **3,408+ migrations**). Connects to Active Directory (`ANDALUSIA` / `andalusia.loc` via LDAP), Medical Setup, and HR. Health: Red (`1.5/5`).
- **Auth model & risks:** Issues signed JWTs; ~18 HMIS services validate tokens themselves using the shared signing key and query `Security.*` permission views directly in `HCMS`. PIN checks sent in query string over HTTP; signing/deployment credentials committed in source; web/mobile/service auth apply inconsistent controls; account lock, PIN protection, and server-side permission checks need hardening.

## HR (`HR` schema, `20-hr.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Runtime & data:** `HMIS.HR.sln` runs on **.NET Framework 4.5** (Web API 2 + OData, EF6, schema `HR`; unmerged `.NET 10` branch exists). Syncs from external HR DBs via **SQL Server linked servers** (`HR.Server`, `HR.*Temp` staging tables, sync stored procs). Health: Red (`2/5`).
- **Integrations & risks:** Read by Medical Setup, LabRad, Nurse Portal, VM, Security, Finance (direct SQL MERGE), and NPHIES banner (employee national ID when user has no physician record). Called inside Medical Setup's new physician-creation DTC (`AddPhysicianIDToEmployee`). Five inconsistent active/termination eligibility predicates exist across `EmployeeFactory`/`Repository`/`Manager`; sync freshness concerns at SNB/SRI.
