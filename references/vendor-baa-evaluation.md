# Vendor BAA Evaluation (Generic Reference)

Determine whether a vendor needs a Business Associate Agreement and whether your existing
agreement actually covers the data it will touch. Not legal advice. When a vendor's role is
ambiguous, treat it as a Business Associate until an attorney says otherwise.

## The Core Rule

Under HIPAA, a vendor that creates, receives, maintains, or transmits PHI on your behalf, to
perform a function or service for you, is a Business Associate and requires a signed BAA before
PHI flows to it. Decide by role and purpose, not by whether bytes touched a disk.

The conduit exception covers a service that merely transports data without accessing it beyond
what transport requires, the way a postal carrier moves a sealed envelope. HHS treats temporary
storage that is incidental to transmission as still within the exception. What takes a vendor
out of it is persistent storage or routine access to the content, not the momentary buffering
every network service performs. The exception is narrower than most people assume, and most
vendors that hold data at rest fall outside it, but "even transiently" is the wrong test.

The conduit case is also not the only situation without a BAA. No BAA is required when:

- No PHI reaches the vendor at all, including when only de-identified data does.
- You disclose PHI to a health care provider for the treatment of an individual.
- The recipient is acting as your workforce rather than as a separate entity.
- The disclosure is to the individual who is the subject of the PHI, or made under an
  authorization they signed.
- The recipient is a plan sponsor, a government agency determining eligibility, or another
  covered entity receiving PHI for its own purposes rather than performing a service for you.

None of these are permission to skip the analysis. Work the role and purpose question, write
down the answer, and when the role is genuinely ambiguous, treat the vendor as a Business
Associate until an attorney says otherwise.

## A BAA Is Not Permission

A BAA and a permitted disclosure are two separate requirements, and passing one says nothing
about the other. A BAA governs what a Business Associate may do with PHI and obligates it to
safeguard the data. It cannot authorize the Business Associate to do something that would
violate the Privacy Rule if you did it yourself.

The failure this prevents: a signed, in-scope BAA with a marketing vendor that then uses a
patient list for its own campaign. The BAA is real, the data class is covered, and the checklist
would report no gap. The disclosure is still impermissible, because marketing generally requires
patient authorization, subject to narrow exceptions. The vendor's paperwork was never the
question.

So for every disclosure, answer both:

1. Legal basis. Is this use or disclosure permitted at all? Treatment, payment, or health care
   operations; another exception in the rule; or a signed patient authorization. Record which.
2. Vendor coverage. Is the recipient a Business Associate, and does an executed BAA reach this
   data class and this use?

A gap in either is a gap. Check the legal basis first, because a disclosure with no permitted
purpose cannot be fixed by signing a BAA.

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
- Purpose: what the vendor does for you.
- Data classes touched: map to the 18 identifiers in phi-identifiers.md.
- Contains PHI: yes, no, or de-identified by a validated method.
- De-identification basis, if claimed: Safe Harbor with all 18 removed and no actual knowledge
  of residual identifiability, or Expert Determination with a dated document. Unvalidated
  scrubbing is not a basis and the payload stays PHI.
- Legal basis for the disclosure: treatment, payment, health care operations, another exception
  in the rule, or a signed patient authorization. Name which one. This is answered before and
  independently of the BAA question, and "we have a BAA" is not an answer to it.
- Role: Business Associate, conduit, recipient outside a BA relationship, or no PHI.
- BAA on file: yes with date, or no.
- BAA scope covers this data class and use: yes or no.
- Subprocessors reviewed: yes or no. Your vendor's subprocessors also touch the PHI.
- Minimum necessary: is the vendor sent only what the purpose requires?
- Gap: what is missing. A missing legal basis and a missing BAA are separate gaps, and either
  one alone blocks the flow.
- Action: establish or document the legal basis, obtain an authorization, sign a BAA, expand
  scope, validate de-identification, reduce the payload to minimum necessary, or remove the
  vendor from the PHI path.

## Common Gotchas

- Free and starter tiers frequently do not include a BAA. The paid or enterprise tier may be
  required before PHI is allowed. Confirm the tier, not just the vendor.
- Analytics and session-replay tools capture form fields, URLs with identifiers, and IP
  addresses by default. These are identifiers. Block PHI capture at the SDK level or keep these
  tools off any PHI surface.
- LLM providers differ on training and retention. If PHI must reach the model, require a BAA and
  a term that excludes your data from training and sets zero or limited retention, and confirm
  the BAA reaches the specific service and model tier you are calling rather than the vendor in
  general. Sending less is the safer default, but "we strip identifiers" only removes the BAA
  question when the result is genuinely de-identified: all 18 identifiers gone with no actual
  knowledge of residual identifiability, or a documented Expert Determination. Removing names
  and emails while keeping exact dates, ZIP codes, record numbers, or a free-text clinical
  narrative is not de-identification, and narratives rarely survive Safe Harbor at all. Until
  the method is validated and written down, treat the payload as PHI and keep every BAA,
  permitted-purpose, retention, and minimum-necessary check in place.
- A vendor that "does not look at your data" may still store it. Storage makes it a Business
  Associate. The conduit exception does not apply to storage.
- Subprocessors inherit the obligation. If your Business Associate uses its own vendors to
  process your PHI, those are covered under your BAA's flow-down terms. Confirm the vendor
  maintains agreements with its subprocessors.

## Output When Used in the DOCUMENT Flow

Produce a checklist with one row per vendor on the data path, sorted so any vendor with a gap
appears first. A gap is any of these, and they are independent:

- No legal basis recorded for the disclosure, or a basis that does not fit the actual use.
- No BAA where the recipient is a Business Associate.
- A BAA whose scope does not reach this data class or this use.
- De-identification claimed but not validated by Safe Harbor or Expert Determination.
- More PHI sent than the purpose requires.

Carry the legal basis as its own column, next to BAA status and never merged with it. A row with
a signed, in-scope BAA and no permitted purpose is a gap, and the checklist must show it as one.
For each gap, state the action. Stamp the not-legal-advice line. Never include real PHI in the
checklist.
