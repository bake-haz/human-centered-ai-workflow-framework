# Human-Centered AI Workflow Framework

The Human-Centered AI Workflow Framework (**HCAW**) is an open research artifact for specifying, analyzing, and evaluating workflows in which people collaborate with AI while retaining meaningful judgment, authority, and oversight.

This repository is **not** a prompt collection, an AI productivity toolkit, or an application. Existing AI skills may provide practical material for study, but they enter HCAW only after being transformed into explicit workflow models, implementation specifications, case studies, and evaluation evidence.

## Research Artifact Status

| Field | Current status |
|---|---|
| Version | HCAW v0.1.0 |
| Artifact Type | Documentation and research protocols |
| Status | Proposed |
| Maturity | Pre-validation |
| Empirical Evidence | No completed empirical studies are claimed |
| Application Status | No executable application or deployment system |

## Start Here

- **Public navigation:** [Research Artifact Index](docs/research-artifact-index.md)
- **Framework:** [Framework Overview](docs/concepts/framework-overview.md), [HJRF](docs/concepts/human-judgment-retention.md), and [HODP](docs/concepts/oversight-degradation.md)
- **Core workflow models:** [Knowledge Transformation Workflow](docs/concepts/knowledge-transformation-workflow.md) and [Human Expertise Expression Workflow](docs/concepts/human-expertise-expression-workflow.md)
- **Implementation examples:** [Implementation example: `video-knowledge`](workflows/knowledge-transformation/video-knowledge-workflow.md) and [Implementation example: `personal-guide-writer`](workflows/human-expertise-expression/personal-guide-writer-workflow.md)
- **Supporting orchestration:** [Workflow Orchestration Layer](docs/architecture/workflow-orchestration-layer.md) and [Orchestration example: `guide-plus`](workflows/orchestration/guide-plus-orchestration-example.md)
- **Case and evaluation protocols:** [Supporting case protocol: `youtube-curation`](case-studies/youtube-curation-case-study.md) and [YouTube Curation evaluation protocol](evaluation/case-evaluation/youtube-curation-evaluation-plan.md)
- **Current release:** [HCAW v0.1.0 — Initial Public Research Artifact](https://github.com/bake-haz/human-centered-ai-workflow-framework/releases/tag/v0.1.0)

## Research purpose

AI-assisted workflows can improve the speed and scale of knowledge work while quietly changing who frames problems, assesses evidence, resolves uncertainty, and accepts consequences. HCAW makes those allocations explicit and empirically inspectable.

The framework connects four lines of inquiry:

- **Human Judgment Retention Framework (HJRF):** where consequential human judgment must be retained, how it is exercised, and what evidence demonstrates that retention.
- **Human Oversight Degradation Pathway (HODP):** how oversight can weaken over time through automation bias, reduced visibility, routinized approval, skill atrophy, or responsibility diffusion.
- **Human–AI collaboration:** how work, authority, information, and accountability are distributed between people and AI systems.
- **AI-assisted knowledge transformation:** how source material becomes interpretations, syntheses, decisions, or other knowledge artifacts through traceable transformations.

These concepts are working constructs within this artifact. They are intended to be operationalized, tested, criticized, and revised rather than treated as settled theory.

## Framework relationship

HCAW connects foundational theories of human judgment and oversight to operational workflow research:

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

- **HJRF and HODP** provide the analytical foundations: which judgments should remain human, what conditions make that retention meaningful, and how oversight may weaken over time.
- **HCAW** provides the common research architecture for representing purpose, roles, artifacts, transformations, decision rights, controls, and consequences.
- **Workflow models** define reusable operational lifecycles, human judgment checkpoints, AI capability boundaries, provenance obligations, and evaluation requirements.
- **Implementation examples** instantiate a workflow model in a bounded task and context. They are research objects, not proof that the model is effective or safe.

## HCAW v0.1.0 three-layer architecture

### Layer 1 — Core workflow models

Core workflow models define general forms of human–AI knowledge work that can be inherited by multiple implementations.

1. **[Knowledge Transformation Workflow](docs/concepts/knowledge-transformation-workflow.md)** — governs how identified sources become derived knowledge artifacts while preserving human authority, provenance, uncertainty, and contestability.
2. **[Human Expertise Expression Workflow](docs/concepts/human-expertise-expression-workflow.md)** — governs how situated human experience, values, and expertise are elicited and expressed through AI-assisted transformation while preserving meaning authority and authorship.

The proposed implementation examples are [Implementation example: `video-knowledge`](workflows/knowledge-transformation/video-knowledge-workflow.md), which instantiates the Knowledge Transformation Workflow, and [Implementation example: `personal-guide-writer`](workflows/human-expertise-expression/personal-guide-writer-workflow.md), which instantiates the Human Expertise Expression Workflow.

### Layer 2 — Supporting architecture

The **[Workflow Orchestration Layer](docs/architecture/workflow-orchestration-layer.md)** is proposed supporting architecture for state continuity, artifact relationships, feedback, correction, version history, and repeated human intervention across long-running workflows. It is not an independent parallel workflow model. [Orchestration example: `guide-plus`](workflows/orchestration/guide-plus-orchestration-example.md) is its proposed implementation example.

### Layer 3 — Supporting case studies

Case studies examine workflow models and supporting architecture in situated settings without treating domain-specific practice as a new framework concept. The first documented [Supporting case protocol: `youtube-curation`](case-studies/youtube-curation-case-study.md) addresses source-grounded knowledge curation. Its [case-specific evaluation protocol](evaluation/case-evaluation/youtube-curation-evaluation-plan.md) defines how evidence could be collected; neither document reports completed empirical findings. `youtube-parenting-research` remains a future supporting case.

## Human judgment checkpoints

Every workflow model must identify consequential judgments, assign each to a named human decision holder, and specify evidence that the person can understand, contest, alter, defer, or reject the AI-assisted result.

The first core model operationalizes checkpoints for:

1. purpose and workflow boundary;
2. source constitution;
3. transformation design;
4. interpretive structure;
5. claim support;
6. consequential use;
7. release and handoff;
8. continued validity, correction, or withdrawal.

Completing a checkpoint is not itself evidence of judgment retention. Evaluation must examine awareness, information access, competence, time, authority, independence, traceability, and feedback.

## AI capability boundaries

HCAW separates technical capability from decision authority. Depending on the workflow, AI may retrieve, extract, classify, translate, compare, reorganize, summarize, synthesize, or draft. Those outputs remain provisional until the relevant human judgment is exercised.

AI does not receive default authority to:

- define the workflow's purpose or affected population;
- determine that a source set or claim is sufficient for consequential use;
- conceal uncertainty, disagreement, omission, or transformation history;
- resolve normative tradeoffs as technical choices;
- authorize recommendations, procedures, publication, or operational action;
- close an escalation involving evidence, expertise, ethics, or harm;
- accept accountability for downstream consequences.

## Core research questions

1. Which judgments in a workflow are consequential, and which must remain meaningfully human?
2. What roles should people and AI systems perform at each stage, and where should authority stop?
3. How can transformations from source evidence to output claims remain traceable and contestable?
4. How does effective oversight degrade, even when a formal human approval step remains?
5. What evidence is sufficient to evaluate workflow quality, judgment retention, collaboration quality, and downstream consequences?

## Repository map

```text
.
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── CITATION.cff
├── LICENSE.md
├── docs/
│   ├── index.md
│   ├── research-artifact-index.md
│   ├── architecture/
│   │   └── workflow-orchestration-layer.md
│   ├── concepts/
│   │   ├── framework-overview.md
│   │   ├── human-judgment-retention.md
│   │   ├── oversight-degradation.md
│   │   ├── knowledge-transformation.md
│   │   ├── knowledge-transformation-workflow.md
│   │   └── human-expertise-expression-workflow.md
│   ├── mapping/
│   │   ├── existing-workflow-analysis.md
│   │   └── workflow-portfolio-strategy.md
│   ├── methodology/
│   │   ├── research-methodology.md
│   │   └── evidence-and-traceability.md
│   └── governance/
│       └── artifact-governance.md
├── workflows/
│   ├── README.md
│   ├── workflow-specification-template.md
│   ├── knowledge-transformation/
│   │   └── video-knowledge-workflow.md
│   ├── human-expertise-expression/
│   │   └── personal-guide-writer-workflow.md
│   └── orchestration/
│       └── guide-plus-orchestration-example.md
├── case-studies/
│   ├── README.md
│   ├── case-study-template.md
│   └── youtube-curation-case-study.md
└── evaluation/
    ├── README.md
    ├── evaluation-plan-template.md
    ├── judgment-retention-assessment.md
    ├── oversight-degradation-assessment.md
    └── case-evaluation/
        └── youtube-curation-evaluation-plan.md
```

## How to use the framework

1. Start with the [research artifact index](docs/research-artifact-index.md), [framework overview](docs/concepts/framework-overview.md), [HJRF](docs/concepts/human-judgment-retention.md), and [HODP](docs/concepts/oversight-degradation.md).
2. Select a core workflow model and identify whether the research object is the abstract model, an implementation, an orchestration arrangement, or a situated case.
3. Use the [workflow specification template](workflows/workflow-specification-template.md) to assign decision rights, transformation provenance, controls, and evaluation links.
4. Define claims, evidence, comparison conditions, and limitations with the [evaluation plan](evaluation/evaluation-plan-template.md).
5. Assess judgment retention and plausible oversight degradation using the dedicated instruments.
6. Report situated findings with the [case study template](case-studies/case-study-template.md), preserving negative and ambiguous results.
7. Propose conceptual or methodological revisions through the contribution and governance process.

Templates are protocols, not checklists for compliance. A completed template should make reasoning and uncertainty visible; completion alone is not evidence of human-centeredness.

## Unit of analysis

The primary unit of analysis is a **bounded human–AI workflow**: a sequence of activities that begins with inputs and an intended purpose, contains one or more knowledge transformations or consequential judgments, and produces outputs used by identifiable stakeholders.

Analysis may be conducted at three nested levels:

- **Step:** one transformation, judgment, handoff, or control point.
- **Workflow:** the end-to-end arrangement of roles, artifacts, decisions, and feedback.
- **Sociotechnical setting:** the organizational incentives, norms, capabilities, infrastructure, and power relations that shape the workflow.

## Design commitments

- Human participation is not equivalent to meaningful human control.
- Oversight must be evaluated by its quality and consequences, not merely its presence.
- AI outputs are intermediate artifacts unless a justified protocol states otherwise.
- Claims should remain connected to source evidence, transformations, and responsible actors.
- Uncertainty, disagreement, abstention, and escalation are legitimate workflow outcomes.
- Evaluation should include affected people and downstream consequences, not only task performance.
- Context matters: results should not be generalized beyond the studied population, task, system, and conditions without justification.

## Maturity and scope

Status: **v0.1.0 proposed research artifact / pre-validation**.

The repository currently contains conceptual foundations, reusable methods and templates, two proposed core workflow models, two proposed workflow implementation specifications, a proposed supporting orchestration layer and implementation example, a proposed supporting case protocol, and a proposed case-specific evaluation protocol. It does not claim empirical validation, completed case findings, normative completeness, or fitness for safety-critical deployment. Future releases should distinguish conceptual proposals, pilot instruments, validated measures, and deprecated constructs.

## Contributing and citation

See [CONTRIBUTING.md](CONTRIBUTING.md) for research contribution expectations and [CITATION.cff](CITATION.cff) for citation metadata. For the current public version, cite the [HCAW v0.1.0 release](https://github.com/bake-haz/human-centered-ai-workflow-framework/releases/tag/v0.1.0) and identify the exact release or commit used. No persistent DOI has been assigned.

## License

The documentation and templates are licensed under [Creative Commons Attribution 4.0 International](LICENSE.md). Reusers must provide attribution and indicate changes. Third-party material, future datasets, and future software components may require separate notices.
