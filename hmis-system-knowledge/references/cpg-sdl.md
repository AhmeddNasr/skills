# Clinical Practice Guidelines (`CPG`) & Shared Decision Layer (`SDL`)

## Don't repeat (past corrections — always read this section)

- (none yet)

## Clinical Practice Guidelines & CDS (`CPG` schema, `06-cpg.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Runtime & data:** `CPG.Service` runs on **ASP.NET Core 2.2** (end-of-life, EF Core 2.2, 6–8 controllers, schema `CPG`, 29 tables on live: `CPGSetup`, `CPGVisit`, `CPGVisitNeed`, `CPGDisease`, `CDSRuleLog`, etc.). `.NET 10` port exists on branch (not live). Health: Amber (`2/5`, fast where monitored: 28–58 ms median).
- **Integrations & DTC:** Called by CPOE (pathway matching, preventive-care CDS reminders) and BackOffice/Medical UIs; calls Medical Setup, Billing (up to 5 sequential coverage calls per request), and PMGT. CPG itself has **no DTC scopes**; CPOE's `StartPlan`/`StopPlan` wraps treatment-plan creation in DTC (low usage: 28 plans at AMH, 6 ever at AHJ).
- **KSA vs Egypt:** **Egypt** runs live off-pathway justification (heavy use: ~80k CPG-tagged orders/90d; mature library AMH 373 / ANC 747 pathways); **KSA** runs preventive-care CDS reminders at AHJ (5 active rules; no off-pathway justification deployed yet; no Dynatrace agent on KSA CPG host).
- **Known live risks:** Off-pathway justification is free-text only (49k justified vs 42k pathway orders at ANC); reminder fatigue (214/217 AHJ actions are Postpone); no guideline approval/versioning (edits take effect hospital-wide immediately); trigger AND/OR logic ignored; approximate age math (`12 months = 360 days` fails `>= 1 year = 365 days`); misleading "Not Covered" when Billing returns empty; no `MPI_PatientMerged` handler (merged patients get old reminders again); cannot load REP/SDL library on .NET Core 2.2.

## Shared Decision Layer / Rules Execution Platform (`SDL`, `22-sdl.md`) [Confirmed — AHBS Analysis v1.1, 2026-12-03]

- **Architecture & runtime:** Proof-of-concept repo `HMIS.POC.SDL.CPOE` consists of `HMIS.SDL.Web` (**Blazor Server on .NET 10**, SQL registry, API-key HTTP reads, background push worker) and `SDL.Model` (.NET Standard 2.0: typed topics/rows, overlays, signed bundle model, decision contract). Health: Amber (`3/5`).
- **Target operating model (1 Dec 2026 benchmark):** Rules are authored and tested centrally in SDL using **Zen**, compiled into **approved signed lookup cards**, distributed to consuming modules, and evaluated **locally in module memory** (requiring .NET 8 or .NET 10 in consumers). No DTC or Temporal participation.
- **Known gaps:** No confirmed production signed-card consumer rollout yet; push acknowledgment does not guarantee `Applied=true` (risk of stale module revision); local sign-in lacks enterprise SSO/MFA; registry change audit exists, but per-decision runtime audit and safety-tier fallback/restoration evidence remain open.
