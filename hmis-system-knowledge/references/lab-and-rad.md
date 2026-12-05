# HMIS — Lab and Rad (LR schema)

## Don't repeat (past corrections — always read this section)

- 2026-11-01 — [Lab and Rad] Assumed: popover is lab-only, shows "Not recorded" for missing values, closes on Esc, physician differs by visit type (appointment/triage/admitting), ambulatory out of scope, needs an AC about picking the investigation's visit over the latest. → Actually: lab + rad grids; hide missing values; small X + click outside; physician = the visit's assigned physician; ambulatory shows physician only; just say it shows the clicked visit's data. (PBI 37217)
- 2026-11-01 — [Lab and Rad] Assumed: restricted results need in-row tooltips and separate messages for each case (5 messages). → Actually: only 2 messages, both on selecting Complete: unauthorized → "can only be saved by authorized users" (also enforced server-side if the screen check is bypassed); authorized without MOH confirmed → "will be saved as Awaiting MOH confirmation". (PBI 34255)
- 2026-11-01 — [Lab and Rad] Assumed: the "MOH confirmed" checkbox is stored with the result. → Actually: it is not saved; it only lets the entered value be kept on that completion. (PBI 34255)
- 2026-11-01 — [Lab and Rad] Assumed: the restriction re-check happens on save. → Actually: it runs before saving in the popup, and a user without the permission cannot save a restricted result. (PBI 34255)
- 2026-11-01 — [Lab and Rad] Assumed: blood bank exclusion needs its own AC. → Actually: leave blood bank out of the story entirely. (PBI 34255)
- 2026-11-01 — [Lab and Rad] Assumed: restricted-result rules apply on save (block unauthorized saves, force analyzer results to provisional, recalculate normality). → Actually: provisional and final save normally for everyone; the only restriction is on complete, using the normality saved with the result. (PBI 34255)
- 2026-11-01 — [Lab and Rad] Assumed: "MOH confirmed" needs a release popup and a history log. → Actually: the checkbox only decides whether the value or the placeholder is saved on complete. (PBI 34255)
- 2026-11-01 — [Lab and Rad] Assumed: stories must list every place a placeholder result is shown (portal, NPHIES, reports, history). → Actually: once the placeholder is the saved value, no per-place ACs are needed. (PBI 34255)
- 2026-11-01 — [Lab and Rad] Assumed: the restricted-component config needs a setup screen and the feature needs 3 PBIs. → Actually: one DB table in `LR`, one PBI. (PBI 34255)


## Databases

- AHJ prelive = MCP `hmis-prelive-db` → database `AHJ.Env.HCMS_prelive` on `AHJ-HMISDBTEST1`. ANC prelive = `anc-prelive-db` → `ANC.Env.HCMS.Prelive`. [Confirmed — prelive DB, 2026-10-31]
- The query login cannot read view/routine definitions (`sys.sql_modules` and `INFORMATION_SCHEMA.VIEWS.VIEW_DEFINITION` come back empty). `INFORMATION_SCHEMA.VIEW_TABLE_USAGE` works for finding which views read a table. [Confirmed — prelive DB, 2026-10-31]
- `execute_query` rejects `UNION`; run separate queries. [Confirmed — prelive DB, 2026-10-31]

## How a lab result is stored [Confirmed — prelive DB, 2026-10-31]

- `LR.Investigation` — one row per ordered test. `LastStatusID` → `LR.InvestigationState` (1 Not Performed, 2 Performed, 3 Specimen Collected, 4 Completed, 5 Specimen Received, 6 Specimen Rejected). Donor tests carry `DonationID` / `BloodUnitID`.
- `LR.InvestigationResult` — result header, `TransactionInstanceID` = `Investigation.ID`. `ResultTypeID` → `LR.SLKP_ResultType` (1 Provisional, 2 Final). Updated in place: practically one row per investigation.
- `LR.InvestigationResultComponent` — one row per component. `Result` is free-text `nvarchar`; also stores `NormalityID`/`Normality`, `Min`/`Max`, `IsPanic`, `AnalyzerId`, `EditResultReasonID`.
- "Final complete" = `ResultTypeID = 2` **and** `LastStatusID = 4`. Final-but-not-completed and Completed-with-Provisional both exist in data.
- `LR.InvestigationComponent` is product-scoped (`ProductID`): the same test (e.g. HIV) exists as many component rows across products/panels. Has `LoincId`.
- `LR.ComponentReferenceRange` — bands by `ComponentID`, gender, age, analyzer, with `Min`/`Max`, `NormalityID`, `IsNormal`, `IsPanic`. HIV: 0–1 NON REACTIVE, ≥1.01 REACTIVE (`IsPanic = 1`).
- `LR.ComponentPredefinedValue` — per-component dropdown values (`ComponentID`, `PredefinedValue`); no normality column.
- `LR.SLKP_Normality` — 21 values, e.g. 2 DETECTED, 7 HIGH Critical, 13 NEGATIVE, 14 NON REACTIVE, 15 NORMAL, 16 NOT DETCTED, 17 POSITIVE, 19 REACTIVE, 21 WEAK POSITIVE. [Confirmed — AHJ prelive DB, 2026-11-18: HIV components use `19 REACTIVE` (Combo/NAT) or `17 POSITIVE` (HIV I&II ABS SCREEN FOR AIDS) in `LR.ComponentReferenceRange`; `7 HIGH Critical` also appeared on 3 HIV results in `LR.InvestigationResultComponent`.]
- `LR.InvestigationHistory.ActionTypeId` → `LR.SLKP_ActionType` (1–15: Collect … Add Provisional/Final Result, Edit provisional/final result, Print, Reprint).
- `LR.InvestigationResultAudit` + `LR.InvestigationResultAuditComponent` — full copy of the result on each save; started 2026-10-25.
- LR table naming for component-level config: `Component<Thing>` with a `ComponentID` column plus standard columns (EntityID, IsDeleted, DeletedBy, DeletedDate, CreatedDate, CreatedBy, UpdatedDate, UpdatedBy, ModifiedTS). Single EntityID 102 on AHJ.

## Data quality facts [Confirmed — prelive DB, 2026-10-31]

- Text results are accepted on numeric components (22,791 in 2026 on 182 components, mostly `< 10.0`-style comparators).
- `NormalityID` is often not saved: 17 of 60 positive HIV results in 2026 had none.
- `AnalyzerId` is empty on result components since July 2026, so analyzer vs manual entry can't be told apart from data.
- Labs type MOH-pending notes by hand in HIV results ("SENT TO MOH", "waiting for confirmation from MOH", ...).

## Feature history

- **Feature 34246 — HIV Result block** (ticket 5205). Merged into a single PBI 34255 (rewritten in ADO, rev 35: 10 ACs, 2 messages, both on selecting Complete; completion is also checked server-side); 35849 and 37234 set to Removed with a comment pointing to 34255. Permission: "Manage restricted lab results" on the Lab Rad business entity. [Confirmed — user + ADO, 2026-11-01]
  - Config: `LR.ComponentRestrictedNormality` (ComponentID + NormalityID), DB-only. A result is restricted when its saved normality is configured for its component.
  - Analyzer results save normally as provisional/final. In the Add/Edit Result popup the restriction is checked **before saving**; a lab user without "Manage restricted lab results" cannot save a restricted result. Only users with the permission can complete an investigation with a restricted result.
  - On complete, a restricted result is saved as "Awaiting MOH confirmation" / "بانتظار تأكيد وزارة الصحة" with no normality, unless the "MOH confirmed" checkbox is ticked. The checkbox is **not saved**; it only lets the entered value be kept on that completion.
  - MOH negative: user undoes complete and edits value/normality; the check runs again before saving.
  - Lab grid: red highlight + blocked icon only (no filter, no hover message). Blood bank is not mentioned in the story at all (user's choice).

- **PBI 37217** (module Lab and Rad, iteration R12.6_Sprint 2): originally "physician + location in the lab patient banner for OPD/ER". User redirected it on 2026-11-01 to the **lab grid**: clicking the visit number opens a popover with visit number, physician and full location (clinic name / ER bed / IPD floor + bed), replacing today's hover tooltip that only repeats the visit number. [Confirmed — user + ADO, 2026-11-01]
  - Rules [Confirmed — user, 2026-11-01]: applies to **both lab and radiology grids**; physician = the physician assigned to the visit (nothing else); ambulatory = physician only, no location; missing values are simply not shown (no "Not recorded"); popover closes with a small X at top right or a click outside (no Esc); the popover shows the clicked row's visit (no "latest visit" wording — the row is already linked to its visit).
  - Applied 2026-11-01 (rev 31, 11 ACs, title "Show visit physician and location in the lab and radiology grid visit popover"). Also confirmed: IPD location = latest bed of the visit; OPD "clinic name" written without naming its source; popover is read-only. Parent 37216, child 43066. Ticket number still empty. [Confirmed — user + ADO]

## Results for the summary widgets (verified prelive, 2026-11-01)

- `LR.Investigation.OrderLineId` = `CPOE.Orders.ID`; usually one investigation per order (705 of 114k orders had 2–4). `InvestigationClassificationId` → `LR.SLKP_InvestigationClassification` 5 Lab, 6 MI, 11 Microbiology (`IsMicrobiology` flag is false even for 11). MI investigations only use statuses 1 Not Performed, 2 Performed, 4 Completed.
- Lab components: `LR.InvestigationResultComponent` (`InvestigationComponentEN/AR`, `Result`, `Unit`, `Min`, `Max`, `ShowRefrenceRanges`, `NormalityID` → `LR.SLKP_Normality` with `Name`/`Color`, `ComponentGroupEnName`, `Type` (2 = organism), `OrganismId`, `Notes`). Header `LR.InvestigationResult` (`ResultTypeID`, `ReportPrintableNotes`, `CreatedByName`, `TemplateBody`).
- Microbiology sensitivities: `LR.AntibioticSensistivityResult` (`Resistance` → `LR.SLKP_AntibioticSensistivity` 1 Resistant, 2 Sensitive, 3 Intermediate, 4 Not tested; `MIC`).
- Radiology report = free text in `LR.InvestigationResult.ReportPrintableNotes`; no components, no separate Findings/Impression fields.
- Existing views in schema `PatientSummery`: `Vw_CPOE_PatientSummary_LRDetails`, `VW_CPOE_PatientSummary_LabFinal_Details`, `VW_CPOE_PatientSummary_RadFinal_Details`, `VW_CPOE_PatientSummary_LR_Investigation`, `Vw_CPOE_PatientSummary_ProcedureOrderlines`, `CPOE_VW_MedicationPatientSummery`.

## Radiology result timing (prelive, 2026-10-15 → 2026-11-02, 27 completed MI investigations) [Confirmed — prelive DB, 2026-11-03]
- Statuses come from `LR.InvestigationHistory` (`StatusID`, `ActionTypeId` → `LR.SLKP_ActionType` with `EnName`, not `Name`): 8 Perform → `StatusID` 2; 11 Add Final Result → `StatusID` 4 in the **same row**. For rad, adding the final result completes the investigation in one step; no provisional results seen.
- Result saved → completed: ~1 s (same action). Perform → complete: median ~1 min (13 s – 6.7 h; 19 of 27 under ~3 min).
- `RadReport` NPHIES send happens ~2–20 s after completion. 9 of 27 completions had no `RadReport` tracking row at all, with both short and long perform→complete times, so timing did not explain the missing sends.

## Job Order Report [Confirmed — AHJ prelive DB & ADO, 2026-11-21]
- `LR.SampleDetails.PatientPreparation` and `reports.VW_LR_JobOrder.PatientPreparation` store patient preparation text (`NULL` or `"No Patient Preparation Required."` seen in AHJ prelive DB). [Confirmed — prelive DB, 2026-11-21]
- PBI 65340 / Ticket 52120: Lab Job Order report currently prints a default "no patient preparation needed" message when patient preparation is not sent; PBI 65340 changes it to leave patient preparation empty when it has no value. [Confirmed — ADO, 2026-11-21]

## `LR.SLKP_Configuration` — MediSpan / MedRight lab components [Confirmed — AHJ prelive DB, 2026-11-24]
- `MediSpanSerumCreatinine = "18403,19492"` (`LR.InvestigationComponent.ID`s for `CREATININE**` under `76955` `CREATININE IN SERUM` and `76315` `GFR (EGFR) WITH CREATININE IN SERUM`).
- `MediSpanCreatinineClearance = "22846"` (`CREATININE CLEARANCE` under `76954` `CREATININE CLEARANCE`).
- `MedRightSerumCreatinine = "23687,22549"` (`22549` is `IsDeleted = 1` on `76955`; `23687` is `CREATININE**` on `76954`); `MedRightCreatinineClearance = "22846"`.

## Architecture, Runtime & KSA vs Egypt (`02-lab-rad.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Runtime & data:** `LR.Service` is **ASP.NET Web API 2 + OData (.NET Framework)** on IIS (40 controllers, ~195 endpoints, EF6 `LabRadEntities`, 75 DbSets in schema `LR`, ~414 migrations; `LR.SLKP_Loinc` has 104,679 rows at AHJ). Health: Red (`2/5`).
- **Integrations & DTC:** Enlists in DTC with CPOE (performed qty/order status) and VM (charges), calls MPI (blood group) and Notification Centre (panic/rejected specimen), subscribes to `LR_PatientMerged` (RabbitMQ), and sends FHIR lab results / rad reports to `NphiesClinicalGateway` (browser-triggered after save; no background retry job yet). Temporal orchestrator is built on `dev` for Perform/Cancel/Complete/UndoComplete/SaveResult, not wired to any UI and missing collection/receive/reject/device/donor flows.
- **KSA vs Egypt differences:** KSA uses LOINC + NPHIES lab/rad submissions, Witness PIN (AHJ), specimen receive step, radiology reporting in DotCare, and Hijri picker in revamp. Egypt has no NPHIES/LOINC requirement, Witness PIN off, specimen receive unused, and radiology performed-only.
- **Known live risks:** Panic alerts fire inside open transactions before commit (ghost alerts on rollback); no usable delta check; two specimen-collection code paths with different charge logic; NPHIES failures driven by missing physician NPHIES codes (13,963 in 90 days at AHJ); AHJ runs hotfix code (auto-complete/A08) not on `dev`.
