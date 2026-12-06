<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/HIPAAgentic-Horizontal-On-Dark.svg">
    <img src="assets/HIPAAgentic-Horizontal-On-Light.svg" alt="HIPAAgentic" width="360">
  </picture>
</p>

**HIPAAgentic for practices:** a security team for dental and medical practices. [hipaagentic.com](https://hipaagentic.com)

# HIPAAgentic

HIPAA and PHI governance for healthcare software built with agentic AI.

HIPAAgentic is a skill bundle that keeps agentic development inside HIPAA and PHI guardrails.
It interviews you before you build, loads the right framework into the conversation, reviews an
existing build for gaps, and produces the documents a compliance officer can act on. It is
built for solo founders and small teams shipping healthcare and dental software with an AI
coding assistant, where there is no separate compliance department to catch a mistake before it
reaches production.

## What it does

HIPAAgentic runs three flows.

Scope is the pre-build interview. It asks what you are building and which of the 18 HIPAA
identifiers are in play, loads only the relevant framework, and flags a design the moment it
heads non-compliant. This is the point of highest leverage, because it prevents a
non-compliant data flow instead of catching it after it ships.

Audit reviews an existing build or data flow. It traces every hop where an identifier moves,
from a database read to a vendor API to an LLM prompt to a log line, and returns findings
graded Critical, Warning, or Suggestion, each with a concrete fix.

Document generates the deliverables. A data-flow map, a vendor BAA gap checklist, and a
readiness summary, all written so a compliance officer or an attorney can review and sign off.

## Frameworks

- HIPAA: Privacy Rule, Security Rule, and Breach Notification.
- SOC 2 readiness: the five Trust Services Criteria, framed as gap analysis. HIPAAgentic
  reports which criteria are covered and which have gaps. It never claims a SOC 2 report exists.

## Install

Clone the repository:

```
git clone https://github.com/drwinslow/hipaagentic.git
```

HIPAAgentic is a skill bundle. Place the `hipaagentic` folder in your assistant's skills
directory. Once it is in place, the skill triggers on its own when you ask a compliance
question or start a build that could touch PHI. You can also invoke a specific flow by asking
for a scope, an audit, or the compliance documents.

## Customize

Keep every framework reference as is. Maintain your own vendor list alongside
`references/vendor-baa-evaluation.md`. The evaluation reference gives you the vendor categories
and the decision template. Your maintained list records which specific vendors you use, whether
each has a BAA on file, and what data class each covers. Keeping your vendor specifics in that
one file, and out of the flow logic, keeps HIPAAgentic portable across projects.

## What HIPAAgentic is not

- It is not legal advice. It assists compliance work. A qualified attorney or compliance
  officer signs off on anything that goes to production.
- It is not a SOC 2 certification, a SOC 2 report, or a badge you may display. SOC 2 coverage
  here is readiness and gap analysis only. A SOC 2 report is issued by a licensed CPA firm after
  an audit.
- It does not store real PHI, and it never puts real PHI into a generated artifact. Every
  example and template uses placeholders.
- It is not a PHI-safe channel, and it cannot make one. HIPAAgentic instructs the assistant to
  refuse PHI on intake and to ask for schemas, field names, and synthetic samples instead. That
  is an instruction, not an enforced control. Anything you paste into the conversation, or any
  file you point the assistant at, still reaches whichever model provider you have configured.
  Redact before you share, and satisfy yourself that the provider path is covered. That
  determination is yours, not this skill's.

## HIPAAgentic for practices

This repository is the free HIPAAgentic skill for teams building healthcare software.
HIPAAgentic is also a security team for dental and medical practices, at
[hipaagentic.com](https://hipaagentic.com).

Rook, the lead security agent, works with six specialists:

- Relay: email and public review replies
- Latch: web and workforce access
- Trace: AI tool permissions and practice software activity, such as Open Dental or your EHR
- Ledger: practice ledger and transaction activity
- Gauge: HIPAA readiness checks and supporting records
- Cloak: PHI in documents and messages being shared, with masking in the browser

When a rule flags a risk, Rook brings the practice the evidence and a next step to review.
The practice decides.

- [Take the free HIPAA check](https://app.hipaagentic.com/check)
- [Search the Healthcare BAA Directory](https://hipaagentic.com/baa-directory)

HIPAAgentic for practices is a separate hosted service. It is not part of this repository
or its MIT license.

## Contents

```
hipaagentic/
  SKILL.md                          the router and the three flows
  README.md                         this file
  LICENSE                           MIT
  .gitignore
  assets/
    HIPAAgentic-Horizontal-On-Light.svg
    HIPAAgentic-Horizontal-On-Dark.svg
    HIPAAgentic-Horizontal-On-Light.png
    HIPAAgentic-Horizontal-On-Dark.png
    social-preview.png
  references/
    phi-identifiers.md              the 18 HIPAA identifiers
    hipaa-privacy-rule.md
    hipaa-security-rule.md
    hipaa-breach-notification.md
    soc2-trust-criteria.md
    vendor-baa-evaluation.md
    data-flow-map-template.md
    readiness-report-template.md
```

## License

HIPAAgentic is released under the MIT License. See the LICENSE file for the full text.

Copyright (c) 2026 Casaway Capital, LLC (DBA Dental Document)

## Disclaimer

HIPAAgentic assists compliance work. It does not provide legal advice and does not constitute a
certification of compliance with HIPAA, SOC 2, or any other framework. HIPAA has no certifying
body, and a SOC 2 report is issued only by a licensed CPA firm following an audit. Nothing this
tool produces is an attestation, and nothing it produces entitles you to display a compliance
badge.

You remain responsible for your own compliance obligations. Review every generated artifact with a
qualified attorney or compliance officer before relying on it.

The software is provided as is, without warranty of any kind, express or implied, including but not
limited to the warranties of merchantability, fitness for a particular purpose, and
noninfringement. In no event shall the authors or copyright holders be liable for any claim,
damages, or other liability arising from or in connection with the software or its use.
