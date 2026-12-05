# Specialty Modules — Dental (`NewDental`) & Operation Theatre (`OR`)

## Don't repeat (past corrections — always read this section)

- (none yet)

## Dental (`NewDental` schema, `03-dental.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Runtime & data:** `Dental.Service` runs on **ASP.NET Core 2.2** (end-of-life, EF Core 2.2, schema `NewDental`, 24 tables; `ProcedureTransactionManagerFactory` ~3,423–3,784 lines). `.NET 10` branch not merged. Health: Red (`2/5`).
- **Integrations & DTC:** 9–10 DTC scopes (60-min timeout via `UI.Utilities` `DTCCoordinatorController` static in-memory dictionary) spanning CPOE (`Create/Edit/DiscontinueDentalOrder`, state changes), VM (charges), Billing (`PriceInquiry`), Patient Problems, and inbound NPHIES approval status; fires NPHIES auto-approval & ADT A08 post-commit via `Task.Run`. Temporal orchestrator (.NET 10) built for Add/Edit/Perform/Complete (not live; planned pilot at JDC).
- **KSA vs Egypt:** KSA uses FDI tooth numbering, child-chart age 11, treatment plans (SNB), diagnosis+chief-complaint required (AHJ), NPHIES A08/auto-approval. Egypt uses Palmer numbering, child-chart age 12, no NPHIES/treatment plans.
- **Known live risks:** X-rays served as static files without auth; clinical rules R15–R17 in browser only; "View chart" writes to DB if numbering setting changes; procedures tab calls VM on every load (p90 >= 4 s); open procedures pile up (15.8k Pending > 30d at AHJ; auto-complete job loads whole table unfiltered); Undo Perform unaudited; cannot load REP/SDL on .NET Core 2.2.

## Operation Theatre (`OR` schema, `09-operation-theatre.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Runtime & data:** `OR.Services` runs on **.NET Framework** (Web API 2 + OData, 5 controllers, EF6, schema `OR`, 36 entities, ~68 migrations). Temporal orchestrator (`SaveReservation`, `SaveFinal`, cancel) exists on `origin/dev` (testing only, 0 pipeline tests). Health: Red (`2/5`).
- **Integrations & DTC:** Enlists in DTC with CPOE (`Create/Edit/CancelOROrder`), VM (`AddEditOperationReservation` at Ended/Closed/Cancelled), and Nurse Portal (`SetORReservationsStatus` — NP transaction flows into OR); calls HR, PMGT/Odoo, Billing, Supply Chain; subscribes to `OR_MPI_PatientMerged`; read by NPHIES Clinical Gateway (`GetOperativeNoteData`).
- **KSA vs Egypt:** KSA (AHJ) runs the **new OR cycle** (detailed nurse steps, Edit Mode drafts, overlap check on new bookings, NPHIES Operative Note) with low usage; **Egypt** (AMH/ANC) runs the **old OR cycle** (`oldORConfig`, Start/End/Close only, no Edit Mode drafts) with heavy after-the-fact logging (78% AMH / 50% ANC entered after surgery ends).
- **Known live risks:** Theatre room double-booking (no server overlap check in Egypt, race condition on KSA new booking, skipped on edits — 164 overlapping active bookings in Egypt); Edit Mode drafts are shared globally (Discard wipes all users' drafts); failures return HTTP 200 with short codes; `byte[] ==` concurrency bug; 4 KSA sites missing `CallVisitManagement` config.
