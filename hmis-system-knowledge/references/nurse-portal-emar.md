# Nurse Portal, eMAR & Milk Bank (`NP` schema)

## Don't repeat (past corrections — always read this section)

- (none yet)

## Nurse Portal & eMAR (`NP` schema, `07-nurse-portal-emar.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Runtime & data:** `NP.Service` runs on **.NET Framework 4.5.1** (Web API 2 + OData, EF6 `NP_Entities`, schema `NP`, ~100 migrations at AHJ; reads `Shared.VW_MPI_Patient`). Main tables: `NP.DispensedItem` (2.05M rows at AHJ, 8.0M at AMH; AHJ lacks `OrderLineID` index), `NP.BedStatusAccommodation`, `NP.PhysicalDischargeConfirmation`, `NP.NurseOrderLineInstance`, `NP.PerformTransaction`. `.NET 10` port (`upgrade/dotnet10`) not merged. Health: Red (`2/5`).
- **Front ends (3 in parallel):** `Medical.Migrated` (AngularJS `UI/NursePortal`), `BackOffice.Migrated` (Vue 2 `medication-administration`, `milk-bank`), and Angular 22 revamp (`UI.NursePortal`, `UI.eMAR` — dev/systest only).
- **Integrations & DTC:** 19 `TransactionScope` uses across 9 BL files (10-min timeout) spanning VM (charges, discharge, bed status, returns), CPOE (order/dose status), Allergy (dispense check), Supply Chain/PMGT (barcodes/batches), and OR (`SetORReservationsStatus`). Subscribes to `NP_NurseStationAssigment` and `NP_WareHouseAssigmentModel` (RabbitMQ). `HMIS.Orchestrator.NursePortal` (.NET 10 + Temporal) has only `DispenseItemsWorkflow` built (1 of 12 cycles), 0 test projects, not wired to any UI.
- **KSA vs Egypt:** Full barcode eMAR (BCMA, witness, skip, auto-skip) used at **AHJ only**; Egypt records "Administered" only. Bedside dispensing is heavy in both (AHJ 324k / 90d, AMH 434k / 90d).
- **Known live risks:** Witness PIN and PRN max/day are enforced in browser only (bypassable via API); 71% of AHJ administrations override wristband scan; 744k past AHJ doses remain `Accepted`; Arabic dose-change error messages are shifted by one enum value; failed bedside dispense (`DispenseItems`) swallows exceptions and returns `Success`; CPOE `Discontinued` shows to nurses as `Cancelled` and `Dismissed` as `Discontinued`; KSA p99 latency > 16 s.

## Milk Bank (`NP` + `CPOE` schemas, `21-milk-bank.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Architecture & data:** Lives inside `NP.Service` (`MilkUnitController`, `MilkUnitODataController`, `MilkUnitOwnerODataController`) and `CPOE` (`CPOE.MilkOrder` for feeding orders). Owns `NP.MilkUnits`, `NP.Fridges`, `NP.SLKP_StorageState` (`ExpirationDuration` in days), `NP.SLKP_VolumeUnit` (mL only), `NP.SLKP_MilkUnitStatus` (`1 New`, `2 Performed`, `3 Expired`). Reads mother–baby link via MPI / `Shared.VW_MPI_Patient`. Health: Amber (`2.5/5`).
- **Known live risks:** CPOE feed write commits before calling Nurse Portal to update milk-unit status (separate scopes — feed recording and bottle stock can disagree in either direction, and a rejected feed can still trigger a bottle update); legacy UI expiry display bug in storage-state lookup; inconsistent stale-edit protection; Angular revamp (`HMIS.UI.milk-bank`) exists in testing without shell router wiring.
