# Cybersecurity risk management: capstone dossier

**Documentation baseline:** December 23, 2026. **Status:** proposed capstone-style framework for review; not a university-approved submission or a runtime validation.

Current: Security+ study notes and sample STIG processing/reference material.

## Contents

1. [Proposal and problem statement](#proposal-and-problem-statement)
2. [Research and precedent](#research-and-precedent)
3. [Requirements and acceptance criteria](#requirements-and-acceptance-criteria)
4. [Architecture and system design](#architecture-and-system-design)
5. [Ethics, responsibility and sustainability](#ethics-responsibility-and-sustainability)
6. [Implementation and milestones](#implementation-and-milestones)
7. [Evaluation and evidence](#evaluation-and-evidence)
8. [Reflection and demonstration](#reflection-and-demonstration)

## Proposal and problem statement

Current: Security+ study notes and sample STIG processing/reference material.

**Research question:** How can a transparent control assessment help a learner prioritize remediation and document limitations?

**Objective:** Create a reproducible synthetic risk register and explain risk acceptance versus remediation.

**Scope:** Document and evaluate existing artifacts or explicitly planned work. New functionality, deployments and academic submissions require a separate decision.

## Research and precedent

Use the repository artifacts below as primary project evidence. Distinguish design/learning notes from implemented code and test results. For the next research iteration, record author or organization, publication date, source, relevance, limitations and access date for each external source. Do not treat planned criteria or illustrative examples as measured evidence.

- [README.md](../../README.md)
- [Risk Management example.md](../../Risk%20Management%20example.md)
- [domain1-general-security-concepts.md](../../domain1-general-security-concepts.md)

## Requirements and acceptance criteria

- **CAP-01:** Record likelihood, impact and rationale.
- **CAP-02:** Map controls to risks.
- **CAP-03:** Document owner and review date.

These CAP labels are documentation-review criteria only, not replacements for existing requirement IDs. Keep a trace from each criterion to an artifact, test, or documented gap.

## Architecture and system design

The following is a conceptual evidence map for the project, not a claim of deployment. Components and transitions must be confirmed against the existing artifacts or marked as planned/historical.

```mermaid
flowchart TD
    N0["Synthetic asset inventory"] --> N1["Threat and vulnerability notes"]
    N1["Threat and vulnerability notes"] --> N2["Risk register"]
    N2["Risk register"] --> N3["Control assessment"]
    N3["Control assessment"] --> N4["Evidence and review"]
    N4["Evidence and review"]
```

**Design decision:** prefer explicit boundaries and traceable inputs/outputs over introducing unnecessary new components; review alternatives against the research question, requirements, effort and risk.

## Ethics, responsibility and sustainability

No organization-specific exposure details, real credentials, or scanning; redact asset identities. Scores are ordinal judgment, not probabilities.

Sustainability includes environmental impact (bounded resource use), social impact (equitable access, privacy and harm reduction), and institutional durability (maintainable code, traceable decisions and honest evidence). Review these dimensions alongside each requirement and keep a decision record when they conflict.

## Implementation and milestones

1. Define three fictional scenarios.
2. Assess controls using sample material.
3. Compare before/after risk rationale.
4. Review assumptions.

**Illustrative code example** — original teaching snippet, not a claim that the repository uses this exact code. It has not been executed for this documentation change.

```python
def risk_rank(likelihood: int, impact: int) -> int:
    if not (1 <= likelihood <= 5 and 1 <= impact <= 5):
        raise ValueError('Use the defined ordinal scale')
    return likelihood * impact
```

Use small reviewable changes with explicit tests; preserve the current implementation and applicable milestone and deployment restrictions.

## Evaluation and evidence

**Proposed acceptance targets / checks** (not test results): Every fictional risk links to a control, owner and rationale; scores remain in 1–25 for 1–5 inputs; record disagreements.

| Evidence to record | Current dossier status |
| --- | --- |
| Existing source baseline | Linked in research section |
| Test run, command, environment and commit | Not executed in this documentation pass |
| Measured results and exceptions | Pending an approved evaluation |
| Independent walkthrough and limitations | Pending review |

Record expected versus observed outcomes, test fixtures, date, and unresolved issues. Do not promote an unverified target to a verified result.

## Reflection and demonstration

Show risk decisions and evidence; revisit the limitations of multiplying ordinal scores.

After evaluation, record: what worked; what did not; which design choice changed and why; how ethical and sustainability constraints affected the result; what evidence supports the conclusion; and the next decision. A capstone is complete only when its claims and limitations can be independently explained.
