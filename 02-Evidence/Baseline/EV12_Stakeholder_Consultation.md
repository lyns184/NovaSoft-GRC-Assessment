# Stakeholder Consultation Record

**Record ID:** EV12  
**Assessment reference date:** 30 November 2026

## Operational context

| Function | Discussion |
|---|---|
| IT | S01 patching may disrupt the legacy release pipeline. The compatibility test environment becomes available after the release. |
| IT | S01 network access is reportedly restricted by an allowlist. The firewall configuration export is outstanding. No formal patch exception has been approved. |
| HR | Employee departure notices are sent manually. HR and IT do not have automated account reconciliation. |
| IT | Existing MFA policy exclusions originate from legacy configurations. |
| Development | Repository access requires review. Inventory reconciliation, backup recovery testing, central logging, policy review and awareness follow-up are included in the remediation estimates. |

## Remediation estimates

| Activity | Estimated effort (hours) | Estimated additional cost (VND) | Source |
|---|---:|---:|---|
| S01 patch compatibility testing and deployment | 24 | 10,000,000 | IT |
| S01 segmentation validation and monitoring | 6 | 2,000,000 | IT |
| HR-to-IT reconciliation and account deactivation | 2 | 0 | HR |
| MFA enrollment, removal of exclusions and sign-in testing | 4 | 0 | IT |
| Private repository access review | 4 | 0 | Development Lead |
| Device inventory reconciliation | 4 | — | Development Lead |
| Backup restore testing | 6 | 1,000,000 | Development Lead |
| Central logging onboarding | 10 | 4,000,000 | Development Lead |
| Policy review and approval preparation | 4 | — | Development Lead |
| Awareness training reminders | 2 | — | Development Lead |

**Estimate status:** Pending resource-owner confirmation. Costs marked — are not recorded.
