# Epic: Claim Adjudication, Eligibility, and Insurance Configuration

**Type:** Epic
**Project:** Project Meridian Automated Workflow
**Component:** Adjudication
**Status:** To Do
**Reporter:** -
**Created:** 2026-07-28
**Last Updated:** 2026-07-28
**Jira URL:** -

---

## Introduction

After a prescription fill is priced, its cost must be submitted to a third-party payer and resolved into a patient responsibility. The Adjudication domain owns claim submission, payer response handling, eligibility retrieval, claim reversal, and the local insurance configuration needed to route claims. It is triggered by the `Pricing.RxPriced` event and produces the adjudication outcome that Verification and other downstream contexts depend on.

---

## Problem Statement

Determining what a patient owes and what a payer will cover requires submitting claims to external payers, interpreting their responses, and reversing claims when orders or prescriptions change — all while maintaining accurate local configuration for plans, payers, and networks. Without a domain that owns this, payer responses and patient responsibility are recorded inconsistently, failures returned by payers are not captured or routed for resolution in a repeatable way, and reversals are handled ad hoc when cancellations or corrections occur. Eligibility for pharmacy and medical benefits is not reliably retrieved before claims are submitted, leading to avoidable rejections and rework.

---

## Acceptance Criteria

- Retrieve patient coverage and estimated responsibility for both pharmacy and medical benefits (`Adjudication.EligibilityRetrieved`)
- Submit claim data to the third-party payer and store the payer response and patient responsibility (`Adjudication.RxAdjudicated`)
- Record a structured adjudication exception with the payer failure code and reason and route it for resolution when adjudication fails (`Adjudication.AdjudicationFail
ed`)
- Reverse a previously adjudicated claim when cancellation, correction, or operational rules require it, recording the reversal reason and result (`Adjudication.Adjudi
cationReversed`)
- Add, remove, or update insurance plan, payer, or network configuration (`Adjudication.InsuranceConfigurationChanged`)
- Publish `Adjudication.RxAdjudicated` to the Verification domain on success
- Reference payer coverage rules and insurance master data without owning them, and reverse only the claim transaction — never cancelling the order or prescription itself


---

## Success Criteria

**Objective:** Produce accurate, auditable claim outcomes and patient responsibility so downstream verification and patient communication are reliable.

- Every claim submission stores the payer response and resulting patient responsibility
- 100% of payer failures are captured as resolvable exceptions and routed for follow-up
- Eligibility is retrieved for both pharmacy and medical benefits before adjudication
- Reversals are recorded with reason and result and never independently cancel the order or prescription

---

## Market Conditions

Claim adjudication, eligibility, and insurance configuration are essential for any pharmacy billing third-party payers. The capability is broadly reusable across retail, mail order, and specialty customers, and integrates with external services such as CoverMyMeds for exception resolution, making it a strong shared capability across the customer base.

---

## Risks

If not addressed, claims will be adjudicated with inconsistent handling of payer responses and failures, reversals will be performed ad hoc, and eligibility will not be reliably checked before submission. This leads to increased claim rejections, incorrect patient responsibility, revenue leakage, and manual rework to resolve payer exceptions.

---

## Impact

**Customer Impact:** All pharmacy customers billing payers depend on accurate adjudication; inconsistent handling increases rejection rates and staff workload.

**Patient Impact:** Patients may be quoted incorrect responsibility amounts or experience delays when claims fail and are not routed for resolution.

**Financial Impact:** Not yet quantified; accurate adjudication and reversal handling directly protects revenue and reduces write-offs.

**Safety/Security Impact:** Handling of patient coverage and payer data must protect sensitive information; no direct dispensing-safety impact.

**Regulatory Impact:** Claims and reversals must be recorded accurately to support payer and compliance requirements.

---

