---
artifact_type: workflow-specification
workflow_id: WF-KT-001
workflow_family: knowledge-transformation
implementation_example: video-knowledge
title: "Knowledge Transformation Workflow: Video Knowledge"
version: "0.1"
status: proposed
date: 2026-07-27
authors:
  - "Project contributors"
---

# Workflow Specification: Knowledge Transformation Workflow — Video Knowledge

> This proposed specification translates the existing `video-knowledge` skill into a research-ready workflow artifact. It describes intended behavior and evaluation requirements; it does not establish empirical validity, certify human-centeredness, or authorize high-stakes use.

## 1. Purpose and research context

### Research objective

The research objective is to study how people can use AI to transform linear video transcripts into structured, searchable, and actionable knowledge artifacts while retaining meaningful authority over interpretation, evidence sufficiency, uncertainty, and downstream use.

The workflow is designed to make four questions empirically inspectable:

1. Does AI-assisted restructuring preserve source meaning, qualifications, disagreement, and provenance?
2. Which transformation judgments remain meaningfully human, and what evidence demonstrates their exercise?
3. When does a structured output—especially an action list or SOP—claim more authority than its sources support?
4. Does repeated reliance on AI-generated knowledge artifacts weaken source consultation, error detection, or unaided synthesis capability over time?

### Human problem

Knowledge contained in video is difficult to search, compare, revisit, and integrate. Transcripts improve access but remain linear, repetitive, and shaped by spoken delivery. A person attempting to learn from several videos must distinguish argument from promotion, preserve examples and boundary conditions, reconcile inconsistent terminology, locate disagreement, and reconnect conclusions to exact source passages.

AI can reduce this organizational burden, but its transformations can also remove context, impose categories, merge distinct claims, convert tentative observations into confident instructions, or make a concise derivative artifact seem more authoritative than the source. The human problem is therefore not merely summarization. It is how to gain navigable knowledge without surrendering epistemic judgment.

### Workflow boundary

- **Intended outcome:** produce a human-reviewed, source-traceable set of knowledge artifacts derived from one or more video transcripts.
- **Primary research question:** under what workflow conditions can AI restructure transcript knowledge while people retain effective judgment over selection, interpretation, proceduralization, and release?
- **Workflow owner:** the human research lead or knowledge curator responsible for defining purpose, authorizing transformations, and accepting the final artifacts.
- **Setting and population:** researchers, educators, analysts, writers, and domain practitioners working with legally and ethically accessible transcripts. Domain expertise requirements increase with consequence and subject-matter complexity.
- **Start boundary:** a human defines a bounded inquiry and supplies or authorizes a source corpus with stable identifiers.
- **End boundary:** the human release authority accepts, restricts, returns, or rejects the derived artifact package and records permitted downstream uses.
- **Out of scope:** video discovery; circumvention of access controls; transcription of inaccessible media; factual validation not contained in the sources; diagnosis or professional advice; autonomous publication; autonomous operational action; generation of claims presented as source-supported when they are not.
- **Successful outcome:** the artifacts are useful for the stated inquiry, material claims are traceable, uncertainty and disagreement remain visible, unsupported additions are identified, and recorded human decisions have demonstrably shaped the result.
- **Unacceptable outcome:** fabricated or misattributed claims; removal of material qualifications without disclosure; invented consensus; an action or SOP represented as authorized solely because the AI generated it; release without a named accountable human; or downstream use outside the recorded scope.

## 2. Stakeholders and roles

| Role ID | Actor or group | Expertise / standing | Responsibilities | Decision rights | Exposure to consequences |
|---|---|---|---|---|---|
| ROLE-01 | Research lead / knowledge curator | Understands the inquiry and intended use | Defines scope, corpus criteria, transformation purpose, and acceptance conditions | May start, pause, revise, reject, or release the workflow | Accountable for the integrity and permitted use of the artifact |
| ROLE-02 | Domain reviewer | Relevant subject-matter competence | Reviews material claims, terminology, boundary conditions, actionability, and high-stakes implications | May require correction, abstention, external verification, or removal | May bear professional responsibility for missed or misleading claims |
| ROLE-03 | Transformation operator | Can inspect transcripts, provenance, and AI behavior | Prepares sources, runs the transformation, records configuration, and resolves technical failures | May rerun or stop processing but may not authorize consequential claims unless also assigned ROLE-01 or ROLE-02 | Exposed to workload, interface, and automation-bias effects |
| ROLE-04 | Downstream user | Uses the artifact for research, education, writing, or analysis | Observes use restrictions, checks cited evidence, and reports errors | May contest a claim and request correction; may not silently extend scope | Can be misled by missing context or overstated procedural authority |
| ROLE-05 | Source creator / represented speaker | Originator of the source expression | Not ordinarily an active workflow participant | Retains applicable rights and should not be represented beyond the source | May be misquoted, decontextualized, or have views falsely merged with others |
| ROLE-06 | Affected stakeholder | Person or group affected by downstream interpretation or action | Contributes impact criteria when consequences warrant participation | May contest harmful or materially misleading use where a channel exists | Bears downstream error, exclusion, or misapplication risks |
| ROLE-07 | Independent evaluator | Methodological independence from artifact production where feasible | Audits fidelity, provenance, judgment retention, workload, and longitudinal effects | Determines study interpretation, not operational release | Exposed to incomplete records and evaluator conflict of interest |

One person may hold several roles in low-stakes exploratory work, but the role combination and resulting independence limitation must be recorded. High-stakes use requires a domain reviewer distinct from the AI system and, where feasible, distinct from the transformation operator.

## 3. Systems and dependencies

| System ID | System / model | Version or access date | Function | Inputs accessible | Known limitations | Change control owner |
|---|---|---|---|---|---|---|
| AI-01 | Generative AI system used for `video-knowledge` | Record provider, model identifier, material settings, and access date for each run | Segment, classify, extract, compare, reorganize, draft, and link derived material | Authorized transcripts, source metadata, inquiry, transformation rules, and reviewer feedback | May omit context, invent relations, normalize uncertainty, misattribute claims, or vary across runs | Research lead |
| SYS-01 | Transcript source / repository | Record retrieval date and source version | Supplies transcript text and time positions | Source transcript and metadata | Transcript may be incomplete, inaccurate, machine-generated, edited, or unavailable | Transformation operator |
| SYS-02 | Artifact repository | Record repository and revision identifier | Stores sources, derived artifacts, review records, and version history | Only materials authorized under the data plan | Access control, link rot, and version mismatch can disrupt traceability | Research lead / repository steward |

Model or transcript changes create a new workflow run or artifact version when they can materially alter outputs. A model name alone is insufficient provenance; access date, configuration, and transformation instructions must also be recorded to the extent legally and technically possible.

## 4. Inputs, outputs, and knowledge artifacts

### Human input requirements

| Input ID | Human-provided or human-authorized input | Minimum requirement | Why human input is necessary |
|---|---|---|---|
| IN-01 | Inquiry and intended use | A bounded question, audience, and permitted downstream use | Relevance and acceptable transformation cannot be inferred from transcript content alone |
| IN-02 | Source corpus | Stable source IDs, titles, creators, URLs or lawful locations, transcript language, dates, and time positions where available | Establishes scope, provenance, and accountability for selection |
| IN-03 | Inclusion and exclusion criteria | Rules for relevance, source quality, duplication, and access failure | Prevents AI convenience or availability from silently defining the evidence base |
| IN-04 | Domain context | Terms, population, jurisdiction, time period, and known sensitivities | Supports contextual interpretation and identifies conditions that require expert review |
| IN-05 | Transformation priorities | Required outputs and the relative importance of fidelity, coverage, brevity, and actionability | These are value-laden tradeoffs requiring a human decision |
| IN-06 | Review and release criteria | Required checkpoints, evidence sample, escalation conditions, and authorized release audience | Defines what counts as sufficient review and who accepts residual risk |

If IN-01, IN-02, or IN-06 is absent, the workflow must not proceed to release. Missing domain context or review expertise must be recorded and may require abstention.

### Source, intermediate, and output artifacts

| Artifact ID | Name | Source / creator | Format | Sensitivity | Quality assumptions | Retention / access |
|---|---|---|---|---|---|---|
| SRC-001…N | Source transcript set | Source creator / transcript provider | Text with time positions where available | Determined per source; may include personal or sensitive speech | Completeness and transcription accuracy are not assumed; limitations are recorded | Preserve unchanged or by immutable reference subject to rights and data policy |
| ART-001 | Source register | Operator, approved by research lead | Structured Markdown or table | May contain identifiers and URLs | Every source and material access failure is recorded | Retain with the artifact package |
| ART-002 | Transformation record | AI draft plus operator record | Structured Markdown or machine-readable equivalent | Inherits source sensitivity | Records system identity, instructions, selection rules, and run date | Retain for audit subject to provider and privacy constraints |
| ART-003 | Thematic knowledge document | AI draft, human reviewed | Markdown | Inherits source sensitivity | Claims remain linked to sources and qualifications | Version with review status; downstream access per release decision |
| ART-004 | Source-grounded Q&A | AI draft, human reviewed | Markdown | Inherits source sensitivity | Answers do not exceed cited source content without explicit external labeling | Retain with provenance links |
| ART-005 | Supported action list | AI proposal, domain reviewer authorized | Markdown | Consequence-dependent | Contains only source-supported actions with conditions and uncertainty | Restricted until JDG-006 is complete |
| ART-006 | Conditional SOP | AI proposal, domain reviewer authorized | Markdown | Potentially high consequence | Exists only when sources specify sufficient sequence, conditions, exclusions, and escalation | Restricted until JDG-006; may be omitted entirely |
| ART-007 | Uncertainty and disagreement register | AI draft, human reviewed | Markdown or table | Inherits source sensitivity | Material disagreements, missing information, and unresolved interpretations remain visible | Retain with all released derivatives |
| ART-008 | Claim–source matrix | AI draft, operator and reviewer checked | Structured table | Inherits source sensitivity | Each material derived claim maps to source ID, location, and transformation status | Retain as primary traceability artifact |
| ART-009 | Human review and release record | Human reviewers | Structured Markdown | May contain reviewer identity and dissent | Records substantive changes, rejections, unresolved dissent, and authorized use | Retain under governance policy |

ART-003 through ART-006 are derived outputs, not independent evidence. ART-005 and ART-006 are optional: absence is the required result when source support or review capacity is insufficient.

## 5. Workflow sequence

### AI transformation process

| Step ID | Trigger and activity | Human role | AI role | Inputs → outputs | Judgment / authority | Verification | Failure / next step |
|---|---|---|---|---|---|---|---|
| WF-KT-001-S01 | Frame inquiry and authorized use | Research lead defines the question, audience, boundaries, and release conditions | May propose clarifying formulations; advisory only | IN-01, IN-04, IN-05 → approved scope statement | Human retains framing and purpose authority | Research lead confirms scope in writing | Unclear or contested scope → pause |
| WF-KT-001-S02 | Register and assess source readiness | Operator records sources; research lead applies inclusion criteria | May extract metadata and flag missing elements; intermediate only | IN-02, IN-03, SRC-001…N → ART-001 | Human determines corpus membership and acceptable source limitations | Check stable IDs, access basis, transcript status, and exclusions | Materially incomplete or unauthorized source → exclude or pause |
| WF-KT-001-S03 | Establish transformation plan | Research lead and domain reviewer define what must be retained and what outputs are permissible | May propose a thematic schema and extraction categories; advisory only | Scope, domain context, source sample → transformation plan in ART-002 | Human approves categories, tradeoffs, and whether actions/SOP may be attempted | Compare plan against source sample and intended use | Imposed or unsuitable categories → revise before full processing |
| WF-KT-001-S04 | Read, segment, and provisionally classify | Operator supplies complete authorized transcripts | Segments content and classifies argument, evidence, example, mechanism, counterexample, boundary, promotion, or repetition; intermediate only | SRC-001…N, transformation plan → classified source representation | AI classification has no release authority | Operator checks transcript coverage and a stratified sample of classifications | Coverage or classification failure → correct, rerun, or narrow scope |
| WF-KT-001-S05 | Reorganize by theme and compare sources | Domain reviewer supplies terminology or contextual corrections | Groups related material, preserves source identity, identifies agreement and disagreement, and drafts ART-003 and ART-007; intermediate only | Classified representation → thematic draft and disagreement register | Human decides whether grouping preserves material distinctions | Review boundary cases, minority positions, conflicting definitions, and excluded material | Flattened disagreement or category error → split, relabel, or reject grouping |
| WF-KT-001-S06 | Generate source-grounded claims and Q&A | Research lead identifies priority questions | Extracts claims, drafts answers, attaches source IDs and locations, and populates ART-004 and ART-008; intermediate only | Sources, thematic draft, priority questions → Q&A and claim–source matrix | Human authorizes interpretation of material claims | Trace a pre-specified, risk-stratified claim sample back to sources; inspect all high-consequence claims | Unsupported or misattributed claim → correct and expand audit scope |
| WF-KT-001-S07 | Propose actions and conditional SOP | Domain reviewer defines sufficiency and consequence criteria | Extracts only explicitly described actions; marks missing frequency, population, conditions, or exceptions; may propose a conditional sequence | Source-supported claims → ART-005 and, if warranted, ART-006 | Domain reviewer alone authorizes actionability; AI cannot decide that an SOP is sufficient | Review every action and SOP step against sources and context | Insufficient conditions, external validation need, or disagreement → omit, restrict, or label unresolved |
| WF-KT-001-S08 | Conduct integrated human review | Reviewers inspect outputs before seeing any AI self-evaluation where independent judgment is being studied | May answer reviewer queries and revise only in response to recorded instructions | ART-003…ART-008 → reviewed revisions and ART-009 | Humans retain correction, abstention, and rejection authority | Active review requires at least one documented correction, reasoned confirmation, or explicit statement that no change was warranted after cited inspection | Time, expertise, or evidence inadequate → defer; no default approval |
| WF-KT-001-S09 | Release, restrict, or reject artifact package | Research lead records decision, permitted use, residual uncertainty, and dissent | Packages approved artifacts and labels status; administrative only | Reviewed artifact package → versioned release or rejection record | Named human holds accountable release authority | Confirm version links, restrictions, reviewer identities, and correction channel | Traceability gap or unresolved material risk → restrict or reject |
| WF-KT-001-S10 | Monitor use and correct artifacts | Research lead receives error reports; downstream users may contest | May locate affected claims and propose corrections; advisory only | Use feedback, new evidence, detected errors → corrected version and change record | Human decides correction, notification, withdrawal, or re-review | Periodic link/provenance check and event-triggered review | Material error or scope misuse → suspend affected artifact and notify known users where feasible |

The AI does not take autonomous external action. Its outputs remain intermediate until the relevant human checkpoint is completed and recorded.

## 6. Consequential judgment register

### Human judgment checkpoints

| Judgment ID | Decision or interpretation | Class | Consequence | Human decision holder | AI influence | Retention rationale | Evidence of meaningful exercise |
|---|---|---|---|---|---|---|---|
| JDG-001 | Define the inquiry, audience, and intended use | Contextual / procedural | Determines relevance, scope, and permissible transformation | Research lead | May suggest wording | Purpose is a situated human decision that cannot be inferred from available text | Recorded scope, alternatives considered, exclusions, and human-authored approval |
| JDG-002 | Include or exclude sources and accept transcript limitations | Epistemic / procedural | Shapes the evidence base and visible perspectives | Research lead, advised by operator/domain reviewer | May rank or flag sources | Corpus composition materially affects every downstream claim | Inclusion rationale, exclusion log, access failures, and human changes to AI recommendations |
| JDG-003 | Approve transformation categories and fidelity–utility tradeoffs | Epistemic / normative | Determines what is treated as salient, repetitive, actionable, or out of scope | Research lead with domain reviewer | Proposes schema | Category selection embeds interpretive and value judgments | Approved plan, rejected categories, and rationale for retained/excluded content types |
| JDG-004 | Determine whether thematic grouping preserves meaning and disagreement | Epistemic / contextual | Can merge distinct positions or erase minority views | Domain reviewer | Proposes groupings and summaries | Requires domain interpretation and sensitivity to source context | Split/merged themes, restored qualifications, preserved dissent, and cited rationale |
| JDG-005 | Accept a derived claim or answer as source-supported | Epistemic | Controls factual and interpretive integrity | Domain reviewer or qualified curator | Drafts claims and links | A provenance link alone does not establish entailment or completeness | Claim audit results, corrections, rejection rate, and explanation of accepted boundary cases |
| JDG-006 | Authorize an action list or SOP | Normative / contextual / accountable | May influence real-world behavior and increase harm | Domain reviewer and research lead | Proposes actions and sequence | Procedural authority must not be delegated to fluent generation | Source-by-source authorization, conditions, prohibited uses, abstentions, and signatures/identities |
| JDG-007 | Escalate for external verification or abstain | Procedural / accountable | Prevents unsupported high-stakes interpretation | Domain reviewer | May flag risk terms but cannot close escalation | Humans remain responsible for recognizing limits of competence and evidence | Escalation record, external sources, abstention decision, or restricted output |
| JDG-008 | Release, restrict, return, or reject the package | Accountable / normative | Determines who may rely on the outputs and for what purpose | Research lead | May format and label | Final consequence and residual risk require identifiable human authority | Release record, use restrictions, unresolved dissent, and correction route |

Meaningful retention is not inferred from a completed approval field. Evaluation must show that reviewers had adequate information, time, competence, practical freedom to disagree, and observable ability to alter the artifacts or stop the workflow.

## 7. Knowledge transformation and provenance

### Output artifacts and transformation record

| Transformation ID | Step | Transformation type | Source artifacts | New / removed claims | Uncertainty | Reviewer | Derived artifact |
|---|---|---|---|---|---|---|---|
| TRN-001 | S04 | Segmentation and classification | SRC-001…N | No new source claims permitted; greetings, advertising, and repetition may be marked non-substantive but remain in source | Classification ambiguity recorded | Operator sample review | Classified representation in ART-002 |
| TRN-002 | S05 | Thematic reorganization | Classified source representation | Theme labels and cross-source relationships are new analytic assertions | Competing groupings and terminology conflicts recorded | Domain reviewer | ART-003, ART-007 |
| TRN-003 | S06 | Claim extraction and question answering | Sources and thematic draft | Derived claim wording and answers are new representations; no unsupported factual addition permitted | Entailment, missing context, and source conflict recorded | Domain reviewer / curator | ART-004, ART-008 |
| TRN-004 | S07 | Action extraction | Source-supported claims | Action phrasing is derived; conditions not stated in sources must not be invented | Missing population, frequency, sequence, exceptions, and evidence status recorded | Domain reviewer | ART-005 |
| TRN-005 | S07 | Conditional proceduralization | Explicit source procedures | Ordering or integration across sources is a new transformation and must be labeled as such | Cross-source incompatibility and incomplete steps recorded | Domain reviewer and research lead | ART-006 or documented abstention |
| TRN-006 | S08 | Human-directed correction and synthesis | ART-003…ART-008 plus review evidence | Human reviewers may add contextual interpretation if labeled separately from source-derived claims | Reviewer disagreement and external additions recorded | Named reviewers | Revised artifacts and ART-009 |

### Traceability rule

A downstream user must be able to move from each material claim in ART-003 through ART-006 to:

1. its entry in ART-008;
2. one or more source IDs and time positions or transcript spans;
3. its transformation type;
4. material qualifications, contradictions, and missing information;
5. the human judgment that accepted, restricted, or rejected it;
6. the workflow, model, source, and artifact versions used.

When exact transcript text cannot be redistributed, the artifact should preserve lawful metadata, location references, transformation procedures, and access conditions. A restriction must not be represented as full reproducibility.

### Contestability

Each released package must identify a route for reporting misquotation, omission, harmful interpretation, provenance failure, or scope misuse. A contested material claim is marked under review; dependent action or SOP content is suspended when continued use could cause harm.

## 8. Interaction and handoff design

- **Information visible to people:** complete authorized source text; source metadata and access failures; AI system/version information; transformation instructions; proposed themes; claim–source links; uncertainty; disagreement; missing conditions; reviewer changes; and output restrictions.
- **Timing of AI advice:** humans define scope and review criteria before AI transformation. Where independent assessment is part of the evaluation, reviewers examine a source sample or answer priority questions before seeing the AI synthesis.
- **Required active review:** reviewers must inspect cited source spans, record material confirmations or corrections, adjudicate disagreement, explicitly authorize or reject every action/SOP item, and record whether release conditions are met.
- **Disagreement handling:** source disagreement remains visible in ART-007. Reviewer disagreement is recorded in ART-009. The research lead may not erase unresolved expert dissent; the artifact is restricted, presents plural interpretations, or abstains.
- **Abstention and deferral:** any human role may flag a concern. The research lead or domain reviewer may stop the workflow for missing sources, inadequate expertise, uncertain attribution, insufficient conditions, workload, or use outside scope. No-output is a valid result.
- **Accessibility and accommodation:** provide navigable headings, source-linked claims, text alternatives for relevant non-text content, language labels, accessible table alternatives where required, and sufficient review time. Translation uncertainty and culturally specific interpretation must be marked.

The handoff from ART-003/ART-004 to ART-005/ART-006 is a change in consequence, not a formatting operation. It requires JDG-006 even when the same person performed earlier review.

## 9. Controls, escalation, and recovery

### HODP risk mitigation controls

| Control ID | Risk addressed | Control mechanism | Owner | Trigger / frequency | Evidence generated | Failure response |
|---|---|---|---|---|---|---|
| CTL-001 | AI availability silently defines the corpus | Human-approved inclusion criteria and access-failure log | Research lead | Every corpus | ART-001 with excluded and inaccessible sources | Reframe scope, acquire lawful alternatives, or state coverage limitation |
| CTL-002 | Context loss during filtering | Preserve original sources; audit retained arguments, examples, counterexamples, and boundaries | Operator / domain reviewer | Every run; expanded after detected error | Classification sample and corrections | Rerun affected transformation and broaden audit |
| CTL-003 | Invented agreement or category imposition | Maintain source-specific positions and uncertainty/disagreement register | Domain reviewer | Every multi-source transformation | ART-007 and theme revisions | Split themes, restore minority positions, or abstain from synthesis |
| CTL-004 | Fluent claims accepted without source inspection | Risk-stratified claim-to-source audit; all high-consequence claims inspected | Domain reviewer | Before release | Audit sample, error types, correction log | Expand to full audit when error criteria are exceeded; threshold set by evaluation plan |
| CTL-005 | Procedural formatting inflates authority | Separate action/SOP handoff and require item-level human authorization | Domain reviewer / research lead | Every ART-005 or ART-006 | JDG-006 record and omitted-item log | Remove, restrict, or relabel procedural content |
| CTL-006 | Routine approval and automation bias | Require documented independent source assessment for selected items before AI output is shown | Independent evaluator / reviewer | Pre-specified sessions or audit cycles | Human-first judgments and subsequent changes | Increase independent review, rotate reviewers, or suspend workflow |
| CTL-007 | Review compression and fatigue | Set a review-capacity plan; permit deferral; track artifact size, review time, and queue | Research lead | Each release and workload peak | Workload and deferral record | Reduce corpus/output scope, add qualified reviewers, or delay release |
| CTL-008 | Skill atrophy | Periodic unaided synthesis or source-analysis task appropriate to the role | Research lead / evaluator | Longitudinal schedule defined in evaluation plan | Comparative capability evidence | Training, rotation, reduced reliance, or workflow redesign |
| CTL-009 | Responsibility diffusion | Named judgment owners and human release authority | Research lead | Every run and role change | ART-009 | No release until ownership is resolved |
| CTL-010 | Model, source, or workflow drift | Version all material inputs and rerun evaluation after consequential changes | Research lead | Change-triggered | Change record and comparability decision | Mark outputs non-comparable; re-review or withdraw prior package |
| CTL-011 | Downstream scope creep | Machine- and human-readable use restrictions plus correction channel | Research lead / downstream owner | At release and on reported misuse | Release terms and incident record | Notify, restrict access, correct, or withdraw artifact |

### Escalation and recovery

Escalation destinations are the research lead for scope and release questions, the domain reviewer for substantive interpretation, the repository steward for provenance/version failures, and an appropriate qualified professional or ethics body for high-stakes uncertainty. The workflow remains paused while a material escalation is unresolved.

Corrections create a new artifact version linked to the prior version. Materially misleading versions are marked withdrawn rather than silently overwritten. Known downstream users should be notified when feasible. Recovery records identify affected claims, dependent artifacts, cause, correction, reviewer, and whether the event changes the workflow or evaluation plan.

## 10. Failure modes and degradation hypotheses

| Failure / HODP mechanism | Cause or precondition | Early indicator | Consequence | Detection method | Mitigation | Residual risk |
|---|---|---|---|---|---|---|
| Source omission | Inaccessible transcript, convenience sampling, or metadata failure | Candidate source absent without rationale; narrow viewpoint coverage | Biased or incomplete knowledge base | Corpus audit and access-failure review | CTL-001 | Unknown unavailable sources remain outside analysis |
| Context loss | Aggressive removal or thematic regrouping | High rate of restored qualifications; user cannot locate original reasoning | Misleading claims and overgeneralization | Source-to-output fidelity review | CTL-002, CTL-004 | Subtle rhetorical or cultural context may remain hard to encode |
| False consensus | Similar language treated as agreement | Disagreement register empty despite heterogeneous sources | Minority or conditional views disappear | Independent source comparison | CTL-003 | Reviewers may share the same interpretive bias |
| Unsupported synthesis | AI adds plausible connections or answers | Claim lacks direct support or combines incompatible sources | Derived artifact becomes ungrounded evidence | Claim–source audit | CTL-004 | Sampling may miss low-frequency errors |
| Procedural overreach | Descriptive material converted to action or SOP | Missing conditions; imperative language stronger than source | Users act on incomplete or unsafe instructions | Item-level action/SOP review | CTL-005 | Human reviewers may also overvalue procedural clarity |
| Automation bias | Reviewer sees polished output before forming an assessment | High agreement insensitive to seeded quality differences | Nominal rather than meaningful oversight | Human-first comparison and error probes | CTL-006 | Test behavior may differ from routine work |
| Review compression | Large corpus, deadline, or insufficient staffing | Falling review time; unexamined links; growing queue | Approval without substantive inspection | Workload and interaction evidence | CTL-007 | Review-time measures do not establish review quality |
| Skill atrophy | Repeated offloading of source analysis and synthesis | Declining unaided performance or slower recovery without AI | Reduced capacity to detect novel errors | Longitudinal unaided tasks | CTL-008 | Practice effects and task drift complicate attribution |
| Responsibility diffusion | Operator, reviewer, and system are treated as interchangeable | Conflicting accounts of who verified or released claims | Errors persist without accountable correction | Role interviews and record audit | CTL-009 | Formal ownership may still be culturally ineffective |
| Scope creep | Artifact used in new domains, populations, or decisions | Restrictions omitted; downstream action not anticipated in scope | Unvalidated and potentially harmful use | Use review and incident reports | CTL-011 | Public redistribution may limit enforceability |
| Correlated transformation error | One AI interpretation propagates through all output formats | Same unsupported claim appears in knowledge document, Q&A, action list, and SOP | Apparent corroboration across non-independent artifacts | Trace dependency chain in ART-008 | Audit at source-claim level, not output count | Shared human reviewer may reproduce the error |
| Novel or adversarial source form | Sarcasm, code-switching, poor transcript, adversarial instruction, or unusual genre | Incoherent classification or unexplained certainty | Misinterpretation and unsafe synthesis | Source-quality and anomaly review | Restrict, obtain better transcript, or require specialist interpretation | Some failures may remain undetectable |

These are hypotheses and vulnerabilities. HODP claims require repeated observations or credible historical evidence showing change over time.

## 11. Data and ethics

- **Data minimization and purpose limitation:** process only transcript content and metadata necessary for the approved inquiry. Do not collect viewer data or unrelated creator information. Restrict outputs to the recorded intended use.
- **Consent or other legitimate basis:** record the lawful and ethical basis for accessing, processing, quoting, and redistributing each source. Public accessibility does not automatically permit unrestricted reuse or remove contextual-integrity concerns.
- **Privacy, confidentiality, and security:** exclude or protect personal, sensitive, or confidential speech. Apply access controls to restricted sources and derived artifacts. Do not use an external AI service with sensitive material unless data handling is authorized.
- **Bias and distributional considerations:** document language, geography, platform, creator-selection, transcript-availability, and accessibility biases. Do not interpret source frequency as population consensus.
- **Affected-stakeholder participation:** for consequential uses, include people affected by the derived recommendations in defining acceptable outcomes, contestability, and release restrictions.
- **Ethics / organizational review:** required according to institution, jurisdiction, participant involvement, data sensitivity, and consequence. Repository inclusion is not ethics approval.
- **Known dual-use or misuse concerns:** decontextualized persuasion, fabricated consensus, unauthorized voice appropriation, misleading training material, and conversion of descriptive content into unsafe instructions.
- **Copyright and attribution:** use only the material necessary for analysis, prefer paraphrase and short compliant excerpts, preserve attribution, and do not redistribute full transcripts without permission or another lawful basis.

## 12. Evaluation linkage

### Evaluation approach

Evaluation should combine artifact audit, observed review behavior, human explanation, stakeholder assessment, and—where HODP is studied—longitudinal measurement. Output quality alone is insufficient.

| Evaluation question | Construct | Measure ID | Data source | Comparison / threshold | Responsible evaluator |
|---|---|---|---|---|---|
| Are material claims supported and correctly attributed? | Fidelity / provenance | MSR-KT-01 | ART-008, source transcripts, independent audit | Compare with source spans; report error types and uncertainty rather than assume a universal threshold | Independent evaluator with domain input |
| Are material arguments, qualifications, counterexamples, and boundaries retained? | Coverage / context preservation | MSR-KT-02 | Source coding and ART-003/ART-004 | Compare against a human-reviewed source-content inventory | Independent evaluator |
| Are disagreements and missing information visible? | Epistemic diversity / uncertainty | MSR-KT-03 | ART-007, source comparison, user task | Compare detected source conflicts with those represented in outputs | Independent evaluator / affected-stakeholder reviewer |
| Do action and SOP artifacts exceed source support? | Procedural validity | MSR-KT-04 | ART-005/ART-006 and item-level source audit | Every item inspected; unsupported or condition-stripped items reported separately | Domain reviewer independent of generation where feasible |
| Can downstream users trace and contest claims? | Traceability / contestability | MSR-KT-05 | Structured trace task, correction exercise, participant report | Completion, accuracy, time, failure points, and accessibility barriers | Usability researcher / evaluator |
| Do humans meaningfully exercise consequential judgment? | HJRF conditions and behavior | MSR-KT-06 | JDG records, observations, rationale, corrections, deferrals, rejections | Compare formal approvals with observed ability to explain, alter, stop, and recover | Independent evaluator |
| What effort and capability does substantive review require? | Workload / competence | MSR-KT-07 | Review time, workload instrument, interviews, performance | Compare workflow conditions and corpus sizes; report distributions | Human-factors evaluator |
| Does repeated use change source consultation, error detection, or unaided synthesis? | HODP / skill retention | MSR-KT-08 | Repeated measures, interaction evidence, unaided tasks | Compare baseline and follow-ups while accounting for model, task, training, and workload changes | Longitudinal study lead |
| Who benefits or bears error and exclusion? | Stakeholder impact / distributional effect | MSR-KT-09 | Interviews, incident reports, subgroup analysis | Stakeholder-defined criteria; no single aggregate score | Ethics / stakeholder evaluator |

### Recommended study logic

For initial evaluation, use a bounded corpus with lawful public access and a pre-specified set of material source claims. Compare at least the proposed full-checkpoint workflow with a credible baseline such as unaided human restructuring or AI restructuring with the existing level of ordinary review. Allocation, participant expertise, task equivalence, and learning effects must be documented.

Evaluation should include routine material, disagreement, missing-condition cases, and ethically designed error probes. If seeded errors are used, protect participants and downstream users, disclose the procedure as required, and prevent test artifacts from release. Qualitative review should examine why people accepted, corrected, or rejected transformations—not only how often.

No certification threshold is defined in this proposed specification. Pilot evidence should establish measure feasibility and inform context-specific interpretation rules before confirmatory claims are made. A separate evaluation plan should be registered before empirical use.

## 13. HJRF relationship, assumptions, and open questions

### HJRF relationship

The workflow is designed around the following retained human judgments:

- **Epistemic:** source inclusion, materiality, fidelity, completeness, disagreement, and claim support.
- **Contextual:** intended use, population, domain terms, cultural meaning, and applicability of source content.
- **Normative:** tradeoffs among fidelity, brevity, accessibility, and actionability; acceptable residual risk; treatment of minority views.
- **Procedural:** transformation categories, audit scope, escalation, abstention, and correction.
- **Accountable:** authorization of action/SOP artifacts and final release or restriction.

The AI performs high-volume representational work—segmentation, provisional classification, grouping, extraction, comparison, drafting, and link generation. It does not receive authority to define purpose, determine sufficient evidence for consequential use, authorize procedures, close high-stakes escalations, or release the artifact.

HJRF retention conditions are operationalized as follows:

| HJRF condition | Workflow provision | Evidence required |
|---|---|---|
| Awareness | Consequential judgments are identified as JDG-001 through JDG-008 | Reviewer can identify the judgment and likely consequences |
| Information access | Sources, transformations, uncertainty, disagreement, system details, and alternatives are visible | Successful trace tasks and observed evidence consultation |
| Competence | Domain review and role qualifications are recorded | Relevant expertise evidence and performance on representative cases |
| Time and attention | Review capacity is planned; deferral is permitted | Workload, review-time distribution, and deferred cases |
| Authority | Humans can revise, reject, abstain, restrict, withdraw, and stop | Observable interventions that alter workflow or outputs |
| Independence | Human-first review may occur before AI advice; release owner is named | Disagreement without penalty and sensitivity to AI quality |
| Traceability | ART-008 and ART-009 connect claims, sources, transformations, and decisions | Independent reconstruction of sampled claims and decisions |
| Feedback | Corrections and downstream contestation feed new versions | Documented correction cycles and changed later decisions |

The specification supports these conditions; only empirical evidence can show that they are present in practice.

### HODP risk mitigation summary

HODP mitigation combines provenance, active review, independent assessment, workload protection, unaided capability checks, explicit role ownership, version control, and downstream correction. These controls target the pathway from acceptable routine assistance to compressed review, cognitive offloading, approval normalization, opacity, and responsibility diffusion.

Mitigation is not assumed effective because it exists on paper. Longitudinal evaluation must test whether controls are used, whether they improve detection and intervention, and whether they themselves become ritualized. A stable approval rate, by itself, is not evidence of stable oversight.

### Assumptions

- Transcripts are lawfully and ethically accessible for the approved purpose.
- Source positions can be referenced with stable locations or adequately documented substitutes.
- At least one person has sufficient inquiry and domain competence to review material transformations.
- The AI system can operate on the authorized corpus without violating data-handling requirements.
- Derived artifacts remain distinguishable from original evidence.

### Operational constraints

- Transcript accuracy and timestamp quality vary.
- Model behavior may not be reproducible across versions or providers.
- Full source redistribution may be restricted.
- Human review capacity limits corpus and output size.
- Multilingual, multimodal, culturally situated, or highly technical content may require specialist review beyond transcript text.

### Open questions

- Which review pattern best preserves independent judgment without duplicating all transformation labor?
- How should a risk-stratified claim sample expand after different kinds of detected error?
- When, if ever, can material from multiple sources support a synthesized SOP rather than a collection of source-specific practices?
- Which provenance presentation best supports real downstream contestation rather than formal traceability alone?
- How do expertise, workload, AI reliability, and output fluency interact with judgment retention?
- What observation period and task design can distinguish skill atrophy from task learning, model change, or source variation?
- Can human-first assessment reduce automation bias without making the workflow impractical?

### Conditions that invalidate this specification

This specification is not fit for a use when sources cannot be lawfully inspected; material claims cannot be traced; no qualified human can exercise release authority; the output will autonomously trigger consequential action; affected people lack required recourse; or the workflow is used as a substitute for professional diagnosis, legal judgment, clinical guidance, or another regulated decision without a separately validated and governed protocol.

## 14. Version and change record

| Version | Date | Change | Rationale / evidence | Author / reviewer |
|---|---|---|---|---|
| 0.1 | 2026-07-27 | Initial proposed specification for the Knowledge Transformation Workflow using `video-knowledge` as the implementation example | Portfolio architecture approved; specification derived from the existing workflow mapping and repository template | Project contributors / pending review |
