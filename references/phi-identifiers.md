# PHI Identifiers (Reference)

Protected health information is health information linked to an individual by one or more of
the identifiers below, held or transmitted by a covered entity or a business associate. Two
parts must both be true for data to be PHI: an identifier is present, and it is tied to a
person's health, care, or payment for care. An identifier with no health context is not PHI. A
diagnosis with no way to tie it to a person is not PHI.

Not legal advice. Use this to scope a build, not to make a final compliance determination.

## The 18 Identifiers (Safe Harbor list)

Data is considered identifiable if it contains any of these, whether for the patient or for a
relative, employer, or household member of the patient:

1. Names.
2. Geographic subdivisions smaller than a state, including street address, city, county,
   precinct, and ZIP code. The first three ZIP digits may remain under specific population rules.
3. All date elements except year that relate to an individual: birth date, admission date,
   discharge date, death date, and exact age if over 89.
4. Telephone numbers.
5. Fax numbers.
6. Email addresses.
7. Social Security numbers.
8. Medical record numbers.
9. Health plan beneficiary numbers.
10. Account numbers.
11. Certificate or license numbers.
12. Vehicle identifiers and serial numbers, including license plate numbers.
13. Device identifiers and serial numbers.
14. Web URLs.
15. IP addresses.
16. Biometric identifiers, including fingerprints and voiceprints.
17. Full-face photographs and any comparable images.
18. Any other unique identifying number, characteristic, or code.

## Dental Stack Examples

In a dental or healthcare application these identifiers commonly appear as:

- Patient name, guarantor name, responsible party.
- Patient ID, chart number, or a PMS internal key such as a patient number.
- Date of birth, appointment date and time, procedure date.
- Phone and email on a patient record.
- Insurance member ID, subscriber ID, group number.
- A clinical photo, x-ray, or intraoral image.
- A voice recording or transcript from a phone agent.
- An IP address captured by analytics on a patient-facing surface.

The last identifier, any other unique code, is the catch-all that snags synthetic keys, hashed
IDs that can be re-linked, and record numbers you invent yourself.

## Placeholder Convention

Never place a real identifier in code, tests, logs, prompts, documents, or examples. Use bracket
placeholders so intent is clear and nothing real leaks:

[PATIENT_NAME], [DOB], [PHONE], [EMAIL], [ADDRESS], [MRN], [INSURANCE_ID], [CHART_NUMBER],
[APPT_DATETIME], [IMAGE_REF], [IP_ADDRESS]

## Quick Test For A Build

Ask two questions of any field or payload:

1. Could this point back to a specific person, alone or combined with other fields present?
2. Does it relate to their health, their care, or payment for that care?

If both are yes, treat it as PHI and route it through the Security Rule safeguards and the
vendor BAA checks. If only one is yes, note it, because a non-PHI field today often becomes PHI
the moment it is joined to a health field downstream.
