# Vendor BAA Evaluation (Generic Reference)

Determine whether a vendor needs a Business Associate Agreement and whether your existing
agreement actually covers the data it will touch. Not legal advice. When a vendor's role is
ambiguous, treat it as a Business Associate until an attorney says otherwise.

## The Core Rule

Under HIPAA, any vendor that creates, receives, maintains, or transmits PHI on your behalf is a
Business Associate and requires a signed BAA before PHI flows to it. The only narrow exception
is a true conduit: a service that merely transports data without accessing it, the way a postal
carrier moves a sealed envelope. The conduit exception is narrower than most people assume. A
vendor that stores PHI, even transiently, or that can access it, is a Business Associate, not a
conduit.

Two failure modes matter equally:

1. No BAA on a path where PHI flows. This is a gap.
2. A BAA on file that does not cover the data class or the use now in play. Signing a BAA once
   does not cover every future data flow to that vendor. Scope matters.

## Vendor Categories in a Healthcare or Dental Stack

For each category, the default expectation on whether a BAA is needed. Always confirm against
the actual data the integration touches.

| Category | Typically needs a BAA | Notes |
|---|---|---|
| PMS or EHR integration | Yes | Direct source of PHI. Always a Business Associate. |
| Hosting, database, infrastructure | Yes | Stores PHI. Needs a BAA and encryption at rest. |
| Email delivery | Yes if messages contain PHI | Appointment or clinical content is PHI. |
| SMS, voice, telephony | Yes if content or transcripts contain PHI | Call recordings and transcripts are PHI. |
| Payments processor | Usually no for card data alone | Card data is PCI, not PHI. Becomes a BAA question if PHI is attached to the transaction. |
| AI or LLM provider | Yes if PHI reaches the prompt | Prefer stripping identifiers. If PHI must flow, require a BAA and a no-training, zero or limited retention term. |
| Analytics and product telemetry | Yes if identifiers are captured | SDKs often capture identifiers by default. Configure to exclude PHI or get a BAA. |
| Error monitoring and logging | Yes if error payloads can contain PHI | Stack traces and request bodies leak PHI. Scrub or get a BAA. |
| E-signature | Yes if documents contain PHI | Consent and clinical forms are PHI. |
| Scheduling and patient communication | Yes | Patient identifiers plus appointment data are PHI. |
| Cloud file storage | Yes if files contain PHI | Images, charts, and exports are PHI. |
| Cloud infrastructure and platform | Yes | Get the platform BAA even if you use a subset of services. |

## Per-Vendor Evaluation Template

Fill one row per vendor on the data path.

- Vendor: name.
- Purpose: what it does in your stack.
- Data classes touched: map to the 18 identifiers in phi-identifiers.md.
- Contains PHI: yes or no.
- Role: Business Associate, conduit, or no PHI.
- BAA on file: yes with date, or no.
- BAA scope covers this data class and use: yes or no.
- Subprocessors reviewed: yes or no. Your vendor's subprocessors also touch the PHI.
- Gap: what is missing.
- Action: sign a BAA, expand scope, strip identifiers before sending, or remove the vendor from
  the PHI path.

## Common Gotchas

- Free and starter tiers frequently do not include a BAA. The paid or enterprise tier may be
  required before PHI is allowed. Confirm the tier, not just the vendor.
- Analytics and session-replay tools capture form fields, URLs with identifiers, and IP
  addresses by default. These are identifiers. Block PHI capture at the SDK level or keep these
  tools off any PHI surface.
- LLM providers differ on training and retention. If PHI must reach the model, require a BAA and
  a term that excludes your data from training and sets zero or limited retention. The safer
  default is to strip identifiers before the prompt so no BAA question arises.
- A vendor that "does not look at your data" may still store it. Storage makes it a Business
  Associate. The conduit exception does not apply to storage.
- Subprocessors inherit the obligation. If your Business Associate uses its own vendors to
  process your PHI, those are covered under your BAA's flow-down terms. Confirm the vendor
  maintains agreements with its subprocessors.

## Output When Used in the DOCUMENT Flow

Produce a checklist with one row per vendor on the data path, sorted so any vendor with a gap
(no BAA, or a BAA that does not cover the data class) appears first. For each gap, state the
action. Stamp the not-legal-advice line. Never include real PHI in the checklist.
