# LGPD Brazil Compliance Skill

**English** | [Português](README.pt-BR.md)

An [agent skill](https://agentskills.io) that reviews code, product flows, and privacy documents against Brazil's data protection law (LGPD, Lei nº 13.709/2018) and the rules of its regulator, ANPD.

Each finding comes with the evidence, the severity, a suggested fix, and the official Brazilian source behind it.

> This is a structured review, not legal advice. It does not certify compliance or replace a lawyer.

## Install

With the [`skills` CLI](https://github.com/vercel-labs/skills), which supports Claude Code, Cursor, Codex, and other agents:

```bash
npx skills add lucassena/lgpd-brazil-compliance-skill
```

This installs the skill in the current project. Add `-g` to make it available in all your projects.

<details>
<summary>Manual install (Claude Code)</summary>

```bash
git clone https://github.com/lucassena/lgpd-brazil-compliance-skill.git
mkdir -p ~/.claude/skills
cp -r lgpd-brazil-compliance-skill/skills/lgpd-brazil-compliance ~/.claude/skills/
```

For other agents, copy the `skills/lgpd-brazil-compliance` folder to the directory where your agent loads skills.

</details>

## Usage

Ask your agent for a review and point it to what you want checked:

```text
Review this codebase for LGPD compliance.
```

```text
Check whether our cookie banner follows ANPD guidance. The code is in src/components/CookieBanner.
```

```text
Revise o aviso de privacidade em docs/privacidade.md com base na LGPD.
```

In Claude Code, you can also call it directly with `/lgpd-brazil-compliance`.

The more context you give, the more precise the review: who the users are, which data you collect, and which vendors you use. When something cannot be verified, the skill marks it as `unclear` and lists the missing evidence.

## What it reviews

The skill first checks whether the LGPD applies and whether you act as controller (`controlador`) or processor (`operador`). It then goes through 15 areas:

| Area | Covers |
| --- | --- |
| Transparency | Privacy notice content and accessibility |
| Legal basis | Purpose limitation, consent, legitimate interest |
| Sensitive data | Health, biometrics, religion, and other Art. 11 data |
| Cookies and trackers | Banner design, easy rejection, non-essential cookies off by default |
| Data subject rights | Request channels and response deadlines |
| Account lifecycle | Deletion, data export, consent withdrawal |
| Retention | Retention periods and disposal |
| Security | Technical and administrative safeguards |
| Incidents | Response plan, notices to ANPD and data subjects |
| Governance | Data protection officer (`encarregado`), processor contracts, small-company rules |
| Processing records | Data mapping required by Art. 37 |
| Impact assessment | Whether a RIPD should be considered |
| Children and adolescents | Best interest standard and safeguards |
| International transfers | Transfer mechanisms and disclosure |
| Automated decisions | Profiling, scoring, and right to review |

## What you get

A report with an executive summary, the applicability analysis, findings by area, prioritized risks, a remediation checklist, open questions, and the official sources cited.

Example finding (illustrative, shortened):

```yaml
area: Account lifecycle and user controls
status: partially compliant
severity: medium
confidence: high
classification: legal requirement
evidence observed: |
  Users can request deletion via email. The privacy notice mentions deletion
  but does not specify what is retained or for how long.
recommended remediation: |
  Add a self-service deletion path and publish what is retained, why, and
  for how long.
official source reference: |
  LGPD (Lei nº 13.709/2018), Art. 18, items IV and VI; Art. 16.
```

## Sources

The skill relies on the LGPD, ANPD resolutions, and ANPD guidance, listed in [official_sources.md](skills/lgpd-brazil-compliance/references/official_sources.md). GDPR is never treated as binding in Brazil.

The rules change over time. Version 1.1.0 was reviewed in December 2026; see the [changelog](CHANGELOG.md) for what changed.

## Feedback

Found an outdated rule, a wrong conclusion, or a missing check? [Open an issue](https://github.com/lucassena/lgpd-brazil-compliance-skill/issues), with a link to the official source if you have one.

## License

[CC-BY-4.0](LICENSE)
