# HIPAA Privacy Rule (Reference)

The Privacy Rule governs how PHI may be used and disclosed and what rights patients have over
their information. It applies to PHI in any form. Where the Security Rule is about protecting
electronic PHI technically, the Privacy Rule is about who may see it, for what purpose, and what
a patient can ask you to do with it. Not legal advice.

## Minimum Necessary

Use or disclose only the minimum PHI needed for the purpose at hand. This is the single rule a
builder violates most often. It shapes design directly:

- Queries return only the fields the feature needs, not the whole patient record.
- Roles see only the records and columns their job requires.
- An API response, an export, or an LLM prompt carries the narrowest slice that does the job.
- Logs and error payloads carry no PHI, because a log line rarely needs the minimum necessary.

Minimum necessary does not apply to disclosures to the patient, to a provider for treatment, or
where the patient has authorized the disclosure.

## Permitted Uses And Disclosures

PHI may be used or disclosed without patient authorization for treatment, payment, and health
care operations, together called TPO. Most in-app data flows in a practice tool fall under TPO.
Beyond TPO, disclosure generally requires a written patient authorization, with specific
exceptions defined in the rule (for example public health or legal requirements).

For a builder this means:

- A feature that supports care, billing, or running the practice is usually a permitted use.
- A feature that sends PHI somewhere new, especially to a third party or a marketing surface,
  needs an authorization or a business associate relationship with a BAA, or both.

## Patient Rights

The Privacy Rule gives patients rights your product may need to support:

- Access: a patient can inspect and get a copy of their record, generally within 30 days.
- Amendment: a patient can request a correction to their record.
- Accounting of disclosures: a patient can request a list of certain disclosures of their PHI.
- Restriction: a patient can request limits on uses and disclosures.
- Confidential communications: a patient can ask to be contacted a certain way, for example a
  specific phone or address.

If your app holds the record of truth or a patient-facing surface, design for access and
accounting from the start. Retrofitting an accounting of disclosures onto a system that kept no
disclosure log is expensive.

## De-Identification

De-identified data is not PHI and falls outside the Privacy Rule. There are two lawful methods:

- Safe Harbor: remove all 18 identifiers listed in phi-identifiers.md, and have no actual
  knowledge that the remaining data could identify the person.
- Expert Determination: a qualified statistician determines and documents that re-identification
  risk is very small.

Stripping names but leaving a full date of birth, a ZIP code, and a rare procedure is not
de-identification. Safe Harbor is all 18 or none.

## Notice Of Privacy Practices

A covered entity must give patients a notice describing how their PHI is used and their rights.
If your product is patient-facing on behalf of a practice, the notice is the practice's
obligation, but your product should not contradict it or collect beyond it.

## Builder Checklist

- Every query and response is scoped to minimum necessary.
- Roles enforce least privilege on records and columns.
- No PHI in logs, error bodies, analytics, or LLM prompts unless stripped or covered.
- Patient access and, where relevant, a disclosure log exist by design.
- Any new disclosure to a third party has a BAA or an authorization behind it.
- De-identification, if claimed, removes all 18 identifiers or is expert-determined.
