# HMIS — NPHIES (`Nphies` schema)

## Don't repeat (past corrections — always read this section)

- (none yet)

## Approval requests & items (`Nphies.ApprovalTransaction`, `Nphies.ApprovalItem`)

- `Nphies.ApprovalTransaction` stores all approval lifecycle rows distinguished by `TransactionType`: `'Request'`, `'Response'`, and `'TaskResponse'`. [Confirmed — AHJ prelive DB, 2026-11-25]
- Request status is `ApprovalTransactionId` → `Nphies.SLKP_ApprovalTransaction`: `1` Pending, `2` Approved, `3` Partially Approved, `4` Rejected, `5` Failed, `6` Not Required. [Confirmed — AHJ prelive DB, 2026-11-25]
- Request type has two lookup dimensions: `ApprovalTransactionTypeId` → `Nphies.SLKP_ApprovalTransactionType` (`1` Priorauth, `2` Referral, `3` Advanced PriorAuth) and `ClaimTypeId` → `Nphies.SLKP_ClaimType` (`1` institutional, `2` Dental, `3` Pharmacy, `4` professional, `5` Optical). [Confirmed — AHJ prelive DB, 2026-11-25]
- Visit classification on `ApprovalTransaction` is stored in `VisitClassificationId` / `VisitClassificationEnName` (and `ClaimSubTypeId` → `Nphies.SLKP_ClaimSubType`: `1` InPatient / `DotCareID = 2`, `2` OutPatient / `DotCareID = 1`, `3` Emergency / `DotCareID = 4`). Note that `ClaimSubTypeId` does not always match `VisitClassificationId` (e.g. some ER visits have `ClaimSubTypeId = 1` InPatient or `2` OutPatient). [Confirmed — AHJ prelive DB, 2026-11-25]
- `ChildId` on `Request` rows links to a subsequent `Request` row for the same visit/items, though failed requests (`ApprovalTransactionId = 5`) may leave `ChildId` NULL even when repeated later. [Confirmed — AHJ prelive DB, 2026-11-25]
- `Nphies.ApprovalItem` links to the request via `ApprovalTransactionID` (and response via `ResponseTransactionID`). Item status is `Status` → `Nphies.SLKP_ClaimItemStatus`: `1` Sent, `2` Approved, `3` Partially Approved, `6` Rejected, `7` ErrorSent. [Confirmed — AHJ prelive DB, 2026-11-25]
- On `Nphies.ApprovalItem`, `ItemId`, `Code`, and `DotCareCode` are always populated on requests, whereas `OrderLineId` and `ServiceId` can be NULL (e.g. `AdmissionAccommodationId` items have both NULL). [Confirmed — AHJ prelive DB, 2026-11-25]

## NPHIES Clinical Gateway Architecture & Operations (`17-nphies-clinical-gateway.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Scope & deployment:** Live at **AHJ only** (since 3 Nov 2026; SNB/SRI/JDC/CHT send nothing; Egypt N/A — forced off by migration). Health: Red (`2.5/5` — outage on 2 Dec 2026 with 0 successes vs 4,027 failed / 941 skipped).
- **Architecture:** `NphiesClinicalGateway.sln` (8 projects: `Service` 6 controllers, `DataRouting`, `DataFlow`, `Core`, `Engine`, `DotCareSources` anti-corruption layer + xUnit golden-file tests). Assumes KSA time (+3), ICD-10-AM (OID `2.16.840.1.113883.6.135`), ACHI procedures, LOINC lab results.
- **Outbound protocols:** ADT (`HL7 v2.5` HTTPS POST, accepted on HTTP 2xx + `MSA-1 = AA`), Orders / Dispense / Lab & Rad Results (`FHIR R4 JSON`), Clinical Documents (`SOAP 1.2 + MTOM`, IHE ITI-41 XDS). Dispense falls back to a hard-coded test URL if config is empty.
- **Known live risks:** Fire-and-forget after save with **no outbox or automatic retry** (0 of 5,035 failed orders resent); orders/home meds/results are triggered from **browser JavaScript** after save (closing tab drops submission); missing physician NPHIES codes block all their lab results; rejected prescriptions cascade-skip dispenses (37% dispense success); ADT A03 waits for Odoo invoice sync; newborns without Health ID are rarely sent; request tracking currently lives in CPOE (`CPOE.NphiesCSRequestTracking`) rather than gateway-owned storage.
