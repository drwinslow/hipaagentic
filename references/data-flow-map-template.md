# Data-Flow Map (Template)

Fill this template during the DOCUMENT flow. It maps every point where an identifier moves
through the system so a compliance officer can see where PHI lives, where it travels, and what
protects it at each step. Never place real PHI in this map. Use the placeholders from
phi-identifiers.md. Not legal advice.

## 1. Scope

- Product or feature:
- Prepared by:
- Date:
- Environments covered (production, staging):

## 2. System Inventory

List every system that stores or processes PHI.

| System | Role | PHI stored | Owner |
|---|---|---|---|
| [DATABASE] | Primary store | Yes | You |
| [SERVER_FUNCTIONS] | Processing | Transient | You |
| [VENDOR] | [purpose] | Yes or No | Vendor |

## 3. Data Classes

Map the identifiers in play to the 18 in phi-identifiers.md.

| Data class | Identifiers present | Sensitivity |
|---|---|---|
| Patient demographics | [PATIENT_NAME], [DOB], [PHONE], [EMAIL], [ADDRESS] | PHI |
| Clinical | [CHART_NUMBER], diagnosis, procedure, [IMAGE_REF] | PHI |
| Insurance | [INSURANCE_ID], subscriber, group | PHI |

## 4. Flow

Describe the path in order. One line per hop.

1. Patient submits [data class] on [surface].
2. [SURFACE] sends it to [SERVER_FUNCTION] over TLS.
3. [SERVER_FUNCTION] writes it to [DATABASE], encrypted at rest.
4. [FEATURE] reads a minimum-necessary slice for [purpose].
5. [VENDOR] receives [data class] over TLS for [purpose].

## 5. Hop Table

The core of the map. One row per movement of an identifier.

Record the legal basis for every hop that leaves your systems, in its own column, separate from
BAA status. A hop with a BAA and no permitted purpose is still a gap. Use TPO for treatment,
payment, or health care operations; name the specific exception; or record the authorization.
Internal hops inside your own systems are uses rather than disclosures, so mark them `internal
use` and keep minimum necessary in view.

| Hop | From | To | Identifiers | Transport | Control | Legal basis | BAA in place |
|---|---|---|---|---|---|---|---|
| 1 | [SURFACE] | [SERVER_FUNCTION] | demographics | TLS | auth, input validation | internal use | n/a |
| 2 | [SERVER_FUNCTION] | [DATABASE] | demographics, clinical | internal | encryption at rest, access control | internal use | n/a |
| 3 | [SERVER_FUNCTION] | [VENDOR] | [data class] | TLS | scoped credential | TPO or authorization | Yes or No |
| 4 | [SERVER_FUNCTION] | [LLM] | [data class] or validated de-identified | TLS | minimum necessary, validated de-identification | TPO or authorization | Yes or No |

## 6. External Vendors

Every vendor that touches PHI. Cross-reference the vendor BAA checklist.

| Vendor | Data class touched | Business associate | Legal basis | BAA on file | Gap |
|---|---|---|---|---|---|
| [VENDOR] | [data class] | Yes | TPO or authorization | Yes with date | none |

## 7. LLM Touchpoints

Every point where data reaches a model. "Stripped" is not a status. Record the de-identification
method and whether it was validated, because partial scrubbing leaves the payload as PHI and
keeps every BAA and permitted-purpose obligation in force.

| Touchpoint | Data sent | De-identification method | Validated | Legal basis | Provider BAA covers this service and use | Retention and training terms |
|---|---|---|---|---|---|---|
| [FEATURE] | [data class] | Safe Harbor, Expert Determination, partial, or none | Yes with date, or No | TPO or authorization | Yes or No | zero or limited, no training |

De-identification method values:

- `Safe Harbor`: all 18 identifiers removed, with no actual knowledge that the remainder could
  identify the person. Free-text clinical narratives rarely qualify.
- `Expert Determination`: a qualified statistician documented that re-identification risk is
  very small. Record the date and where the determination lives.
- `partial`: some identifiers removed. This is still PHI. Treat the hop as a PHI disclosure.
- `none`: full PHI reaches the model.

Only `Safe Harbor` or `Expert Determination` with `Validated: Yes` takes a touchpoint out of
PHI scope. Everything else needs a BAA reaching that specific service and use, a permitted
purpose, and minimum-necessary payload.

## 8. Gaps

List every gap the map exposes, ordered by severity. Each with the fix.

1. [Critical] [description] -> fix.
2. [Warning] [description] -> fix.

---

This map assists compliance work. It is not legal advice. A qualified attorney or compliance
officer signs off.
