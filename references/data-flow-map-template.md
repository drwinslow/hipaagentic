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

| Hop | From | To | Identifiers | Transport | Control | BAA in place |
|---|---|---|---|---|---|---|
| 1 | [SURFACE] | [SERVER_FUNCTION] | demographics | TLS | auth, input validation | n/a |
| 2 | [SERVER_FUNCTION] | [DATABASE] | demographics, clinical | internal | encryption at rest, access control | n/a |
| 3 | [SERVER_FUNCTION] | [VENDOR] | [data class] | TLS | scoped credential | Yes or No |
| 4 | [SERVER_FUNCTION] | [LLM] | stripped or [data class] | TLS | identifier stripping | Yes or No |

## 6. External Vendors

Every vendor that touches PHI. Cross-reference the vendor BAA checklist.

| Vendor | Data class touched | Business associate | BAA on file | Gap |
|---|---|---|---|---|
| [VENDOR] | [data class] | Yes | Yes with date | none |

## 7. LLM Touchpoints

Every point where data reaches a model.

| Touchpoint | Data sent | Stripped | Provider BAA | Retention term |
|---|---|---|---|---|
| [FEATURE] | [data class or stripped] | Yes or No | Yes or No | zero or limited |

## 8. Gaps

List every gap the map exposes, ordered by severity. Each with the fix.

1. [Critical] [description] -> fix.
2. [Warning] [description] -> fix.

---

This map assists compliance work. It is not legal advice. A qualified attorney or compliance
officer signs off.
