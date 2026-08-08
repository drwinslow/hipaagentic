# SOC 2 Trust Services Criteria (Readiness Reference)

This pack is for readiness and gap analysis only. It never asserts that a SOC 2 report
exists, that a Type I or Type II attestation has been issued, or that any badge may be
displayed. Not legal advice. A SOC 2 report is produced only by a licensed CPA firm after an
audit. Readiness means the controls exist and generate evidence, not that an auditor has
signed anything.

## The Difference That Matters

- Readiness: your controls are designed and operating, and you can show evidence. You can say
  this to yourself and to an auditor. You cannot say it to a customer as a certification.
- Type I: an auditor's opinion that controls are suitably designed at a point in time.
- Type II: an auditor's opinion that controls operated effectively over a window, usually
  three to twelve months. Type II requires an observation period, an auditor, and evidence
  collected across that whole window.

Until a CPA issues a report, the honest statements are "working toward SOC 2", "SOC 2 readiness
in progress", or "HIPAA-aligned controls in place". Never "SOC 2 certified" or a Type II badge.

## The Five Trust Services Criteria

Security is the only required category and is called the Common Criteria. The other four are
included only if the service commits to them. For a dental SaaS handling PHI, Security plus
Confidentiality plus Privacy is the natural scope, with Availability added once uptime is a
contractual promise.

### 1. Security (Common Criteria, required)

The baseline. Protection against unauthorized access, disclosure, and damage. Organized as
CC1 through CC9:

- CC1 Control Environment: org structure, roles, background checks, code of conduct.
- CC2 Communication and Information: policies published, responsibilities communicated.
- CC3 Risk Assessment: a documented risk assessment, refreshed on a cadence.
- CC4 Monitoring: control monitoring, internal review, findings tracked to closure.
- CC5 Control Activities: the controls that mitigate the assessed risks.
- CC6 Logical and Physical Access: authentication, authorization, least privilege, MFA,
  encryption, key management, physical access to infrastructure.
- CC7 System Operations: vulnerability management, monitoring, incident detection and response.
- CC8 Change Management: reviewed, tested, approved changes to code and infrastructure.
- CC9 Risk Mitigation: vendor and business partner risk management.

### 2. Availability

The system is available for operation as committed. Backups, disaster recovery, capacity
monitoring, uptime targets, and tested restore procedures.

### 3. Processing Integrity

Processing is complete, valid, accurate, timely, and authorized. In healthcare software this
usually means sync fidelity with a practice management or EHR system: records land complete and
correct, derived figures reconcile against a known yardstick, and there is no silent data loss
between ingestion and display.

### 4. Confidentiality

Information designated confidential is protected. Encryption, access restriction, and defined
retention and disposal for confidential business and clinical data.

### 5. Privacy

Personal information is collected, used, retained, disclosed, and disposed of per the entity's
privacy notice and applicable criteria. This overlaps HIPAA heavily for PHI, and covers notice,
choice, access, and disposal.

## Common Controls Mapped to Evidence

For each criterion the auditor wants a control and the evidence it produces. This is the
readiness checklist. Mark each as present, partial, or gap.

| Control area | Criterion | Evidence an auditor expects |
|---|---|---|
| MFA on all admin and infra access | CC6 | MFA enforcement screenshots, IdP config |
| Least-privilege RBAC | CC6 | Role definitions, access review records |
| Encryption in transit and at rest | CC6 | TLS config, DB encryption settings |
| Key management and rotation | CC6 | Key inventory, rotation log with dates |
| Audit logging on PHI access | CC6, CC7, Privacy | Log samples, retention policy |
| Vulnerability scanning | CC7 | Scan reports, remediation tracking |
| Incident response plan | CC7 | Written plan, test or tabletop record |
| Change management | CC8 | PR reviews, approvals, deploy records |
| Vendor and subprocessor management | CC9 | Vendor list, BAAs, security reviews |
| Backup and restore | Availability | Backup schedule, tested restore log |
| Risk assessment | CC3 | Dated risk assessment document |
| Access reviews on a cadence | CC6, CC4 | Quarterly access review records |
| Data retention and disposal | Confidentiality, Privacy | Retention policy, disposal records |
| Published privacy notice | Privacy | Live notice, consent handling |

## Readiness Framing for a Solo-Founder SaaS

A single operator can reach readiness. The gaps that usually block it are not technical, they
are evidence and cadence:

- Controls exist but produce no dated evidence. Fix: turn each control into an artifact with a
  timestamp (a logged access review, a rotation entry, a scan report).
- No written risk assessment or incident response plan. Fix: write both, review on a cadence.
- Key rotation overdue. Fix: rotate, then log the rotation as recurring evidence.
- Vendor BAAs on file but no security review or subprocessor list. Fix: maintain the registry
  and record a review per vendor.
- Access is broad. Fix: least privilege plus a scheduled access review that leaves a record.

A compliance automation platform can collect and organize much of this evidence for you. The
skill's job is to flag which controls are present, partial, or a gap, and to keep every statement
honest: readiness with named gaps, never a certification.

## What This Skill Should Never Do

- Never generate a badge, seal, or marketing line implying SOC 2 certification or Type II.
- Never tell the user they "are SOC 2 compliant". Say which criteria are covered and which have
  gaps.
- Never treat readiness as equivalent to an issued report.
