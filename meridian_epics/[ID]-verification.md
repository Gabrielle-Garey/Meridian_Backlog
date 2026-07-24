# ERXM-905: Prescription Verification, Edit, and Release

**Type:** Epic
**Project:** Project Meridian Automated Workflow
**Component:** Verification
**Status:** To Do
**Reporter:** -
**Created:** 2026-07-24
**Last Updated:** 2026-07-24
**Jira URL:** -

---

## Overview

This Epic establishes the Verification Domain capability for Project Meridian: running Drug Utilization Review (DUR) screening, performing pre-verification steps (PV1 and optional PV2), completing final pharmacist verification, handling prescription edits that trigger reprocessing, releasing prescriptions for the next operational step, and reversing dispense state when correction is required.

When `Adjudication.RxAdjudicated` is received, the domain runs DUR screening via Shield, performs PV1 (and PV2 when configured), and forwards `Verification.PreVerification2Complete` to Fulfillment. After local dispense completes, it performs final verification and releases the prescription (`Verification.RxReleased`).

This Epic does **not** own DUR clinical data (retrieved from Shield), pricing/adjudication outcomes, dispensing execution, or inventory balances — it coordinates and emits events to the owning domains.

---

## Background & Context

Verification is the clinical safety gate of the workflow. It ensures a pharmacist reviews DUR alerts and validates prescription data before the prescription is dispensed and released to the patient. The domain sequences multiple checkpoints — DUR, PV1, optional PV2, and final verification — with final verification occurring after local dispense when required.

Prescription edits are a first-class concern: when a prescription changes, dependent workflow steps (pricing, adjudication, verification) must be re-triggered so the fill remains correct and safe. Similarly, undispense reverses a dispensed prescription and coordinates inventory return. The domain owns the verification decisions and workflow reprocessing coordination but not the underlying clinical, financial, or inventory data.

**High-level workflow (from sequence diagram):**

`Adjudication.RxAdjudicated` received → RunDURScreening (Shield) → DURComplete → ApprovePreVerification1 → (ApprovePreVerification2 if required) → `Verification.PreVerification2Complete` to Fulfillment. After local dispense complete → ApproveFinalVerification → ReleaseRx → `Verification.RxReleased` to Fulfillment.

---

## Business Objectives

- Ensure DUR screening is performed and clinical alerts are reviewed before dispense.
- Sequence pre-verification (PV1, optional PV2) and final verification correctly.
- Re-trigger pricing, adjudication, and verification when a prescription is edited.
- Release prescriptions only after required verification conditions are satisfied.
- Coordinate inventory correction when a dispense is reversed.

---

## Functional Scope

### Capabilities In Scope (Commands)

1. **`RunDURScreening`** — Call the DUR service (Shield) and record the DUR outcome.
2. **`ApprovePreVerification1`** — Validate prescription data and approve the PV1 step.
3. **`ApprovePreVerification2`** — Perform a second validation check when workflow configuration requires it.
4. **`ApproveFinalVerification`** — Record final verification approval after required dispense/workflow steps.
5. **`EditRx`** — Change prescription data and trigger pricing, adjudication, and verification workflows as needed.
6. **`ReleaseRx`** — Release the prescription after required verification conditions are satisfied.
7. **`UndispenseRx`** — Reverse dispense state and trigger inventory/workflow corrections.

### Core Functional Behavior

On receipt of `Adjudication.RxAdjudicated`:

1. Run DUR screening via Shield (`RunDURScreening`); record `Verification.DURComplete`.
2. Approve PV1 (`ApprovePreVerification1`) → `Verification.PreVerification1Complete`.
3. If configured, approve PV2 (`ApprovePreVerification2`) → `Verification.PreVerification2Complete`; forward to Fulfillment.
4. After local dispense completes → `ApproveFinalVerification` → `Verification.FinalVerificationCompleted`.
5. `ReleaseRx` → `Verification.RxReleased` for sale/pickup/shipment.
6. `EditRx` at any point emits `Verification.RxEdited` and re-enters dependent workflow steps.
7. `UndispenseRx` emits `Verification.RxUndispensed` and triggers inventory update when stock must be returned.

### Events (Outcomes)

- `Verification.DURComplete`, `Verification.PreVerification1Complete`, `Verification.PreVerification2Complete`, `Verification.FinalVerificationCompleted`, `Verification.RxEdited`, `Verification.RxReleased`, `Verification.RxUndispensed`.

### Aggregates Owned

- `DURReview`, `PreVerification`, `FinalVerification`, `RxEdit`, `Release`, `Undispense`.

---

## Technical Considerations

- Verification consumes `Adjudication.RxAdjudicated` and `Pricing.RxPriced` as prerequisites, and dispense-complete status from Fulfillment before final verification.
- DUR results are retrieved from **Shield** (or the designated DUR service); the domain does not own DUR clinical data.
- PV2 executes **only** when workflow configuration requires it.
- `EditRx` must determine which dependent steps to re-trigger (pricing, adjudication, and the appropriate verification steps) and record affected workflow steps in `RxEdit`.
- Final verification occurs after local dispense when required — sequencing must respect the dispense dependency.
- `UndispenseRx` emits an inventory update/return trigger but does not adjust inventory balances directly.
- `Verification.PreVerification1/2Complete`, `FinalVerificationCompleted`, and `RxReleased` are consumed by Fulfillment and CPS integration.

---

## Out of Scope

- DUR clinical data ownership (retrieved from Shield).
- Pricing and adjudication outcome ownership (may trigger those workflows on edit).
- Performing dispensing (verifies readiness and releases the next step).
- Original prescription intake ownership (records edit impact and coordinates reprocessing).
- Inventory balance ownership (emits/coordinates inventory events only).

---

## Acceptance Criteria

| Scenario | GIVEN | WHEN | THEN |
|---|---|---|---|
| Run DUR screening | `Adjudication.RxAdjudicated` is received | `RunDURScreening` calls Shield | The DUR outcome is recorded and `Verification.DURComplete` is emitted |
| Approve PV1 | DUR is complete | `ApprovePreVerification1` validates prescription data | `Verification.PreVerification1Complete` is emitted |
| PV2 required | Workflow configuration requires PV2 | `ApprovePreVerification2` executes | `Verification.PreVerification2Complete` is emitted and forwarded to Fulfillment |
| PV2 not configured | Workflow configuration does not require PV2 | Pre-verification proceeds | PV2 is skipped and the prescription advances after PV1 |
| Final verification after dispense | Local dispense is complete and required steps are satisfied | `ApproveFinalVerification` executes | `Verification.FinalVerificationCompleted` is emitted |
| Release prescription | Required verification conditions are satisfied | `ReleaseRx` is triggered by a user or system | `Verification.RxReleased` is emitted for sale, pickup, or shipment |
| Edit triggers reprocessing | A prescription is edited | `EditRx` executes | `Verification.RxEdited` is emitted and pricing, adjudication, and required verification steps re-run |
| Undispense returns stock | A dispensed prescription must be reversed | `UndispenseRx` executes | `Verification.RxUndispensed` is emitted and an inventory update/return is triggered |
| DUR data not owned | DUR screening is performed | Shield returns results | The domain records the outcome but does not own the DUR clinical data |
| No dispensing performed | A prescription is verified | Verification completes | The domain releases the next step but does not perform dispensing itself |
| Release blocked | Required verification conditions are not satisfied | `ReleaseRx` is attempted | The prescription is not released |
