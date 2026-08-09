# HIPAA Security Rule (Reference)

The Security Rule sets the safeguards that protect electronic PHI (ePHI). It is organized into
administrative, physical, and technical safeguards. Each safeguard has implementation
specifications that are either required or addressable. Not legal advice.

## Required vs Addressable

Required specifications must be implemented. Addressable specifications are not optional in the
casual sense, but they are not a blanket obligation to substitute something either.

Assess each addressable specification against your environment, size, and risk. Three outcomes
are lawful:

1. It is reasonable and appropriate. Implement it.
2. It is not reasonable and appropriate, but an equivalent alternative is. Document why the
   specification does not fit, then implement the alternative.
3. Neither the specification nor an alternative is reasonable and appropriate, and the
   underlying standard is already satisfied by other means. Document that reasoning and
   implement neither.

The third outcome is real but narrow, and it is the one most often claimed without support.
Every outcome requires a written, dated rationale tied to your risk analysis, and the standard
above the specification must still be met. Treat addressable as "assess, decide, and write down
why", never as "skip".

## Administrative Safeguards

The policies, people, and process controls. The heaviest category by volume.

- Security management process: risk analysis (required), risk management, sanction policy,
  information system activity review. The risk analysis is the foundation. Everything else
  references it.
- Assigned security responsibility: name a security official.
- Workforce security: authorization, clearance, and termination procedures for access.
- Information access management: access authorization and access establishment and modification.
- Security awareness and training: reminders, protection from malicious software, log-in
  monitoring, password management.
- Security incident procedures: identify and respond to incidents.
- Contingency plan: data backup, disaster recovery, emergency mode operation, testing.
- Evaluation: periodic technical and non-technical review.
- Business associate contracts: a BAA before a vendor touches ePHI.

## Physical Safeguards

Controls over physical access to systems and media.

- Facility access controls.
- Workstation use and workstation security.
- Device and media controls: disposal, media re-use, accountability, data backup and storage.

For a cloud-hosted product much of this is inherited from your infrastructure provider under
their BAA, but device and workstation controls remain yours, including how you handle laptops
and screens that reach ePHI.

## Technical Safeguards

The controls a builder implements in code and configuration.

- Access control: unique user identification (required), emergency access procedure (required),
  automatic logoff (addressable), encryption and decryption (addressable).
- Audit controls (required): record and examine activity in systems that hold ePHI.
- Integrity: protect ePHI from improper alteration or destruction, with a mechanism to
  authenticate that ePHI has not been altered.
- Person or entity authentication (required): verify that a person or system seeking access is
  who they claim to be.
- Transmission security: integrity controls and encryption for ePHI in transit (both
  addressable, but encryption in transit is expected in practice).

## Encryption

Encryption is addressable in the rule, but treat it as expected for any modern build. Encrypt
ePHI at rest and in transit.

Encryption also matters for breach notification, with a condition that is easy to miss. PHI is
secured, and its exposure outside the reportable category, only when both of these hold:

- What was actually acquired was ciphertext meeting the HHS standard, and
- the decryption key or confidential process was not itself compromised.

Encrypted at rest is not the same as secured at the moment of the incident. An attacker using
stolen application credentials reads plaintext through the application, because the database
decrypts for authorized callers. A stolen laptop holding both an encrypted volume and its key
fails the second condition. In each case the safe harbor does not apply and the four-factor
risk assessment in hipaa-breach-notification.md still runs.

Manage keys deliberately: store them separately from the data they protect, scope access to
them narrowly, rotate on a schedule, and log rotations as evidence. Key separation is what
makes the safe harbor available at all.

## Builder Mapping

Translate the technical safeguards into concrete controls:

- Unique user identification and authentication: per-user accounts, MFA on privileged access,
  no shared credentials, scoped service credentials rather than broad ones.
- Access control at the data layer: row-level access control so a user reaches only their
  authorized records, and least-privilege roles on tables and columns.
- Automatic logoff: session timeouts on the client and short-lived tokens.
- Audit controls: an append-only log of access to ePHI, retained per policy.
- Integrity: checks that data was not silently altered in transit or storage.
- Transmission security: TLS everywhere, no ePHI over unencrypted channels.
- Contingency: tested backups and a documented restore procedure.

## Builder Checklist

- Encrypt ePHI at rest and in transit.
- Enforce unique identity, authentication, and MFA on privileged access.
- Row-level access control and least privilege at the data layer.
- Append-only audit log on ePHI access, with a retention policy.
- Session timeout and short-lived tokens.
- Tested backup and restore.
- A BAA on file before any vendor touches ePHI.
- A documented risk analysis that the rest of the program references.
