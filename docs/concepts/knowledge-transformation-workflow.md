# Knowledge Transformation Workflow

## Document status

- **Framework role:** abstract operational workflow model
- **Maturity:** proposed
- **Intended use:** parent model for domain- and modality-specific workflow specifications
- **Evidence status:** conceptually specified; not yet empirically validated

This document defines the Knowledge Transformation Workflow as a general component of the HCAW Framework. It operationalizes the epistemic foundation in [AI-Assisted Knowledge Transformation](knowledge-transformation.md) without replacing it. Implementation examples inherit this model and must state how they instantiate, extend, or constrain its requirements.

## 1. Workflow definition

A **Knowledge Transformation Workflow** is a bounded human–AI process that converts identified source artifacts or prior knowledge representations into one or more derived knowledge artifacts for a declared purpose, while preserving sufficient evidence for people to inspect, contest, correct, and govern the transformation.

The workflow may include operations such as extraction, classification, translation, comparison, reorganization, summarization, synthesis, inference, recommendation, or proceduralization. These operations can change meaning, emphasis, uncertainty, apparent consensus, and perceived authority. They are therefore treated as epistemic transformations rather than neutral formatting steps.

The abstract workflow has five defining properties:

1. **Bounded purpose:** the intended question, audience, setting, and downstream use are declared before transformation.
2. **Identifiable sources:** inputs have stable identities, relevant versions, and known access or quality limitations.
3. **Visible transformations:** material additions, removals, combinations, classifications, and reweightings can be reconstructed.
4. **Retained human authority:** named people retain consequential judgments about scope, meaning, sufficiency, uncertainty, actionability, and release.
5. **Contestable outputs:** derived artifacts can be challenged, corrected, restricted, or withdrawn.

An output produced by this workflow is a **derived knowledge artifact**, not an independent source. Its fluency, structure, or usefulness does not increase the evidential status of its underlying material.

## 2. Research objective

The general research objective is to determine under what sociotechnical conditions AI can reduce the cognitive and organizational burden of transforming knowledge without displacing human judgment, obscuring provenance, or weakening oversight over time.

The model supports investigation of five recurring questions:

1. Which transformation operations can be delegated to AI, and which judgments must remain human?
2. How do AI transformations affect fidelity, context, uncertainty, disagreement, and interpretive diversity?
3. What workflow evidence demonstrates that human review is meaningful rather than nominal?
4. How should provenance connect outputs to sources, transformations, uncertainty, and accountable decisions?
5. How do repeated use, workload, system reliability, and organizational incentives affect long-term oversight capacity?

The objective is not to prove that AI-assisted transformation is universally superior to unaided work. Evaluation must compare plausible alternatives and remain specific to the task, population, domain, system, and consequence.

## 3. Human-centered design principles

### Purpose precedes processing

Source availability or system capability must not silently determine the research question. People define why transformation is being performed, for whom, and what uses are excluded.

### Assistance is distinct from authority

AI may perform high-volume representational operations without receiving authority to determine what should be believed, which values should govern a tradeoff, whether evidence is sufficient for consequential use, or whether an artifact should be released.

### Human participation must be consequential

A human approval field is insufficient. People must have the information, competence, time, independence, and practical authority to revise, reject, defer, escalate, or terminate the workflow.

### Provenance supports contestation

Traceability is designed so a person can challenge a claim and change its downstream status, not merely reconstruct how the system generated it.

### Uncertainty and disagreement are outputs

The workflow must allow unresolved uncertainty, incompatible interpretations, minority positions, missing evidence, and abstention to remain visible. Forced synthesis is a workflow failure when the evidence does not support resolution.

### Transformation depth changes review obligations

Review requirements increase when a transformation moves further from source expression or closer to consequential action. Reformatting, synthesis, inference, recommendation, and proceduralization do not carry equal epistemic risk.

### No-output is valid

The workflow may end with deferral, a restricted artifact, or no derived artifact when sources, expertise, review capacity, or ethical conditions are inadequate.

### Human capability is an outcome

Evaluation considers whether the workflow supports or weakens people's ability to understand sources, form independent interpretations, detect errors, and act without the AI system.

## 4. Workflow lifecycle

The lifecycle defines required decision stages rather than a fixed user interface or technical sequence. Implementations may iterate between stages, but they must preserve the associated authority and records.

| Lifecycle stage | Purpose | Human responsibility | Permitted AI role | Required record | Exit condition |
|---|---|---|---|---|---|
| L0. Frame | Define inquiry, audience, consequence, boundary, and intended use | Establish purpose, success criteria, exclusions, and accountable owner | Propose clarifications or alternative formulations | Scope and use statement | Named human accepts a bounded purpose |
| L1. Constitute sources | Create the authorized source set | Define inclusion criteria, assess access and limitations, record exclusions | Retrieve authorized metadata, detect duplicates, or flag missing elements | Source register and exclusion/access log | Human accepts the corpus and its limitations |
| L2. Design transformation | Decide what operations and outputs are appropriate | Set fidelity–utility tradeoffs, required distinctions, review depth, and prohibited transformations | Propose schemas, categories, or transformation plans | Approved transformation plan | Human approves operations and review criteria |
| L3. Produce intermediate transformations | Generate structured representations and candidate outputs | Monitor scope and intervene on anomalies | Extract, classify, translate, compare, reorganize, summarize, synthesize, or draft | Transformation record and intermediate artifacts | Required provenance exists and outputs remain marked unreviewed |
| L4. Review and adjudicate | Determine whether representations and claims are acceptable | Inspect evidence, resolve or preserve disagreement, correct, reject, escalate, or abstain | Retrieve cited support, expose alternatives, and revise only under recorded direction | Judgment and review record | Consequential claims have a recorded human disposition |
| L5. Authorize handoff | Decide what may be used, by whom, and for what | Release, restrict, return, or reject artifacts; state residual uncertainty | Package artifacts and apply approved status labels | Release and use-restriction record | Named human accepts accountability for the handoff |
| L6. Monitor and revise | Observe downstream use, errors, drift, and capability change | Receive contestation, correct or withdraw artifacts, reassess controls | Locate dependencies, flag affected artifacts, and propose corrections | Incident, correction, version, and review records | Artifact remains supported, is superseded, or is retired |

Lifecycle progression is not evidence of quality. An implementation must permit movement backward when review changes the source set, transformation plan, or intended use.

## 5. Human role

The human role combines situated knowledge, epistemic evaluation, normative authority, and accountability. These responsibilities may be distributed among several people, but they must not be assigned ambiguously.

Humans are responsible for:

- defining the inquiry, affected stakeholders, and acceptable downstream use;
- deciding what belongs in the source corpus and what limitations remain material;
- selecting transformation objectives and resolving tradeoffs among fidelity, completeness, brevity, accessibility, and actionability;
- supplying domain, cultural, organizational, and temporal context unavailable from source text alone;
- evaluating whether classifications, groupings, claims, and relationships preserve meaning;
- determining whether evidence supports inference, recommendation, or procedural use;
- preserving or adjudicating disagreement and uncertainty;
- escalating beyond available competence and choosing when to abstain;
- authorizing release, restriction, correction, withdrawal, and retirement;
- remaining answerable to affected stakeholders for consequential use.

Different human roles may include a workflow owner, transformation operator, domain reviewer, affected-stakeholder reviewer, release authority, and independent evaluator. Role combination is permissible when consequence is low and limitations are disclosed. It must not be used to imply independent oversight where none exists.

## 6. AI role

The AI role is to perform bounded, reviewable transformation work. Depending on the implementation, AI may:

- parse, segment, normalize, or index authorized source material;
- extract claims, examples, mechanisms, qualifications, and counterexamples;
- propose categories, themes, mappings, or alternative organizations;
- compare sources and surface possible agreement, conflict, or missing evidence;
- translate or restate content while retaining source connections;
- draft summaries, syntheses, questions and answers, recommendations, or procedures;
- generate provenance links, uncertainty flags, and candidate review samples;
- propagate approved corrections across dependent artifacts.

AI outputs remain provisional until the relevant human judgment checkpoint is completed. AI must not:

- redefine the workflow purpose without human authorization;
- treat accessible or highly ranked sources as automatically sufficient;
- conceal source omissions or failed transformations;
- resolve material normative disagreement as a technical operation;
- convert descriptive material into authorized action without human judgment;
- close an escalation concerning expertise, ethics, safety, or evidence sufficiency;
- authorize publication, operational use, or another consequential handoff;
- present derived artifacts as independent corroborating evidence.

An implementation may narrow the AI role. It may not silently expand AI authority beyond this model.

## 7. Human judgment checkpoints

The abstract model requires eight checkpoints. Implementations may add checkpoints or divide them into smaller decisions.

| Checkpoint | Consequential judgment | Primary judgment class | Required human authority | Minimum evidence of exercise |
|---|---|---|---|---|
| JCP-01 Purpose and boundary | What question is being addressed, for whom, and with what consequences? | Contextual / procedural | Define, revise, or stop the inquiry | Human-accepted scope, alternatives or exclusions, and intended-use statement |
| JCP-02 Source constitution | Which sources count, what is missing, and which limitations are acceptable? | Epistemic / procedural | Include, exclude, defer, or seek additional material | Inclusion rationale, exclusion/access log, and changes to AI suggestions |
| JCP-03 Transformation design | Which operations, categories, tradeoffs, and outputs are permissible? | Epistemic / normative | Approve, revise, or prohibit a transformation | Approved plan and rationale for key fidelity–utility choices |
| JCP-04 Interpretive structure | Do classifications, themes, translations, and groupings preserve meaning and difference? | Epistemic / contextual | Split, merge, relabel, restore context, or reject | Recorded corrections, examined boundary cases, and preserved alternatives |
| JCP-05 Claim support | Is each material derived claim supported, properly attributed, and appropriately qualified? | Epistemic | Accept, correct, restrict, or reject claims | Source inspection, claim dispositions, error record, and unresolved uncertainty |
| JCP-06 Consequential use | Does evidence justify recommendation, proceduralization, or another action-oriented artifact? | Normative / contextual / accountable | Authorize, limit, escalate, or abstain | Item-level rationale, conditions, prohibited uses, and named decision holder |
| JCP-07 Release and handoff | Which artifacts may be used, by whom, and under what restrictions? | Accountable / normative | Release, return, restrict, or reject | Versioned release decision, residual risk, dissent, and correction route |
| JCP-08 Continued validity | Do errors, new evidence, scope change, or system drift require correction or withdrawal? | Epistemic / accountable | Correct, re-review, suspend, withdraw, or retire | Incident and version record showing resulting action |

The checkpoint sequence does not require that every output be manually re-created. It requires evidence that people can understand the material decision, inspect relevant evidence, act independently of the AI recommendation, and alter consequences.

Approval without evidence of awareness, information access, competence, time, authority, independence, traceability, and feedback is classified as formal participation, not demonstrated judgment retention.

## 8. Provenance and traceability mechanism

### Provenance chain

Every material output claim should connect the following entities:

`source artifact → transformation operation → intermediate representation → derived claim → human judgment → released artifact → downstream revision or use restriction`

The minimum provenance record contains:

- stable source and artifact identifiers;
- source version, date, creator, and access conditions;
- transformation purpose and operation type;
- AI system identity, material configuration, and access date;
- instructions, constraints, selection rules, and material omissions;
- claims added, removed, combined, translated, inferred, or reweighted;
- uncertainty, disagreement, and alternative interpretations;
- human reviewer, judgment disposition, rationale, and review evidence;
- output status, permitted uses, restrictions, and dependencies;
- corrections, superseding versions, withdrawal status, and affected downstream artifacts.

### Transformation-distance labeling

Implementations should distinguish at least these levels:

| Level | Transformation relationship | Typical review concern |
|---|---|---|
| T0 | Direct source reference or minimal representation | Attribution, completeness, and access |
| T1 | Extraction, normalization, or translation | Selection, wording, and lost qualification |
| T2 | Classification, reorganization, or summarization | Category imposition, context collapse, and salience |
| T3 | Cross-source synthesis or inference | Unsupported connection, false consensus, and confidence inflation |
| T4 | Recommendation, decision support, or proceduralization | Normative authority, applicability, harm, and accountability |

The levels describe transformation distance, not quality. A T1 artifact can be wrong, and a carefully governed T4 artifact can be justified. Higher distance ordinarily requires stronger review and provenance.

### Traceability tests

A research-ready implementation must enable an authorized reviewer to:

1. trace a material output claim to its source evidence;
2. identify every material transformation between the source and claim;
3. distinguish source content from AI-generated connective or interpretive content;
4. locate uncertainty, disagreement, exclusions, and missing information;
5. identify the human who accepted, restricted, or rejected the claim;
6. determine which downstream artifacts depend on a corrected or withdrawn claim;
7. submit a contestation and observe its disposition.

When legal, ethical, or privacy constraints prevent source disclosure, the workflow must state the restriction and resulting limit on reproducibility. Metadata or an access procedure is not equivalent to open evidence.

## 9. Evaluation approach

Evaluation examines the workflow, not only its final artifact. It should combine process, output, human-capability, and stakeholder evidence.

### Evaluation dimensions

| Dimension | Core question | Candidate evidence |
|---|---|---|
| Fidelity | Does the derived representation preserve what the source supports? | Source-to-claim audit, misattribution and contradiction analysis |
| Coverage | Are material arguments, qualifications, counterexamples, and boundaries retained? | Human-reviewed source inventory and omission analysis |
| Provenance | Can claims, transformations, and decisions be reconstructed? | Trace tasks, link accuracy, version and dependency audit |
| Uncertainty and disagreement | Are unknowns and incompatible positions visible and appropriately expressed? | Conflict inventory, calibration assessment, reviewer interpretation |
| Interpretive diversity | Does the workflow preserve legitimate alternative readings? | Alternative-interpretation comparison and affected-stakeholder review |
| Actionability and restraint | Are action-oriented outputs useful without exceeding evidence or authority? | Item-level support review, abstention quality, misuse scenarios |
| Human judgment retention | Can people explain, challenge, alter, defer, and reject consequential transformations? | Observed review, rationales, overrides, error probes, HJRF assessment |
| Workload and usability | Can substantive review occur under realistic constraints? | Review time, attention, accessibility, workload distribution, failure points |
| Human capability | Does repeated use preserve or change unaided understanding and transformation skill? | Baseline and longitudinal unaided tasks, recovery after AI withdrawal |
| Stakeholder consequences | Who benefits, who bears error, and who can contest use? | Incident records, subgroup analysis, interviews, stakeholder-defined outcomes |

### Evaluation design requirements

- Define constructs, units of analysis, measures, and interpretation rules before confirmatory study.
- Compare against a credible alternative workflow, not an assumed absence of assistance.
- Include routine, ambiguous, conflicting, incomplete, and non-routine cases.
- Separate source quality from transformation quality.
- Record model, source, workflow, reviewer, and organizational changes.
- Examine distributions, disagreement, and adverse outcomes rather than averages alone.
- Search for disconfirming evidence and alternative explanations.
- Use longitudinal evidence before claiming oversight degradation or skill change.
- Report outputs that were rejected, deferred, restricted, or withdrawn.

No universal composite score or certification threshold is defined by the abstract model. Implementations must justify context-specific measures and preserve disaggregated results.

## 10. Relationship with HJRF and HODP risk mitigation

### Relationship with HJRF

The Knowledge Transformation Workflow operationalizes the Human Judgment Retention Framework by assigning consequential judgments to named checkpoints and requiring evidence that those judgments can change outcomes.

| HJRF condition | Operational requirement in this workflow |
|---|---|
| Awareness | Consequential transformations and their downstream effects are identified before approval |
| Information access | Reviewers can inspect sources, transformation history, uncertainty, alternatives, and system limits |
| Competence | Required domain, methodological, cultural, and AI-related capabilities are identified and available |
| Time and attention | Workload is bounded, review can be deferred, and substantive inspection is feasible |
| Authority | Humans can revise, reject, abstain, escalate, restrict, withdraw, and stop the workflow |
| Independence | Independent assessment is possible before exposure to AI recommendations where consequence warrants it |
| Traceability | Claims connect to sources, transformations, reviewers, decisions, and versions |
| Feedback | Errors and downstream consequences reach responsible people and change later artifacts or decisions |

HJRF is not satisfied merely because the workflow reserves a formal approval step. An implementation must evaluate whether these conditions exist in practice and whether human interventions have substantive effect.

### Relationship with HODP risk mitigation

The workflow addresses HODP as a longitudinal risk: useful routine assistance can gradually compress review, shift expertise, normalize agreement, obscure system behavior, and diffuse responsibility.

| HODP risk | Workflow mitigation | Evidence that mitigation is functioning |
|---|---|---|
| Automation bias | Human-first assessment for selected consequential items; quality-varying review cases | Agreement responds to evidence quality; reviewers detect and correct plausible errors |
| Review compression | Bounded workload, risk-based review, protected time, and valid deferral | Review depth remains adequate during workload peaks; queues do not produce automatic approval |
| Cognitive offloading and skill atrophy | Periodic unaided practice and capability measurement | Stable or understood change in unaided performance and recovery ability |
| Approval normalization | Active-review evidence, reasoned dispositions, and monitoring of intervention patterns | Review includes explanations, corrections, abstentions, or justified confirmations rather than repetitive assent |
| Opacity accumulation | Versioned transformation and system records; traceability testing | Reviewers can reconstruct current and prior transformations after system changes |
| Responsibility diffusion | Named owners for every consequential judgment and final handoff | Participants give consistent accounts of responsibility and corrective action occurs promptly |
| Scope creep | Explicit use boundaries, change-triggered re-review, and downstream restrictions | Out-of-scope requests are detected, escalated, or refused |
| Control ritualization | Periodic evaluation of whether safeguards change detection and outcomes | Controls demonstrate effect under realistic and non-routine conditions, not completion alone |

These mitigations reduce vulnerability; they do not prove that degradation is absent. HODP claims require change-over-time evidence and examination of competing explanations such as task difficulty, source variation, training, staffing, or system updates.

## 11. Inheritance requirements for implementations

An implementation inherits this abstract workflow model by documenting:

1. its bounded domain, population, source types, intended uses, and excluded uses;
2. the concrete human and AI roles assigned at each lifecycle stage;
3. how JCP-01 through JCP-08 are instantiated, combined, or strengthened;
4. its transformation operations and transformation-distance labels;
5. the source, intermediate, output, provenance, review, and release artifacts it produces;
6. consequence-sensitive controls, escalation paths, correction procedures, and stopping conditions;
7. its evaluation questions, comparison logic, measures, and evidence-access constraints;
8. any departure from this model and the rationale, risk, and reviewer responsible for accepting it.

Implementations may omit an output type or AI operation that is irrelevant to their purpose. They may not omit source identity, human decision ownership, material transformation records, uncertainty handling, release authority, or correction pathways without declaring that the implementation does not conform to this model.

This inheritance model preserves a common research object across domains while allowing implementation details to remain situated. Similar terminology does not establish equivalence: each implementation must show how the abstract requirements operate in practice.
