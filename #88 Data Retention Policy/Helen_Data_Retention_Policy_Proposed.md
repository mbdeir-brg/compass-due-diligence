# Data Retention Policy

**Helen Now, LLC ("Helen")**  
**PROPOSED POLICY — NOT APPROVED OR IN EFFECT**  
**Draft for management and legal review; prepared for investor due diligence**  
October 9, 2026

> **Important status notice:** This document is a proposal only. It has **not been approved, adopted, or implemented as an operational policy**. The retention periods, deletion deadlines, review frequencies, and technical controls described below are proposed requirements, **not representations of Helen's current practices or capabilities**. They become binding internal policy only upon written approval and the specified effective date. Approval does not itself establish that all technical controls have been implemented. Any external disclosure must distinguish proposed requirements, approved requirements, implemented controls, and outstanding gaps.

| Field | Details |
|---|---|
| **Version** | 1.1 — proposed revision |
| **Draft date** | October 9, 2026 |
| **Status** | Proposed; not approved or operationally effective |
| **Effective date** | To be established by written management approval |
| **Policy owner (proposed)** | Mahmoud Bdeir, Chief Digital Innovation Officer |
| **Approver (proposed)** | Jeff Bennett, Chief Executive Officer |
| **Next review** | To be set at approval |

## Introduction

This document proposes a Data Retention Policy for Helen Now, LLC ("Helen"). It describes intended requirements for retention, protection, legal preservation, and disposal of company and tenant information. It is subject to legal, contractual, technical, and management validation before adoption.

## Purpose

The proposed policy covers customer, employee, contractor, financial, operational, engineering, and corporate information. Its objectives are to retain information for documented purposes and applicable obligations; minimize unnecessary retention; preserve information under authorized legal holds; and securely dispose of information when retention is no longer justified.

Helen's current service-request operations do not maintain clinical medical records as a core function. They do use system-generated patient identifiers to associate requests initiated by or on behalf of patients with related operational activity. Such identifiers and request information **must not be presumed anonymous or outside the scope of protected health information (PHI)** merely because names are not stored. Their classification and any applicable HIPAA or other privacy obligations require legal and customer-specific assessment.

## Scope and Responsibilities

This proposal applies to personnel and providers handling Helen information across databases, cloud systems, analytics environments, email, collaboration tools, development systems, endpoints, exports, paper records, and backups, from creation through disposal.

| Role | Proposed responsibility |
|---|---|
| **Policy Owner** | Maintain this policy and the retention register; coordinate approval, exceptions, reviews, and management reporting. |
| **Legal Counsel or Designated Legal Adviser** | Validate legal and contractual retention obligations, advise on privacy classifications and conflicts, and authorize issuance and release of legal holds. |
| **Engineering and IT** | Implement retention, access, deletion, backup expiry, recovery, and verification controls; document capabilities and gaps. |
| **Customer Operations** | Coordinate customer authorizations, service-related retention needs, data returns, and requests affecting tenant data. |
| **Security Function** | Coordinate security-log and incident retention, access controls, and relevant control testing; the responsible individual or team must be designated. |
| **Business Record Owners** | Classify records, propose retention triggers and periods, authorize disposal scope, and review exceptions. |
| **Privacy Contact** | Receive and coordinate privacy requests with customers, Legal, and relevant technical teams; the contact must be designated. |
| **All Personnel** | Use approved repositories, follow adopted procedures, and report unauthorized copies, retention, or disposal failures. |

One individual may fulfill multiple roles. Named assignments and escalation paths must be recorded before the policy becomes operational.

## Retention Rules

### Database-per-Tenant Architecture and Data Retention

Helen employs a **database-per-tenant architecture** in which each tenant has a dedicated primary Online Transaction Processing (OLTP) database and a corresponding staging database. Data from primary OLTP databases is periodically transferred to Online Analytical Processing (OLAP) environments, data lakes, and backup storage under operational processes. Analytical, storage, or recovery infrastructure may contain data from multiple tenants; tenant separation in the primary database does not alone establish isolation in downstream systems.

![Database-per-Tenant Architecture](Database_Per_Tenant_Architecture.png)

*Figure 1. Helen's database-per-tenant architecture. The referenced image must be supplied alongside this Markdown file for PDF generation.*

The proposed retention and disposal requirements apply to tenant data and associated copies throughout this architecture, including replicas, exports, indexes, and caches. Tenant-specific operations must not alter another tenant's information. Backup-specific limitations and controls are addressed under **Backups and Recovery**.

### Retention Register

Each record category must have an approved owner, purpose, systems and providers, legal or contractual basis where applicable, retention trigger, period, disposal method, verification method, and exceptions. Copying, exporting, migrating, or restoring a record does not restart its original retention period.

Retain only information necessary for a documented purpose. A longer retention requirement for one category does not authorize retaining unrelated sensitive attachments, credentials, or customer content. Information that is genuinely anonymous may be handled outside personal-data requirements where lawful; pseudonymized or coded information remains subject to this policy when re-identification is reasonably possible.

Applicable preservation obligations and legal requirements override routine deletion. Customer instructions and contracts govern data handled on a customer's behalf, subject to law. Legal must resolve conflicting obligations rather than automatically selecting the longest period. Categories without an approved schedule must be assessed before continued processing; newly introduced regulated data requires a category-specific review.

## Proposed Retention Schedule

**All periods in this section are proposed, unapproved, and unverified against Helen's current technical configurations and contractual obligations.** Record owners and Legal must validate the periods and document their justification before adoption. A blank or pending period is not authorization for indefinite retention.

A retention period starts at the trigger stated for the category. Unless a row specifies another deadline, eligible data must be disposed of within 30 calendar days after expiration; this execution window does not authorize ordinary use of expired records. Active legal holds, binding obligations, and documented approved exceptions may delay disposal. Recovery backups are governed by their separate expiry and restoration controls.

| Record Category | Proposed Owner | Proposed Retention Period, Trigger, and Requirements |
|---|---|---|
| **Tenant Service Request and Operational Data** | Engineering and Customer Operations | Retain service requests, concierge assignments, statuses, completion records, timestamps, and related operational data during the contractual relationship, subject to any applicable post-termination obligations. Upon termination or an authorized deletion instruction, arrange agreed return or export and delete **eligible** data from active systems within 30 days; retain only records subject to documented continuing obligations. |
| **Patient Identifiers and Request Associations** | Engineering and Customer Operations | Helen uses system-generated identifiers to link patient-associated service requests. Retain identifiers and associations for the period applicable to the related operational records; evaluate whether the data is PHI or otherwise regulated in its actual context. |
| **Customer Organization and Contact Information** | Customer Operations | Retain organization profiles and business contacts during the customer relationship; delete eligible information within 30 days after closure or termination, subject to separately scheduled business records. Review inactive accounts annually. |
| **Application User Accounts and Profiles** | Engineering and Customer Operations | Retain active account information while access is authorized. Deactivate access promptly when no longer required; preserve only identity references needed for traceability of requests created, assigned, or serviced by the user, for the retention period of the associated records. Remove unnecessary credentials, permissions, and profile fields according to the applicable schedule. |
| **Support Tickets and Correspondence** | Customer Operations | 24 months after ticket closure. Remove unnecessary sensitive attachments sooner; separately preserve records subject to claims or holds. |
| **Raw Product Analytics** | Engineering | 90 days from collection. Collect only necessary usage and performance information; minimize identifiers and sensitive tenant content. |
| **Routine Application Logs** | Engineering | 90 days from collection. Retain troubleshooting and diagnostic events; exclude secrets and unnecessary sensitive content. Records serving as security or audit evidence follow the applicable longer category. |
| **Security, Authentication, and Administrative Audit Logs** | Security or IT | 12 months from event date; relevant incident evidence follows the incident schedule or a hold. Validate against customer security requirements. |
| **Routine Email and Internal Chat** | IT and Business Owners | 24 months from message date. Preserve substantive business records under their own categories. Implement through validated Microsoft 365 and other collaboration-system retention settings, accounting for preservation holds. |
| **Temporary Exports and Production-Derived Test Data** | Engineering and Business Owners | Delete within 30 days of creation or when the task ends, whichever is earlier. Prefer synthetic data; production-derived test data requires authorization and appropriate safeguards. |
| **Security Incident Files** | Security and Legal | 3 years after incident closure, subject to verified legal, insurance, contractual, or preservation obligations. Minimize personal information. |
| **Privacy Requests, Deletion Evidence, and Exception Approvals** | Policy Owner | 3 years after the relevant request closes, disposal is verified, or exception expires, respectively. Retain minimal evidence without reproducing deleted content. |
| **Recovery Backups** | IT and Engineering | Proposed maximum 90 days from creation for routine recovery backups. Validate all backup, snapshot, point-in-time recovery, and provider-managed copies; exceptions and legal preservation are separately controlled. |
| **Employee and Contractor Records** | Management / HR and Legal | **Pending legal and contractual validation.** Define separate triggers and periods for personnel files, agreements, compensation, and related records before approval. |
| **Financial, Accounting, and Tax Records** | Finance and Legal | **Pending legal validation.** Define jurisdiction-specific periods and triggers for invoices, payments, ledgers, and tax records. |
| **Corporate and Governance Records** | Management and Legal | **Pending legal validation.** Identify records requiring long-term or permanent retention, including governance approvals and entity records. |
| **Customer Contracts and Agreements** | Management and Legal | **Pending contractual and legal validation.** Define retention after termination or expiry, including amendments and statements of work. |
| **Vendor and Subcontractor Agreements** | Management and Legal | **Pending contractual and legal validation.** Define periods following agreement termination and final settlement. |
| **Software Development and Engineering Records** | Engineering | **Pending operational and legal validation.** Classify source code, release artifacts, deployment history, work items, and engineering evidence separately from transient logs. |
| **Intellectual Property and Patent Records** | Management and Legal | **Pending legal validation.** Determine appropriate long-term preservation of patent, invention, ownership, and related intellectual-property records. |

The categories marked **Pending** must receive approved periods, triggers, and owners in the retention register before this schedule can be considered complete. This table does not assert that any proposed retention duration is already configured or enforced.

## Deletion and Disposal

Engineering executes technical disposal; designated record owners confirm authorization and scope. Before deleting data, responsible personnel must check the retention trigger, legal holds, contractual requirements, and approved exceptions. Data subject to an active legal hold must not be deleted. Use automated expiration where technically feasible; implementation status must be verified and documented.

Deletion applies to all applicable active systems and copies described in the architecture and retention register, including service providers, employee devices, exports, collaboration systems, and derived storage. Archiving or moving records to a recycle bin is not completed disposal. Recovery copies may remain until approved backup expiry under the safeguards below.

Procedures must distinguish **record-level deletion** from **tenant-level deletion**. Both require appropriate authorization, verification of affected systems, and safeguards against altering another tenant's data, particularly in shared downstream environments.

Use disposal methods appropriate to the storage technology and sensitivity of the data, including secure logical deletion, media sanitization, or validated cryptographic erasure. For managed cloud services, documented provider lifecycle and sanitization controls may be used where suitable. Paper records must be securely destroyed. Removing names or substituting system-generated IDs does not, by itself, establish anonymization.

Record the category, affected systems, tenant or deletion scope where appropriate, trigger, authorization, execution and verification dates, method, owner, outcome, and exception. Evidence must not recreate deleted content. Assign failed or incomplete deletions to an owner, assess impact, track remediation, and escalate unresolved issues to the policy owner. Review overdue records and failed deletion jobs **monthly** as specified under Security and Oversight.

## Backups and Recovery

Recovery backups are for business continuity and recovery, not indefinite archives. Under this proposal, routine backups must be encrypted, access-controlled, logged where appropriate, and expired within **90 days of creation**, subject to validated legal and contractual exceptions. Engineering and IT must verify actual schedules and capabilities for database backups, snapshots, point-in-time recovery, and provider-managed copies before claiming compliance.

Backup and restoration procedures must preserve tenant isolation, including when shared recovery infrastructure is involved. When targeted deletion within an immutable or otherwise non-editable backup is technically unavailable, eligible deleted data may remain only until scheduled expiry, with restricted access and documented limitations, expiry dates, and safeguards. The permissibility of delayed expiry must be validated against applicable obligations.

Before a restored environment returns to ordinary use, Engineering and IT must reapply relevant deletion instructions, expired-record rules, and tenant-specific requirements. Maintain a minimal deletion ledger for at least as long as recoverable copies could reintroduce deleted records. Test this process in documented recovery exercises **at least annually** under the proposed oversight schedule.

Legal preservation copies must be controlled separately from routine recovery backups, restricted to their authorized purpose, and disposed of after formal hold release when no other obligation remains.

## Legal Holds and Exceptions

When litigation, regulatory investigations, preservation-related audits, or similar obligations arise or are reasonably anticipated, personnel must notify the designated legal adviser promptly. Legal must issue a written hold identifying affected records, tenants, systems, custodians, scope, and safeguards. Suspend routine and automated deletion only for affected information, including relevant provider-held copies; unaffected information continues under its normal schedule.

Preservation must cover relevant copies across the architecture and maintain tenant isolation. Legal reviews active holds **at least quarterly** and releases them in writing. After release, apply the original retention trigger; dispose of already-expired records within 30 calendar days unless another documented obligation applies.

Non-hold exceptions require written policy-owner approval and Legal review. Document purpose, justification, affected records and systems, responsible owner, safeguards, approval and end dates, and next review. Review exceptions at least quarterly. Storage convenience or unspecified future usefulness is not sufficient justification for extended retention. Maintain an auditable record of holds, releases, and exceptions.

## Individual Requests and Service Providers

Route privacy requests involving personal information, patient identifiers, or tenant data promptly to the designated privacy contact. Verify requests proportionately and meet applicable deadlines. Helen must assess its legal role under the relevant law and agreement; where it handles data for a healthcare customer, coordinate with that customer and obtain appropriate authorization before disclosure, alteration, export, or deletion.

Authorized requests must be assessed across relevant copies and systems, with necessary restrictions on information retained under a valid obligation. Engineering and Customer Operations must document execution and verification using the procedures in this policy.

Contracts with relevant providers must address retention, safeguards, return and deletion at termination, recovery backups, assistance with requests and holds, and applicable subprocessor obligations. Obtain suitable deletion confirmation or evidence and escalate capability gaps before relying on a provider for an obligation it cannot fulfill.

Customer agreements and privacy notices must accurately reflect approved retention rules and verified operational capabilities. Helen must not represent proposed controls as implemented or promise deletion timelines it cannot reliably meet.

## Security and Oversight

Information retained under this proposed policy must be protected through least-privilege access, appropriate encryption, approved repositories, access review, tenant isolation, and secure disposal. Archival or extended-retention status does not remove these safeguards.

| Review or Control | Proposed Frequency and Requirement |
|---|---|
| **Policy Review** | At least annually and after material legal, contractual, product, system, or data-category changes; coordinated by the policy owner. |
| **Retention and Deletion Monitoring** | Monthly review of overdue records, failed deletion processes, and unresolved disposal activities, with documented ownership and remediation. |
| **Legal Holds and Exceptions** | At least quarterly; confirm necessity, scope, safeguards, approvals, and expiry dates. |
| **Service Provider Compliance** | At least annually and after material service or agreement changes; review retention and deletion capabilities. |
| **Access Control Review** | At least annually and after significant access changes; verify that deactivated users cannot access Helen systems. |
| **Deletion Evidence and Backup Recovery Testing** | At least annually; sample disposal evidence, test backup expiry and restoration, and verify previously deleted data is not reintroduced. |
| **Policy Compliance and Corrective Actions** | At least quarterly; review unresolved deficiencies and remediation status. |

Relevant personnel must receive training at onboarding and after material changes. Suspected unauthorized retention, access, loss, or incomplete disposal must be reported through Helen's security incident process and escalated as warranted. The policy owner must maintain review, training, exception, and corrective-action evidence according to the approved schedule.

## Adoption and Investor Disclosure

Before the policy becomes effective, management must complete or formally address the following:

| Step | Requirement |
|---|---|
| 1 | Obtain legal review of applicable jurisdictions, PHI and other regulated-data classifications, customer contracts, and retention obligations. |
| 2 | Complete pending retention categories and approve the retention register, triggers, exceptions, and customer-facing commitments. |
| 3 | Assign named owners for policy, legal, privacy, security, customer operations, and technical controls. |
| 4 | Inventory systems and providers; validate deletion, tenant isolation, backup expiry, restoration, Microsoft 365 retention, and evidence capabilities. |
| 5 | Record any unimplemented requirements, risks, remediation owners, target dates, and interim safeguards in a separate implementation register. |
| 6 | Approve the policy in writing, set an effective date and first review date, and communicate applicable obligations to personnel. |

**Investor disclosure:** Until written approval, describe this document only as a **proposed, non-operational policy**. Following approval, distinguish adopted policy requirements from controls actually implemented and tested. Disclose material gaps and remediation plans accurately; do not characterize policy approval alone as proof of operational compliance. Share aggregate control evidence without unnecessarily exposing tenant or personnel data.

**Approval record (to be completed):** Approving authority; approval date; effective date; named policy owner; next review date; implementation register reference.

## Reference Guidance

Legal and technical reviewers should consult applicable customer agreements and business associate arrangements, relevant federal and state record-retention and privacy requirements, provider documentation, and recognized information-disposal guidance such as NIST SP 800-88. References inform validation; they do not establish that Helen currently complies with any particular standard.
