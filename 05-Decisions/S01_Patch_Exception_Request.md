# S01 Patch Exception Request

| Record | Details |
|---|---|
| Exception ID | EXC-01 |
| System / asset | S01 — Legacy Build Service / AST-06 |
| Assessment criterion | REQ-10 / ISO/IEC 27001:2022 A.8.8 |
| Finding / risk | FND-10 / RSK-04 |
| Treatment actions | ACT-04, ACT-10 |
| Requesting role | IT Manager |
| Risk owner | DevOps Lead |
| Decision authority | DevOps Lead and Management |
| Status at 14 December 2026 | Pending approval; not effective |
| Proposed start / expiry | 2 December / 28 December 2026 |
| Actual effective date | Not established |

## Business justification

S01 supports the legacy release workflow. The critical patch became available on 1 November 2026 and was due on 15 November. At the 30 November baseline, it was 15 days overdue. The release freeze runs through 21 December, with the compatibility test environment available after the release. IT reports that S01 network access is restricted by an allowlist. Firewall configuration and connectivity test records are unavailable.

Compromise of S01 could disrupt software delivery or compromise the release workflow. The baseline deadline breach remains recorded in FND-10.

## Treatment options

| Option | S01 effort / additional cost | Business impact | Immediate plan |
|---|---|---|---|
| Immediate patch | 24h / VND 10m | Earlier exposure reduction; compatibility testing unavailable during freeze, risking release disruption. | 58h / VND 15m subtotal |
| Temporary mitigation, then patch | 6h / VND 2m now; 24h / VND 10m later | Preserves release continuity if safeguards are effective; exposure persists until patching. | 40h / VND 7m subtotal |
| Isolation or suspension | Not estimated | Reduces reachable exposure if effective; may interrupt releases. | Schedule and cost not estimated |

Immediate patching exceeds the 40-hour limit by 18 hours. Temporary mitigation is the preferred option, subject to safeguard validation and authorization. Immediate patching replaces ACT-04 with ACT-10 in the initial plan. Temporary mitigation retains ACT-04 and schedules ACT-10 after the freeze. Both options retain the other eight immediate actions. Inventory and awareness costs are outstanding; ACT-05's planning allowance is unconfirmed. Total S01 effort and cost under the preferred option are 30h and VND 12m across both phases.

## Compensating controls

| Safeguard | Acceptance criteria | Evidence | Responsible function | Status |
|---|---|---|---|---|
| Segmentation | Firewall rules restrict access to approved build-subnet paths. | Dated rule export, approved access matrix | IT / DevOps | Outstanding |
| Reachability | Permitted paths accessible, unauthorized paths denied; deviations resolved. | Authorized connectivity tests | DevOps | Outstanding |
| Monitoring | S01 security events visible, alerts routed and detection demonstrated with approved test events. | Monitoring and alert records | DevOps | Outstanding |
| Daily oversight | Access restrictions, alerts and exceptions reviewed daily; failed safeguards escalated. | Daily review and escalation records | DevOps Lead | Outstanding |

## Residual risk

| Stage | Likelihood | Impact | Score / rating | Basis |
|---|---:|---:|---|---|
| Current | 4 | 5 | 20 — Critical | Overdue critical patch; allowlist unverified. |
| Interim target | 3 | 5 | 15 — High | Verified segmentation, reachability restrictions and monitoring. |
| Permanent target | 2 | 5 | 10 — High | Compatible patch installed, build workflow validated and safeguards maintained. |

The interim and permanent scores are treatment targets. No post-treatment risk reassessment is recorded. Risk acceptance is a separate authorization decision.

## Exception lifecycle

| Milestone | Date / frequency | Status |
|---|---|---|
| Proposed start | 2 December 2026 | Not effective |
| Decision checkpoint | 14 December 2026 | ACT-04 past target date |
| Safeguard oversight | Daily during authorized exception | Not evidenced |
| Release freeze ends / patch readiness review | 21 December 2026 | Scheduled |
| ACT-10 deployment and exception closure | By 28 December 2026 | Proposed |

Authorization is conditional on verified safeguards, contractual and regulatory compatibility, and approval by the risk owner and Management. Critical-risk escalation applies on identification and at the checkpoint. Failed safeguards, suspected exploitation, increased exposure or an obligation precluding deferral trigger urgent escalation for isolation, suspension or emergency maintenance. ACT-10 includes compatibility testing, installation evidence, build validation and risk reassessment. Permanent treatment has separate resource approval. Exceptions expire without automatic renewal; changes require documented authorization.

## Decision record

| Role | Responsibility / record | Status |
|---|---|---|
| IT Manager | Exception request and patch plan | Pending confirmation |
| DevOps Lead | Technical validation, feasibility and risk acceptance | Pending |
| GRC Analyst | Risk assessment and mitigation verification | Assessment recorded; verification outstanding |
| Legal reviewer | Contractual and regulatory compatibility | Pending |
| Management | Exception authorization and resource allocation | Pending |

Decision date, approval references and approved conditions: not recorded.

**Related records:** [Management decisions, page 6](../06-Report/Assessment_Report.pdf#page=6) · [EV05 patch records](../02-Evidence/Baseline/EV05_Patches.csv) · [EV12 stakeholder consultation](../02-Evidence/Baseline/EV12_Stakeholder_Consultation.md) · [Assessment criteria](../01-Case/Assessment_Context.md) · [Proposed patch policy](../04-Governance/Proposed_Security_Policies.md#4-pol-02--patch-management) · [Regulatory review](../04-Governance/Regulatory_Review.md) · [Risk and treatment registers](../03-Assessment/GRC_Assessment.xlsx).
