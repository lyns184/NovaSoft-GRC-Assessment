# NovaSoft — IT Security Governance, Risk & Compliance

An information security assessment of a fictional Vietnamese software development company with 50 employees, operating across Microsoft Entra ID, Intune, Microsoft 365, GitHub Enterprise Cloud, office servers and Azure workloads.

The assessment covers 12 selected ISO/IEC 27001:2022 Annex A controls, with supporting NIST CSF 2.0 and CIS Controls v8.1 mappings. This independent case study uses synthetic records, with a baseline of 30 November 2026 and a hypothetical follow-up on 14 December 2026.

## Assessment Results

| Controls | Risks | Remediation Actions |
|---|---|---|
| 11 Partial, 1 Insufficient evidence | 5 Critical, 4 High, 1 Medium | 12 Open, 1 Pending verification, 1 Closed |

Key findings include an active former-employee account, exceptions in three of seven sampled repository grants, three overdue patches and gaps in backup recovery and legal governance.

![Security assessment dashboard](06-Report/Dashboard.png)

## Deliverables

| Deliverable | Contents |
|---|---|
| [Assessment Report](06-Report/Assessment_Report.pdf) | Executive assessment, findings, risk exposure and management decisions |
| [Assessment Workbook](03-Assessment/GRC_Assessment.xlsx) | Asset register, control testing, framework mapping, risk and remediation registers |
| [Proposed Security Policies](04-Governance/Proposed_Security_Policies.md) | Access control, patch management and backup/recovery |
| [Regulatory Review](04-Governance/Regulatory_Review.md) | Vietnamese personal data protection and contractual obligations |
| [S01 Patch Exception Request](05-Decisions/S01_Patch_Exception_Request.md) | Treatment alternatives, compensating controls and exception conditions |
| [Verification Record](05-Decisions/Verification_Record.md) | MFA and backup remediation results |

## Risk Treatment and Verification

Immediate patching of the legacy build server would raise the proposed remediation plan to 58 staff-hours and VND 15 million in known costs. Temporary mitigation preserves the initial allocation of 40 hours and VND 7 million, excluding two unestimated costs. The exception remains pending approval.

At the hypothetical follow-up, MFA enrollment and enforcement improved from 4/6 to 6/6 baseline accounts. Latest successful backup jobs increased from 2/3 to 3/3, while restore tests within 90 days remained at 2/3. One action closed; both associated findings remain open.

[Assessment Context](01-Case/Assessment_Context.md) · [Evidence Register](02-Evidence/README.md) · [References](References.md)
