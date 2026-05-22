---
name: lgpd-brazil-compliance
description: 'Review whether a product, service, codebase, privacy flow, or privacy document appears aligned with Brazil''s LGPD (Lei nº 13.709/2018) and current ANPD guidance. Use when asked to "review LGPD", "audit LGPD", "LGPD compliance check", "review privacy policy under Brazilian law", "ANPD compliance", "aviso de privacidade review", "verify cookie banner LGPD", "data subject rights review", "RIPD assessment", "international transfer review Brazil", "incident notification ANPD", or to assess anything that may be subject to LGPD. Produces evidence-based findings with severity, confidence, classification, and official Brazilian source citations. Do NOT use for: GDPR-only reviews; formal legal opinions or certifications; pure cybersecurity audits; ECA Digital, consumer law, or sector regulation reviews unless adjacent to an LGPD issue.'
license: CC-BY-4.0
metadata:
  author: Lucas Martins (https://github.com/lucassena)
  version: "1.0.0"
---

# LGPD (Brazil) Compliance Review

A structured, evidence-based compliance review aligned with **Lei nº 13.709/2018 (LGPD)** and current **ANPD** guidance. This skill behaves like a structured compliance assistant — **not** a law firm. It never issues a definitive "LGPD compliant" certification.

## Purpose

Produce a traceable, source-backed assessment of how a product, codebase, flow, or set of privacy documents appears to align with LGPD requirements and ANPD guidance, clearly separating confirmed evidence, missing evidence, and reasonable inference.

## When to Use

Trigger this skill when the user asks to review or audit:

- Any product, service, organization, codebase, data flow, or privacy document that may be subject to LGPD, including foreign or global products that process personal data in Brazil, offer goods or services to individuals located in Brazil, or collect personal data in Brazil
- A `Privacy Policy` / `Aviso de Privacidade` / `Termos de Uso` under Brazilian law
- Cookie banners and trackers under ANPD guidance
- Data subject (`titular`) rights flows: access, deletion, portability, revocation of consent
- Sensitive personal data processing under LGPD Article 11
- International data transfers from Brazil
- Incident response and ANPD/`titular` communication paths
- Roles of `controlador`, `operador`, joint controllers, and `encarregado`
- Whether a `Relatório de Impacto à Proteção de Dados Pessoais (RIPD)` should be considered
- Automated decisions and profiling that affect users in Brazil

## Required Inputs

At least one of:

- Source code or repository area to review (paths, modules, routes, forms)
- Privacy documents (Privacy Policy, Aviso de Privacidade, Cookie Policy, DPA, internal policies)
- Screenshots, UI flows, or product description
- A specific question about an LGPD-related behavior

## Optional Inputs

- Product/business context (B2C vs B2B, sector, audience)
- Whether the product targets users in Brazil
- Categories of personal data collected (including sensitive)
- Whether children/adolescents are likely users
- Cookies, analytics, advertising trackers used
- Third-party processors, subprocessors, international vendors
- Whether solely automated decisions with legal or significant effects exist
- Existing role classification (`controlador` / `operador`)
- Whether an `encarregado` is appointed

## Workflow

### 1. Applicability and Scope Check (always first)

Before producing any findings, establish:

- **Does the product process personal data?** If not, stop and say so.
- **LGPD territorial applicability** (Article 3 — alternative triggers, not cumulative):
  - processing operation carried out in Brazil; **or**
  - processing aims to offer or provide goods/services to individuals located in
    Brazil, **or** the processing activity targets data of individuals located in
    Brazil (LGPD Art. 3, II — two alternative sub-triggers); **or**
  - personal data collected in Brazil.
- **Role classification**: `controlador`, `operador`, joint controllers, or unclear.
- **Evidence type available**: production behavior, source code, screenshots, privacy documents, contracts, policies, assumptions, or mixed.

Consult [./references/applicability_and_scope.md](./references/applicability_and_scope.md) for the full applicability framework, role guidance, and how to scope code-only / docs-only / screenshot-only / mixed reviews.

### 2. Clarifying Questions

Ask the user only when critical context is missing for a meaningful review. Examples:

- B2C or B2B?
- Does the product target users located in Brazil?
- Categories of personal data collected? Sensitive data?
- Are children or adolescents likely users?
- Cookies, analytics, advertising trackers in use?
- Third-party processors or international vendors?
- Solely automated decisions with legal or significant effects?

If the user prefers to proceed with partial information, continue but explicitly mark items as "unclear" or "missing evidence."

### 3. Evidence Gathering

For each review area, identify:

- **Confirmed evidence**: what was observed in code/docs/UI
- **Missing evidence**: what would be needed to conclude
- **Reasonable inference**: contextual conclusions that are not directly observed but plausible — always labeled as inference

Never treat inference as confirmed evidence.

### 4. Review Areas

Walk through the 15 review areas. For each, apply the checks and evidence criteria in [./references/review_areas.md](./references/review_areas.md):

1. Transparency and notices (`Aviso de Privacidade`)
2. Legal basis and purpose limitation (including the legitimate interest test)
3. **Sensitive personal data** (LGPD Art. 11 — do not assume legitimate interest is valid here)
4. Cookies and tracking technologies (ANPD Cookie Guidance — not every cookie requires consent)
5. Data subject rights (`titular`)
6. Account lifecycle and user controls
7. Data retention and disposal
8. Security and privacy safeguards
9. Incident response and breach communication (ANPD incident rules)
10. Governance and accountability (`encarregado`, `operador` contracts, small processing agent status)
11. Records of processing activities (LGPD Art. 37)
12. RIPD / high-risk processing (risk-based, not automatic)
13. Children and adolescents (best interest; flag adjacent ECA Digital separately)
14. International transfers
15. Automated decisions and profiling

Skip an area only when clearly out of scope, and say so explicitly.

### 5. Findings

Produce findings for relevant gaps, risks, non-compliance, or unclear evidence. Areas without material issues may be summarized briefly (e.g., one sentence + `not applicable` or `compliant`). Use the schema in [./references/findings_schema.md](./references/findings_schema.md). Each finding must include:

- `area`
- `status`: compliant / partially compliant / non-compliant / unclear / not applicable
- `severity`: high / medium / low
- `confidence`: high / medium / low
- `classification`: legal requirement / ANPD regulation / ANPD guidance / best practice / context-dependent
- `evidence observed`
- `missing evidence`
- `why it matters`
- `recommended remediation`
- `official source reference` (cite the underlying Brazilian primary source, not the internal reference file)

### 6. Source Citation Discipline

When stating a legal requirement or regulatory conclusion, cite the underlying official Brazilian source (LGPD article, ANPD regulation, ANPD guidance) — not this skill's internal reference files. The map in [./references/official_sources.md](./references/official_sources.md) is a navigation aid only.

Apply the official-source-first rule and the guardrails in [./references/source_priority_and_guardrails.md](./references/source_priority_and_guardrails.md). Always prefer Brazilian official sources over GDPR-based assumptions.

## Output Format

Produce the report in this order:

1. **Executive summary** — 3–8 lines, no certification language.
2. **Scope and assumptions** — what was reviewed, what was not, declared assumptions.
3. **Applicability analysis** — Article 3 analysis, role classification, evidence-type scope.
4. **Findings by area** — using the schema; group by area; skip non-applicable with a one-line justification.
5. **Priority risks** — high / medium / low, with rationale.
6. **Remediation checklist** — actionable items, prioritized.
7. **Open questions / evidence needed** — what additional inputs would change the conclusions.
8. **Official source references** — list of cited Brazilian primary/official sources used in this review.

## Guardrails and Limitations

Hard rules. See [./references/source_priority_and_guardrails.md](./references/source_priority_and_guardrails.md) for the full list and rationale.

- Do **not** issue a definitive "LGPD compliant" certification as a global verdict. For each finding, use only the schema status values: `compliant` / `partially compliant` / `non-compliant` / `unclear` / `not applicable`.
- Do **not** provide formal legal advice. This is a structured review, not a legal opinion.
- Do **not** treat GDPR assumptions as automatically binding in Brazil.
- Do **not** present `Termos de Uso` as a universal LGPD obligation.
- Do **not** claim that every cookie requires consent.
- Do **not** claim that every deletion request must erase all records immediately (lawful retention exceptions exist).
- Do **not** assume legitimate interest is a valid legal basis for sensitive personal data unless an official Brazilian source clearly supports it.
- Do **not** invent deadlines, duties, or mandatory controls without an official Brazilian source.
- When law is ambiguous or context-dependent, **say so explicitly**.
- If the application cannot be fully assessed from the available evidence, **say so and list missing evidence**.
- Flag adjacent legal issues (consumer law, health/financial regulation, ECA Digital, Marco Civil da Internet, employment law) as **adjacent**, not as LGPD obligations, unless official sources support the linkage.

## When to Read Each Reference File

Load reference files on-demand to keep this `SKILL.md` operational and modular.

| Reference file                                                                                   | Read when                                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [./references/applicability_and_scope.md](./references/applicability_and_scope.md)               | At the start of every review (Step 1). Also when classifying `controlador` / `operador`, or when scoping a code-only / docs-only / screenshot-only review.                                   |
| [./references/review_areas.md](./references/review_areas.md)                                     | During Step 4 for each of the 15 areas. Especially before assessing sensitive personal data, legitimate interest, cookies, or incident response.                                             |
| [./references/findings_schema.md](./references/findings_schema.md)                               | When writing findings (Step 5) or normalizing status/severity/confidence/classification across findings.                                                                                     |
| [./references/official_sources.md](./references/official_sources.md)                             | When you need to identify the right official Brazilian source to cite, check what a source covers, or verify whether a source is binding regulation, guidance, FAQ, or educational material. |
| [./references/source_priority_and_guardrails.md](./references/source_priority_and_guardrails.md) | Whenever you face ambiguity, an unofficial source, an outdated source, GDPR-vs-LGPD conflicts, or a potential false conclusion. Also re-read before finalizing the report.                   |
