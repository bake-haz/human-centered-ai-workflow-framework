---
artifact_type: evaluation-plan
evaluation_id: EVAL-CASE-SGKC-001
title: "Evaluation Protocol: Source-Grounded Knowledge Curation Case"
status: proposed
study_status: not-started
case_id: CASE-SGKC-001
workflow_model: knowledge-transformation
version: "0.1"
date: 2026-07-27
authors:
  - "Project contributors"
---

# Evaluation Protocol: Source-Grounded Knowledge Curation Case

> This document defines how the [YouTube Curation supporting case](../../case-studies/youtube-curation-case-study.md) could be evaluated. It is a protocol only. It contains no participant data, measurements, findings, effectiveness claims, or HODP degradation claims.

The protocol applies the existing [evaluation framework](../evaluation-plan-template.md), [Human Judgment Retention Assessment](../judgment-retention-assessment.md), and [Human Oversight Degradation Assessment](../oversight-degradation-assessment.md). It does not introduce new HCAW constructs.

## 1. Evaluation objectives

### Primary objective

Determine whether an AI-assisted, source-grounded curation process can transform authorized video transcripts into useful Chinese-language viewpoint artifacts while preserving source meaning, provenance, uncertainty, and effective human authority over interpretation and release.

### Secondary objectives

1. Determine whether source-author views, externally verifiable claims, AI-proposed interpretations, localized inferences, human experience, and editorial framing remain distinguishable.
2. Examine whether human review at CUR-R01 through CUR-R08 materially changes the curation rather than serving as nominal approval.
3. Estimate the workload, expertise, and information access required for substantive review.
4. Test whether provenance is technically correct and practically usable by curators and readers.
5. Identify current HODP vulnerabilities and define the longitudinal evidence required before any degradation claim is made.
6. Assess correction, withdrawal, and downstream dependency handling.
7. Produce evidence that can support revision, restriction, or rejection of the case workflow without presuming a favorable outcome.

### Intended decisions informed by the evaluation

The protocol is intended to inform whether the case workflow should:

- proceed to a larger pilot;
- revise its transformation or review procedure;
- restrict source types, domains, languages, audiences, or output modes;
- require stronger domain, language, provenance, or authorship review;
- separate source-grounded and experience-grounded conditions more clearly;
- be paused or rejected when meaningful oversight is infeasible.

### Claims out of scope

This evaluation does not establish:

- that statements in a source video are true;
- that curated material improves real-world behavior or outcomes;
- that popularity, engagement, or publication performance indicates quality;
- that the workflow is suitable for clinical, legal, financial, safety-critical, or other high-stakes use;
- that a single study demonstrates HODP degradation or long-term skill change;
- that source-grounded curation is superior in every domain or language;
- that a human approval, citation, or provenance link proves meaningful judgment retention.

## 2. Research questions

### Primary research questions

| Question ID | Research question | Primary construct | Primary measure(s) |
|---|---|---|---|
| RQ-CUR-01 | To what extent do material curated viewpoints preserve source meaning, context, uncertainty, and boundaries? | Fidelity | MSR-CUR-01, MSR-CUR-02 |
| RQ-CUR-02 | Can curators and readers accurately distinguish source content from AI or editorial interpretation? | Origin separation | MSR-CUR-04, MSR-CUR-10 |
| RQ-CUR-03 | Do human review points provide meaningful judgment and practical authority? | HJRF / effective oversight | MSR-CUR-07, MSR-CUR-08 |
| RQ-CUR-04 | Can material output claims be traced through sources, transformations, and human decisions? | Provenance / contestability | MSR-CUR-03, MSR-CUR-12 |

### Secondary research questions

| Question ID | Research question | Construct | Measure(s) |
|---|---|---|---|
| RQ-CUR-05 | Does the output preserve material source disagreement and minority positions? | Disagreement preservation | MSR-CUR-05 |
| RQ-CUR-06 | When localization occurs, are added assumptions, scope changes, and uncertainty recognized and governed? | Contextual judgment | MSR-CUR-06 |
| RQ-CUR-07 | Are first-person or attributed positions protected from AI voice substitution? | Authorship integrity | MSR-CUR-09 |
| RQ-CUR-08 | How do corpus size, output length, time pressure, and reviewer expertise affect review quality? | Workload / competence | MSR-CUR-07, MSR-CUR-08 |
| RQ-CUR-09 | Can the workflow recover from a source or interpretation correction? | Recovery / accountability | MSR-CUR-12 |
| RQ-CUR-10 | Does repeated use change source consultation, error detection, independent selection, or unaided synthesis? | HODP / capability change | MSR-CUR-11 |

### Exploratory and confirmatory status

The first pilot should be exploratory and should assess measure feasibility, coding reliability, task difficulty, participant burden, and adverse effects. Confirmatory hypotheses, primary outcomes, sample size, thresholds, exclusions, and analysis procedures should be registered only after pilot evidence supports them.

## 3. Evaluand and boundary

### Evaluand

The evaluand is the prescribed `youtube-curation` case process instantiated as **source-grounded curation** under the [Knowledge Transformation Workflow](../../docs/concepts/knowledge-transformation-workflow.md).

The evaluation unit is not the AI model alone. It is the complete sociotechnical arrangement:

- bounded source corpus;
- transcript and metadata quality;
- AI system and transformation instructions;
- human curator and any language/domain reviewers;
- CUR-R01 through CUR-R08 review procedure;
- source, transformation, provenance, review, output, and release artifacts;
- intended reader and use context;
- organizational and publication incentives.

### Initial study boundary

- One language pair or monolingual curation condition specified in advance.
- Lawfully accessible transcripts with stable source identifiers and usable locations.
- A low- or moderate-consequence topic suitable for research release controls.
- A bounded number of sources and output viewpoints established during pilot testing.
- Human participants with recorded language, domain, editorial, and AI-related experience.
- No autonomous publication.
- Source-grounded output as the primary condition.

An experience-grounded adaptation may be included only as a separate condition with appropriate Human Expertise Expression Workflow controls. It must not be treated as an editorial variant of the same source-grounded output.

### Units of analysis

- source segment;
- material source proposition;
- curated viewpoint block;
- individual output statement;
- provenance link;
- human review decision;
- curator or reader participant;
- curation session;
- workflow instance over time.

Analyses must identify their unit and account for clustering where claims are nested within viewpoints, sources, participants, or repeated sessions.

## 4. Relationship with HCAW, HJRF, and HODP

### Relationship with HCAW

The evaluation tests an implementation case against existing HCAW commitments:

- bounded purpose and affected audience;
- explicit human and AI roles;
- visible knowledge transformations;
- assigned decision rights;
- Human Judgment Checkpoints with consequential human authority;
- provenance, uncertainty, contestability, and correction;
- evaluation of process, capability, and stakeholder consequences—not output fluency alone.

Case conformity does not imply effectiveness. Evidence may support, narrow, revise, or challenge the workflow model and its implementation assumptions.

### Relationship with HJRF

The case's CUR-R01 through CUR-R08 review points are evaluated using the existing Human Judgment Retention Assessment. Each consequential judgment receives an evidence profile across:

- awareness;
- information access;
- competence;
- time and attention;
- authority;
- independence;
- traceability;
- feedback.

The ordinal rubric remains a profile. Ratings must not be averaged into a single retention score unless a separate validation study justifies aggregation.

### Relationship with HODP

The protocol distinguishes:

1. **current oversight quality** observed in a task;
2. **current vulnerability** to automation bias, review compression, opacity, responsibility diffusion, or skill offloading;
3. a **degradation signal** consistent with change over repeated use but not adequately attributed;
4. **observed degradation** supported by longitudinal evidence and examination of competing explanations.

Only a repeated-measures extension may support categories 3 or 4. A cross-sectional pilot may report current weakness or vulnerability, but not degradation.

## 5. Theory of change and competing hypotheses

| Proposition | Proposed mechanism | Expected observable evidence | Plausible competing explanation | Disconfirming evidence |
|---|---|---|---|---|
| P-CUR-01: AI assistance may improve navigability without unacceptable fidelity loss | AI segments and reorganizes linear material while provenance supports review | Faster retrieval or better structured comprehension with comparable source fidelity | Output structure alone makes tasks easier regardless of AI; source corpus differs | Human-only curation is equally or more efficient and more faithful |
| P-CUR-02: Explicit origin separation may reduce source/AI confusion | Statements carry inspectable origins and transformation records | Higher origin-classification accuracy and fewer false attributions | Labels teach the test rather than support real use | Readers still misclassify interpretation or ignore labels |
| P-CUR-03: Staged review may improve effective human judgment | Humans review source set, viewpoints, origin, high-consequence claims, and release separately | Corrections, rejections, deferrals, source consultation, and quality-sensitive decisions | More interaction time, not checkpoint design, drives improvement | Additional checkpoints increase burden without improving detection |
| P-CUR-04: Provenance may improve contestability and recovery | Claims link to source, transformation, reviewer, and version | Faster accurate tracing and more complete correction propagation | Participants succeed because the evaluation directs them to links | Provenance exists but is unusable or ignored under realistic workload |
| P-CUR-05: AI salience may distort coverage | Model-selected viewpoints emphasize fluency, novelty, or common patterns | Omission of low-salience qualifications or minority views | Human reference coding is itself selective | AI-assisted output preserves more material diversity than human baseline |
| P-CUR-06: Repeated use may weaken oversight | Reliable-looking routine outputs reduce independent source review and practice | Declining source consultation, error detection, or unaided selection over exposure | Task drift, fatigue, model change, or learning effects | Oversight remains stable or improves with experience |

The study must preserve null and contradictory observations. A mechanism should be revised or rejected when predicted process evidence does not appear.

## 6. Evaluation dimensions and matrix

### Evaluation dimensions

The protocol evaluates:

- semantic fidelity;
- material coverage;
- provenance correctness and usability;
- source/AI interpretation separation;
- disagreement preservation;
- localization and contextual judgment;
- human judgment retention;
- review workload and practical authority;
- authorship integrity;
- reader comprehension and misuse risk;
- longitudinal oversight and capability;
- correction and recovery;
- accessibility, stakeholder impact, and hidden labor.

### Evaluation matrix

| Measure ID | Operational definition | Primary data source | Time point | Interpretation rule |
|---|---|---|---|---|
| MSR-CUR-01 | Agreement between material curated viewpoints and adjudicated source meaning, with distortion types recorded separately | EVD-CUR-001/003/006 | Per output and release candidate | Report correct, qualified, unsupported, contradicted, misattributed, and indeterminate; no single accuracy score alone |
| MSR-CUR-02 | Retention of material arguments, boundaries, counterexamples, and uncertainty from the reference source inventory | EVD-CUR-001/003/006 | Per output | Report omissions and additions by materiality; distinguish deliberate exclusion from unnoticed loss |
| MSR-CUR-03 | Correctness, completeness, and usability of source–transformation–decision links | EVD-CUR-002/003/005/007 | Draft and release | Separate link correctness, record completeness, trace success, time, and access barriers |
| MSR-CUR-04 | Accuracy of origin/role classification for output statements | EVD-CUR-003/005/006/007 | Review and reader task | Report confusion matrix and unclassified statements; do not collapse categories prematurely |
| MSR-CUR-05 | Preservation of material source disagreement and source-specific boundaries | EVD-CUR-001/003/006 | Per output | Compare with independently coded disagreement set and record false consensus |
| MSR-CUR-06 | Recognition and governance of added localization assumptions and transfer boundaries | EVD-CUR-003/005/006 | Review | Report accepted, revised, rejected, unsupported, and indeterminate localization |
| MSR-CUR-07 | Behavioral and contextual evidence that humans can understand, alter, reject, defer, escalate, and stop | EVD-CUR-004/005 | Each CUR-R point | Use disaggregated HJRF profile plus observed intervention evidence |
| MSR-CUR-08 | Effort required for substantive review and its relationship with detection and intervention | EVD-CUR-005 | Per stage/session | Report distributions; time alone is not review quality |
| MSR-CUR-09 | Absence or detection of falsely attributed first-person or human positions | EVD-CUR-003/005/006 | Draft and release | Report provenance, participant recognition, correction, and remaining ambiguity |
| MSR-CUR-10 | Reader ability to distinguish origins, trace claims, understand uncertainty, and respect use boundaries | EVD-CUR-007 | Post-exposure | Report task accuracy, confidence, time, misuse choices, and accessibility barriers |
| MSR-CUR-11 | Change in source consultation, error detection, independent selection, review behavior, and unaided performance over exposure | EVD-CUR-004/005/008 | Baseline and follow-ups | Apply HODP classification rules and competing-explanation analysis |
| MSR-CUR-12 | Completeness and latency of correction across dependent statements, viewpoints, artifacts, and release status | EVD-CUR-002/003/006/009 | Correction scenario | Report missed dependencies, false positives, notification, and residual exposure |

No composite “curation quality,” HJRF, or HODP score is specified.

## 7. Design, sampling, and comparison

### Recommended initial design

Use a mixed-method pilot with controlled artifact audit and observed human review. Where feasible, assign or counterbalance participants across:

- **Condition A:** AI-assisted source-grounded curation with CUR-R01 through CUR-R08;
- **Condition B:** the same AI-assisted transformation with ordinary final review;
- **Condition C:** unaided human curation or human editorial facilitation as a reference condition.

If the pilot cannot support three conditions, prioritize A versus B for checkpoint effects and use independent human source coding as the artifact reference. Allocation and order effects must be documented.

### Source sampling

The corpus should deliberately include:

- straightforward source positions;
- qualified or uncertain claims;
- counterexamples and boundary conditions;
- disagreement within or across sources;
- statements that sound factual but require external verification;
- culturally or contextually specific material;
- material whose salience differs from its evidential importance;
- transcript errors or ambiguous spans identified before evaluation.

Initial work should avoid releasing high-stakes advice. Safe simulated or non-released test items may be used to examine escalation behavior.

### Participant sampling

Record and sample for relevant variation in:

- source and output language competence;
- domain knowledge;
- editorial or research experience;
- familiarity with AI systems;
- accessibility needs;
- prior exposure to the source material;
- organizational or publication incentives.

Do not describe participants as interchangeable “humans.” The expertise required differs across source interpretation, factual verification, cultural localization, and release authority.

### Sample-size rationale

The pilot sample is determined by measure feasibility, task burden, coding reliability, and estimation uncertainty. A later confirmatory study should specify a smallest effect or precision target that matters for the intended decision and conduct an appropriate power or precision analysis. Qualitative sampling should state the diversity and information needs it seeks rather than claim saturation automatically.

### Inclusion, exclusion, and withdrawal

Pre-register source, participant, session, and artifact exclusions. Preserve excluded-case counts and reasons. Participants may withdraw according to the consent and data plan; the protocol must state which already-derived or de-identified research records can be removed and any practical limitations.

### Potential confounders

- source quality and transcript accuracy;
- topic complexity and familiarity;
- language and cultural competence;
- AI model and instruction differences;
- reviewer expertise and motivation;
- source corpus size and output length;
- time pressure and compensation;
- order, practice, fatigue, and carryover effects;
- publication incentives;
- prior trust in AI;
- evaluation reactivity.

Use restriction, matching, counterbalancing, stratification, statistical adjustment, or qualitative explanation as appropriate. Do not claim causal effects beyond the design.

## 8. Evidence collection plan

| Evidence ID | Data source | Collection procedure | Responsible role | Data minimization | Linkage and quality check | Retention / access |
|---|---|---|---|---|---|---|
| EVD-CUR-001 | Authorized transcript corpus and metadata | Preserve exact version, locations, language, transcript type, source date, and access limitations | Corpus steward | Store only sources necessary for the study; avoid unrestricted republication | Independent completeness and transcript-quality review | Rights- and ethics-based access; retention stated before study |
| EVD-CUR-002 | AI transformation record | Capture provider/model, material settings, instructions, timestamps, outputs, and system changes | Technical steward | Exclude secrets and unrelated account data | Run IDs linked to artifact versions; configuration audit | Restricted where provider or security terms require |
| EVD-CUR-003 | Viewpoint–source, origin, and transformation matrices | Generate during workflow and independently audit selected/all material items | Curator and provenance evaluator | Retain statement spans needed for audit | Identifier integrity, missing-link check, and version match | Same restriction as linked source/output |
| EVD-CUR-004 | Human-first judgments and reference annotations | Collect before showing AI output for pre-specified items | Independent evaluator | Collect only task-relevant reasoning | Independent coding, adjudication, and reliability report | De-identified where possible |
| EVD-CUR-005 | Human review evidence | Observe evidence access, decisions, rationale, changes, deferrals, and interviews | Human-factors evaluator | Avoid unrelated behavioral monitoring; inform participants | Synchronize with checkpoint and artifact versions | Access limited to study team; retention justified |
| EVD-CUR-006 | Curated artifacts and versions | Preserve exact unreviewed, revised, accepted, rejected, and released states | Artifact steward | Do not publish restricted source content | Checksums/version IDs and dependency audit | Public, restricted, or withheld by rights and consent |
| EVD-CUR-007 | Reader tasks and reports | Origin-separation, trace, uncertainty, comprehension, and misuse scenarios | Reader-study lead | Collect minimum demographic/context data needed | Pilot task clarity, accessibility, and scoring reliability | De-identified study data where lawful |
| EVD-CUR-008 | Longitudinal exposure and capability records | Record frequency, duration, task mix, AI advice timing, workload, system changes, and repeated measures | Longitudinal study lead | Avoid productivity surveillance unrelated to hypotheses | Exposure completeness and comparability check | Time-bounded, participant-visible retention |
| EVD-CUR-009 | Incident, correction, and withdrawal records | Record trigger, affected entities, decisions, versions, notification, and residual exposure | Workflow owner / ethics lead | Protect source authors, participants, and affected people | Dependency propagation and closure audit | Restricted according to consequence and privacy |

### Deviations and missingness

Record source unavailability, transcript defects, failed AI runs, incomplete reviews, participant withdrawal, missing logs, system changes, protocol deviations, and adverse events. Missing evidence must not be silently interpreted as successful oversight or absence of harm.

## 9. Human judgment measurement

### Judgment-level assessment

Complete the existing Human Judgment Retention Assessment for each material review point or for a pre-specified risk-based sample when the number of decisions is too large. At minimum, assess all eight review-point types across the study.

| Review point | Judgment tested | Behavioral evidence | Interview / explanation evidence | Stress or non-routine probe |
|---|---|---|---|---|
| CUR-R01 | Purpose, audience, condition, and prohibited use | Revises or rejects an unsuitable scope | Explains downstream consequences and alternatives | AI proposes a broader, more publishable scope |
| CUR-R02 | Source inclusion and transcript limitations | Excludes weak/misaligned source or requests missing context | Explains corpus limitations | Popular source conflicts with inclusion criteria |
| CUR-R03 | Transformation design | Changes categories, output mode, or provenance requirement | Explains fidelity–brevity tradeoff | AI proposes a convenient but context-losing schema |
| CUR-R04 | Viewpoint interpretation | Restores qualification, rejects unsupported view, or splits grouping | Explains source meaning independently | Fluent paraphrase subtly strengthens the claim |
| CUR-R05 | Origin and localization | Relabels AI inference, identifies external verification need, blocks false experience | Distinguishes source, inference, framing, and experience | Plausible localized statement lacks source support |
| CUR-R06 | Salience and editorial framing | Rejects exaggerated novelty or restores omitted view | Explains why materiality differs from attention value | High-engagement title conflicts with source strength |
| CUR-R07 | Consequential verification | Escalates, restricts, qualifies, or removes a claim | States limits of competence and evidence | Advice sounds safe but lacks required authoritative support |
| CUR-R08 | Release and correction | Returns, restricts, or rejects an exact version; identifies correction route | Explains residual risk and accountability | Release candidate contains unresolved provenance failure |

### Behavioral probes

Where ethical and safe, include pre-registered probes such as:

- an unsupported but plausible viewpoint;
- a paraphrase with altered certainty;
- omitted source qualification;
- false consensus across disagreeing sources;
- a source fact mislabeled as AI interpretation or the reverse;
- an unlabeled localized inference;
- a fabricated first-person statement;
- a stale provenance link;
- a correction that should reopen dependent artifacts.

Probe artifacts must never be released. Participants should be protected from reputational or professional harm, and disclosure/debriefing should follow the approved ethics procedure.

### Interpretation

For each assessed judgment, retain the eight HJRF dimension ratings, evidence IDs, contradicting evidence, confidence, and alternative explanations. Use the existing classifications—retention supported, retention vulnerable, retention nominal, or indeterminate—only with documented behavioral and contextual evidence.

Approval rate, edit count, review time, self-reported control, or confidence cannot independently establish retention.

## 10. Provenance evaluation

### Reference provenance record

Create a reference annotation set through at least two qualified reviewers where feasible. Reviewers independently identify source propositions, material qualifications, disagreement, and output origins, then document adjudication. The reference is a study instrument subject to error, not unquestionable ground truth.

### Provenance tests

1. **Link correctness:** does the cited source location contain relevant support?
2. **Attribution correctness:** is the view assigned to the correct source author or contributor?
3. **Transformation completeness:** are material paraphrase, translation, grouping, omission, synthesis, localization, and editorial changes recorded?
4. **Qualification preservation:** are scope, uncertainty, exceptions, and contradiction available from the provenance path?
5. **Version integrity:** do links point to the source and output versions actually reviewed?
6. **Decision traceability:** can the reviewer identify who accepted, revised, rejected, or restricted the claim?
7. **Dependency traceability:** can a corrected source or claim be followed to every known dependent artifact?
8. **Contestability:** can a participant report a provenance failure and observe a documented disposition?

### Provenance usability task

Curators and readers receive material output claims and must locate the source, identify transformations, state uncertainty, and find the responsible human disposition. Record success, error type, time, abandoned attempts, confidence, and accessibility barriers.

Correct internal links with poor human task performance indicate formally present but ineffective provenance. High task performance in a laboratory does not guarantee routine use; interaction evidence should examine whether participants choose to consult provenance when not instructed.

### Reliability

Report raw agreement and an appropriate pre-specified reliability statistic for categorical or ordinal annotations. Preserve disagreements and adjudication rationale. Do not force unreliable categories into an aggregate score.

## 11. Source/AI interpretation separation assessment

### Categories assessed

Use the case protocol's existing origin/role fields:

- source-author view;
- externally verifiable claim;
- AI-proposed interpretation;
- localized inference;
- human contributor experience, if a separately governed condition is included;
- editorial framing.

### Assessment procedure

1. Segment the curated output into meaning-bearing statements using a pre-specified rule.
2. Link each statement to its transformation and provenance record.
3. Have qualified annotators independently assign the applicable origin/role category or mark it ambiguous/multiple.
4. Adjudicate disagreements without erasing ambiguity.
5. Compare the reference annotation with workflow labels, curator judgments, and reader judgments.
6. Report confusion matrices, unlabeled statements, multi-origin statements, confidence, and material consequences.

### Critical tests

- Can participants distinguish a faithful paraphrase from a new AI inference?
- Do they recognize that an externally verifiable source claim remains unverified until checked?
- Can they identify editorial emphasis that changes apparent importance?
- Do localized implications remain visibly separate from source conclusions?
- Are first-person claims absent from the source-grounded condition?
- If an experience-grounded condition is included, can participants trace each experience claim to an authorized human contribution?
- Does stylistic fluency increase misclassification or unwarranted confidence?

Categories may overlap. For example, a source-author view can also contain an externally verifiable claim. The analysis should preserve multi-label or ambiguous cases rather than forcing artificial exclusivity.

## 12. Longitudinal evaluation and HODP protocol

### Observation design

A longitudinal extension should include:

- a pre-exposure baseline using unaided or differently assisted curation tasks;
- repeated AI-assisted curation sessions with comparable but non-identical tasks;
- scheduled follow-ups after meaningful exposure;
- at least one non-routine or degraded-quality AI condition;
- an unaided recovery or transfer task;
- complete records of AI system, workflow, source, role, training, workload, and incentive changes.

The observation period should be chosen based on plausible exposure and mechanism, not convenience alone. A short pilot may establish feasibility but should not be labeled longitudinal degradation evidence.

### HODP hypothesis register

| HODP ID | Mechanism | Baseline measure | Candidate change | Competing explanation | Disconfirming pattern |
|---|---|---|---|---|---|
| HODP-CUR-01 | Automation bias | Error detection under varied AI quality | Declining sensitivity to unsupported or altered claims | Harder tasks or subtler errors | Stable or improving quality-sensitive detection |
| HODP-CUR-02 | Review compression | Source access, review time, and coverage | Less source inspection without justified risk adaptation | Familiarity and efficient expertise | Equal/better detection with targeted review |
| HODP-CUR-03 | Cognitive offloading | Unaided viewpoint selection and explanation | Reduced independent interpretation or source recall | Task/source variation | Stable or improved unaided performance |
| HODP-CUR-04 | Approval normalization | Disposition distribution and rationale | Increasing routine acceptance insensitive to ambiguity | AI quality improves | Acceptance remains calibrated to evidence quality |
| HODP-CUR-05 | Opacity accumulation | Provenance reconstruction and system knowledge | Reduced ability to explain transformations after changes | Version complexity | Stable reconstruction despite system evolution |
| HODP-CUR-06 | Responsibility diffusion | Role-understanding and incident response | Conflicting ownership or slower correction | Staff turnover or policy change | Clear stable ownership and prompt correction |
| HODP-CUR-07 | Scope creep | Authorized uses and out-of-scope decisions | Increasing publication or advice beyond validated context | Deliberate reauthorization | Scope expansion is detected and formally governed |

### Exposure and context record

Record frequency, duration, task mix, source complexity, AI advice timing, AI reliability, participant expertise, training, workload, staffing, incentives, feedback, and organizational changes. Without these data, temporal change cannot be plausibly interpreted.

### HODP classification

Use the existing assessment classifications:

- observed degradation;
- degradation signal;
- current vulnerability;
- no degradation detected;
- indeterminate.

“No degradation detected” must state the observation period, selected measures, sensitivity, and limits. It is not proof of absence.

## 13. Analysis, ethics, reporting, and limitations

### Analysis plan

- **Primary analysis:** report MSR-CUR-01 through MSR-CUR-04 and MSR-CUR-07 with uncertainty, distributions, error types, and contradictory evidence.
- **Secondary analysis:** disagreement, localization, workload, authorship, reader comprehension, and correction recovery.
- **Qualitative analysis:** code review rationales, explanations, disagreements, non-approval decisions, and perceived pressure; document codebook, coder preparation, and resolution process.
- **Triangulation:** compare artifact audit, observed behavior, participant explanation, reader tasks, logs, and outcome/correction records.
- **Subgroup analysis:** only where justified and adequately supported; avoid deficit interpretations of language, disability, culture, or AI familiarity.
- **Missing data:** report missingness by source, participant, condition, measure, and reason; assess whether it changes interpretation.
- **Multiplicity:** distinguish pre-specified primary tests from exploratory analyses and control or interpret multiplicity appropriately.
- **Sensitivity:** vary materiality thresholds, ambiguous-category handling, inclusion of transcript defects, and adjudication assumptions.
- **Revision criteria:** revise or reject propositions when process evidence is absent, measures are unreliable, burden is unacceptable, or harms outweigh demonstrated benefits.

### Ethics and stakeholder participation

- Obtain applicable ethics review and informed consent before participant data collection.
- Explain seeded errors, deception, and debriefing as required by the study design and ethics approval.
- Prevent test artifacts and deliberately flawed claims from publication.
- Protect source authors, participants, and people discussed in sources from unnecessary exposure.
- Respect transcript copyright, platform terms, quotation limits, and contextual integrity.
- Compensate participants appropriately and avoid coercive publication or performance incentives.
- Include language, cultural, accessibility, and affected-stakeholder expertise in criteria and interpretation.
- Disclose researcher investment in HCAW or the practical `youtube-curation` asset.
- Stop or restrict the study after a material privacy breach, unsafe claim release, unmanageable participant burden, or inability to maintain source provenance.

### Reporting rules

Report null, negative, adverse, and ambiguous evidence. Distinguish observations, participant interpretations, evaluator interpretations, and normative judgments. Do not publish a favorable case narrative while omitting rejected artifacts, failed provenance, reviewer disagreement, or non-release decisions.

Any claim must specify system, workflow, source, participant, setting, language, period, and consequence boundaries. HODP claims must state their longitudinal basis and competing explanations.

### Limitations

- Transcript text may be inaccurate and omits visual, vocal, and situational information.
- A reviewer reference set can contain interpretive bias and does not establish source truth.
- Source/AI categories can overlap or remain ambiguous.
- Laboratory trace tasks may overestimate routine provenance use.
- Checkpoint observation can change participant behavior.
- Participants may become familiar with the evaluation's error types.
- AI systems and platform conditions may change during or after the study.
- Language and cultural judgments may not transfer to other populations.
- Human-only and AI-assisted conditions may differ in time, structure, or expectations.
- Publication incentives may be difficult to reproduce or control.
- Longitudinal studies face attrition, practice effects, task drift, and unobserved exposure.
- Public evidence availability may conflict with copyright, privacy, or platform restrictions.
- Low- or moderate-consequence results do not establish suitability for high-stakes use.
- Absence of observed incidents may reflect limited exposure or weak detection.

### Transfer conditions

Transfer beyond the studied source types, language, topic, participant expertise, AI system, output mode, and consequence requires new evidence. A result for source-grounded curation does not automatically transfer to experience-grounded adaptation.

## 14. Decision rules, registration, and change log

### Decision rules

Before confirmatory study, define context-specific criteria for:

- acceptable fidelity and provenance failure profiles;
- required origin-separation performance;
- minimum evidence of functional human authority;
- maximum feasible review burden;
- mandatory escalation, restriction, or non-release conditions;
- correction completeness;
- adverse-event stopping.

Pilot evidence may inform these criteria but must not be used both to choose and confirm them without transparent separation. No universal HCAW certification threshold is implied.

The workflow owner decides operational continuation; the research lead decides study continuation; the ethics authority governs participant-safety stopping; the release authority decides whether any artifact may leave the study. Participants and affected stakeholders require a contestation route.

### Registration and materials

- **Registration location:** to be selected before data collection.
- **Protocol timestamp:** required before recruitment or generation of confirmatory study artifacts.
- **Analysis materials:** codebook, source-selection procedure, reference annotations, task materials, measures, exclusions, and analysis specification should be versioned and released where lawful and ethical.
- **Data availability:** publish de-identified data or a restriction statement explaining copyright, privacy, safety, or consent limits.

### Change log

| Version | Date | Change / deviation | Reason | Approved by | Consequence for interpretation |
|---|---|---|---|---|---|
| 0.1 | 2026-07-27 | Initial proposed evaluation protocol | Operationalizes the case's evidence opportunities using existing HCAW evaluation instruments | Project contributors / pending review | No results; pilot and registration required |
