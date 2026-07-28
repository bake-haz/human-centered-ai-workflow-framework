# Evidence and Traceability

## Purpose

Traceability enables a reader to reconstruct how a claim emerged, examine the evidence and transformations behind it, and identify where human judgment entered. It does not guarantee truth, fairness, or accountability; those require separate evaluation.

## Identifier scheme

Projects may adapt the following prefixes while keeping references stable:

| Entity | Example |
|---|---|
| Workflow | `WF-001` |
| Step | `WF-001-S03` |
| Human or organizational role | `ROLE-02` |
| AI system configuration | `AI-01` |
| Source artifact | `SRC-014` |
| Derived artifact | `ART-009` |
| Consequential judgment | `JDG-005` |
| Control or safeguard | `CTL-004` |
| Measure | `MSR-008` |
| Evidence item | `EVD-021` |
| Claim | `CLM-006` |

Identifiers should point to versioned records, not mutable labels alone.

## Claim–evidence record

For each material research claim, record:

| Field | Description |
|---|---|
| Claim ID and wording | A bounded, falsifiable statement where possible |
| Claim type | Descriptive, associational, causal, normative, or methodological |
| Supporting evidence | Evidence IDs and relevance |
| Contradicting evidence | Negative or inconsistent observations |
| Transformations | How raw material became analytic evidence |
| Assumptions | Conditions required for the inference |
| Confidence | Defined scale and rationale |
| Scope | Population, workflow, system, setting, and period |
| Responsible authors | Who made and reviewed the claim |

## Traceability tests

A reviewer should be able to:

1. trace a consequential output claim back to source artifacts;
2. identify transformations and material exclusions;
3. locate the human judgments applied;
4. inspect recorded uncertainty and disagreement;
5. identify the system and workflow versions;
6. determine who could contest or correct the artifact;
7. follow a research conclusion back to measures and raw evidence, subject to ethical access limits.

## Proportionality and privacy

Maximal logging can conflict with privacy, safety, dignity, and contextual integrity. Define the minimum provenance necessary for the risk and research purpose. When access is restricted, publish metadata, procedures, synthetic examples, or controlled-access conditions sufficient to explain what cannot be reproduced.
