# Workflow Orchestration Layer

## Document status

- **Framework role:** supporting architecture within HCAW
- **Maturity:** proposed
- **Scope:** coordination of long-running human–AI workflow instances
- **Non-claim:** this layer is not an independent workflow model and does not define a new class of substantive work

The Workflow Orchestration Layer supports continuity, artifact coordination, feedback, correction, and repeated human judgment across workflows that extend over time. It surrounds an instantiated workflow model without replacing that model's purpose, lifecycle, roles, judgments, or evaluation requirements.

## 1. Definition

The **Workflow Orchestration Layer** is a supporting record-and-coordination architecture that maintains the state of a human–AI workflow across sessions, stages, artifacts, participants, and revisions.

Its function is to ensure that people can recover what has happened, understand what is current, locate unresolved questions, exercise the next required judgment, and trace how feedback or corrections changed the workflow.

The layer may:

- preserve workflow state and context;
- relate sources, intermediate artifacts, outputs, and decisions;
- expose pending Human Judgment Checkpoints;
- carry feedback into later work;
- coordinate correction and re-review;
- maintain version and dependency history;
- support pause, resumption, handoff, and retirement.

The layer does **not**:

- define the substantive purpose of a workflow;
- transform evidence as an independent workflow activity;
- decide whether a claim, interpretation, recommendation, or artifact is acceptable;
- convert progress state into authorization;
- certify that human judgment was meaningful;
- release an artifact or close an escalation without the human authority specified by the underlying workflow.

Orchestration state is a representation of the workflow, not the workflow itself. If the state record conflicts with authoritative artifacts or human decisions, the discrepancy must be surfaced and resolved rather than silently normalized.

## 2. Research motivation

Many human–AI workflows do not finish in one interaction. They may span days or months, involve several people, produce related artifacts, revisit earlier decisions, and continue after the AI system, organizational context, or intended use has changed.

Without explicit orchestration, long-running workflows are vulnerable to:

- loss of scope, rationale, uncertainty, or prior decisions between sessions;
- use of obsolete or incompatible artifact versions;
- repeated requests for feedback that has already been given;
- feedback being summarized inaccurately or applied inconsistently;
- corrections reaching one artifact but not its dependents;
- unclear ownership when participants or systems change;
- approvals becoming habitual continuation signals;
- progress metrics displacing substantive review;
- final outputs appearing coherent while their development history is not reconstructable.

The research problem is therefore two-sided. Orchestration can improve continuity and make human intervention more feasible, but it can also create momentum, obscure uncertainty behind a clean status display, and turn repeated judgment into routinized approval. HCAW treats orchestration as an object of human-centered evaluation rather than neutral infrastructure.

Research should ask:

1. Does persistent state improve people's ability to recover context and exercise informed judgment?
2. Are artifact relationships and corrections represented accurately across time?
3. Do repeated checkpoints create meaningful opportunities for intervention or approval fatigue?
4. Does orchestration preserve human ownership, or does the state representation become the de facto authority?
5. Which records are necessary for traceability without creating disproportionate privacy, surveillance, or cognitive burdens?

## 3. Relationship with HCAW

The Workflow Orchestration Layer occupies the **supporting architecture** layer of HCAW. It is subordinate to, and parameterized by, one or more workflow models.

```text
HCAW analytical foundations
          ↓
Instantiated workflow model
  ├── purpose and boundary
  ├── human and AI roles
  ├── lifecycle and artifacts
  ├── Human Judgment Checkpoints
  └── controls and evaluation
          ↕
Workflow Orchestration Layer
  ├── state and context continuity
  ├── artifact and dependency records
  ├── checkpoint scheduling and status
  ├── feedback and correction history
  └── version, handoff, and retirement records
```

The underlying workflow model determines **what work is being done and who has authority**. The orchestration layer determines **how the current state and history of that work remain visible and coordinated**.

### Architectural invariants

An HCAW-conformant orchestration arrangement must preserve these invariants:

1. **Model precedence:** workflow-model definitions and decision rights take precedence over orchestration convenience.
2. **Human authority:** only an authorized human can satisfy a consequential checkpoint, approve a change in purpose, authorize release, or accept residual risk.
3. **Artifact identity:** every referenced artifact has a stable identity, version, status, and relationship to authoritative sources or prior artifacts.
4. **Visible uncertainty:** unresolved questions, dissent, missing evidence, and failed operations remain visible across sessions.
5. **Reversible progression:** work can return to an earlier stage when evidence, feedback, or scope changes.
6. **Non-destructive history:** superseded states and material decisions remain reconstructable subject to lawful retention and privacy limits.
7. **Explicit composition:** when orchestration coordinates more than one workflow model, handoffs and decision-right changes are declared rather than inferred.

The orchestration layer may support one workflow instance, repeated instances of the same model, or an explicitly composed sequence of different workflow models. Composition does not merge their human judgment checkpoints or transfer authority automatically.

## 4. Relationship with HJRF

The orchestration layer supports the Human Judgment Retention Framework by preserving the conditions and evidence people need to exercise judgment over time. It cannot itself prove that judgment has been retained.

| HJRF condition | Orchestration support | Failure to avoid |
|---|---|---|
| Awareness | Surface the current decision, its consequence, dependencies, and prior disposition | Showing only task progress or a generic approval request |
| Information access | Reconstitute relevant sources, artifacts, uncertainty, alternatives, and change history | Presenting a compressed status summary without accessible evidence |
| Competence | Maintain role assignments, expertise requirements, and escalation destinations | Routing a checkpoint to whoever is available rather than qualified |
| Time and attention | Track review load, support deferral, and preserve a safe resumption point | Treating delay as failure or auto-advancing under deadline pressure |
| Authority | Expose revise, reject, pause, escalate, reopen, and withdraw actions | Offering approval as the easiest or only practical action |
| Independence | Preserve human-first assessments and distinguish them from later AI-influenced judgments | Rewriting prior human reasoning after showing an AI recommendation |
| Traceability | Link human dispositions to evidence, artifacts, versions, and downstream consequences | Logging a status change without its decision basis |
| Feedback | Record feedback verbatim where appropriate, its interpretation, disposition, and verified effect | Marking feedback “handled” without showing what changed |

Repeated judgment opportunities are meaningful only when the person can recover context, inspect material evidence, understand what changed, and affect the workflow. A sequence of approvals can indicate retained authority, careful confirmation, review fatigue, or automation bias. Orchestration must preserve evidence that allows evaluation to distinguish among those interpretations.

The layer should never infer checkpoint satisfaction from elapsed time, file creation, model completion, lack of response, progress percentage, or a prior approval of a different artifact version.

## 5. Relationship with HODP risk mitigation

Orchestration is particularly relevant to HODP because degradation can emerge gradually across repeated cycles even when every cycle contains a formal human review.

| HODP risk | How orchestration can worsen it | Required mitigation | Evidence to examine |
|---|---|---|---|
| Approval normalization | Repeated identical prompts turn judgment into a continuation habit | Decision-specific checkpoint summaries, variable evidence review, and valid reject/defer paths | Response patterns, rationale quality, interventions, and sensitivity to case difficulty |
| Review compression | Growing queues and progress targets shorten substantive inspection | Workload visibility, protected review states, capacity limits, and no automatic advancement | Review time distribution, deferred items, evidence access, and error detection |
| Cognitive offloading | The state summary replaces human memory and understanding of the work | Periodic context reconstruction, explanation tasks, and access to authoritative artifacts | Human ability to explain current scope, evidence, uncertainty, and next decision |
| Skill atrophy | AI increasingly plans, prioritizes, and diagnoses workflow problems | Human-led replanning and periodic unaided coordination or review tasks | Longitudinal unaided performance and recovery after AI withdrawal |
| Opacity accumulation | Successive summaries hide earlier transformations and exceptions | Immutable event history, version lineage, and drill-down from status to evidence | Successful historical reconstruction and detection of stale summaries |
| Responsibility diffusion | System status appears to own progression and completion | Named owners for every checkpoint, correction, handoff, and release | Consistency of responsibility accounts and corrective response |
| Scope creep | Later sessions inherit and expand goals without renewed authorization | Versioned scope, explicit change requests, and re-opening of affected checkpoints | Detected scope changes, re-authorization, and refused out-of-scope work |
| Proxy-goal substitution | Completion percentage, word count, or velocity becomes the objective | Separate administrative progress from epistemic and human-centered quality status | Decisions that pause or reverse progress for substantive reasons |
| Control ritualization | Logs and checkpoints are completed without changing behavior | Periodic tests of whether controls improve detection, correction, and stopping | Counterfactual or longitudinal control-effect evidence |

Mitigation controls must be evaluated under realistic workload and non-routine conditions. A complete log, stable approval rate, or absence of recorded incidents is not evidence that oversight remains effective.

## 6. Human responsibilities

Human responsibility remains anchored in the underlying workflow model. The orchestration layer adds responsibilities for maintaining an accurate, usable, and ethically governed coordination record.

### Workflow owner

The workflow owner must:

- authorize the initial workflow instance and its governing model/version;
- assign human and AI roles and resolve responsibility gaps;
- approve scope changes and composition with other workflows;
- define which records are authoritative and which are summaries;
- ensure checkpoint owners have time, competence, information, and practical authority;
- decide pause, resumption, release, withdrawal, and retirement;
- review whether orchestration incentives are distorting substantive goals.

### Checkpoint decision holder

Each decision holder must:

- inspect the relevant evidence and state changes rather than rely on status alone;
- record a disposition and sufficient rationale for consequential decisions;
- correct the orchestration record when it misrepresents their judgment;
- distinguish confirmation from independent assessment;
- defer or escalate when context, competence, evidence, or time is inadequate;
- identify which downstream artifacts or decisions must be revisited after a change.

### Artifact steward or operator

The artifact steward must:

- maintain stable identifiers, version relationships, access controls, and retention rules;
- verify that orchestration summaries point to current authoritative artifacts;
- preserve material corrections and superseded states without silent overwrite;
- resolve broken links, conflicting versions, and incomplete dependency records;
- protect personal, confidential, proprietary, and security-sensitive information.

### Independent evaluator

Where research claims are made, an evaluator should assess continuity accuracy, checkpoint effectiveness, correction propagation, workload, human capability, and degradation indicators. The evaluator must not infer meaningful oversight solely from the records produced by the orchestration mechanism.

## 7. AI responsibilities

Within orchestration, AI may perform bounded administrative and analytic support:

- assemble a current state view from authorized records;
- identify unresolved questions, pending checkpoints, dependencies, and stale artifacts;
- link sources, intermediate artifacts, outputs, feedback, decisions, and versions;
- summarize prior work while preserving links to authoritative records;
- compare versions and identify material differences or inconsistent terminology;
- carry recorded feedback into a proposed revision plan;
- identify artifacts potentially affected by a correction or scope change;
- propose next actions based on the governing workflow model;
- remind participants of unresolved risks, restrictions, or required reviews;
- prepare handoff packages for human inspection.

AI orchestration outputs are advisory or administrative. AI must not:

- mark a consequential checkpoint accepted without an authorized human disposition;
- infer consent, approval, or completion from silence or elapsed time;
- overwrite, paraphrase away, or merge material human dissent;
- change scope, priority, ownership, or release conditions without authorization;
- treat an AI-generated summary as more authoritative than its linked records;
- close feedback because a revision was generated rather than verified;
- declare a correction complete before dependent artifacts are checked;
- resolve a responsibility conflict or high-stakes escalation;
- use private workflow history beyond its authorized purpose.

When AI detects inconsistent or missing state, its correct action is to surface the conflict and request a human disposition—not to manufacture a coherent history.

## 8. Orchestration mechanisms

### 8.1 Workflow instance manifest

Each orchestrated instance requires a stable manifest containing:

- workflow instance ID and governing workflow model/version;
- purpose, scope, intended use, exclusions, and current lifecycle stage;
- participant roles, decision rights, and escalation destinations;
- source, artifact, checkpoint, feedback, and risk registers;
- current authoritative versions and superseded versions;
- open questions, unresolved dissent, restrictions, and stopping conditions;
- next proposed action and the human authority required before it occurs.

The manifest is an index and state representation. It should link to authoritative evidence rather than duplicate or silently replace it.

### 8.2 Artifact relationship graph

The layer maintains typed relationships among artifacts, including:

- `derived-from`;
- `transforms`;
- `supports` or `contradicts`;
- `reviewed-by`;
- `approved-for-use-by`;
- `supersedes`;
- `corrects`;
- `depends-on`;
- `restricted-by`;
- `generated-during`.

Relationships should be directional and version-specific. Visual display is optional; reconstructable dependency information is required.

### 8.3 Checkpoint gate register

For every Human Judgment Checkpoint inherited from a workflow model, record:

- checkpoint ID, decision, consequence, and responsible human role;
- evidence and artifact versions presented;
- AI recommendation or influence, if any;
- status: `not-ready`, `ready-for-review`, `deferred`, `escalated`, `accepted`, `rejected`, `reopened`, or `superseded`;
- human disposition, rationale, conditions, and timestamp;
- downstream transitions enabled or prohibited by that disposition.

Administrative readiness is not acceptance. Only the named human decision holder can move a consequential checkpoint to `accepted` or `rejected`.

### 8.4 Feedback loop

Feedback passes through a visible cycle:

`feedback received → source and scope identified → interpretation confirmed → change proposed → human disposition → artifact revised → effect verified → feedback closed or reopened`

Record the original feedback where privacy and safety permit, any AI-generated interpretation, the human-confirmed meaning, the affected artifacts, the action taken, and verification that the change addressed the feedback. Unresolved or rejected feedback remains visible with rationale.

### 8.5 Correction cycle

A material error, new evidence, changed scope, or successful contestation triggers:

1. suspension or warning for affected artifacts where consequence warrants it;
2. identification of the originating source, transformation, or decision;
3. dependency tracing across downstream artifacts and decisions;
4. human determination of correction scope;
5. versioned revision or withdrawal;
6. re-opening of affected checkpoints;
7. verification and notification to known downstream users where feasible;
8. update of the failure, control, or evaluation record.

A correction is incomplete while dependent artifacts remain unexamined.

### 8.6 Version and event history

Material state changes are recorded as append-only events or an equivalently reconstructable history. Each event identifies actor, time, prior state, new state, affected entities, rationale, and authority. Corrections create new versions; they do not silently rewrite the historical record.

Where retention conflicts with privacy, legal, ethical, or security obligations, the record should document deletion or restriction at the highest safe level of detail. Non-destructive history does not justify indefinite or excessive data retention.

### 8.7 Context reconstitution

At resumption or handoff, the layer presents a bounded context package containing:

- current purpose and scope;
- authoritative artifact versions;
- completed and pending checkpoints;
- material decisions and rationales;
- unresolved uncertainty, dissent, risks, and restrictions;
- feedback not yet verified;
- changes since the recipient's last review;
- the next decision and available actions.

The recipient must be able to drill down to underlying evidence. A concise summary is a navigation aid, not sufficient context for every judgment.

### 8.8 Pause, resume, handoff, and retirement

Pausing records why work stopped, what remains unsafe or incomplete, and what conditions permit resumption. Resumption requires checking for model, source, artifact, personnel, scope, and policy changes. Handoff records the sender, recipient, transferred authority, unresolved issues, and acknowledgement. Retirement identifies the final status, retained records, withdrawn artifacts, and ongoing correction obligations.

### 8.9 Drift and consistency checks

The layer may flag changes in terminology, purpose, output requirements, source set, role ownership, AI system, review behavior, or artifact relationships. A flag is not a determination of materiality. The appropriate human role decides whether to reopen scope, transformation, review, or release checkpoints.

### 8.10 Data governance

Orchestration records may contain user feedback, work habits, reviewer performance, unpublished artifacts, personal experience, and inferred preferences. Implementations must define purpose limitation, access, retention, deletion, participant visibility, correction rights, and permitted AI processing. State continuity must not become covert surveillance.

## 9. Evaluation considerations

Evaluation must examine both whether orchestration improves workflow continuity and whether it changes human authority, attention, capability, or accountability.

| Evaluation dimension | Core question | Candidate evidence |
|---|---|---|
| State accuracy | Does the current state representation match authoritative artifacts and decisions? | Record audit, discrepancy rate and severity, participant correction |
| Context recovery | Can participants accurately recover purpose, evidence, uncertainty, and next decisions after interruption? | Resumption tasks, explanation accuracy, time and failure points |
| Artifact integrity | Are dependencies, versions, restrictions, and supersession relationships complete and correct? | Lineage reconstruction and correction-impact tests |
| Feedback fidelity | Is feedback preserved, interpreted correctly, applied, and verified? | Feedback-to-change audit, participant confirmation, reopened items |
| Checkpoint effectiveness | Do checkpoints enable informed intervention rather than routine assent? | Evidence access, rationale, corrections, rejections, deferrals, escalations |
| Correction performance | Do detected errors reach all dependent artifacts and decision holders? | Correction latency, propagation completeness, notification records |
| Human authority | Can people pause, redirect, reopen, reject, withdraw, and change orchestration state? | Observed interventions and practical barriers |
| Workload and attention | Does orchestration reduce coordination burden without compressing substantive review? | Workload measures, queue behavior, review time, deferred decisions |
| Longitudinal oversight | Do review depth, error detection, source consultation, and independent capability change? | Baseline and repeated measures with competing explanations |
| Responsibility clarity | Can participants consistently identify who owns each decision and correction? | Role interviews, incident response, record consistency |
| Privacy and power | Who can observe, infer from, change, or delete orchestration records? | Access audit, participant reports, governance review |

### Study design

Where feasible, compare an orchestrated condition with a credible alternative such as the same workflow using manual coordination or a less structured state mechanism. Evaluation should include interruptions, role handoffs, conflicting feedback, correction propagation, scope changes, workload peaks, stale artifacts, and non-routine failures.

Longitudinal claims require repeated observation. Researchers should distinguish orchestration effects from changes in task difficulty, participants, source material, AI system, training, incentives, and organizational policy.

### Interpretation cautions

- Fewer coordination errors may coexist with weaker independent understanding.
- Faster resumption may reflect useful context support or superficial reliance on a summary.
- More recorded feedback may indicate participation, burden, conflict, or ineffective initial alignment.
- A low correction rate may reflect high quality, weak detection, suppressed reporting, or missing downstream evidence.
- Frequent checkpoint acceptance may reflect agreement or approval normalization.
- Complete logs measure documentation, not legitimacy or meaningful oversight.

No single orchestration score should substitute for the disaggregated evidence.

## 10. Relationship with `guide-plus` as a future implementation example

The existing `guide-plus` asset is a candidate future implementation example of the Workflow Orchestration Layer. It is not itself the abstract architecture and is not currently documented as an HCAW implementation.

Its relevant existing mechanisms include:

- a persistent project state file;
- project scope and output definition;
- outline and progress tracking;
- source-use records;
- style continuity anchors;
- round-by-round plans;
- user feedback history;
- reversible chapter status;
- explicit commands to continue, report status, adjust, or polish.

These mechanisms make `guide-plus` useful for studying continuity and repeated human intervention. They also expose HODP-relevant risks: progress and word count can become proxy goals, repeated confirmation can become routine, style continuity can be mistaken for substantive coherence, and the state file can acquire authority beyond the underlying evidence.

Before it can become an implementation artifact, a future specification should determine how `guide-plus`:

1. declares the workflow model or models it orchestrates;
2. distinguishes administrative progress from substantive checkpoint status;
3. assigns named human authority for evidence, revision, release, and completion;
4. links state summaries to authoritative artifacts and versions;
5. preserves feedback meaning, dissent, and verification of changes;
6. propagates corrections across dependent chapters or artifacts;
7. supports pause, handoff, withdrawal, and final human acceptance;
8. protects personal experience, writing samples, feedback, and behavioral records;
9. generates evidence suitable for HJRF and HODP evaluation.

This future work would instantiate the architecture in a bounded setting. It must not turn orchestration into a third independent core workflow model.
