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

State plainly where things stand. Use honest language only, and let the coverage count decide
which sentence you are allowed to write.

Count the rows in sections 3 and 4 first. If any row is still `unverified`, you may not make an
overall claim about safeguards being in place. Say what was assessed and what was not:

"[PRODUCT] has been assessed against [N] of [TOTAL] applicable controls. [X] are present with
dated evidence, [Y] are partial, [Z] are gaps, and [U] remain unverified. Section 6 lists the
prioritized gaps. Assessment is incomplete and this report does not state that safeguards are
in place. SOC 2 readiness is in progress. No SOC 2 report has been issued. A SOC 2 report is
produced by a licensed CPA firm after an audit."

Only when every applicable row is resolved to present, partial, gap, or out of scope, and every
present row carries named dated evidence, may you write the stronger form:

"[PRODUCT] has HIPAA-aligned safeguards in place across all [TOTAL] applicable controls, with
the gaps listed in section 6. SOC 2 readiness is in progress. No SOC 2 report has been issued.
A SOC 2 report is produced by a licensed CPA firm after an audit."

Never average, round up, or describe partial coverage as alignment. An unassessed control is
not a passing control.

### Status Vocabulary

Every row starts at `unverified` and stays there until someone looks. Use exactly these values:

- `unverified`: not yet assessed. The default. Never leave a row blank.
- `present`: implemented, with named evidence and a date in the evidence column. A `present`
  row without dated evidence is `unverified`.
- `partial`: implemented incompletely, or implemented without evidence you can produce.
- `gap`: not implemented.
- `out of scope`: genuinely inapplicable, with the reason stated in the evidence column. Valid
  for optional SOC 2 categories and for HIPAA specifications the entity does not trigger. Not
  valid as a way to retire a control nobody has looked at.

Evidence goes stale. Record the date it was produced as `YYYY-MM-DD`, and treat evidence older
than your review cadence as `partial` until refreshed.

## 3. HIPAA Safeguard Coverage

Every row below must carry a status from the vocabulary in section 2. Default is `unverified`.
This table traces to the Security Rule standards in hipaa-security-rule.md; do not delete rows
to make the report look complete. Mark an inapplicable row `out of scope` with the reason.

Administrative safeguards:

| Safeguard | Control | Status | Evidence and date, or gap |
|---|---|---|---|
| Administrative | Risk analysis documented (required) | unverified | |
| Administrative | Risk management process | unverified | |
| Administrative | Sanction policy for workforce violations | unverified | |
| Administrative | Information system activity review | unverified | |
| Administrative | Security official assigned | unverified | |
| Administrative | Workforce authorization and clearance | unverified | |
| Administrative | Termination procedures revoke access | unverified | |
| Administrative | Information access management | unverified | |
| Administrative | Security awareness and training program | unverified | |
| Administrative | Protection from malicious software | unverified | |
| Administrative | Log-in monitoring and password management | unverified | |
| Administrative | Security incident procedures | unverified | |
| Administrative | Contingency plan: backup, recovery, emergency mode | unverified | |
| Administrative | Contingency plan tested | unverified | |
| Administrative | Periodic evaluation, technical and non-technical | unverified | |
| Administrative | BAAs on file for all vendors | unverified | |

Physical safeguards:

| Safeguard | Control | Status | Evidence and date, or gap |
|---|---|---|---|
| Physical | Facility access controls | unverified | |
| Physical | Workstation use and workstation security | unverified | |
| Physical | Device and media controls: disposal and re-use | unverified | |
| Physical | Media accountability and backup storage | unverified | |

Technical safeguards:

| Safeguard | Control | Status | Evidence and date, or gap |
|---|---|---|---|
| Technical | Unique user identification (required) | unverified | |
| Technical | Emergency access procedure (required) | unverified | |
| Technical | Automatic logoff, short-lived tokens | unverified | |
| Technical | Encryption and decryption of ePHI at rest | unverified | |
| Technical | Encryption in transit | unverified | |
| Technical | Row-level access control, least privilege | unverified | |
| Technical | Audit controls: logging on PHI access (required) | unverified | |
| Technical | Integrity: ePHI not improperly altered or destroyed | unverified | |
| Technical | Mechanism to authenticate ePHI integrity | unverified | |
| Technical | Person or entity authentication, MFA (required) | unverified | |
| Technical | Transmission security: integrity controls | unverified | |

Organizational and documentation requirements:

| Safeguard | Control | Status | Evidence and date, or gap |
|---|---|---|---|
| Organizational | BAA terms meet the required content | unverified | |
| Documentation | Policies and procedures written and current | unverified | |
| Documentation | Records retained six years from creation or last effect | unverified | |
| Privacy Rule | Notice of Privacy Practices current, including Part 2 content where applicable | unverified | |
| Privacy Rule | Patient access, amendment, and accounting of disclosures supported | unverified | |
| Privacy Rule | Fully self-paid restriction can be honored | unverified | |

Addressable specifications still need a recorded decision. For each one marked `out of scope` or
satisfied by an alternative, state which of the three outcomes in hipaa-security-rule.md applies
and where the written rationale lives.

## 4. SOC 2 Trust Services Criteria Coverage

Readiness view. Default every row to `unverified`. Reference soc2-trust-criteria.md.

Security is the only required category and covers CC1 through CC9. All nine must be assessed,
not just the technical ones. The other four categories are optional and are included only if the
service commits to them; mark an uncommitted category `out of scope` with that reason, which is
different from leaving it unassessed.

Security, Common Criteria (required):

| Criterion | Control area | Status | Evidence and date, or gap |
|---|---|---|---|
| CC1 Control Environment | Org structure, roles, background checks, code of conduct | unverified | |
| CC2 Communication and Information | Policies published, responsibilities communicated | unverified | |
| CC3 Risk Assessment | Documented risk assessment, refreshed on a cadence | unverified | |
| CC4 Monitoring | Control monitoring, internal review, findings tracked to closure | unverified | |
| CC5 Control Activities | Controls that mitigate the assessed risks | unverified | |
| CC6 Logical and Physical Access | MFA, least privilege, encryption, key management | unverified | |
| CC7 System Operations | Vulnerability management, monitoring, incident response | unverified | |
| CC8 Change Management | Reviewed, tested, approved changes | unverified | |
| CC9 Risk Mitigation | Vendor and business partner risk management | unverified | |

Optional categories. Set each to `out of scope` if not committed to, or assess every row:

| Criterion | Control area | Status | Evidence and date, or gap |
|---|---|---|---|
| Availability | Backup and tested restore | unverified / out of scope | |
| Availability | Capacity monitoring and uptime targets | unverified / out of scope | |
| Processing Integrity | Sync fidelity and reconciliation | unverified / out of scope | |
| Confidentiality | Encryption and retention policy | unverified / out of scope | |
| Confidentiality | Defined disposal for confidential data | unverified / out of scope | |
| Privacy | Notice, choice, access, disposal | unverified / out of scope | |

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
- That claim is only available when section 3 is complete. Any row still `unverified` means the
  report describes partial assessment, and the statement in section 2 must say so. Coverage
  claims are bounded by what was actually examined, never by what was listed.
- An `out of scope` row needs a stated reason. Without one it is `unverified`.

---

This report assists compliance work. It is not legal advice. A qualified attorney or compliance
officer signs off.
