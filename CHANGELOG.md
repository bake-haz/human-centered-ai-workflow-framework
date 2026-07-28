# Changelog

This changelog records the public evolution of the Human-Centered AI Workflow Framework (**HCAW**) research artifact.

Version numbers identify repository releases and compatibility changes. They do not indicate empirical validation, theoretical consensus, safety certification, or readiness for high-stakes deployment.

## [v0.1.1] — 2026-07-28

### Release status

- **Purpose:** documentation and metadata consistency maintenance release
- **Artifact status:** proposed
- **Research maturity:** pre-validation
- **Empirical evidence:** no completed studies or empirical findings are claimed

This maintenance release does not change HJRF, HODP, HCAW definitions, workflow models, implementation specifications, case protocols, evaluation protocols, or research scope.

### Changed

- Added the README research-artifact status summary, newcomer navigation, clearer implementation and case labels, and current-release citation guidance.
- Updated citation metadata to version `0.1.1`, identified the public repository, retained author attribution to Zhihui Zhu, and aligned the release date.
- Aligned the public repository description and research-oriented topics with the repository's proposed, pre-validation positioning.
- Replaced the summarized license notice with the canonical CC BY 4.0 legal text to improve automated license recognition without changing licensing intent.

## [v0.1.0] — 2026-07-27

### Release status

- **Artifact status:** proposed
- **Research maturity:** pre-validation
- **Empirical evidence:** no completed studies or empirical findings are claimed
- **Instrument maturity:** proposed and unvalidated
- **Implementation maturity:** documentation specifications only

This initial public version establishes the HCAW research architecture, its conceptual foundations, two core workflow models, bounded implementation examples, supporting orchestration, a prospective case protocol, and a case-specific evaluation protocol.

### Framework introduction

- Introduced HCAW as an open research artifact for specifying, analyzing, and evaluating human–AI workflows.
- Positioned the repository as a methodology and documentation framework rather than a prompt collection, productivity toolkit, software product, or application.
- Defined the primary unit of analysis as a bounded human–AI workflow situated within a broader sociotechnical setting.
- Established research commitments concerning human authority, effective oversight, provenance, uncertainty, contestability, affected stakeholders, and contextual limits.
- Added the [public README](README.md), [Framework Overview](docs/concepts/framework-overview.md), and [Research Artifact Index](docs/research-artifact-index.md).

### HJRF and HODP conceptual foundations

- Added the [Human Judgment Retention Framework](docs/concepts/human-judgment-retention.md) working definition, judgment classes, retention conditions, evidence expectations, and validity cautions.
- Added the [Human Oversight Degradation Pathway](docs/concepts/oversight-degradation.md) working definition, candidate pathway, mechanisms, indicators, protective factors, and longitudinal evidence requirement.
- Established the distinction between formal human participation and meaningful human judgment.
- Established the distinction between current oversight weakness, vulnerability, degradation signals, and observed longitudinal degradation.
- Added proposed [judgment-retention](evaluation/judgment-retention-assessment.md) and [oversight-degradation](evaluation/oversight-degradation-assessment.md) assessment instruments.

### HCAW architecture

- Established the relationship:

  ```text
  HJRF / HODP
       ↓
      HCAW
       ↓
  Workflow Models
       ↓
  Implementation Examples
       ↓
  Case Studies
       ↓
  Evaluation Protocols
  ```

- Defined the v0.1.0 three-layer portfolio architecture:
  1. core workflow models;
  2. supporting orchestration architecture;
  3. supporting case studies.
- Defined Human Judgment Checkpoints as explicit points of consequential human interpretation, authorization, escalation, restriction, or release.
- Defined AI capability boundaries that separate permitted transformation work from human decision authority.
- Added the [Workflow Orchestration Layer](docs/architecture/workflow-orchestration-layer.md) as supporting architecture rather than an independent core workflow model.
- Added research methodology, evidence and traceability guidance, workflow and case templates, evaluation templates, governance policy, contribution guidance, citation metadata, and licensing.

### Core workflow models

- Added the [Knowledge Transformation Workflow](docs/concepts/knowledge-transformation-workflow.md) abstract model.
  - Defined its lifecycle, human and AI roles, judgment checkpoints, transformation-distance records, provenance requirements, evaluation dimensions, HJRF relationship, HODP mitigations, and implementation inheritance requirements.
- Added the [Human Expertise Expression Workflow](docs/concepts/human-expertise-expression-workflow.md) abstract model.
  - Defined expertise and tacit-knowledge transformation, meaning authority, authorship integrity, human and AI roles, nine judgment checkpoints, E0–E4 representation labels, evaluation requirements, HJRF relationship, HODP mitigations, and implementation inheritance requirements.
- Preserved [AI-Assisted Knowledge Transformation](docs/concepts/knowledge-transformation.md) as the conceptual foundation distinct from the operational workflow model.

### Implementation specifications

- Added the [Video Knowledge Workflow](workflows/knowledge-transformation/video-knowledge-workflow.md) as the first proposed implementation of the Knowledge Transformation Workflow.
  - Specified source and artifact provenance, human authority, transformation operations, action/SOP authorization, controls, evaluation measures, and longitudinal oversight requirements.
- Added the [Personal Guide Writer Workflow](workflows/human-expertise-expression/personal-guide-writer-workflow.md) as the first proposed implementation of the Human Expertise Expression Workflow.
  - Instantiated JCP-HEE-01 through JCP-HEE-09, expertise inputs, authorship labels, staged human review, AI boundaries, data and ethics requirements, evaluation measures, and HODP controls.
- Classified both implementation artifacts as proposed research specifications rather than prompts, products, or evidence of effectiveness.

### Supporting orchestration example

- Added the [Guide Plus Orchestration Example](workflows/orchestration/guide-plus-orchestration-example.md).
- Positioned `guide-plus` as an implementation example of the Workflow Orchestration Layer, not a third core workflow model.
- Documented state continuity, artifact dependency tracking, JCP-HEE coordination, feedback verification, correction propagation, version history, pause/resume/handoff/withdrawal handling, governance controls, and longitudinal evaluation support.
- Separated administrative progress, readiness for review, human checkpoint disposition, and release authorization.

### Supporting case protocol

- Added the [Source-Grounded Knowledge Curation Case: YouTube Curation](case-studies/youtube-curation-case-study.md).
- Positioned `youtube-curation` as a supporting case rather than a core workflow.
- Defined the prospective problem context, AI transformation role, source provenance, source-versus-AI interpretation separation, eight human review points, HJRF relevance, HODP risks, and evaluation evidence opportunities.
- Kept source-grounded curation distinct from any separately governed experience-grounded adaptation.
- Marked the case as protocol-only with no participants, observations, outcomes, or findings.

### Evaluation protocol

- Added the [YouTube Curation Evaluation Protocol](evaluation/case-evaluation/youtube-curation-evaluation-plan.md).
- Defined evaluation objectives, research questions, evaluand boundaries, theory of change, competing hypotheses, comparison conditions, source and participant sampling, and evidence collection.
- Operationalized twelve disaggregated measures covering fidelity, coverage, provenance, source/AI separation, disagreement, localization, human judgment, workload, authorship, reader comprehension, longitudinal oversight, and correction recovery.
- Defined CUR-R01 through CUR-R08 human-judgment assessment, provenance correctness and usability tests, origin-separation assessment, longitudinal HODP hypotheses, ethics, reporting, limitations, and registration requirements.
- Marked the evaluation as not started and prohibited interpretation as completed evidence.

### Supporting research infrastructure

- Added the [Research Methodology](docs/methodology/research-methodology.md) and [Evidence and Traceability](docs/methodology/evidence-and-traceability.md) guidance.
- Added the [Workflow Specification Template](workflows/workflow-specification-template.md), [Case Study Template](case-studies/case-study-template.md), and [Evaluation Plan Template](evaluation/evaluation-plan-template.md).
- Added the [Existing Workflow Analysis](docs/mapping/existing-workflow-analysis.md) and [Workflow Portfolio Strategy](docs/mapping/workflow-portfolio-strategy.md) as curation and decision records.
- Added [Artifact Governance](docs/governance/artifact-governance.md), [Contributing](CONTRIBUTING.md), [citation metadata](CITATION.cff), and the [CC BY 4.0 license notice](LICENSE.md).

### Evidence and maturity boundary

Version v0.1.0 does **not** claim:

- empirical support for HJRF or HODP as validated theories;
- validated reliability, validity, sensitivity, or thresholds for evaluation instruments;
- demonstrated effectiveness, safety, fairness, or generalizability of a workflow model or implementation;
- observed HODP degradation;
- completed participant research, case findings, or outcome data;
- certification of meaningful human control;
- suitability for clinical, legal, financial, safety-critical, or other high-stakes use;
- a finished software system or executable workflow platform.

All framework components remain open to testing, criticism, revision, restriction, replication, or rejection as evidence develops.

### Compatibility and migration

This is the first versioned public artifact release. No migration from an earlier release is required.
