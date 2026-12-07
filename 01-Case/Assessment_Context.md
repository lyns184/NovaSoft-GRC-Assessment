# NovaSoft Technologies — Assessment Context

| Assessment profile | Details |
|---|---|
| Business | Software development, Vietnam |
| Workforce | 50 active employees; one leased office and remote work |
| Baseline | 30 November 2026 |
| Scenario follow-up | 14 December 2026 |
| Assessment basis | 12 selected ISO/IEC 27001:2022 Annex A controls |

## 1. Business and ownership

NovaSoft is a software development company operating in a hybrid working environment. Its priorities are reliable software delivery, protection of company and client information, business continuity, and cost-effective operations. HR also retains records for two former employees.

| Department | Employees | Accountable role and responsibility |
|---|---:|---|
| IT | 6 | IT Manager — corporate identity, endpoints and Microsoft 365 |
| HR | 4 | HR Lead — employee records and personnel lifecycle |
| Development | 25 | Development Lead — source code, repository access decisions and client test data |
| DevOps | 10 | DevOps Lead — build, test, deployment, workload operations, recovery and monitoring |
| Management | 5 | Management — business direction, security governance and risk decisions |
| **Total** | **50** | |

## 2. IT architecture

![NovaSoft logical IT architecture](Architecture.png)

| ID | Component | Business function | Responsible team |
|---|---|---|---|
| ARC-01 | Hybrid workplace | Office and remote access over the internet | IT |
| ARC-02 | Windows laptops / Microsoft Intune | Managed endpoints and device administration | IT |
| ARC-03 | Microsoft Entra ID | Corporate identity tenant for Microsoft 365, Azure and GitHub SAML SSO | IT |
| ARC-04 | GitHub Enterprise Cloud | Private source repositories with separately managed memberships and roles | Development Lead; DevOps |
| ARC-05 | Microsoft 365 | Exchange Online email; separate SharePoint sites for project documents and HR records | IT; HR; document-owning teams |
| ARC-06 | S01 — Legacy build service | Legacy build and release workflow on an office server | DevOps |
| ARC-07 | S02 — Self-hosted GitHub runner | Build and test jobs on a separate office server | DevOps |
| ARC-08 | S03 — Azure app VM | Application and test service; controlled release deployment | DevOps |
| ARC-09 | S04 — Azure DB VM | Client test data for S03; possible personal data | DevOps; Development Lead |
| ARC-10 | Backup and logging | Recovery for local servers and Azure VMs; Azure Monitor / Log Analytics as the designated central log destination | DevOps |

Entra ID authenticates corporate users. Application data flows directly between endpoints and the relevant services. GitHub uses SAML SSO, while repository memberships and roles are managed separately. SCIM provisioning and deprovisioning are not configured. SharePoint access is based on assigned roles. HR sends departure notices manually to IT. HR and IT do not use automated account reconciliation. IT disables corporate accounts and coordinates repository access revocation with DevOps.

GitHub provides source code and build/test jobs to S02. DevOps manages deployment to S03 independently of the runner. S03 exchanges test data queries and responses with S04. Patch coverage includes S01–S04 and sampled laptops. Backup and logging coverage includes S01, S03 and S04.

Microsoft and GitHub operate their physical infrastructure and managed platform components. NovaSoft is responsible for customer-side identity, data, tenant and repository configuration, contractual obligations, office servers, and Azure guest operating systems and applications. The diagram shows logical trust boundaries and responsibilities, not the physical network topology.

### Trust and responsibility boundaries

| ID | Boundary | Assessment focus | Requirements |
|---|---|---|---|
| TB-01 | Workplace and endpoint management | Device inventory, ownership, patching, awareness | REQ-02, REQ-06, REQ-10 |
| TB-02 | Identity and authentication | Account lifecycle and privileged interactive MFA | REQ-03, REQ-09 |
| TB-03 | Resource authorization | Access reviews, privileged grants and repository permissions | REQ-04, REQ-07–09 |
| RB-01 | Customer/provider responsibility | Customer configuration, workload operations and obligations | REQ-05, REQ-07, REQ-09–12 |
| AB-01 | Assessment boundary | Selected criteria, populations and samples | REQ-01–12 |

### Business dependencies

| ID | Activity | Dependency | Business exposure | Requirements |
|---|---|---|---|---|
| DEP-01 | Offboarding | HR notice, IT deactivation, DevOps repository revocation | Continued access and potential disclosure | REQ-03, REQ-04, REQ-08 |
| DEP-02 | Application sign-in | Entra ID for Azure, M365 and GitHub SSO | Disrupted sign-ins and delayed access | REQ-03, REQ-07, REQ-09 |
| DEP-03 | Software development | Authorized source access and build/test runner | Disclosure, unauthorized changes, delivery delays | REQ-04, REQ-08, REQ-10 |
| DEP-04 | Cloud application operation | Azure infrastructure, VM configuration, app-to-DB access | Application or testing disruption | REQ-05, REQ-10–12 |
| DEP-05 | System recovery | Usable backups and tested restoration | Data loss or prolonged downtime | REQ-11 |
| DEP-06 | Monitoring and investigation | System logging, central collection and log retention | Reduced visibility and investigation capability | REQ-12 |
| DEP-07 | Legacy build patching | Compatibility testing and release planning | Vulnerability exposure or release disruption | REQ-10 |

## 3. Scope and assessment basis

The assessment covers corporate IT, HR, Development, DevOps and Management. It includes all 50 active employees and records for two former employees where relevant. Information assets include source code, client test data, HR records, business email and project documents. The architecture and assessment criteria below define the systems and processes in scope.

The assessment excludes a full ISMS assessment, the remaining 81 Annex A controls, certification, live technical testing, direct assessment of provider infrastructure or landlord facilities, and a comprehensive legal compliance review. The regulatory assessment focuses on the legal register and the applicability of relevant obligations.

### Control criteria and coverage

The thresholds below are NovaSoft's assessment criteria. Coverage includes all records in each defined population unless a sample is specified.

| ID | ISO reference | Control area | Criterion and coverage |
|---|---|---|---|
| REQ-01 | A.5.1 | Policies for information security | Three existing policies have named owners, approval and review within 12 months. |
| REQ-02 | A.5.9 | Inventory of information and other associated assets | All managed laptops in the MDM population are recorded in the inventory with an assigned owner. |
| REQ-03 | A.5.16 | Identity management | Corporate accounts of departed staff are disabled within 24 hours of departure, based on HR and identity records (UTC+7). |
| REQ-04 | A.5.18 | Access rights | Active accounts are reviewed and approved within 90 days. No unsupported access grants are found in the access sample. |
| REQ-05 | A.5.31 | Legal, statutory, regulatory and contractual requirements | The legal register identifies applicable obligations, their owners, review dates and documented applicability. |
| REQ-06 | A.6.3 | Information security awareness, education and training | All 50 active employees complete security awareness training within 12 months. |
| REQ-07 | A.8.2 | Privileged access rights | All active privileged accounts have documented authorization supported by grant approval records. |
| REQ-08 | A.8.4 | Access to source code | Access to sampled private repositories matches approved job roles and access approvals. No former staff have access. |
| REQ-09 | A.8.5 | Secure authentication | All active privileged interactive accounts are enrolled in MFA and subject to an applicable MFA enforcement policy. |
| REQ-10 | A.8.8 | Management of technical vulnerabilities | Critical patches are applied within 14 calendar days of availability; high-severity patches within 30 days. Approved exceptions must have an expiry date and mitigating controls. Coverage: S01–S04 and sampled laptops. |
| REQ-11 | A.8.13 | Information backup | Daily backup jobs succeed or failures are remediated. A successful restore test must be documented within 90 days for S01, S03 and S04. |
| REQ-12 | A.8.15 | Logging | Logging is enabled, logs are centrally collected and retained for at least 90 days for S01, S03 and S04. Evidence of actual retention is assessed separately from configuration. |

### Assessment method

The assessment is based on document examination, record reconciliation, stakeholder consultation records and documented test results. Control status is determined by evaluating available evidence against the defined criteria. Observed failures remain reportable where other evidence is unavailable. Risk evaluation follows the asset and risk methodology in the assessment workbook. Evidence coverage is limited to recorded populations, samples and snapshots. Follow-up verification is recorded separately against action-specific closure criteria; baseline results are retained.

| Status | Definition |
|---|---|
| Implemented | Evidence supports the criteria within scope. |
| Partial | Some criteria are met and others fail. |
| Not implemented | Evidence establishes that the control is absent. |
| Insufficient evidence | Available evidence does not support a determination. |
| N/A | Applicability analysis supports exclusion. |

## 4. Governance and decision authority

Management sponsors the assessment and approves governance decisions. IT, HR, Development and DevOps are responsible for operational evidence and remediation. GRC conducts the assessment, tracks actions and verifies closure. It does not authorize risk acceptance. Customers, cloud service providers and regulatory authorities are external stakeholders.

The IT Manager owns POL-01 Access Control and POL-02 Patch Management. The DevOps Lead owns POL-03 Backup and Recovery. GRC coordinates the legal-register review. The IT Manager may propose exceptions, but risk acceptance requires approval from both the business risk owner and Management. Critical risks must be escalated on the same day.

### Responsibility matrix

R = Responsible; A = Accountable; C = Consulted; I = Informed; — = no assigned role. Department accountability refers to its lead or manager.

| Activity | Management | IT | HR | Development | DevOps | GRC |
|---|---|---|---|---|---|---|
| Approve security policies | A | R | C | C | R | C |
| Maintain laptop inventory | I | A/R | C | — | — | C |
| Provide departure notices | — | C | A/R | — | — | — |
| Disable corporate accounts | — | A/R | C | — | I | C |
| Approve source code access | — | C | — | A/R | C | — |
| Administer repository permissions and revocation | — | C | I | A | R | C |
| Manage corporate MFA | I | A/R | — | — | C | C |
| Maintain legal register | A | C | C | — | — | R |
| Coordinate security awareness | A | R | R | — | — | C |
| Patch managed laptops | I | A/R | — | — | — | C |
| Patch S01–S04 | I | C | — | C | A/R | C |
| Perform backup and restore tests | I | — | — | C | A/R | C |
| Maintain critical-system logging | I | C | — | — | A/R | C |
| Conduct control assessment | A | C | C | C | C | R |
| Track and verify remediation | A | C | C | C | C | R |

## 5. Resource constraints

| Constraint | Planning basis |
|---|---|
| Immediate budget | VND 15 million |
| Staff capacity | 40 total staff-hours over 14 days from baseline |
| Technology | Existing subscriptions; no new enterprise platform |
| S01 release freeze | Until 21 December 2026; patching subject to compatibility testing |

Cost and effort figures are planning estimates. Resource allocation, exception decisions and implementation status are documented in the assessment workbook and decision records.

[Evidence register](../02-Evidence/README.md) · [Assessment workbook](../03-Assessment/GRC_Assessment.xlsx) · [References](../References.md)