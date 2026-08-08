---
name: hipaagentic
description: |
  HIPAAgentic is an interview-driven HIPAA and SOC 2 readiness guardrail for teams building
  healthcare and dental software with an agentic AI coding assistant. Use this skill whenever
  starting a new app,
  feature, data flow, vendor integration, or AI capability that could touch protected health
  information, or when the user asks whether something is HIPAA compliant, needs a BAA, is
  SOC 2 ready, or wants a compliance review before building. Also trigger on "compliance
  check", "is this HIPAA/SOC 2 compliant", "do I need a BAA", "data flow map", "compliance
  gaps", "vendor compliance", "readiness assessment", or when scoping any build that ingests,
  stores, transmits, or processes patient data. Runs three flows: SCOPE (interview plus load
  the right framework before building), AUDIT (review an existing build or data flow for
  gaps), and DOCUMENT (emit a data-flow map plus a BAA gap checklist plus a readiness
  summary). Not legal advice.
---

# HIPAAgentic

PHI-safe workflow and governance for healthcare software built with agentic AI. HIPAAgentic
loads the right framework into the conversation before code is written, audits an existing
build for gaps, and generates the documents a compliance officer needs. It is self-sufficient:
it does not depend on any other skill, though it will defer to a dedicated PHI-leak skill if
one is present in your setup.

Two frameworks are in scope: HIPAA (Privacy Rule, Security Rule, Breach Notification) and
SOC 2 readiness (the five Trust Services Criteria). SOC 2 here is always readiness and gap
analysis, never a claim of certification.

## Hard Rules (apply to every output this skill produces)

- This skill assists compliance work. It is not legal advice. Every generated document and
  audit report must carry that line. A qualified attorney or compliance officer signs off.
- Never assert or imply SOC 2 certification, a SOC 2 Type II badge, or an active attestation.
  Talk readiness, controls, gaps, and evidence only.
- No em dashes anywhere, including generated documents and code comments.
- ASCII-clean output. Verify with `grep -nP "[^\x00-\x7F]"` before presenting any file.
- Never place real PHI into any generated artifact. Use placeholders such as [PATIENT_NAME],
  [DOB], [INSURANCE_ID] in every example, template, and data-flow illustration.

## Baseline Knowledge

This skill carries its own PHI baseline so it works standalone:

- references/phi-identifiers.md lists the 18 HIPAA identifiers. When any identifier is linked
  to health information, PHI is in scope.

If your environment already has a dedicated PHI-leak-prevention skill or a database-safety
skill, defer to those for code-level and database-level findings and use this skill for the
framework, flow, and document layer. If not, this skill's references stand on their own.

## Flow Selection

Pick the flow from what the user is doing:

- New app, feature, vendor, or AI capability, or "before I build" framing -> SCOPE.
- Existing build, deployed data flow, or "review what I have" framing -> AUDIT.
- "Generate the map", "give me the BAA checklist", "readiness summary for my officer" -> DOCUMENT.

If unclear, run SCOPE first. It prevents a non-compliant design instead of catching it after
it ships.

## Flow 1: SCOPE (pre-build interview and guardrail)

Goal: load only the relevant framework before any code is written, then flag a design the
moment it heads non-compliant.

Ask these in one batch, then stop for answers:

1. What are you building? (patient-facing app, PMS or EHR sync, AI feature, marketing site,
   internal tool, vendor integration)
2. Which data classes are in play? Map the answer against the 18 identifiers in
   references/phi-identifiers.md. If any identifier is present and linked to health data,
   PHI is in scope.
3. Where does the data live and travel? (which database, which server functions, which
   third-party vendors, whether it reaches an LLM)
4. Who touches it? (staff, patients, admins, you as operator, subprocessors)
5. What are you worried about? (a specific vendor, an AI prompt, a public surface, an audit)

Then load references based on the answers:

- PHI is in scope -> load references/hipaa-security-rule.md and references/hipaa-privacy-rule.md.
- Data leaves your systems to a vendor -> load references/vendor-baa-evaluation.md and evaluate
  whether that vendor is a Business Associate and needs a BAA for the data class it will touch.
- The build is a SaaS surface sold to businesses -> load references/soc2-trust-criteria.md and
  note which Trust Services Criteria the feature implicates.
- A breach path exists (public endpoint, export, email, SMS) -> load
  references/hipaa-breach-notification.md.

Flag, in plain language, any of these design smells as they appear:

- PHI heading to a vendor with no BAA, or a data class outside an existing BAA's scope.
- PHI reaching an LLM prompt without identifier stripping.
- A database table without row-level access control, or a broad service credential used where a
  scoped one would do.
- A public surface, export, or notification channel that could carry an identifier.
- Auth that is not least-privilege.

Output of SCOPE: a short readout of which framework applies, which references were loaded, and
a numbered list of the flags with the fix for each. End with the not-legal-advice line.

## Flow 2: AUDIT (review an existing build or data flow)

Goal: trace a real data flow and surface every gap where protected data touches an uncovered
vendor or an LLM, or where a control is missing.

Steps:

1. Establish the flow. Ask for or read the relevant files (server functions, table
   definitions, vendor calls). For repo work, list the app pages, components, and server
   functions first, then read the files that govern auth, data movement, and vendor calls.
2. Enumerate every hop where an identifier moves: DB read, server function, vendor API, LLM
   call, log line, error response, notification, export.
3. Check each hop against the loaded framework and the vendor evaluation reference.
4. Grade each finding:
   - Critical: PHI exposure, missing BAA on an active data path, missing access control, PHI in
     an LLM prompt, PHI in a log or error body.
   - Warning: control present but weak (broad access, verbose logging near PHI, no audit trail).
   - Suggestion: hardening that is not yet a gap (rotate a key, tighten a scope, add monitoring).
5. For each Critical and Warning, give the concrete fix and the file or config to change.

Output of AUDIT: a severity-tagged findings list, ordered Critical first, each with a fix. End
with the not-legal-advice line.

## Flow 3: DOCUMENT (generate the deliverables)

Goal: produce artifacts a compliance officer can read and act on. Produce three files and
present them:

1. Data-flow map, from references/data-flow-map-template.md. Every identifier hop, the systems
   it crosses, and the control at each hop. No real PHI, use placeholders.
2. Vendor BAA gap checklist, from references/vendor-baa-evaluation.md. Each vendor on the data
   path, whether it is a Business Associate, whether a BAA is on file, what data class it
   covers, and any gap.
3. Readiness summary, from references/readiness-report-template.md. HIPAA safeguard coverage and
   SOC 2 Trust Services Criteria coverage, framed as readiness with gaps, never certification.

Verify ASCII-clean, stamp the not-legal-advice line on each file, then present the files.

## Customize

To adapt this skill to your own stack, keep every framework reference as is and maintain your
own vendor list alongside references/vendor-baa-evaluation.md. The evaluation reference gives
you the categories and the decision template. Your maintained list records which specific
vendors you use, whether each has a BAA on file, and what data class each covers. Keeping your
vendor specifics in that one maintained file, and out of the flow logic, keeps this skill
portable across projects.
