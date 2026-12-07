# NovaSoft Technologies — Proposed Security Policies

## 1. Document control

| Policy ID | Policy | Owner | Baseline document |
|---|---|---|---|
| POL-01 | Access Control | IT Manager | [Access Control](../02-Evidence/Policies/Access_Control.md) |
| POL-02 | Patch Management | IT Manager | [Patch Management](../02-Evidence/Policies/Patch_Management.md) |
| POL-03 | Backup and Recovery | DevOps Lead | [Backup and Recovery](../02-Evidence/Policies/Backup_Recovery.md) |

**Status:** Draft — pending approval  
**Approval authority:** Management  
**Effective date:** Upon approval and publication  
**Review cycle:** At least annually and after material changes

## 2. General governance requirements

Policy owners maintain their policies and supporting records. Management approves policies before publication, and policy owners communicate approved requirements to affected teams.

Exceptions require documented scope, business justification, risk, compensating controls, ownership, expiry and written approval from the business risk owner and Management. Expired exceptions cease to apply unless separately approved. Exceptions cannot waive legal or contractual obligations. Critical risks must be escalated on the same day.

## 3. POL-01 — Access Control

### 3.1 Scope and responsibilities

Access to corporate identities, Microsoft 365, Azure and private GitHub repositories is governed by business need and least privilege. HR maintains personnel records, business managers authorize access, and IT administers identities and authentication. The Development Lead approves repository access and DevOps implements repository permissions. The IT Manager maintains access records and coordinates reviews.

### 3.2 Access authorization

New and modified access requires a documented request, business justification, approved role and authorization from the accountable manager or resource owner. Records include the account, resource, permissions, approver, approval date and implementation. Unsupported or unnecessary access is removed.

### 3.3 Privileged access and MFA

Privileged role assignments and changes require prior documented business authorization. IT retains the underlying approvals and reconciles them against active privileged assignments. All active privileged interactive accounts must be enrolled in MFA and subject to an applicable MFA enforcement policy. IT checks policy assignments, exclusions and sign-in challenge results against the current privileged account population. Unauthorized grants and authentication gaps are investigated, unjustified exclusions are removed, and affected access is restricted until the gaps are resolved.

### 3.4 Access reviews

Active accounts and access rights are reviewed at least every 90 days. Resource owners confirm role suitability and document their approval. IT and DevOps maintain review results, exceptions, corrective actions and completion records.

### 3.5 Employee offboarding

HR records the effective departure time and notifies IT. IT disables corporate accounts within 24 hours of departure and records the disable timestamp. The Development Lead and DevOps coordinate separate repository revocation. HR, IT and DevOps reconcile departure and revocation records and investigate discrepancies.

### 3.6 Source code access

The Development Lead approves private repository permissions according to job role and business need before DevOps implements them. DevOps retains access requests, approvals and applied roles. Repository membership and permissions are reviewed separately from Entra ID authentication as part of the access review cycle. Unsupported grants and former employee access are removed.

## 4. POL-02 — Patch Management

### 4.1 Scope and responsibilities

This policy covers managed Windows endpoints, office servers S01 and S02, and Azure workloads S03 and S04. IT manages endpoint patching and the patch register. DevOps manages server and VM patching, compatibility testing and recovery arrangements. The IT Manager coordinates prioritization, overdue work and exception requests.

### 4.2 Patch deadlines

| Severity | Maximum time from availability |
|---|---:|
| Critical | 14 calendar days |
| High | 30 calendar days |

Other severities are prioritized by exposure and business impact. The patch register records affected assets, severity, availability, due dates, installation dates and verification evidence.

### 4.3 Testing and deployment

System owners arrange compatibility testing, approved maintenance windows and rollback or recovery plans. Installation and relevant service functionality are verified after deployment.

### 4.4 Patch exceptions

Patch deferrals due to release freezes or compatibility issues follow the exception process in Section 2. Requests are submitted before the patch deadline and include the affected patch, verified mitigating controls and permanent remediation plan. Owners monitor safeguards and review exceptions at agreed intervals. Failed mitigation, increased exposure and expiry are escalated.

### 4.5 Monitoring

IT and DevOps review overdue patches weekly, retain records of late installations and report outstanding exposure.

## 5. POL-03 — Backup and Recovery

### 5.1 Scope and responsibilities

Backup and recovery coverage includes the legacy build service S01, Azure application S03 and Azure database S04. DevOps operates backups, investigates failures and maintains recovery procedures. Business owners define recovery priorities and validate recovered information or service functionality. The DevOps Lead maintains records and reports recovery risks.

### 5.2 Backup operations and failure management

Each critical system is backed up daily. Backup records include scope, schedule, job status and recovery location. Access is restricted to authorized personnel. DevOps reviews jobs daily, investigates failures and records the cause, owner, corrective action and successful rerun or other recovery evidence. Unresolved failures are escalated promptly. Job history is retained to demonstrate daily operation.

### 5.3 Restoration testing

Each critical system has a documented successful restore test at least every 90 days. Records include the tested backup, scope, timestamps, outcome, integrity and functionality checks, and business owner sign-off. Failed tests are investigated and repeated after corrective action.

### 5.4 Recovery objectives

Business owners and DevOps define workload-specific recovery time and recovery point objectives (RTO/RPO). Approved objectives are recorded in recovery procedures and assessed through restoration tests. Gaps are managed through risk treatment.

## 6. Assessment references

| Policy | Policy review records | Assessment criteria |
|---|---|---|
| POL-01 | PR-01–04, PR-11, PR-13 | REQ-01, REQ-03, REQ-04, REQ-07–09 |
| POL-02 | PR-05–07, PR-12 | REQ-01, REQ-10 |
| POL-03 | PR-08–10 | REQ-01, REQ-11 |

[Assessment context](../01-Case/Assessment_Context.md) · [Assessment workbook](../03-Assessment/GRC_Assessment.xlsx)
