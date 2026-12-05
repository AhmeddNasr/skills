# Clinical Documentation — Clinical Sheet (`CS`) & Clinical Notes / Voice Dictation (`CN`)

## Don't repeat (past corrections — always read this section)

- (none yet)

## Clinical Sheet (`CS` schema, `04-clinical-sheet.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Runtime & data:** `HMIS.ClinicalSheet.sln` runs on **.NET Framework 4.5.1** (Web API 2 + OData, 9 controllers, EF6 `HCMS_ClinicalSheet_Entities`, 27 migrations; schema `CS`: `Form`, `Category`, `FormVisitClassification`, `UserFavoriteForm`, `PatientClinicalSheet`, `PatientClinicalSheetSignLog`, `ConfigurationSheet`, `SLKP_*`, view `VWPSGetClinicalSheetsPerVisit`). Health: Red (`2/5`).
- **Volume & storage:** ~263,700 sheets signed in 90 days across 7 hospitals (94% at ANC/AHJ/AMH). `CS.PatientClinicalSheet` is ~145 GB at AHJ (510k rows, avg 260 KB HTML + 337 KB JSON) and ~64 GB at AMH (423k rows). Files on IIS server disk are treated as the real record/PDF store.
- **Integrations & DTC:** Calls Security (`GetUserClinicalSheetPages`, `AddNewSheet`), VM (`GetRelatedVisitData`, `GetEpisodeVisitsByPatientID`), Physician service; subscribes to `CS_PatientMerged` (RabbitMQ); read by CPOE discharge/transfusion gates and NPHIES claim attachments (e.g. AHJ `ApprovalReport` #43). **No DTC scopes** of its own, and its own multi-step writes (PDF → disk → DB row) have no transaction.
- **KSA vs Egypt:** Multi-sign used at AHJ only; each hospital maintains separate form IDs/copies; KSA attaches signed sheets to NPHIES claims; both regions store diagnoses as free text.
- **Known live risks:** Signed sheets are mutable (re-signing overwrites stored HTML/PDF; 4,441 AHJ re-signs in 90d); viewing a signed sheet re-runs today's `.aspx` page; server does not check owner or status on edit/cancel/delete; required fields not enforced; sheets website uses `authentication mode="None"` and SSRF risk on download URL; cannot load SDL/REP library on .NET 4.5.1 (planned rewrite via Sheet Builder + Workflow Runtime on latest .NET).

## Clinical Notes & Voice Dictation (`CN` schema, `05-clinical-notes.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Runtime & data:** `ClinicalNotes.Service` runs on **.NET Framework 4.5.2** (Web API 2, 7–9 controllers, EF6 `HCMS_ClinicalNotes_Entities`, schema `CN`, 13 tables, 28 migrations on release; `CN.ClinicalNote` has ~997k rows / 6.2 GB at AHJ; view `CN.VWPSGetClinicalNotesPerVisit`). `.NET 10` port exists on a branch (not live). Health: Red (`2/5`).
- **Voice Dictation (`VoiceDictationProxy`):** Runs on **.NET 8** (out of support; sessions held in-memory — proxy restart drops active dictations). Live in KSA (absent from Egypt R12.x release branches). Browser opens MedVoice AI Portal with patient/doctor context in URL; AI Portal posts back to proxy → `AddClinicNote`. Arabic dictation is stored as English translation.
- **Integrations & DTC:** Calls VM (`GetRelatedVisitData`, `GetEpisodeVisitsByPatientID`), Vital Signs (macro tokens), and on `dev` up to 9 sequential calls for new macro data sources. Called by **CPOE inside a DTC scope** for `SaveConsultationOrderNotes` (AHJ only; Clinical Notes lacks enlist filter, so consultation notes can persist even when CPOE rolls back; Temporal orchestrator replacement is in testing). `MPI_PatientMerged` subscription is commented out (merged patients lose notes).
- **Known live risks:** Signed notes can be overwritten/un-signed/deleted via API (no server author/status check, no version history, no concurrency token); raw HTML stored XSS risk; safety checks (open visit, nurse type, author cancel) live in UI only; dictated data is unstructured free text (blocks AI learning loop `F06.7`); Settings Save broken; note types uncontrolled (21 types at AHJ vs 4 in enum, including trailing line breaks).
