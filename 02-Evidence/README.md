# Evidence Register

**Baseline:** 30 November 2026  
**Scenario follow-up:** 14 December 2026

Baseline records cover the selected control assessments. Follow-up records document remediation status at the second checkpoint. The [assessment workbook](../03-Assessment/GRC_Assessment.xlsx) contains the control tests, findings and evidence requests.

## 1. Baseline evidence

| Record | Function | Coverage | Requirements | Evidence limits |
|---|---|---|---|---|
| [EV01 — HR roster](Baseline/EV01_HR.csv) | HR | 50 active and 2 former employees | REQ-03, 06, 08 | Notification receipt times not recorded |
| [EV02 — Identity register](Baseline/EV02_Identity.csv) | IT | 52 accounts | REQ-03, 04, 07–09 | Account types and original grant approvals absent |
| [EV03 — MFA status](Baseline/EV03_MFA.csv) | IT | 6 privileged accounts | REQ-09 | Enrollment and enforcement records only |
| [EV04 — Device reconciliation](Baseline/EV04_Devices.csv) | IT | 50 managed laptops | REQ-02 | Unmanaged devices excluded; recorded owner accuracy unverified |
| [EV05 — Patch records](Baseline/EV05_Patches.csv) | IT / DevOps | 8 sampled patch records | REQ-10 | Network restrictions unverified; no supporting exception approvals |
| [EV06 — Repository access](Baseline/EV06_Repo_Access.csv) | Development / DevOps | 7 grants across 2 repositories | REQ-04, 08 | Sample; original approvals absent |
| [EV07 — Backup status](Baseline/EV07_Backup.csv) | DevOps | S01, S03, S04 | REQ-11 | Job and restore snapshot; no complete daily history or detailed restore reports |
| [EV08 — Logging status](Baseline/EV08_Logging.csv) | DevOps | S01, S03, S04 | REQ-12 | Configuration summary; collector samples and oldest retrievable S04 log date absent |
| [EV09 — Awareness training](Baseline/EV09_Training.csv) | HR | 50 active employees | REQ-06 | Completion records only; E012 course label and date inconsistent |
| [EV10 — Policy register](Baseline/EV10_Policy_Register.csv) | IT / DevOps | 3 policies | REQ-01 | Signed approvals absent |
| [EV11 — Legal register](Baseline/EV11_Legal_Register.csv) | Management | 2 obligations | REQ-05 | Contract text and supporting legal review absent |
| [EV12 — Stakeholder consultation](Baseline/EV12_Stakeholder_Consultation.md) | IT / HR / Development | Operational context and planning estimates | REQ-03, 07, 10; risk treatment | Stakeholder statements; estimates not confirmed by resource owners |

## 2. Policy documents

| Policy | Owner | Version | Recorded status | Requirements |
|---|---|---|---|---|
| [POL-01 — Access Control](Policies/Access_Control.md) | IT Manager | 0.9 | Draft | REQ-01, 03, 04, 07–09 |
| [POL-02 — Patch Management](Policies/Patch_Management.md) | IT Manager | 1.0 | Approved | REQ-01, 10 |
| [POL-03 — Backup and Recovery](Policies/Backup_Recovery.md) | DevOps Lead | 1.0 | Approved | REQ-01, 11 |

Approval and review dates are recorded in [EV10](Baseline/EV10_Policy_Register.csv). These are baseline policy extracts. Proposed policies are maintained in [Governance](../04-Governance/Proposed_Security_Policies.md).

## 3. Follow-up evidence

| Record | Function | Coverage | Requirements | Evidence limits |
|---|---|---|---|---|
| [EV03-v2 — MFA status](Followup/EV03_v2_MFA.csv) | IT | 6 baseline privileged accounts | REQ-09 | No refreshed identity population |
| [EV07-v2 — Backup status](Followup/EV07_v2_Backup.csv) | DevOps | S01, S03, S04 | REQ-11 | Snapshot only; no new S01 restore test |
| [EV13 — MFA sign-in tests](Followup/EV13_MFA_Signin_Test.csv) | IT | 6 baseline account tests | REQ-09 | Recorded policy, challenge and result |
| [FU-NOTE — Management update](Followup/Management_Update.md) | Management | MFA and backup | REQ-09, 11 | Management-reported resolution |

Verification results are documented in the [Verification Record](../05-Decisions/Verification_Record.md).

## 4. Record conventions

| Field | Meaning |
|---|---|
| `employee_id`, `assigned_employee` | Employee identifier (E###) |
| `account_id` | Corporate account identifier (U###) |
| `device_id`, `system_id` | Laptop (L###) or system (S01–S04); patch records also use laptop IDs |
| `inventory_owner` | Recorded device owner; separate from logical asset accountability |
| `grant_approval_id`, `approval_id` | Reference to an approval, not the approval document |
| Dates and timestamps | YYYY-MM-DD; departure and deactivation timestamps use UTC+7 |
| Blank fields | No recorded value; zero, `No`, `N/A` and `none` retain their source meanings |

EV03, EV07, their follow-up versions and EV13 contain explicit record dates. Other baseline files have no separate collection timestamp. Event dates represent the recorded activity. EV12 costs marked — are unrecorded, not zero.

[Assessment Context](../01-Case/Assessment_Context.md) · [Assessment workbook](../03-Assessment/GRC_Assessment.xlsx)
