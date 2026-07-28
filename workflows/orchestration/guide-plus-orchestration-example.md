---
artifact_type: orchestration-implementation-example
orchestration_id: ORCH-001
inherits: docs/architecture/workflow-orchestration-layer.md
implementation_example: guide-plus
coordinates_workflow: WF-HEE-001
title: "Workflow Orchestration Layer: Guide Plus Example"
version: "0.1"
status: proposed
date: 2026-07-27
authors:
  - "Project contributors"
---

# Workflow Orchestration Layer — Guide Plus Example

> This document specifies `guide-plus` as a proposed implementation example of the [Workflow Orchestration Layer](../../docs/architecture/workflow-orchestration-layer.md). It is not a core workflow model, does not define a new substantive workflow, and does not replace the decision rights or evaluation requirements of the workflow it coordinates.

## 1. Implementation purpose

Guide Plus supports a long-running, multi-session instance of the [Personal Guide Writer workflow](../human-expertise-expression/personal-guide-writer-workflow.md). It maintains sufficient state and history for a contributor and collaborating roles to resume work, understand current artifacts, locate pending Human Judgment Checkpoints, apply feedback, propagate corrections, and determine whether a guide remains authorized and endorsed.

The implementation adapts the practical `guide-plus` asset's existing strengths—persistent project state, outline and progress tracking, style continuity, source records, round planning, and feedback history—into an HCAW-conformant orchestration record.

Its purpose is coordination, not authorship or substantive transformation. The underlying Personal Guide Writer workflow determines:

- what expertise is elicited and represented;
- which AI transformations are permitted;
- who decides meaning, claim boundaries, voice, authorship, and release;
- what evidence is required at JCP-HEE-01 through JCP-HEE-09;
- when an artifact must be corrected, restricted, withdrawn, or retired.

Guide Plus may surface, schedule, and record those decisions. It may not make them.

## 2. Bounded context

### Intended setting

This example is bounded to:

- one identified Personal Guide Writer workflow instance;
- one primary expertise contributor;
- a long-form guide developed across multiple sessions or writing rounds;
- a finite, human-approved scope and intended audience;
- versioned local or access-controlled project records;
- staged drafting and review rather than autonomous publication;
- human roles capable of completing the inherited checkpoints.

The implementation may coordinate an editor, facilitator, domain reviewer, affected-stakeholder reviewer, release authority, and evaluator. It must identify their distinct decision rights.

### Out of scope

This example does not cover:

- orchestration of an unspecified or newly invented workflow model;
- automatic satisfaction of checkpoints from task completion or inactivity;
- autonomous publication, distribution, or operational action;
- multi-workflow pipelines unless each handoff and authority transition is separately specified;
- large-scale team or enterprise workflow management without additional identity, access, conflict, and governance controls;
- covert monitoring of contributor productivity, writing behavior, or review performance;
- indefinite retention or unrelated reuse of personal experience, writing samples, feedback, or interaction records;
- replacement of the contributor's memory, reasoning, or whole-artifact review with an AI state summary.

### Research objective

The research objective is to determine whether structured orchestration improves continuity, correction, and repeated human intervention in long-running expertise-expression work without creating approval normalization, review compression, state-file authority, skill offloading, or responsibility diffusion.

## 3. Relationship with HCAW

Guide Plus occupies the **supporting architecture** layer of HCAW:

```text
Human Expertise Expression Workflow (abstract model)
                       ↓
Personal Guide Writer (workflow implementation)
                       ↕
Guide Plus (orchestration implementation example)
```

The vertical relationship between the abstract model and Personal Guide Writer is inheritance. The relationship between Personal Guide Writer and Guide Plus is coordination.

Guide Plus inherits no authority from the artifacts it tracks. Its state representation is subordinate to:

1. the governing workflow model and implementation version;
2. authoritative source and expertise records;
3. version-specific human checkpoint dispositions;
4. applicable governance, ethics, privacy, and release decisions.

When orchestration state conflicts with an authoritative artifact or human disposition, Guide Plus must expose the inconsistency and block affected progression until the responsible human resolves it.

## 4. Human roles and responsibilities

| Role ID | Orchestration role | Responsibilities | Authority retained | Must not be inferred from activity |
|---|---|---|---|---|
| ROLE-ORCH-01 | Expertise contributor | Reviews state concerning their expertise, supplies feedback, completes assigned JCP-HEE decisions, and controls attributed endorsement | Meaning, voice, attribution, participation, and withdrawal as defined by Personal Guide Writer | Continued participation is not blanket approval |
| ROLE-ORCH-02 | Workflow owner / orchestration steward | Creates the instance, assigns roles, maintains governance, confirms model/version, and resolves administrative conflicts | Pause, resume, rescope, role assignment, and orchestration retirement subject to contributor rights | Editing state does not authorize substantive claims |
| ROLE-ORCH-03 | Artifact steward | Maintains identifiers, versions, relationships, access controls, and correction dependencies | May repair administrative records and access; cannot change contributor meaning | File ownership is not authorship or release authority |
| ROLE-ORCH-04 | Domain reviewer | Completes assigned JCP-HEE-06 review and re-review after relevant corrections | May qualify, reject, restrict, or escalate consequential claims | Lack of comment is not validation |
| ROLE-ORCH-05 | Release authority | Completes JCP-HEE-08 for an exact artifact version | May release, restrict, return, or reject | Completion percentage is not release approval |
| ROLE-ORCH-06 | Independent evaluator | Assesses state accuracy, checkpoint effectiveness, feedback fidelity, HJRF, and HODP evidence | Interprets research evidence, not guide content or release | Log completeness is not effective oversight |

One person may hold multiple roles, but the manifest must show the combination and resulting independence limitation. The orchestration layer must never route a checkpoint to an unqualified person merely because they are available.

### Human responsibilities

Humans must:

- verify that the project manifest accurately represents current purpose, scope, roles, and authoritative artifacts;
- inspect evidence beneath state summaries before making consequential decisions;
- record checkpoint dispositions, rationale, conditions, and unresolved dissent;
- correct summaries that misstate feedback, expertise, or prior decisions;
- decide whether a change requires re-opening earlier checkpoints;
- maintain manageable review scope and defer when capacity is inadequate;
- authorize resumption after interruption or material change;
- determine correction, withdrawal, downstream notification, and retirement;
- review whether progress metrics or orchestration convenience are distorting the guide's human-centered purpose.

## 5. AI roles and capability boundaries

### Permitted orchestration roles

Guide Plus may use AI to:

- assemble a current state view from authorized records;
- identify the governing workflow stage and pending checkpoint requirements;
- summarize completed work with links to authoritative artifacts;
- compare artifact versions and surface material differences;
- map chapters, expertise units, claims, sources, feedback, and decisions;
- identify missing, stale, conflicting, or superseded records;
- prepare a bounded plan for the next session or review round;
- carry confirmed feedback into proposed revisions;
- locate downstream artifacts potentially affected by a correction;
- report administrative progress separately from substantive review status;
- prepare handoff, pause, resumption, correction, release-review, or retirement packages.

### AI capability boundaries

AI orchestration must not:

- create a new guide purpose, audience, claim, or authorship position as an administrative update;
- mark JCP-HEE-01 through JCP-HEE-09 accepted or rejected without the named human's version-specific disposition;
- infer approval, consent, endorsement, or completion from silence, inactivity, a file's existence, or a progress percentage;
- overwrite material feedback, dissent, corrections, or superseded decisions;
- treat a state summary, style anchor, outline, or “next action” as more authoritative than linked evidence;
- decide that an artifact is ready for release because all chapters are drafted;
- close feedback because text was revised rather than because the human verified its effect;
- declare a correction complete before dependent artifacts and checkpoints are examined;
- resume after material scope, model, source, role, or policy change without human review;
- reuse workflow history outside the authorized purpose;
- optimize for word count, velocity, or completion at the expense of expertise sufficiency, review quality, or human authority.

If the records do not support a coherent state, the AI must present the conflict and identify the human decision required. It must not reconstruct missing history as fact.

## 6. Orchestration mechanisms

### 6.1 State continuity

Each project has one orchestration manifest identified as `ORCH-001-INSTANCE-<ID>` or an equivalent stable identifier. The manifest records:

| State area | Required content |
|---|---|
| Governing specification | Personal Guide Writer workflow ID and version; orchestration-example version |
| Project definition | Human-approved purpose, audience, scope, format, intended scale, exclusions, and authorized use |
| Human roles | Contributor, workflow owner, reviewers, artifact steward, release authority, and evaluator |
| Lifecycle state | Current H0–H7 stage and the evidence supporting that representation |
| Checkpoint state | JCP-HEE-01 through JCP-HEE-09 readiness and human dispositions |
| Artifact state | Stable IDs, current authoritative versions, status, owners, and access restrictions |
| Source state | Expertise records, external sources, writing samples, permissions, and use restrictions |
| Feedback state | Received, interpreted, awaiting confirmation, planned, applied, verified, rejected, or reopened |
| Risk state | Open uncertainties, dissent, privacy issues, workload constraints, incidents, and stopping conditions |
| Session state | Previous session outcome, changes since last review, next proposed action, and required human authority |

The manifest is an index. It does not replace the full expertise, source, review, or release artifacts. Each summary must link to the record from which it was derived.

#### Context reconstitution

At each new session, Guide Plus prepares a bounded context package:

1. current human-approved purpose and scope;
2. governing workflow and orchestration versions;
3. authoritative artifact versions;
4. completed, pending, deferred, escalated, reopened, and superseded checkpoints;
5. material human decisions and unresolved dissent;
6. unverified feedback and incomplete corrections;
7. relevant source, model, role, or policy changes;
8. the next proposed action and the human authority required.

The responsible human confirms or corrects material state before work continues. A summary may speed navigation; it is not sufficient evidence for a substantive checkpoint by itself.

### 6.2 Artifact dependency tracking

Guide Plus maintains a version-specific dependency graph rather than a flat file list.

```text
Participation and scope record
        ├── Expertise profile and boundaries
        ├── Elicitation record
        │       └── Expertise-unit register
        ├── External-source register
        └── Structure decision
                ├── Chapter drafts
                │       ├── Claim and authorship matrix
                │       └── Human review records
                └── Complete guide candidate
                        ├── Release record
                        └── Continued-endorsement record
```

Permitted relationship types include:

- `derived-from`;
- `contains`;
- `supports` or `contradicts`;
- `uses-source`;
- `represents-expertise-unit`;
- `reviewed-at-checkpoint`;
- `revised-in-response-to`;
- `approved-for-use-by`;
- `supersedes`;
- `corrects`;
- `depends-on`;
- `restricted-by`;
- `withdrawn-with`.

Every chapter and material claim must identify the expertise units, external sources, and prior decisions it depends on. When a source, expertise unit, or claim changes, Guide Plus identifies candidate dependents for human review. Identification is advisory; the artifact steward or relevant checkpoint holder determines actual impact.

### 6.3 Human Judgment Checkpoint coordination

| Checkpoint | Orchestration trigger | State presented to the human | Human action required before progression |
|---|---|---|---|
| JCP-HEE-01 Participation and purpose | Project initialization or material purpose/use change | Proposed scope, audience, exclusions, data use, withdrawal path, and alternatives | Contributor and workflow owner accept, revise, decline, or pause |
| JCP-HEE-02 Expertise boundary | Initial expertise profile or changed domain/claim scope | Experience basis, period, setting, non-claims, contested standing, and review needs | Contributor confirms or narrows; reviewer escalation where needed |
| JCP-HEE-03 Elicitation direction | Before each elicitation round and after a material gap | Covered topics, proposed questions, declined areas, sensitive material, and remaining gaps | Contributor chooses, revises, withholds, or ends elicitation |
| JCP-HEE-04 Interpretation | Expertise units or patterns ready for review | Origin links, AI-proposed interpretation, alternatives, uncertainty, and prior feedback | Contributor confirms, corrects, rejects, splits, or leaves unresolved |
| JCP-HEE-05 Structure and emphasis | Alternative outlines ready or major outline change requested | Alternatives, expertise/source coverage, emphasis, omissions, and dependency effects | Contributor selects, revises, or rejects before full drafting proceeds |
| JCP-HEE-06 Claim and boundary | Section review, consequential claim, or correction | Claim type, origins, sources, counterexamples, uncertainty, transfer, and domain review | Contributor/reviewer accept, qualify, verify, restrict, omit, or abstain |
| JCP-HEE-07 Voice and authorship | Section authorship review or style-direction change | E0–E4 labels, first-person claims, AI transformations, alternatives, and attribution effects | Contributor adopts, rewrites, relabels, removes, or rejects |
| JCP-HEE-08 Release and use | Complete guide candidate ready for release review | Exact version, unresolved items, provenance, disclosure, audience, permissions, restrictions, and correction path | Contributor and release authority release, restrict, return, defer, or reject |
| JCP-HEE-09 Continued endorsement | Feedback, correction, new experience, source change, scope drift, or review date | Affected claims/artifacts, prior endorsement, downstream use, and revision options | Contributor and steward reaffirm, correct, supersede, restrict, withdraw, or retire |

Guide Plus may mark a checkpoint `ready-for-review` when the underlying workflow's evidence requirements appear complete. Only the named human may set a consequential disposition. An accepted checkpoint is version-specific and is reopened when its evidence or dependent artifact materially changes.

### 6.4 Feedback loop

Feedback follows this state sequence:

`received → scoped → interpretation awaiting confirmation → interpretation confirmed → change proposed → human disposition → revision applied → effect verified → closed or reopened`

For each feedback item, record:

- stable feedback ID, date, contributor, and applicable access restrictions;
- original wording or a protected reference;
- affected artifact, chapter, claim, structure, style, or workflow condition;
- AI-proposed interpretation clearly labeled as provisional;
- human-confirmed meaning and priority;
- checkpoint(s) to reopen;
- proposed and authorized action;
- resulting artifact versions;
- human verification of effect;
- closure, rejection, deferral, or reopening rationale.

The existing practical pattern of recording feedback and how it was handled becomes a traceable cycle. “Handled” is not a valid terminal state unless the contributor or responsible reviewer has verified the result.

### 6.5 Correction cycle

A material error, authorship dispute, privacy concern, changed experience, source correction, or successful contestation triggers:

1. flagging or suspension of affected artifacts where consequence warrants;
2. identification of the originating expertise unit, source, AI transformation, or decision;
3. dependency traversal across claims, chapters, full-guide versions, and derivatives;
4. human determination of correction and notification scope;
5. versioned revision, restriction, or withdrawal;
6. reopening of every materially affected JCP-HEE checkpoint;
7. verification that the correction reached dependent artifacts;
8. notification of known downstream users where feasible;
9. update to risk, control, and evaluation records.

The cycle remains open while a dependent artifact is unexamined. AI may propose affected dependencies but cannot declare the correction complete.

### 6.6 Version history

Guide Plus maintains an append-only event history or an equivalently reconstructable version record.

| Event field | Requirement |
|---|---|
| Event ID and time | Stable identifier and recorded time zone |
| Actor | Human role or AI system responsible for the operation |
| Event type | Create, revise, review, accept, reject, defer, escalate, reopen, supersede, restrict, withdraw, or retire |
| Prior and new state | Version-specific state before and after the event |
| Affected entities | Artifact, claim, checkpoint, feedback, role, source, or scope IDs |
| Authority | Human decision right or bounded AI administrative operation |
| Rationale and evidence | Linked human rationale, source, feedback, or system result |
| Dependency consequence | Downstream entities requiring review or notification |

Material history must not be silently overwritten. A polished final guide does not erase earlier drafts, rejected claims, dissent, or corrections when those records are necessary for research and accountability. Retention remains subject to privacy, legal, ethical, and contributor-withdrawal requirements.

### 6.7 Pause, resume, handoff, withdrawal, and retirement

#### Pause

A pause record includes:

- the person or rule initiating the pause;
- reason, unresolved risk, and affected artifacts;
- whether generation, review, access, or release is blocked;
- protected state required for safe resumption;
- conditions and human authority required to resume.

Valid reasons include contributor request, insufficient expertise, review overload, unresolved authorship, missing evidence, privacy concern, system change, or scope conflict. Delay is not treated as contributor consent.

#### Resume

Before resumption, Guide Plus checks for changes in:

- contributor intention and availability;
- purpose, audience, and permitted use;
- governing model and implementation versions;
- AI system and data-handling conditions;
- artifact and source versions;
- assigned roles and reviewer competence;
- unresolved feedback, corrections, dissent, and stopping conditions.

The workflow owner and any checkpoint holder affected by a material change must authorize the new state. Old approval does not transfer automatically.

#### Handoff

A handoff package identifies sender, recipient, transferred administrative responsibility, retained decision rights, current artifacts, open checkpoints, unresolved risks, feedback, and restrictions. The recipient acknowledges the package and corrects discrepancies before acting.

#### Withdrawal

Contributor withdrawal may concern participation, specific material, attribution, endorsement, or the entire artifact. Guide Plus traces affected expertise units, claims, chapters, versions, and known derivatives; blocks new release; records what can be deleted, restricted, corrected, or must remain in a protected audit record; and routes the decision to the responsible humans.

Withdrawal is not complete merely because the current draft was edited. Downstream propagation and any practical limits on recall must be documented.

#### Retirement

Retirement records the final artifact status, reason, retained or deleted records, unresolved obligations, correction contact, and whether any version remains authorized for use.

### 6.8 Longitudinal HJRF/HODP evaluation support

Guide Plus can generate process evidence across repeated rounds, including:

- checkpoint readiness and human dispositions by version;
- evidence accessed before decisions;
- corrections, rejections, deferrals, escalations, and reopened decisions;
- time and workload associated with review;
- contributor-led versus AI-proposed changes to scope, structure, claims, and voice;
- source consultation and provenance tracing behavior;
- feedback interpretation and correction latency;
- unaided explanation, planning, or revision assessments when a study includes them;
- changes in AI system, workflow version, source set, roles, and organizational context;
- incidents, withdrawals, and downstream notification.

These records support evaluation; they are not self-interpreting. For example, fewer corrections may indicate better fidelity, weaker detection, review fatigue, or reluctance to disagree. The evaluator must triangulate logs with observations, artifact audits, interviews, and outcome evidence.

## 7. Governance controls

| Control ID | Governance risk | Control | Owner | Evidence / response |
|---|---|---|---|---|
| CTL-ORCH-01 | Orchestration state becomes authoritative | Every summary links to an authoritative artifact/version; conflicts block progression | Artifact steward | State-to-artifact audit and discrepancy resolution |
| CTL-ORCH-02 | Administrative progress is confused with substantive approval | Separate chapter progress, checkpoint readiness, human disposition, and release status | Workflow owner | Status-schema audit; no automatic state coupling |
| CTL-ORCH-03 | Approval normalization | Decision-specific evidence, alternatives, reject/defer actions, and periodic human-first review | Checkpoint holder / evaluator | Rationale, intervention, and quality-sensitivity evidence |
| CTL-ORCH-04 | Review compression | Review-capacity limits, workload visibility, valid pause/deferral, and bounded rounds | Workflow owner | Review time, queue, deferral, error-detection evidence |
| CTL-ORCH-05 | Feedback distortion | Preserve original feedback, label AI interpretation, require human confirmation and effect verification | Contributor / steward | Feedback-to-change audit |
| CTL-ORCH-06 | Incomplete correction propagation | Version-specific dependency graph and open correction state until verification | Artifact steward | Dependency and propagation test |
| CTL-ORCH-07 | Responsibility diffusion | Named owners for checkpoint, artifact, correction, and release decisions | Workflow owner | Role consistency and incident response |
| CTL-ORCH-08 | Scope and model drift | Versioned scope/model fields and change-triggered checkpoint reopening | Workflow owner | Change events and renewed dispositions |
| CTL-ORCH-09 | Skill offloading | Contributor-led planning/revision and periodic unaided capability assessment | Contributor / evaluator | Baseline and longitudinal performance |
| CTL-ORCH-10 | Proxy-goal substitution | Progress and word count remain administrative; quality risks can pause or reverse progress | Workflow owner | Cases where substantive concerns override progress |
| CTL-ORCH-11 | Privacy and surveillance | Purpose limitation, least access, bounded retention, participant visibility, and deletion/restriction process | Data steward | Access audit, retention review, contributor requests |
| CTL-ORCH-12 | Silent history rewrite | Append-only or reconstructable event history with versioned corrections | Artifact steward | Historical reconstruction test |
| CTL-ORCH-13 | System or instruction change | Record material AI changes and assess comparability before continuing | Workflow owner / evaluator | Change-impact decision and re-review |
| CTL-ORCH-14 | Unsupported release | JCP-HEE-08 tied to an exact version; only release authority can set released status | Release authority | ART-HEE-010 and repository state match |

### Data governance

The orchestration record may reveal personal experience, sensitive feedback, writing patterns, reviewer behavior, pace, uncertainty, and organizational conflict. Guide Plus must implement:

- a declared purpose for every retained record category;
- role-based access and contributor visibility into relevant records;
- minimization of behavioral analytics not required for research or coordination;
- retention and deletion schedules;
- restrictions on model training, profiling, performance management, and unrelated reuse;
- protected handling of withdrawn material and audit evidence;
- an accessible process for correcting the state record itself.

State continuity must not become covert monitoring.

## 8. Evaluation approach

### Evaluation questions and measures

| Evaluation question | Construct | Measure ID | Data source | Interpretation approach |
|---|---|---|---|---|
| Does the manifest accurately represent the workflow? | State accuracy | MSR-ORCH-GP-01 | Manifest, authoritative artifacts, event history | Report discrepancy types, severity, duration, and corrective effect |
| Can people recover context after interruption? | State continuity / context recovery | MSR-ORCH-GP-02 | Resumption tasks, explanation, time, errors | Separate rapid recall from correct understanding |
| Are artifact and correction dependencies complete? | Relationship integrity | MSR-ORCH-GP-03 | Dependency graph and seeded correction test | Measure missed, false, and stale dependencies |
| Do checkpoints enable meaningful human intervention? | HJRF / checkpoint effectiveness | MSR-ORCH-GP-04 | Evidence access, dispositions, observations, artifact changes | Compare formal statuses with ability to explain, alter, defer, reject, and reopen |
| Is feedback preserved and resolved faithfully? | Feedback fidelity | MSR-ORCH-GP-05 | Feedback records, participant confirmation, revisions | Examine interpretation error, correction, verification, and reopening |
| Are versions and material decisions reconstructable? | Version integrity / transparency | MSR-ORCH-GP-06 | Event and artifact history | Historical reconstruction accuracy and access limitations |
| Can pause, resume, handoff, and withdrawal operate effectively? | Human authority / recovery | MSR-ORCH-GP-07 | Scenario tests and real events | Completion, latency, barriers, residual exposure, and participant experience |
| Does orchestration reduce coordination burden without compressing review? | Workload / oversight quality | MSR-ORCH-GP-08 | Workload, review time, errors, deferred work, interviews | Relate efficiency to substantive detection and intervention |
| Does repeated use change independent planning, review, or explanation? | HODP / capability retention | MSR-ORCH-GP-09 | Baseline and repeated unaided tasks plus use history | Account for practice, task, model, role, and source changes |
| Are responsibility and release authority understood? | Accountability | MSR-ORCH-GP-10 | Role interviews, records, incident response | Compare formal assignments with consistent practical action |
| Does state retention create disproportionate privacy or power effects? | Data governance / stakeholder impact | MSR-ORCH-GP-11 | Access audit, contributor reports, use and deletion requests | Assess necessity, proportionality, control, and harm |

### Study design considerations

Initial evaluation should coordinate a bounded Personal Guide Writer instance over several sessions and include at least one interruption, substantial feedback item, correction affecting multiple artifacts, checkpoint reopening, and final release or non-release decision.

Where feasible, compare Guide Plus with a credible alternative such as manual notes or a less structured project record. The comparison should keep the underlying workflow and contributor task as stable as possible. Researchers should pre-specify whether the primary claim concerns continuity, review quality, correction, workload, human authority, or longitudinal capability.

Non-routine evaluation scenarios should include:

- a stale state summary conflicting with an authoritative artifact;
- a scope change after earlier checkpoint acceptance;
- feedback that the AI initially misinterprets;
- a corrected expertise unit affecting several chapters;
- a style-consistent passage containing an unendorsed position;
- reviewer overload and a valid deferral;
- contributor withdrawal or removal of endorsement;
- an AI model or orchestration-instruction change between sessions.

### Longitudinal interpretation

HODP conclusions require repeated evidence and competing explanations. Guide Plus records can help examine whether review depth, source consultation, correction behavior, independent explanation, and practical authority change over time. They cannot establish degradation solely from declining intervention rates or faster approvals.

No aggregate orchestration score is defined. State accuracy, continuity, checkpoint effectiveness, workload, capability, accountability, privacy, and harm remain separate evaluation dimensions.

## 9. Limitations and non-claims

- This example has not been empirically validated.
- It coordinates one bounded workflow implementation and should not be generalized to every HCAW model.
- A local or persistent state file improves availability, not necessarily accuracy or understanding.
- Artifact links do not prove that evidence was inspected.
- Feedback logs do not prove that contributors had equal power or that changes were satisfactory.
- Version history can conflict with privacy and withdrawal; governance decisions must be context-specific.
- Longitudinal records may change participant behavior and create surveillance risks.
- Style continuity is not authorship integrity, substantive coherence, or evidence of retained judgment.
- Administrative completion is not workflow success, HJRF satisfaction, or release authorization.

## 10. Version and change record

| Version | Date | Change | Rationale / evidence | Author / reviewer |
|---|---|---|---|---|
| 0.1 | 2026-07-27 | Initial proposed orchestration implementation example for Guide Plus | Instantiates the Workflow Orchestration Layer around the Personal Guide Writer workflow without creating a new workflow model | Project contributors / pending review |
