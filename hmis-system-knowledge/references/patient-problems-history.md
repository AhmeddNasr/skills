# Patient Problems (`PatPrlm`), Medical History & Allergy (`MedHistory`/`Allergy`) & Screening (`Screening`)

## Don't repeat (past corrections — always read this section)

- (none yet)

## Patient Problems (`PatPrlm` schema, `10-patient-problems.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Runtime & data:** `PatientProblems.Service` runs on **ASP.NET Core 2.2** (end-of-life, EF Core 2.2, schema `PatPrlm`, plus reads `ICD10` DB via `Legacy.Base.ICD`). Main tables: `ProblemCard` (715k AHJ / 2.15M AMH), `ProblemCardDetail`, `ChiefComplaint`, `SignsAndSymptoms`, `PhyscianDiagnoses`, `MorphologyFlaggedDiseases`. `.NET 10` branch (`net10.0-windows`) not merged. Health: Red (`2.2/5`).
- **Integrations & DTC:** Calls VM (`AddEditVisitDiagnosis`, `DeleteVisitDiagnosis`) inside 10-min `TransactionScope`, fires NPHIES `VM_SendNphiesAdtA08` post-commit (`Task.Run`), and calls MPI `UpdatePatientMaritalStatus` on maternity diagnosis (**MPI does not enlist**, so rollback leaves marital status changed). Subscribes to `PatientProblems_PatientMerged` (skips `SignsAndSymptoms`). Temporal orchestrator (`AddProblemCardWorkflow`, `PatientProblemSagaWorkflow`) built on `dev` with 26 tests, not live.
- **KSA vs Egypt & known risks:** KSA expects ICD-10-AM, morphology search on, heavy Signs & Symptoms, high deletion rate (9.5%/90d at AHJ, 235 live diagnoses missing VM copy in 30d). Egypt uses ICD-10 WHO, 0 VM drift. Browser-only edit/delete restrictions (R13–R15); cash-only diagnosis check trusts caller-sent `FinancialTypeID`; delete returns `Success` when nothing deleted; weak DRG coding detail (`Final` rarely used, no onset flag).

## Medical History & Allergy (`MedHistory` / `Allergy` schemas, `11-medical-history-allergy.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Runtime & data:** Two separate services (`MedicalHistory.Service`: 5 controllers, 21 endpoints; `Allergy.Service`: 5 controllers, 15 endpoints incl. 4 OData). `.NET 10` upgrade exists on a branch for MedicalHistory (not live). Health: Amber (`2/5`).
- **Integrations & DTC:** `SetPatientMedicalHistory` opens a `TransactionScope` calling MPI (`UpdatePatientMaritalStatus`) and Patient Problems (`DeletePatientProblemCardScreening`, `AddCards`) — neither properly rolls back on failure. Allergy is called by Nurse Portal & VM for dispense/service allergy checks, calls Product Management for brand→generic lookup, and pushes NPHIES ADT A08 to VM via fire-and-forget `Task.Run`. Temporal orchestrator is not ready/live.
- **Known live risks:** On DB error, allergy reads silently return "no allergies" (affects banners, MPI full banner, NPHIES discharge summary); "own allergies only" enforced only in browser; patient merge loses medical history; history is overwrite-only (no past-version UI); Egypt runs older schema (no SNOMED column or profile log table); health data leaks to logs and browser console (`debugger` statements).

## Screening (`Screening` schema, `13-screening.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Runtime & data:** `Screening.Service` runs on **.NET 7** (4 controllers, EF Core, schema `Screening`, 26 tables, `Screening.Disease` has 195 3-char ICD-10 rows). `.NET 10` (`net10.0-windows`) on `dev-revamp` under test. Health: Amber (`2/5`).
- **Usage & integrations:** Almost unused as a standalone tab (17 questionnaires ever across 4 of 7 hospitals); NPHIES Clinical Gateway calls it (`26–230` req/day) for admission medications on discharge summary. Live `SavePatientQuestionnaire` opens a **60-min nested DTC** across 5 services (Medical History, Patient Problems, Allergy, MPI, Screening). Temporal `SaveMedicalHistorySagaWorkflow` built on `ORC@dev`, not wired.
- **Known live risks:** Very slow cold loads (15 s AMH, up to 100 s p99 KSA); errors hidden ("Something went wrong", no log); delete permissions browser-only and deleting a questionnaire does not undo pushed allergies/diagnoses; diagnosis list is 3-char ICD-10 (not ICD-10-AM/SDL).
