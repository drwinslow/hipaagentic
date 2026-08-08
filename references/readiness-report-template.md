# Readiness Report (Template)

Fill this template during the DOCUMENT flow. It summarizes HIPAA safeguard coverage and SOC 2
Trust Services Criteria coverage as readiness with named gaps. It never states that a SOC 2
report exists or that any certification has been issued. Not legal advice.

## 1. Scope

- Product or feature:
- Prepared by:
- Date:
- Frameworks assessed: HIPAA, SOC 2 readiness.

## 2. Readiness Statement

State plainly where things stand. Use honest language only. Example:

"[PRODUCT] has HIPAA-aligned safeguards in place with the gaps listed in section 5. SOC 2
readiness is in progress. No SOC 2 report has been issued. A SOC 2 report is produced by a
licensed CPA firm after an audit."

## 3. HIPAA Safeguard Coverage

Mark each present, partial, or gap.

| Safeguard | Control | Status | Evidence or gap |
|---|---|---|---|
| Administrative | Risk analysis documented | present / partial / gap | |
| Administrative | Security official assigned | | |
| Administrative | Incident response procedure | | |
| Administrative | Contingency and backup plan | | |
| Administrative | BAAs on file for all vendors | | |
| Physical | Device and workstation controls | | |
| Technical | Encryption at rest and in transit | | |
| Technical | Unique identity and authentication, MFA | | |
| Technical | Row-level access control, least privilege | | |
| Technical | Audit logging on PHI access | | |
| Technical | Automatic logoff, short-lived tokens | | |

## 4. SOC 2 Trust Services Criteria Coverage

Readiness view. Mark each present, partial, or gap. Reference soc2-trust-criteria.md.

| Criterion | Control area | Status | Evidence or gap |
|---|---|---|---|
| Security (CC) | MFA and least-privilege access | present / partial / gap | |
| Security (CC) | Change management with review | | |
| Security (CC) | Vulnerability management | | |
| Security (CC) | Vendor and subprocessor management | | |
| Security (CC) | Risk assessment, dated | | |
| Availability | Backup and tested restore | | |
| Processing Integrity | Sync fidelity and reconciliation | | |
| Confidentiality | Encryption and retention policy | | |
| Privacy | Notice, access, disposal | | |

## 5. Vendor BAA Summary

Pull from the vendor BAA checklist. Any gap first.

| Vendor | Data class | BAA on file | Gap | Action |
|---|---|---|---|---|
| [VENDOR] | [data class] | Yes or No | | |

## 6. Top Gaps, Prioritized

1. [Critical] [gap] -> action, owner, target date.
2. [Warning] [gap] -> action, owner, target date.
3. [Suggestion] [hardening] -> action.

## 7. Honest Framing Reminder

- This is a readiness assessment, not an attestation.
- Do not display a SOC 2 badge or claim SOC 2 certification based on this report.
- HIPAA has no certification. HIPAA-aligned means the safeguards are in place, evidenced by
  section 3, not that a body has certified compliance.

---

This report assists compliance work. It is not legal advice. A qualified attorney or compliance
officer signs off.
