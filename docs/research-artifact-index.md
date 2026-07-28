# HCAW Research Artifact Index

## Purpose and status

This index is the public navigation map for the Human-Centered AI Workflow Framework (**HCAW**) repository. It explains how the conceptual foundations, workflow models, implementation examples, supporting architecture, case documentation, and evaluation protocols relate to one another.

The repository is a **research artifact**, not a prompt collection, software product, or catalogue of AI productivity skills. Practical AI assets appear only as bounded objects of specification, implementation analysis, case study, or evaluation.

Current maturity: **proposed architecture and protocols / pre-validation**. The repository contains no completed empirical study and makes no claim that its models, implementations, assessments, or controls have been validated.

## 1. Research motivation

AI-assisted knowledge work changes more than task speed. It can change who defines a problem, chooses evidence, interprets uncertainty, creates structure, expresses expertise, authorizes an action, and remains accountable for downstream consequences.

A visible human approval step does not necessarily preserve meaningful human judgment. The person may lack time, source access, competence, independence, or practical authority to disagree. Oversight may also weaken gradually as reliable-looking outputs encourage cognitive offloading, compressed review, routine acceptance, opaque transformation, or responsibility diffusion.

HCAW addresses these research problems by making human–AI workflows explicit and inspectable. Its artifacts support researchers and practitioners in asking:

1. Which judgments are consequential, and which remain human?
2. What transformations does AI perform, and where does its authority stop?
3. Can outputs be traced to sources, human expertise, transformations, uncertainty, and responsible decisions?
4. Do Human Judgment Checkpoints provide effective intervention or formal participation only?
5. How might oversight quality and human capability change through repeated use?
6. What evidence would support, limit, revise, or reject a workflow claim?

The framework treats uncertainty, disagreement, abstention, restriction, non-release, correction, and withdrawal as legitimate research outcomes.

## 2. Artifact relationship

The repository follows this analytical and evidential sequence:

```text
Human Judgment Retention Framework (HJRF)
Human Oversight Degradation Pathway (HODP)
                    ↓
                HCAW Framework
                    ↓
               Workflow Models
                    ↓
           Implementation Examples
                    ↓
                Case Studies
                    ↓
           Evaluation Protocols
```

### How to read the sequence

- **HJRF and HODP** define the analytical questions about retained judgment and weakening oversight.
- **HCAW** defines the common research structure for purpose, roles, transformations, decision rights, controls, and consequences.
- **Workflow models** define reusable operational lifecycles, Human Judgment Checkpoints, AI capability boundaries, provenance requirements, and evaluation obligations.
- **Implementation examples** show how a practical workflow instantiates an abstract model in a bounded context.
- **Case studies** examine a situated application without turning domain-specific practices into universal framework requirements.
- **Evaluation protocols** specify the evidence, comparisons, measurements, limitations, and reporting rules needed before empirical claims can be made.

Moving downward increases contextual specificity. Moving upward supports interpretation and comparison. Conformance to an upstream artifact does not confer empirical validity on a downstream artifact.

## 3. Artifact architecture

### Analytical foundations

HJRF and HODP provide the central analytical lenses. The knowledge-transformation foundation describes epistemic changes that occur when source material becomes a derived representation. The HCAW overview connects those foundations to workflow research.

### Layer 1 — Core workflow models

HCAW v0.1.0 currently defines two abstract core models:

1. **Knowledge Transformation Workflow** — governs transformation from identified sources into derived knowledge artifacts.
2. **Human Expertise Expression Workflow** — governs transformation from situated human expertise into communicable artifacts.

These are abstract models. They are not tools, prompts, or claims that one workflow design fits every domain.

### Layer 2 — Supporting architecture

The **Workflow Orchestration Layer** supports long-running workflow instances through state continuity, artifact relationships, checkpoint coordination, feedback, correction, version history, and pause/resume/withdrawal handling.

Orchestration is not a third core workflow model. It coordinates an instantiated workflow without inheriting authority to satisfy its Human Judgment Checkpoints.

### Layer 3 — Supporting case studies

Case studies preserve domain, source, language, participant, system, and use constraints. They are evidence-oriented research protocols or reports, not product demonstrations.

The first supporting case is the Source-Grounded Knowledge Curation Case based on `youtube-curation`.

### Evaluation layer

The evaluation framework spans all three layers. It assesses outputs, processes, provenance, human authority, workload, capability, stakeholder effects, recovery, and longitudinal change. Evaluation is kept separate from workflow design so documented controls are not mistaken for evidence that the controls work.

## 4. Major artifact catalogue

### 4.1 Public entry points

| Artifact | Purpose | Current status |
|---|---|---|
| [Repository README](../README.md) | Introduces HCAW, its research purpose, three-layer architecture, Human Judgment Checkpoints, AI capability boundaries, and repository scope | Public overview |
| [Framework Overview](concepts/framework-overview.md) | Defines the HCAW stack, analytical model, core workflow architecture, and minimum workflow description | Proposed framework overview |
| [Documentation Index](index.md) | Provides the original concept-, method-, governance-, and template-oriented documentation route | Navigation aid |
| [Research Artifact Index](research-artifact-index.md) | Provides the complete public navigation and relationship map | This document |

### 4.2 Analytical and conceptual foundations

| Artifact | Purpose | Current status |
|---|---|---|
| [Human Judgment Retention Framework](concepts/human-judgment-retention.md) | Defines meaningful retention of human judgment, judgment classes, enabling conditions, evidence, and threats to validity | Working construct |
| [Human Oversight Degradation Pathway](concepts/oversight-degradation.md) | Defines a candidate longitudinal pathway through which human oversight may weaken and identifies mechanisms, indicators, and protective factors | Working construct / longitudinal hypothesis |
| [AI-Assisted Knowledge Transformation](concepts/knowledge-transformation.md) | Defines the epistemic foundation of transformation, records, risks, provenance, and quality dimensions | Conceptual foundation |

### 4.3 Core workflow models

| Artifact | Purpose | Current status |
|---|---|---|
| [Knowledge Transformation Workflow](concepts/knowledge-transformation-workflow.md) | Defines the abstract operational model for transforming source artifacts into derived knowledge artifacts, including lifecycle, roles, checkpoints, provenance, evaluation, HJRF, and HODP requirements | Proposed core workflow model |
| [Human Expertise Expression Workflow](concepts/human-expertise-expression-workflow.md) | Defines the abstract operational model for eliciting, externalizing, structuring, authenticating, and releasing situated human expertise | Proposed core workflow model |

### 4.4 Supporting architecture

| Artifact | Purpose | Current status |
|---|---|---|
| [Workflow Orchestration Layer](architecture/workflow-orchestration-layer.md) | Defines non-authoritative coordination for state continuity, artifact dependencies, checkpoint scheduling, feedback, correction, versions, handoff, and retirement | Proposed supporting architecture |

### 4.5 Workflow implementation examples

| Artifact | Inherits or coordinates | Purpose | Current status |
|---|---|---|---|
| [Video Knowledge Workflow](../workflows/knowledge-transformation/video-knowledge-workflow.md) | Knowledge Transformation Workflow | Instantiates source-grounded transformation for transcript-derived knowledge artifacts with explicit provenance, review, action/SOP authorization, and evaluation links | Proposed implementation specification |
| [Personal Guide Writer Workflow](../workflows/human-expertise-expression/personal-guide-writer-workflow.md) | Human Expertise Expression Workflow | Instantiates expertise elicitation and long-form guide expression with JCP-HEE-01 through JCP-HEE-09, authorship labels, staged review, and HODP controls | Proposed implementation specification |
| [Guide Plus Orchestration Example](../workflows/orchestration/guide-plus-orchestration-example.md) | Coordinates Personal Guide Writer under the Workflow Orchestration Layer | Instantiates multi-session state, dependency, feedback, correction, version, checkpoint, and withdrawal coordination | Proposed orchestration example; not a core workflow model |

### 4.6 Supporting case documentation

| Artifact | Purpose | Current status |
|---|---|---|
| [Source-Grounded Knowledge Curation Case: YouTube Curation](../case-studies/youtube-curation-case-study.md) | Defines a prospective case for examining transcript curation, source/AI interpretation separation, provenance, human review, HJRF, HODP risks, and evidence opportunities | Proposed case protocol; no empirical findings |
| [Case Study Template](../case-studies/case-study-template.md) | Provides a structured protocol for reporting context, participants, method, findings, negative evidence, limitations, and claim traceability | Reusable template |
| [Case Studies Guide](../case-studies/README.md) | States how situated cases should be documented without promotional framing | Directory guide |

### 4.7 Evaluation framework and protocol

| Artifact | Purpose | Current status |
|---|---|---|
| [Evaluation Framework Guide](../evaluation/README.md) | States evaluation principles and the status of proposed instruments | Directory guide |
| [Evaluation Plan Template](../evaluation/evaluation-plan-template.md) | Structures evaluation purpose, theory of change, measures, design, analysis, ethics, and reporting | Reusable template |
| [Human Judgment Retention Assessment](../evaluation/judgment-retention-assessment.md) | Provides an evidence-based profile for awareness, information access, competence, time, authority, independence, traceability, and feedback | Proposed / unvalidated instrument |
| [Human Oversight Degradation Assessment](../evaluation/oversight-degradation-assessment.md) | Provides longitudinal hypotheses, indicators, exposure records, protective-factor assessment, and classification rules | Proposed / unvalidated instrument |
| [YouTube Curation Evaluation Protocol](../evaluation/case-evaluation/youtube-curation-evaluation-plan.md) | Defines objectives, research questions, comparison logic, measures, evidence collection, human-judgment testing, provenance evaluation, source/AI separation, longitudinal HODP analysis, and limitations for the supporting case | Proposed protocol; study not started |

### 4.8 Research methodology and traceability

| Artifact | Purpose | Current status |
|---|---|---|
| [Research Methodology](methodology/research-methodology.md) | Defines mixed-method study framing, workflow specification, construct selection, comparison, evidence collection, analysis, ethics, and reproducibility | General methodology |
| [Evidence and Traceability](methodology/evidence-and-traceability.md) | Defines stable identifiers, claim–evidence records, traceability tests, proportionality, and privacy considerations | General traceability method |

### 4.9 Workflow and reporting templates

| Artifact | Purpose | Current status |
|---|---|---|
| [Workflow Specification Template](../workflows/workflow-specification-template.md) | Provides the common structure for workflow purpose, roles, systems, artifacts, sequence, judgments, provenance, controls, ethics, and evaluation | Reusable template |
| [Workflow Documentation Guide](../workflows/README.md) | Explains how workflow specifications should be treated as research objects rather than evidence of effectiveness | Directory guide |

### 4.10 Portfolio mapping and curation records

| Artifact | Purpose | Current status |
|---|---|---|
| [Existing Workflow Analysis](mapping/existing-workflow-analysis.md) | Maps six practical AI assets by purpose, human problem, inputs, AI transformations, judgment checkpoints, outcomes, HJRF, and HODP | Descriptive source analysis |
| [Workflow Portfolio Strategy](mapping/workflow-portfolio-strategy.md) | Records the initial portfolio-selection rationale across human-centered alignment, HJRF, knowledge transformation, generalizability, and evidence potential | Portfolio decision record; read with the approved architecture in the Framework Overview |

The portfolio strategy predates the final architectural adjustment that classifies `guide-plus` as supporting orchestration rather than a parallel core workflow. The current public architecture is authoritative in the [Framework Overview](concepts/framework-overview.md) and this index.

### 4.11 Governance, contribution, citation, and license

| Artifact | Purpose | Current status |
|---|---|---|
| [Artifact Governance](governance/artifact-governance.md) | Defines maturity labels, change control, decision records, roles, conflicts, corrections, withdrawal, and release checks | Governance policy |
| [Contributing Guide](../CONTRIBUTING.md) | Defines suitable research contributions, evidence expectations, ethics, documentation conventions, and review criteria | Contribution policy |
| [Citation Metadata](../CITATION.cff) | Supplies machine-readable project citation metadata | Initial metadata |
| [License](../LICENSE.md) | Defines CC BY 4.0 terms for repository documentation and templates, subject to noted exceptions | License notice |

## 5. Suggested exploration paths

### For a researcher studying human judgment

1. Start with [HJRF](concepts/human-judgment-retention.md).
2. Read the [Framework Overview](concepts/framework-overview.md) to see how judgments become workflow checkpoints.
3. Choose a core workflow model and inspect how it assigns decision rights.
4. Compare the abstract model with its implementation example.
5. Use the [Human Judgment Retention Assessment](../evaluation/judgment-retention-assessment.md) to define required evidence.
6. Examine the case protocol and evaluation plan for behavioral probes, competing explanations, and reporting limits.

### For a researcher studying oversight degradation

1. Start with [HODP](concepts/oversight-degradation.md).
2. Read the [Workflow Orchestration Layer](architecture/workflow-orchestration-layer.md) for longitudinal coordination risks.
3. Inspect the implementation's HODP controls and the evaluation protocol's exposure and repeated-measures requirements.
4. Use the [Human Oversight Degradation Assessment](../evaluation/oversight-degradation-assessment.md).
5. Keep current vulnerability, degradation signals, and observed degradation separate.

### For a researcher studying knowledge transformation

1. Read [AI-Assisted Knowledge Transformation](concepts/knowledge-transformation.md).
2. Continue to the [Knowledge Transformation Workflow](concepts/knowledge-transformation-workflow.md).
3. Inspect the [Video Knowledge implementation](../workflows/knowledge-transformation/video-knowledge-workflow.md).
4. Study the [YouTube Curation case](../case-studies/youtube-curation-case-study.md) as a separate situated application.
5. Use the [case evaluation protocol](../evaluation/case-evaluation/youtube-curation-evaluation-plan.md) to see how fidelity, provenance, source/AI separation, and human judgment could be measured.

### For a researcher studying human expertise and authorship

1. Read the [Human Expertise Expression Workflow](concepts/human-expertise-expression-workflow.md).
2. Inspect the [Personal Guide Writer implementation](../workflows/human-expertise-expression/personal-guide-writer-workflow.md).
3. Compare meaning authority, factual validity, authorship, and release as separate decisions.
4. Examine how [Guide Plus](../workflows/orchestration/guide-plus-orchestration-example.md) coordinates repeated review without receiving authorship authority.

### For a practitioner documenting an existing workflow

1. Define a bounded purpose, setting, affected stakeholders, and excluded uses.
2. Select the closest abstract workflow model; do not begin by copying an implementation.
3. Use the [Workflow Specification Template](../workflows/workflow-specification-template.md).
4. Identify consequential judgments, named human decision holders, AI capability boundaries, provenance, stopping conditions, and correction paths.
5. Use the HJRF and HODP assessments to define what evidence would be required.
6. Treat the resulting specification as proposed until evaluated in context.

### For a case-study author

1. Specify or link the workflow being studied.
2. Use the [Case Study Template](../case-studies/case-study-template.md).
3. Separate prescribed behavior from observed behavior.
4. Preserve negative, null, ambiguous, adverse, and non-release outcomes.
5. Link every material research claim to supporting and contradicting evidence.

### For an evaluator

1. Begin with the [Evaluation Plan Template](../evaluation/evaluation-plan-template.md).
2. Define evaluand, theory of change, competing explanations, comparison condition, units, and measures.
3. Combine artifact audit, observed human behavior, participant interpretation, outcome evidence, and stakeholder impact.
4. Evaluate provenance correctness and practical usability separately.
5. Require longitudinal evidence for HODP degradation claims.
6. Pre-register confirmatory claims and report all material deviations.

### For a contributor or reviewer

1. Read the [Contributing Guide](../CONTRIBUTING.md) and [Artifact Governance](governance/artifact-governance.md).
2. Identify whether the proposed change is conceptual, methodological, implementation-specific, case-based, evaluative, or editorial.
3. State evidence, assumptions, limitations, conflicts, and compatibility effects.
4. Do not present a proposed measure as validated or an implementation as a product endorsement.

## 6. How artifacts should be interpreted

### Models are not implementations

An abstract model defines reusable requirements. An implementation must show how those requirements operate in a specific setting and must document any departure.

### Implementations are not evidence

A detailed workflow specification can make a design auditable, but documentation quality does not establish effectiveness, safety, fairness, or retained judgment.

### Cases are not demonstrations

A supporting case preserves situated questions and evidence. It should not be written as promotional proof that an implementation works.

### Protocols are not results

An evaluation protocol specifies how evidence could be collected and interpreted. It contains no finding until a study is conducted, analyzed, and reported with its limitations.

### Human presence is not human control

Meaningful control requires the conditions identified by HJRF and observable ability to change consequences. Approval counts and interface affordances are insufficient.

### Controls are hypotheses until evaluated

Provenance records, checkpoints, logs, and escalation paths may help. They can also become unusable, burdensome, or ritualized. Their practical effect is an empirical question.

## 7. Current boundary of the artifact

The repository currently includes:

- conceptual and methodological foundations;
- two proposed core workflow models;
- one proposed supporting orchestration architecture;
- two proposed workflow implementation specifications;
- one proposed orchestration implementation example;
- one prospective supporting case protocol;
- one case-specific evaluation protocol;
- reusable assessment and documentation templates.

It does **not** yet include:

- completed empirical findings;
- validated measures or thresholds;
- a certification system;
- claims of safety-critical fitness;
- final supporting-case results;
- a software application or executable workflow platform.

Readers should cite the exact artifact version used and preserve these maturity and scope boundaries when adapting the work.
