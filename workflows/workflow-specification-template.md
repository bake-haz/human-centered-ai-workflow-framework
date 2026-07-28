---
artifact_type: workflow-specification
workflow_id: WF-XXX
title: "[Workflow title]"
version: "0.1"
status: proposed
date: YYYY-MM-DD
authors: []
---

# Workflow Specification: [Title]

> Replace bracketed guidance. Use `Not applicable — [reason]` rather than silently deleting fields. This template describes a workflow; it does not certify safety or human-centeredness.

## 1. Purpose and research context

- **Intended outcome:** [What should the workflow accomplish?]
- **Research question:** [What will be studied using this specification?]
- **Workflow owner:** [Role or organization]
- **Setting and population:** [Where, for whom, and under what conditions?]
- **Start and end boundary:** [Trigger and terminal output/action]
- **Out of scope:** [Explicit exclusions]
- **Success and unacceptable outcomes:** [Include stakeholder-defined criteria]

## 2. Stakeholders and roles

| Role ID | Actor or group | Expertise / standing | Responsibilities | Decision rights | Exposure to consequences |
|---|---|---|---|---|---|
| ROLE-XX | | | | | |

Include operators, reviewers, managers, subjects of decisions, downstream users, maintainers, and parties who may be indirectly affected.

## 3. Systems and dependencies

| System ID | System / model | Version or access date | Function | Inputs accessible | Known limitations | Change control owner |
|---|---|---|---|---|---|---|
| AI-XX | | | | | | |

Document non-AI dependencies when they materially affect the workflow.

## 4. Inputs, outputs, and knowledge artifacts

| Artifact ID | Name | Source / creator | Format | Sensitivity | Quality assumptions | Retention / access |
|---|---|---|---|---|---|---|
| SRC/ART-XX | | | | | | |

## 5. Workflow sequence

| Step ID | Trigger and activity | Human role | AI role | Inputs → outputs | Judgment / authority | Verification | Failure / next step |
|---|---|---|---|---|---|---|---|
| WF-XXX-SXX | | | | | | | |

For each AI role, use functional language such as retrieve, rank, extract, generate, compare, or recommend. State whether its output is advisory, intermediate, or action-triggering.

## 6. Consequential judgment register

| Judgment ID | Decision or interpretation | Class | Consequence | Human decision holder | AI influence | Retention rationale | Evidence of meaningful exercise |
|---|---|---|---|---|---|---|---|
| JDG-XX | | epistemic / normative / contextual / procedural / accountable | | | | | |

Explain why each retained, delegated, or collective arrangement is appropriate. A human approval step is not, by itself, evidence of retention.

## 7. Knowledge transformation and provenance

| Transformation ID | Step | Transformation type | Source artifacts | New / removed claims | Uncertainty | Reviewer | Derived artifact |
|---|---|---|---|---|---|---|---|
| TRN-XX | | | | | | | |

Describe how a downstream user can trace consequential claims to evidence and contest errors.

## 8. Interaction and handoff design

- **Information visible to people:** [Sources, uncertainty, alternatives, system limits]
- **Timing of AI advice:** [Before or after independent human assessment, with rationale]
- **Required active review:** [Actions that demonstrate examination]
- **Disagreement handling:** [How human–AI and human–human disagreements are resolved]
- **Abstention and deferral:** [Who may stop the workflow and on what grounds]
- **Accessibility and accommodation:** [Language, disability, literacy, and access considerations]

## 9. Controls, escalation, and recovery

| Control ID | Risk addressed | Control mechanism | Owner | Trigger / frequency | Evidence generated | Failure response |
|---|---|---|---|---|---|---|
| CTL-XX | | | | | | |

Define escalation destinations, response time, authority during escalation, rollback or correction procedures, notification obligations, and paths for affected people to contest outcomes.

## 10. Failure modes and degradation hypotheses

| Failure / HODP mechanism | Cause or precondition | Early indicator | Consequence | Detection method | Mitigation | Residual risk |
|---|---|---|---|---|---|---|
| | | | | | | |

Include routine error, correlated error, novel cases, misuse, scope creep, review compression, skill atrophy, automation bias, and responsibility diffusion where relevant.

## 11. Data and ethics

- **Data minimization and purpose limitation:**
- **Consent or other legitimate basis:**
- **Privacy, confidentiality, and security:**
- **Bias and distributional considerations:**
- **Affected-stakeholder participation:**
- **Ethics / organizational review:**
- **Known dual-use or misuse concerns:**

## 12. Evaluation linkage

| Evaluation question | Construct | Measure ID | Data source | Comparison / threshold | Responsible evaluator |
|---|---|---|---|---|---|
| | | | | | |

Link the complete evaluation plan rather than reproducing it here.

## 13. Assumptions, constraints, and open questions

- **Assumptions:**
- **Operational constraints:**
- **Unknowns requiring study:**
- **Conditions that invalidate this specification:**

## 14. Version and change record

| Version | Date | Change | Rationale / evidence | Author / reviewer |
|---|---|---|---|---|
| 0.1 | | Initial specification | | |
