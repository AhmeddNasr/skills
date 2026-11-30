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
