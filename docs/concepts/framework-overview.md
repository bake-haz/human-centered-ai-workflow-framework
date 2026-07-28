# Framework Overview

## Purpose

The Human-Centered AI Workflow Framework (**HCAW**) is a descriptive and evaluative research framework for studying how people and AI systems jointly perform knowledge work. It helps researchers locate consequential judgment, represent transformations of evidence, define the boundary of AI authority, identify conditions that weaken oversight, and evaluate outcomes in context.

HCAW is not a collection of skills, prompts, or productivity techniques. Practical AI assets may become implementation examples or case-study subjects only after their purpose, roles, transformations, decision rights, evidence, and limitations have been made explicit as research artifacts.

The framework does not assume that more automation or more human involvement is inherently better. It asks whether a particular allocation of work and authority is justified by task characteristics, stakeholder values, evidence, and consequences.

## Framework stack

HCAW connects analytical foundations to observable workflow practice:

```text
Human Judgment Retention Framework (HJRF)
Human Oversight Degradation Pathway (HODP)
                    ↓
                HCAW Framework
                    ↓
               Workflow Models
                    ↓
           Implementation Examples
```

- **HJRF** identifies which consequential judgments should remain human and the conditions required for their meaningful exercise.
- **HODP** identifies plausible pathways through which effective human oversight may weaken during repeated or institutionalized AI use.
- **HCAW** supplies a common unit of analysis and documentation structure for human–AI workflows.
- **Workflow models** operationalize reusable lifecycles, role boundaries, judgment checkpoints, provenance mechanisms, controls, and evaluation obligations.
- **Implementation examples** instantiate a model in a bounded task, domain, source type, and sociotechnical setting. They do not inherit empirical validity merely by conforming to a model.

## Three-layer architecture

### Layer 1 — Core workflow models

Core workflow models describe general forms of human–AI work and provide requirements that implementations can inherit.

1. **[Knowledge Transformation Workflow](knowledge-transformation-workflow.md)** — a proposed core model that operationalizes how source artifacts become derived knowledge artifacts through traceable AI-assisted transformations and consequential human judgments.
2. **[Human Expertise Expression Workflow](human-expertise-expression-workflow.md)** — a proposed core model for transforming situated human expertise, experience, values, and judgment into communicable artifacts while preserving meaning authority and authorship.

The conceptual basis for the first model remains [AI-Assisted Knowledge Transformation](knowledge-transformation.md). The abstract workflow model adds operational lifecycle, role, checkpoint, provenance, and evaluation requirements without replacing that definition.

### Layer 2 — Supporting architecture

The proposed **[Workflow Orchestration Layer](../architecture/workflow-orchestration-layer.md)** supports workflows that extend across sessions, stages, or artifacts. It addresses state, continuity, progress, feedback, correction, version history, and repeated opportunities for human intervention. It is supporting architecture rather than an independent parallel workflow artifact. [Guide Plus](../../workflows/orchestration/guide-plus-orchestration-example.md) is its proposed implementation example.

### Layer 3 — Supporting case studies

Case studies examine how workflow models and orchestration arrangements operate in specific domains and conditions. They preserve contextual constraints and provide evidence for testing, revising, or limiting general claims. A case study is not a product demonstration or an automatic endorsement of the underlying implementation. The first documented supporting case is the [Source-Grounded Knowledge Curation Case: YouTube Curation](../../case-studies/youtube-curation-case-study.md), accompanied by a [proposed evaluation protocol](../../evaluation/case-evaluation/youtube-curation-evaluation-plan.md); neither artifact reports empirical findings.

## Analytical model

A workflow is represented through six connected elements:

1. **Purpose and boundary:** intended outcome, excluded activities, operating context, and termination conditions.
2. **Actors and affected stakeholders:** people who perform, govern, receive, or bear consequences from the work.
3. **Artifacts and transformations:** inputs, intermediate representations, outputs, and the operations connecting them.
4. **Judgments and decision rights:** choices requiring interpretation, value application, uncertainty management, or accountability.
5. **Controls and feedback:** verification, contestability, escalation, monitoring, and learning mechanisms.
6. **Outcomes and consequences:** performance, epistemic quality, human capability, distributional effects, and harms over time.

## Relationship among core constructs

HJRF identifies judgments that should remain human and tests whether the conditions for meaningful exercise are present. HODP examines how those conditions can weaken through repeated use and institutionalization. Human–AI collaboration describes the allocation and coordination of work. Knowledge-transformation analysis follows how evidence and meaning change across the workflow. Evaluation connects these constructs to observable process evidence and outcomes.

## Human Judgment Checkpoints

A **Human Judgment Checkpoint** is a specified point at which a consequential interpretation, tradeoff, authorization, escalation, or release decision belongs to an identified person or human group. A checkpoint must state:

- the decision being made and its consequence;
- the human decision holder and required competence;
- how AI output may influence the decision;
- the information, uncertainty, alternatives, and provenance available;
- the actions the person can take, including revision, rejection, deferral, escalation, or termination;
- the evidence used to evaluate whether judgment was meaningfully exercised.

The Knowledge Transformation Workflow defines checkpoints for purpose and boundary, source constitution, transformation design, interpretive structure, claim support, consequential use, release and handoff, and continued validity. The Human Expertise Expression Workflow defines its own checkpoint sequence for expertise elicitation, representation, validation, authorship, and release. Each model must identify all consequential judgments and decision rights.

A completed approval step demonstrates formal participation only. HJRF evaluation determines whether awareness, information access, competence, time, authority, independence, traceability, and feedback made that participation meaningful.

## AI capability boundaries

HCAW distinguishes what an AI system can perform from what it is authorized to decide.

AI may be assigned bounded functions such as retrieval, extraction, classification, translation, comparison, ranking, reorganization, summarization, synthesis, inference, recommendation drafting, or consistency checking. A workflow specification must state whether each output is advisory, intermediate, or action-triggering and which human checkpoint governs its use.

AI does not receive default authority to:

- define workflow purpose, affected stakeholders, or acceptable consequences;
- determine that evidence is sufficient for consequential belief or action;
- resolve value conflicts or stakeholder disagreement as technical questions;
- conceal uncertainty, source exclusion, transformation history, or system limitations;
- authorize a recommendation, procedure, publication, or operational action;
- close an escalation involving missing expertise, ethics, safety, or harm;
- release an artifact or assume accountability for its consequences.

An implementation may narrow AI capability further. Any expansion of AI authority must be explicit, justified, evaluated, and compatible with the framework's human-centered commitments.

## First operational workflow model

The **[Knowledge Transformation Workflow](knowledge-transformation-workflow.md)** is the first operational model specified within HCAW. It defines a general lifecycle:

1. frame the purpose and boundary;
2. constitute the authorized source set;
3. design the transformation;
4. produce provisional AI transformations;
5. review and adjudicate material interpretations and claims;
6. authorize, restrict, or reject the handoff;
7. monitor, correct, supersede, or retire the artifact.

Its first proposed implementation example is [Knowledge Transformation Workflow — Video Knowledge](../../workflows/knowledge-transformation/video-knowledge-workflow.md). The implementation is a research specification, not an assertion of effectiveness. Evidence from future evaluations and cases may support, revise, narrow, or reject parts of the abstract model.

## Key distinctions

### Task execution versus authority

An AI system may generate, classify, retrieve, rank, or recommend without receiving final decision authority. Conversely, a nominal human decision can become functionally automated when the person lacks time, information, competence, or practical freedom to disagree.

### Formal oversight versus effective oversight

A required approval is a formal control. It is effective only when the reviewer can detect material errors, understand uncertainty, intervene before consequences occur, and remain accountable without becoming a rubber stamp.

### Output quality versus workflow quality

A high-quality output does not by itself demonstrate a sound workflow. Evaluation should also examine provenance, hidden labor, rejected alternatives, capability change, error recovery, distributional effects, and robustness under non-routine conditions.

## Minimum description of a workflow

A research-ready specification identifies the workflow model it inherits; workflow boundary; stakeholders; inputs and outputs; lifecycle and step sequence; human and AI responsibilities; Human Judgment Checkpoints; capability and authority boundaries; uncertainty handling; provenance requirements; failure modes; escalation and correction paths; HJRF and HODP relationships; and evaluation plan.

## Explicit non-claims

The framework does not establish a universal level of human control, a single optimal collaboration pattern, or validated causal relationships among all constructs. Its templates support structured inquiry; empirical claims require study-specific evidence.
