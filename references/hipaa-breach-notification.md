# HIPAA Breach Notification (Reference)

The Breach Notification Rule sets what counts as a breach of unsecured PHI and what you must do
when one occurs. A builder's job is to make breaches rare, make them detectable, and make the
required records possible. Not legal advice.

## What Counts As A Breach

A breach is an acquisition, access, use, or disclosure of PHI in a manner not permitted by the
Privacy Rule that compromises the security or privacy of the PHI. An impermissible use or
disclosure is presumed to be a breach unless you demonstrate a low probability that the PHI was
compromised, using the risk assessment below.

Secured PHI is out of scope, but the safe harbor is narrower than "we encrypt". PHI counts as
secured only when both conditions hold:

1. What was actually acquired or accessed was ciphertext encrypted to the HHS standard, and
2. the decryption key or confidential process was not itself breached.

Both must be true. Encrypted at rest describes storage, not the state of the data at the moment
of the incident. These common cases fail the test and remain full breaches:

- Stolen or misused credentials used to read records through the application. The database
  decrypts for an authorized caller, so what the attacker acquired was plaintext.
- A compromise that takes the key or the key store along with the data.
- An authorized session, an export, a report, or an API response that returns decrypted PHI.
- A misconfigured bucket or endpoint serving decrypted content.

Encryption is still the strongest lever available, and it is the practical reason to encrypt
ePHI at rest and in transit with keys held separately. But never close a breach analysis on the
existence of encryption alone. Establish what was actually acquired and whether the key held.
If either is unclear, the presumption of breach stands and the four-factor assessment below
runs.

## The Four-Factor Risk Assessment

To rebut the presumption of a breach, assess and document at least these four factors:

1. The nature and extent of the PHI involved, including the types of identifiers and the
   likelihood of re-identification.
2. The unauthorized person who used the PHI or to whom the disclosure was made.
3. Whether the PHI was actually acquired or viewed, or only had the opportunity to be.
4. The extent to which the risk to the PHI has been mitigated.

If the assessment shows a low probability of compromise, notification may not be required, but
the assessment must be documented and retained.

## Exceptions

Three narrow exceptions mean an event is not a breach:

- Unintentional access by a workforce member acting in good faith and within scope, with no
  further impermissible use or disclosure.
- Inadvertent disclosure between two authorized persons at the same covered entity or business
  associate, with no further impermissible use or disclosure.
- A disclosure where there is a good-faith belief that the unauthorized recipient could not
  reasonably have retained the information.

## Notification Timelines

If a breach of unsecured PHI is confirmed:

- Individuals: notify without unreasonable delay and no later than 60 days after discovery.
- HHS: for a breach affecting 500 or more individuals, notify no later than 60 days after
  discovery. For fewer than 500, log it and report to HHS within 60 days after the end of the
  calendar year.
- Media: for a breach affecting more than 500 residents of a state or jurisdiction, notify
  prominent media outlets in that area, within the same 60 day window.

A business associate must notify the covered entity of a breach, without unreasonable delay and
no later than 60 days after discovery, so the covered entity can meet its own obligations.

## Builder Implications

- Encryption is the strongest lever, but only against the incidents where ciphertext is what
  leaves and the key stays behind. Store keys separately from the data and scope access to them
  narrowly, or the safe harbor is unavailable when you need it.
- Design so you can prove what was acquired. Credential theft and authorized-session abuse are
  the common paths, and encryption at rest does nothing for either.
- Keep an append-only audit log so factor three, whether PHI was actually acquired or viewed,
  can be answered with evidence rather than a guess.
- Maintain a breach and incident log with dates of discovery, because every timeline runs from
  discovery.
- Have a written incident response procedure that includes the four-factor assessment and who
  performs it.
- If you operate as a business associate to a practice, wire in the obligation to notify the
  covered entity, and know your BAA's notification window, which is often shorter than 60 days.

## Builder Checklist

- ePHI encrypted at rest and in transit, with keys stored separately and access to them scoped,
  so the safe harbor is actually available.
- Append-only audit log capable of showing whether PHI was viewed or acquired.
- Breach and incident log with discovery dates.
- Written incident response procedure including the four-factor assessment.
- Business associate notification path to the covered entity, aligned to the BAA window.
