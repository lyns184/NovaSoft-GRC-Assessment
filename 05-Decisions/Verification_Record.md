# Remediation Verification Record

| Record | Details |
|---|---|
| Reporting checkpoint | 14 December 2026 |
| Baseline | 30 November 2026 |
| Reviewing function | GRC Analyst |
| Assessment method | Examination and reconciliation of dated records |
| Scope | Privileged MFA and backup / recovery |

## Verification summary

| Verification | Action / finding / risk | Action owner | Action status | Finding status |
|---|---|---|---|---|
| VER-01 | ACT-02 / FND-09 / RSK-02 | IT Manager | Closed — baseline cohort | Open |
| VER-02 | ACT-06 / FND-11 / RSK-06 | DevOps Lead | Pending verification | Open |

Management-reported resolution ([FU-NOTE](../02-Evidence/Followup/Management_Update.md)): partially substantiated. Remediation status: 12 Open, 1 Pending verification, 1 Closed.

## VER-01 — Privileged MFA

**Criterion:** REQ-09. Four of six baseline privileged accounts were enrolled and enforced. U003 and U037 were excluded from enforcement.

| Account | Baseline enrolled | Baseline enforced | Follow-up enrolled | Follow-up enforced | Policy | Challenge |
|---|---|---|---|---|---|---|
| U001 | Yes | Yes | Yes | Yes | CA-ADMIN | Pass |
| U002 | Yes | Yes | Yes | Yes | CA-ADMIN | Pass |
| U003 | No | No | Yes | Yes | CA-ADMIN | Pass |
| U036 | Yes | Yes | Yes | Yes | CA-ADMIN | Pass |
| U037 | Yes | No | Yes | Yes | CA-ADMIN | Pass |
| U038 | Yes | Yes | Yes | Yes | CA-ADMIN | Pass |

| Acceptance criterion | Evidence | Result |
|---|---|---|
| Baseline account IDs match both follow-up registers | [EV03](../02-Evidence/Baseline/EV03_MFA.csv), [EV03-v2](../02-Evidence/Followup/EV03_v2_MFA.csv), [EV13](../02-Evidence/Followup/EV13_MFA_Signin_Test.csv) | Pass — 6/6 |
| Enrollment, enforcement, applicable policy and challenge | EV03-v2, EV13 | Pass — 6/6 |
| Current privileged interactive population | Updated full identity export | Outstanding |

| Closure record | Result |
|---|---|
| ACT-02 | Closed — baseline cohort, 14 December 2026 |
| Implementation date | Not recorded |
| FND-09 | Open |
| ACT-11 (IT Manager) | Current identity export, account types, documented authorizations, population reconciliation and applicable MFA evidence outstanding |
| RSK-02 | Not reassessed |

## VER-02 — Backup and Recovery

**Criterion:** REQ-11. S04's latest baseline job failed on 30 November; last success was 28 November. S01's restoration evidence exceeded 90 days.

| System | Baseline latest job | Follow-up latest job | Last successful restore | Restore age at checkpoint | Recency check |
|---|---|---|---|---:|---|
| S01 | Success | Success | 20 July 2026 | 147 days | Fail |
| S03 | Success | Success | 1 October 2026 | 74 days | Pass |
| S04 | Failed | Success | 5 October 2026 | 70 days | Pass |

| Acceptance criterion | Evidence | Result |
|---|---|---|
| S04 job recovery and latest successful jobs | [EV07](../02-Evidence/Baseline/EV07_Backup.csv), [EV07-v2](../02-Evidence/Followup/EV07_v2_Backup.csv) | Recovery recorded; 3/3 latest jobs successful |
| Successful restore within 90 days | EV07-v2 | 2/3 pass; S01 fails |
| Daily backup performance and failure handling | Daily job and failure records | Outstanding |
| Documented restoration results | Detailed restore reports | Outstanding |

| Closure record | Result |
|---|---|
| ACT-06 | Pending verification |
| FND-11 | Open |
| Outstanding records (DevOps Lead) | Current successful S01 restore test, daily job history, failure/remediation records and detailed restore reports for S01, S03 and S04 |
| RSK-06 | Not reassessed |

[Assessment workbook](../03-Assessment/GRC_Assessment.xlsx)
