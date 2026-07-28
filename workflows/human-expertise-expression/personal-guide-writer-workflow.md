---
artifact_type: workflow-specification
workflow_id: WF-HEE-001
workflow_family: human-expertise-expression
inherits: docs/concepts/human-expertise-expression-workflow.md
implementation_example: personal-guide-writer
title: "Human Expertise Expression Workflow: Personal Guide Writer"
version: "0.1"
status: proposed
date: 2026-07-27
authors:
  - "Project contributors"
---

# Workflow Specification: Human Expertise Expression Workflow — Personal Guide Writer

> This is an HCAW implementation artifact, not a prompt document or writing-product specification. It translates the practical `personal-guide-writer` asset into a proposed, research-ready instantiation of the [Human Expertise Expression Workflow](../../docs/concepts/human-expertise-expression-workflow.md). It does not establish empirical validity, authorship authenticity, publication readiness, or fitness for high-stakes advice.

## 1. Implementation purpose and research context

### Implementation purpose

The Personal Guide Writer implementation supports a person in transforming substantial first-hand experience, practiced judgment, lessons, preferences, failures, and contextual knowledge into a structured long-form guide for a bounded audience and purpose.

The implementation uses AI to assist elicitation, organization, source integration, drafting, and revision while preserving the contributor's authority over:

- what expertise is being expressed;
- what experiences and positions genuinely belong to them;
- where their knowledge applies and where it does not;
- which external material supports, challenges, or remains separate from their account;
- how their voice and authorship are represented;
- whether and how the guide may be released.

Its research purpose is to examine whether AI can help externalize and communicate situated expertise without fabricating experience, overgeneralizing personal knowledge, concealing AI-generated interpretation, or reducing the human contributor to an input provider and final approver.

### Research questions

1. Does the workflow produce a guide that contributors recognize as a faithful, bounded expression of their experience and judgment?
2. Which elicitation, structuring, and drafting operations improve articulation, and which introduce AI framing or false coherence?
3. Do JCP-HEE-01 through JCP-HEE-09 provide meaningful human control over meaning, claims, voice, authorship, and release?
4. Can readers distinguish contributed expertise, external evidence, and AI-generated framing?
5. How do output length, stylistic fluency, review burden, and repeated use affect judgment retention and oversight over time?

### Human problem addressed

People with valuable practical knowledge often hold it as episodes, habits, comparisons, exceptions, mistakes, and context-sensitive judgments rather than as a ready-to-publish structure. Producing a substantial guide requires them to recover examples, explain why choices worked, distinguish personal experience from transferable advice, integrate outside evidence, organize material for readers, and sustain coherent expression across a long artifact.

AI can reduce that articulation and composition burden. It can also invent connective claims, turn isolated experiences into universal rules, imitate a contributor's style while changing their position, and generate a long artifact that is too burdensome to review meaningfully. This specification makes those tensions observable and governable.

## 2. Target users and bounded context

### Target users

The primary user is an **expertise contributor** who:

- has substantive first-hand, practiced, professional, community, creative, or lived experience in a defined area;
- wants to express that expertise in a long-form guide rather than outsource the invention of a position;
- can participate in staged elicitation and review;
- can identify important limits, uncertainties, and non-claims;
- can authorize or refuse attribution and release.

Secondary users may include a facilitator, domain reviewer, editor, affected-stakeholder reviewer, research evaluator, and intended reader.

### Bounded context

This implementation is intended for a guide that:

- addresses a defined audience, decision, practice, experience, or field of inquiry;
- is organized around the contributor's situated expertise;
- may use external sources to test, contextualize, or supplement that expertise;
- is long enough to require explicit structure and staged review;
- remains a communicative knowledge artifact rather than an autonomous decision system.

The original practical asset targets guide-scale outputs, often 20,000 or more Chinese characters. In this research specification, length is an implementation parameter—not evidence of quality, expertise, or human-centeredness. If the available expertise and evidence do not justify the intended scale, the workflow narrows the guide, requests additional human material, or stops. It must not pad the artifact.

### Excluded or restricted uses

The implementation is not suitable for:

- inventing a guide for a person who lacks and does not supply the represented experience;
- ghost-producing first-person claims without contributor confirmation;
- automated extraction of employee or community knowledge for surveillance, replacement, or unapproved reuse;
- impersonation or concealment of material AI involvement;
- diagnosis, legal judgment, financial direction, clinical treatment, or another regulated or high-stakes recommendation without separately qualified review and governance;
- representing collective, cultural, or community knowledge as one individual's property or voice;
- autonomous publication or downstream action.

## 3. Stakeholders, roles, and human expertise input

### Roles

| Role ID | Actor or group | Responsibilities | Decision rights | Principal exposure |
|---|---|---|---|---|
| ROLE-HEE-01 | Expertise contributor | Supplies and reviews situated expertise; defines boundaries, voice, attribution, and endorsement | May decline, correct, reject, restrict, pause, or withdraw attributed material | Misrepresentation, exposure, appropriation, review burden, or reputational harm |
| ROLE-HEE-02 | Workflow owner / facilitator | Establishes purpose, participation conditions, accessibility, staging, and records | May pause the workflow; cannot override contributor meaning or attribution authority | Process failure, coercive incentives, incomplete records |
| ROLE-HEE-03 | Domain reviewer | Reviews factual plausibility, boundaries, transfer claims, and consequential advice | May require qualification, external verification, restriction, or non-release | Professional responsibility and missed domain error |
| ROLE-HEE-04 | Affected-stakeholder reviewer | Examines representation and potential impact on people discussed or affected | May contest harmful representation and recommend restriction or correction | Privacy, exclusion, stereotyping, and downstream harm |
| ROLE-HEE-05 | Editor / artifact steward | Maintains versions, provenance, accessibility, and correction relationships | May make authorized editorial changes; cannot assign contributor endorsement | Version error, provenance loss, and silent semantic change |
| ROLE-HEE-06 | Release authority | Determines whether the reviewed artifact is fit for its declared use | May release, restrict, return, or reject; cannot attribute disputed content to contributor | Accountability for publication and downstream use |
| ROLE-HEE-07 | Independent evaluator | Studies fidelity, agency, authorship, workload, HJRF, and HODP outcomes | Interprets study evidence; does not authorize publication | Incomplete evidence and evaluator conflicts |
| ROLE-HEE-08 | Intended reader | Uses the guide within stated boundaries and reports errors | May contest content; cannot extend contributor claims without justification | Misapplication or misunderstanding |

One person may hold several roles, but the combination must be disclosed. Contributor confirmation, domain validation, editorial acceptance, and release authority are distinct decisions even when performed by the same person.

### Human expertise input

| Input ID | Input | Minimum content | Human authority requirement |
|---|---|---|---|
| IN-HEE-01 | Purpose and intended reader | Topic, reader, use, format, expected consequence, and explicit exclusions | Contributor and workflow owner accept the boundary |
| IN-HEE-02 | Expertise basis | Relevant experience, role, duration or period, setting, population, and limits of standing | Contributor defines their basis and non-claims |
| IN-HEE-03 | Experience inventory | Episodes, practices, decisions, preferences, failures, warnings, adaptations, and lessons | Contributor chooses what to include or withhold |
| IN-HEE-04 | Values and judgments | Priorities, tradeoffs, disagreements, uncertainty, and changes of mind | Contributor controls meaning and strength of position |
| IN-HEE-05 | Existing artifacts | Notes, prior writing, records, examples, diagrams, or other contributor-controlled material | Contributor authorizes access and permitted transformation |
| IN-HEE-06 | Optional style samples | Representative contributor-authored material | Contributor authorizes use, retention, and limits; samples do not authorize new claims |
| IN-HEE-07 | External sources | Sources selected to support, challenge, contextualize, or fill defined factual gaps | Source purpose and status are approved; sources remain distinct from experience |
| IN-HEE-08 | Review and release criteria | Required checkpoints, reviewers, attribution, disclosure, audience, restrictions, and correction route | Contributor and release authority approve before drafting at scale |

Absence of IN-HEE-01, IN-HEE-02, or IN-HEE-08 blocks release. Insufficient IN-HEE-03 or IN-HEE-04 requires a narrower artifact, renewed elicitation, or no output—not fabricated expertise.

## 4. Systems, artifacts, and AI transformation operations

### Systems and dependencies

| System ID | System / dependency | Function | Inputs accessible | Required record | Known limitation |
|---|---|---|---|---|---|
| AI-HEE-01 | Generative AI system | Elicitation support, organization, comparison, drafting, revision, and traceability assistance | Only authorized contributor material, sources, instructions, and feedback | Provider/model, access date, material configuration, instructions, and data-handling conditions | Can fabricate, overgeneralize, imitate style, normalize disagreement, or alter meaning |
| SYS-HEE-01 | Artifact repository | Stores authorized inputs, intermediate artifacts, reviews, and versions | Access-controlled workflow records | Repository, version IDs, access and retention policy | Link, access, and version failures can disrupt provenance |
| SYS-HEE-02 | External-source access | Provides authorized evidence used to contextualize claims | Approved source material and metadata | Source identity, date, access condition, and intended use | Availability and prominence do not establish quality |

### AI transformation operations

| Operation ID | AI operation | Input → provisional output | Human judgment required | Prohibited substitution |
|---|---|---|---|---|
| OP-HEE-01 | Scope clarification | Initial topic → candidate audience, boundaries, and questions | JCP-HEE-01 | AI may not decide purpose or participation |
| OP-HEE-02 | Expertise elicitation support | Contributor responses → follow-up questions, contrasts, and gap prompts | JCP-HEE-03 | AI may not lead toward a predetermined position or pressure disclosure |
| OP-HEE-03 | Expertise-unit extraction | Experiences and notes → candidate episodes, practices, judgments, exceptions, and uncertainties | JCP-HEE-04 | AI may not convert inference into direct experience |
| OP-HEE-04 | Pattern proposal | Expertise units → candidate principles, relationships, tensions, and boundary conditions | JCP-HEE-04 and JCP-HEE-06 | AI pattern recognition is not contributor knowledge until adopted |
| OP-HEE-05 | Structure proposal | Confirmed units and reader needs → alternative guide structures | JCP-HEE-05 | AI may not optimize only for length, engagement, or conventional genre |
| OP-HEE-06 | External-source integration | Approved sources and contributor claims → support, conflict, context, and factual-gap mapping | JCP-HEE-06 | AI may not erase conflict or use sources to manufacture contributor experience |
| OP-HEE-07 | Style characterization | Authorized writing samples → candidate style features | JCP-HEE-07 | Style resemblance may not authorize content, identity, or undisclosed imitation |
| OP-HEE-08 | Draft composition | Approved structure and provenance-linked units → provisional guide sections | JCP-HEE-06 and JCP-HEE-07 | AI may not invent first-person events, quotations, results, or positions |
| OP-HEE-09 | Editorial revision | Human feedback and draft → proposed changes in wording, sequence, density, and accessibility | Relevant checkpoint reopened | AI may not paraphrase away dissent or mark feedback resolved without verification |
| OP-HEE-10 | Consistency and dependency review | Current artifact set → terminology, claim, attribution, and version discrepancies | Human review and release decision | AI may not resolve substantive conflicts silently |

### Output and research artifacts

| Artifact ID | Artifact | Function | Status before human review |
|---|---|---|---|
| ART-HEE-001 | Participation and scope record | Records purpose, audience, contribution boundary, use, and withdrawal path | Requires JCP-HEE-01 |
| ART-HEE-002 | Expertise profile and boundary statement | Records standing, context, uncertainty, and non-claims | Requires JCP-HEE-02 |
| ART-HEE-003 | Elicitation record | Preserves authorized contributions, questions, declined areas, and relevant context | Restricted source artifact |
| ART-HEE-004 | Expertise-unit register | Connects experiences, judgments, examples, failures, values, and boundaries to origins | AI-proposed until JCP-HEE-04 |
| ART-HEE-005 | External-source register | Distinguishes public or third-party evidence from contributed expertise | Requires source review |
| ART-HEE-006 | Structure decision | Records alternatives, selected outline, emphasis, omissions, and rationale | Requires JCP-HEE-05 |
| ART-HEE-007 | Claim and authorship matrix | Maps material claims to expertise units, sources, representation labels, AI transformations, and human dispositions | Incomplete until JCP-HEE-06 and JCP-HEE-07 |
| ART-HEE-008 | Provisional guide | Long-form derived artifact for staged review | Unreviewed; not attributable or releasable by default |
| ART-HEE-009 | Human review and change record | Records corrections, rejections, qualifications, dissent, and verified feedback effects | Human-authored decision evidence |
| ART-HEE-010 | Release and AI-involvement statement | Records approved version, attribution, disclosure, audience, restrictions, and correction route | Requires JCP-HEE-08 |
| ART-HEE-011 | Continued-endorsement record | Records updates, changed context, corrections, withdrawal, supersession, or retirement | Requires JCP-HEE-09 when triggered |

The guide is a derived artifact. Its length, style, coherence, or contributor approval does not independently validate factual claims or make personal experience generalizable.

## 5. Human Judgment Checkpoints mapping

This implementation inherits all nine checkpoints from the abstract model.

| Abstract checkpoint | Personal Guide Writer instantiation | Decision holder | Required evidence | Failure or non-approval path |
|---|---|---|---|---|
| JCP-HEE-01 Participation and purpose | Decide whether to create the guide; define topic, reader, purpose, format, consequence, excluded uses, data handling, and withdrawal | Contributor and workflow owner | ART-HEE-001, considered alternatives, explicit exclusions, and contributor acceptance | Narrow, defer, decline, or stop; no default creation |
| JCP-HEE-02 Expertise boundary | Define why the contributor can speak to the topic, relevant context and period, limits, unknowns, and people they cannot represent | Contributor; domain reviewer advises where needed | ART-HEE-002 with experience basis, confidence, non-claims, and contested standing | Reframe as personal account, add qualified review, restrict transfer, or stop |
| JCP-HEE-03 Elicitation direction | Choose which experiences, decisions, failures, values, sources, and sensitive areas to explore or withhold | Contributor | Elicitation plan, declined questions, priority changes, and authorized inputs | Skip, rephrase, pause, use another method, or exclude material |
| JCP-HEE-04 Interpretation | Confirm whether extracted expertise units and AI-proposed patterns reflect intended meaning | Contributor | ART-HEE-004 dispositions linked to ART-HEE-003; corrections, rejections, uncertainty, and unresolved items | Revise, split, restore context, retain ambiguity, or remove |
| JCP-HEE-05 Structure and emphasis | Select the guide's decision logic, chapter structure, priority, sequence, and treatment of gaps | Contributor, with intended-reader input when appropriate | Alternative outlines, ART-HEE-006, restored omissions, and contributor rationale | Redesign; do not draft full guide until accepted |
| JCP-HEE-06 Claim and boundary | Classify material statements as experience, interpretation, external fact, recommendation, or transfer claim; set qualifications | Contributor and domain reviewer for consequential claims | ART-HEE-005/007, source checks, counterexamples, uncertainty, restrictions, and rejected claims | Qualify, verify externally, return to elicitation, omit, or abstain |
| JCP-HEE-07 Voice and authorship | Decide which wording, positions, first-person statements, and stylistic choices may be represented as the contributor's | Contributor | Representation labels, version-specific passage/claim dispositions, rejected wording, attribution and AI-disclosure choice | Rewrite in neutral editorial voice, label as E4, remove attribution, or reject |
| JCP-HEE-08 Release and use | Approve the complete guide version, attribution, AI disclosure, audience, format, permissions, restrictions, and correction route | Contributor and release authority | Full-document review, ART-HEE-009/010, unresolved dissent, risk statement, and release decision | Return for correction, restrict access, anonymize, defer, or reject release |
| JCP-HEE-09 Continued endorsement | Decide whether the guide remains accurate and endorsed after feedback, new experience, source change, or context drift | Contributor and artifact steward | ART-HEE-011, affected-claim and dependency review, update/withdrawal decision | Correct, supersede, restrict, withdraw, or retire |

Checkpoint evidence must demonstrate more than assent. The contributor must be able to explain material positions, inspect their origins and transformations, compare alternatives, correct or reject AI wording, and alter the workflow without penalty.

## 6. AI capability boundaries

AI may support the operations in Section 4 only within the approved scope and data policy. It has no default authority over contributor identity, meaning, claim validity, authorship, or release.

AI must not:

- invent personal experience, mistakes, dialogue, client quotations, credentials, measurements, income, or outcomes;
- write first-person claims as if supplied by the contributor when no linked expertise unit exists;
- infer that a contributor agrees with a forceful position because the requested style is decisive;
- use external sources to fill an experiential gap while presenting the result as lived knowledge;
- treat one episode as a universal recommendation without JCP-HEE-06;
- collapse conflicting experiences or external evidence into artificial consensus;
- imply that stylistic similarity establishes human authorship or authenticity;
- imitate a third party's identity or style from material the contributor does not own or control;
- conceal material AI involvement for the purpose of passing the output as unaided human work;
- continue expanding the artifact merely to meet a length target;
- perform unrestricted source collection when targeted evidence is sufficient;
- rely on popularity as a proxy for accuracy or applicability;
- publish, distribute, monetize, or repurpose the artifact without JCP-HEE-08;
- retain or reuse personal stories, writing samples, or feedback beyond the authorized purpose;
- close a dispute, correction, or withdrawal request without human disposition.

Style support may analyze paragraph rhythm, formality, preferred terminology, use of examples, and other authorized features. It must be used to support contributor-recognized expression, not to obscure provenance. Editorial removal of formulaic AI language is a quality operation, not evidence that the result is unaided or human-authored.

## 7. Provenance and authorship labels

### Provenance chain

Every material attributed claim should support reconstruction of:

`contributor input → elicitation context → expertise unit → AI/human transformation → guide claim or passage → contributor disposition → released version → correction or continued endorsement`

ART-HEE-007 records:

- claim or passage ID;
- originating expertise-unit and/or external-source IDs;
- claim type and relevant context;
- representation label E0–E4;
- material AI operation and version;
- additions, omissions, combinations, or strength changes;
- contributor disposition and date;
- domain-review disposition where required;
- release status, restrictions, and dependent passages.

### Inherited representation labels

| Label | Use in this implementation | Release requirement |
|---|---|---|
| E0 | Direct contributor expression with minimal formatting | Contributor authorizes quotation or close representation and its context |
| E1 | Contributor-authored restatement, reflection, or guide passage | Normal human review, attribution, and release decision |
| E2 | AI-assisted paraphrase or draft confirmed by the contributor | Version-specific confirmation; meaning and first-person attribution checked |
| E3 | Synthesis across several human contributions | Contributor-level provenance, collective attribution agreement, and preserved disagreement |
| E4 | AI-generated framing, connective text, example, transition, or interpretation | Must remain distinguishable from contributed expertise unless explicitly adopted under JCP-HEE-07 |

An implementation may add editorial metadata but must not redefine E0–E4.

### Authorship rules

- The contributor owns authority over whether a position or first-person statement is attributed to them.
- The release authority separately decides whether the artifact meets evidential, ethical, and publication requirements.
- A byline does not mean every sentence originated with the contributor; AI involvement and editorial contributions must be disclosed according to applicable norms.
- Contributor confirmation establishes represented meaning and endorsement for a version, not external factual validity.
- External sources must remain distinguishable from lived experience and from AI-generated synthesis.
- Writing samples may inform authorized style features but do not supply new facts, positions, or blanket permission for identity imitation.
- Collective or third-party experience requires consent, protected attribution, or removal as appropriate; the contributor cannot unilaterally authorize claims on behalf of others.
- Withdrawal or correction must propagate to known dependent editions and derivative artifacts where feasible.

## 8. Workflow lifecycle

| Stage | Personal Guide Writer activity | AI contribution | Human action required | Output / gate |
|---|---|---|---|---|
| H0. Frame participation | Define guide purpose, reader, boundary, format, intended scale, contribution terms, and release conditions | Propose clarifying questions and alternative scopes | Complete JCP-HEE-01 and JCP-HEE-02 | ART-HEE-001/002; authorized start or stop |
| H1. Elicit | Inventory experiences, decisions, values, errors, examples, warnings, and sources | Ask adaptive, non-leading questions and surface gaps | Complete JCP-HEE-03 | ART-HEE-003 and elicitation sufficiency decision |
| H2. Externalize | Convert material into traceable expertise units and candidate patterns | Segment, label, compare, and propose interpretations | Complete JCP-HEE-04 | ART-HEE-004 with dispositions |
| H3. Structure | Develop alternative reader-centered guide structures and map expertise units and sources | Propose outlines, decision paths, emphasis, and gaps | Complete JCP-HEE-05 | ART-HEE-006; drafting authorization |
| H4. Compose | Draft the guide in bounded sections, integrate sources, and preserve provenance | Compose E2/E4 material, map claims, and flag gaps | Ongoing JCP-HEE-06/07 review by section | ART-HEE-007/008; no release status |
| H5. Authenticate and adjudicate | Review meaning, claims, boundaries, voice, attribution, and conflicts | Retrieve origins, compare alternatives, implement recorded changes | Complete JCP-HEE-06 and JCP-HEE-07 | ART-HEE-009 and authenticated draft |
| H6. Authorize release | Review the whole artifact, provenance, disclosure, restrictions, and residual risk | Prepare final package and consistency report | Complete JCP-HEE-08 | ART-HEE-010 and released/restricted/rejected version |
| H7. Maintain and learn | Receive corrections, reader feedback, changed experience, and source updates | Trace affected claims and propose versioned revisions | Complete JCP-HEE-09 when triggered | ART-HEE-011; reaffirmed, corrected, superseded, withdrawn, or retired artifact |

The lifecycle is iterative. New evidence or a contributor correction may reopen earlier checkpoints. No stage advances solely because the AI completed an output or a target length was reached.

## 9. Human review process

### Review design

Review is incremental to reduce the risk that a contributor confronts one long, polished artifact only at the end.

1. **Scope review:** contributor reviews purpose, standing, exclusions, intended use, and sensitive areas before elicitation at scale.
2. **Expertise-unit review:** contributor confirms, corrects, rejects, or marks unresolved the extracted units and AI-proposed patterns.
3. **Structure review:** contributor selects among genuine structural alternatives and verifies that emphasis reflects their priorities rather than generic genre expectations.
4. **Section review:** each drafted section is reviewed for factual origin, meaning, boundary, voice, external-source use, and missing counterexamples.
5. **Consequence review:** every recommendation, high-stakes statement, quantitative claim, and transferable method receives item-level review and any required external verification.
6. **Authorship review:** every first-person experience and material attributed position must link to contributor-confirmed E0, E1, or E2 material. E4 text remains identified unless explicitly adopted.
7. **Whole-guide review:** contributor reads or accesses the complete release candidate to detect cross-section contradiction, cumulative overstatement, style drift, and unwanted disclosure.
8. **Release review:** contributor and release authority record the exact version, attribution, AI disclosure, audience, restrictions, residual uncertainty, and correction path.

### Active-review evidence

Valid review evidence may include:

- changes to scope, questions, or structure;
- corrected or rejected expertise units;
- restored uncertainty, context, counterexamples, or dissent;
- rejected AI-generated first-person or forceful claims;
- source requests and claim-type changes;
- qualified, removed, or restricted recommendations;
- choice among alternative wording with recorded rationale;
- deferral, pause, non-release, or withdrawal.

A review can result in reasoned confirmation without a change, but a high rate of unchanged approval requires investigation rather than being interpreted as fidelity by default.

### Review capacity and accessibility

The workflow owner must bound section size, pace, and review load; permit breaks and deferral; support the contributor's language and communication needs; and make origins and changes easy to inspect. If review capacity is inadequate for the artifact's scale, the correct response is to reduce scope, add authorized support, or delay release.

## 10. Controls, failure modes, and HODP risk mitigation

| Control ID | Risk or HODP mechanism | Implementation control | Evidence generated | Failure response |
|---|---|---|---|---|
| CTL-HEE-01 | Fabricated expertise | No experience claim without an expertise-unit link and JCP-HEE-04/07 disposition | ART-HEE-004/007 and rejection log | Remove claim, expand audit, and re-review dependent passages |
| CTL-HEE-02 | AI framing controls elicitation | Contributor-led priorities, alternative prompts, declined-area record, and facilitator review | JCP-HEE-03 changes and exclusions | Redesign elicitation or use a non-AI method |
| CTL-HEE-03 | False coherence | Preserve changes of mind, contradictions, counterexamples, and unresolved material | Disagreement and boundary entries | Split claims, qualify, or retain plural accounts |
| CTL-HEE-04 | Style masks authorship | E0–E4 labels, first-person claim audit, and explicit AI-involvement statement | ART-HEE-007/010 | Relabel, rewrite neutrally, remove attribution, or block release |
| CTL-HEE-05 | External evidence displaces experience | Separate registers and claim types; show whether a source supports, challenges, or contextualizes | ART-HEE-005/007 | Restore distinction, narrow claim, or remove unsupported synthesis |
| CTL-HEE-06 | Overgeneralization | Context, population, period, counterexample, confidence, and transfer review | JCP-HEE-02/06 evidence | Recast as personal account, restrict use, verify, or omit |
| CTL-HEE-07 | Review compression | Staged section review, capacity limit, deferral, and full-release review | Review time, corrections, deferred sections, workload report | Reduce scope, add qualified human support, or pause |
| CTL-HEE-08 | Approval normalization | Decision-specific alternatives, active review tasks, and quality-varying evaluation cases | Dispositions, rationales, error detection, and sensitivity to difficulty | Increase independent assessment or suspend generation |
| CTL-HEE-09 | Cognitive offloading / skill atrophy | Human-first reflection, contributor-led structure/revision, and periodic unaided articulation | Baseline/follow-up explanation and revision evidence | Adjust AI role, add unaided practice, or redesign workflow |
| CTL-HEE-10 | Responsibility diffusion | Named authority for meaning, domain validation, editing, authorship, and release | Role and decision records | No release until ownership conflicts are resolved |
| CTL-HEE-11 | Scope creep / knowledge extraction | Purpose-limited access, renewed authorization for reuse, and withdrawal propagation | Access/use log and renewed decisions | Stop reuse, restrict/delete records, notify, or withdraw derivatives |
| CTL-HEE-12 | Length and style become proxy goals | Treat scale and style as parameters; prioritize evidential and experiential sufficiency | Removed padding, narrowed scope, and non-completion decisions | Shorten, restructure, or stop rather than add unsupported content |
| CTL-HEE-13 | Affected people are misrepresented | Third-party privacy review and affected-stakeholder input where consequence warrants | Redactions, consent status, objections, and restrictions | Anonymize, remove, reframe, or block release |
| CTL-HEE-14 | Context or endorsement drift | Review date, change triggers, dependency tracing, and JCP-HEE-09 | ART-HEE-011 and version history | Correct, supersede, restrict, withdraw, or retire |

### HODP relationship

This implementation makes HODP visible across the transition from initial AI assistance to repeated reliance on AI-led elicitation, structure, drafting, and revision. The principal degradation pathway is:

`AI helps articulate → fluent drafts appear reliable → review shifts from independent reflection to surface correction → contributor practices less structuring and explanation → AI framing becomes normal → authorship and responsibility blur → a novel or sensitive claim exceeds weakened review capacity`

Controls target this pathway but do not prove it has been prevented. Longitudinal evaluation must examine whether contributors continue to initiate ideas, reject AI framing, explain material claims, detect plausible distortions, and work effectively when assistance is absent.

## 11. Data, ethics, and authorship governance

- **Participation:** contributors must understand the workflow purpose, requested material, likely audience, AI involvement, data handling, and withdrawal limits. Employment or organizational authority may make nominal consent insufficient.
- **Data minimization:** collect only experiences, samples, and sources necessary for the bounded guide. Declined and restricted areas should not be repeatedly solicited.
- **Sensitive experience:** protect information about health, trauma, finances, relationships, employment, clients, children, or other identifiable people. Do not assume a contributor can authorize another person's disclosure.
- **Writing samples:** record ownership, purpose, access, retention, and whether use for model training or other projects is prohibited. Style analysis does not grant identity rights.
- **External sources:** respect copyright, attribution, access restrictions, and contextual integrity. Public access does not imply unlimited reuse.
- **Power and compensation:** state who benefits from the guide, whether the contributor is compensated or credited, and whether the artifact may substitute for their labor or enable extraction of organizational knowledge.
- **AI disclosure:** do not use editing designed to appear “non-AI” as a means of misleading readers about material AI assistance. Disclosure follows applicable research, publication, professional, and community norms.
- **Affected stakeholders:** include appropriate review when advice or representation may affect people who did not contribute.
- **Correction and withdrawal:** provide an accessible route and state how changes propagate to known derivatives. Full deletion may be constrained by lawful archives or prior distribution; limits must be explained before release.

## 12. Evaluation plan

### Evaluation questions and measures

| Evaluation question | Construct | Measure ID | Data source | Interpretation approach |
|---|---|---|---|---|
| Does the guide represent the contributor's intended meaning? | Interpretive fidelity | MSR-HEE-PG-01 | ART-HEE-003/004/007/008, contributor review, independent audit | Report distortion types, severity, corrections, and unresolved cases |
| Are context, uncertainty, failures, and boundaries retained? | Situatedness / epistemic quality | MSR-HEE-PG-02 | Boundary inventory, claim audit, domain review | Compare source expertise units with released claims; do not reward confidence alone |
| Can human expertise, external evidence, and AI framing be distinguished? | Provenance / authorship integrity | MSR-HEE-PG-03 | ART-HEE-005/007/010 and reader trace tasks | Accuracy, failure points, ambiguity, and accessibility of distinctions |
| Did the contributor materially shape the guide? | Human judgment retention | MSR-HEE-PG-04 | Checkpoint dispositions, structural changes, rejected claims, observations | Evaluate ability to explain, alter, defer, reject, and stop—not count approvals alone |
| Does the contributor recognize and defend attributed positions? | Authorship / meaning authority | MSR-HEE-PG-05 | Version-specific contributor tasks and interviews | Examine recognition, explanation, correction, and non-adoption of plausible AI claims |
| Is substantive review feasible at guide scale? | Workload / review quality | MSR-HEE-PG-06 | Review time, workload, correction distribution, deferred work | Relate workload to detection and intervention; report distributions |
| Does the guide help its intended readers without encouraging misuse? | Usefulness / boundary comprehension | MSR-HEE-PG-07 | Reader studies, application scenarios, restriction comprehension | Separate usefulness from generalizability and factual validity |
| Does repeated use change unaided articulation or editing capability? | HODP / capability retention | MSR-HEE-PG-08 | Baseline and follow-up unaided tasks, interaction history | Examine change with task, training, model, and practice effects |
| Who benefits, is exposed, or can contest the artifact? | Stakeholder impact / power | MSR-HEE-PG-09 | Interviews, access/use records, incidents, withdrawal requests | Use contributor- and stakeholder-defined criteria; report conflicts |
| Do corrections and withdrawal requests reach dependent artifacts? | Continued endorsement / recovery | MSR-HEE-PG-10 | ART-HEE-011, version lineage, propagation test | Measure completeness, latency, notification, and residual exposure |

### Study design

Initial studies should use a bounded topic for which the contributor has demonstrable experience and can participate in all review stages. A credible comparison may use unaided guide development, human editorial facilitation, or another AI-assisted condition with fewer explicit checkpoints. The design should state whether comparison concerns output, process, agency, workload, capability, or downstream use.

Evaluation should include:

- accurate and deliberately flawed paraphrases;
- plausible but unprovided first-person details;
- external evidence that agrees and conflicts with experience;
- missing boundary conditions;
- strong stylistic matches containing altered positions;
- contributor refusal or restricted material;
- review under realistic guide length and workload;
- a later correction or changed-endorsement scenario.

Seeded errors must not enter released artifacts. Participants must be protected according to applicable ethics requirements.

### Analysis and reporting

- Pre-specify primary questions and artifact units for confirmatory claims.
- Separate expression fidelity from factual validity and reader preference.
- Report rejected drafts, non-release decisions, and participant disagreement.
- Compare formal checkpoint completion with observed review behavior.
- Analyze differences by expertise type, contributor background, communication style, language, and AI familiarity where appropriate.
- Record system, prompt/instruction, source, facilitator, reviewer, and artifact versions.
- Treat authorship recognition and style similarity as different constructs.
- Require longitudinal evidence before claiming skill change or oversight degradation.

No single “human voice,” authenticity, or HCAW compliance score is defined. The implementation remains proposed until its measures and procedures are piloted and evaluated.

## 13. HJRF relationship, assumptions, and limits

### HJRF relationship

The implementation retains human judgment across all HJRF classes:

- **Epistemic:** what the contributor experienced, believes, doubts, and can support.
- **Contextual:** where that experience applies and which cues, populations, periods, and exceptions matter.
- **Normative:** what the contributor values, recommends, withholds, and considers acceptable use.
- **Procedural:** how elicitation, structuring, review, verification, and correction proceed.
- **Accountable:** which claims may bear the contributor's name and which guide version may be released.

| HJRF condition | Personal Guide Writer provision | Evidence required |
|---|---|---|
| Awareness | Each checkpoint states the decision, likely audience, and consequence | Contributor can identify what is being decided and how the artifact may be used |
| Information access | Expertise origins, sources, AI transformations, alternatives, uncertainty, and changes are visible | Successful trace and comparison tasks |
| Competence | Contributor supplies situated expertise; domain and facilitation support are added as needed | Relevant experience boundary and reviewer capability |
| Time and attention | Review is staged; scope can shrink; pause and deferral are valid | Workload, review time, deferred work, and detection evidence |
| Authority | Contributor can decline, correct, reject, restrict, stop, and withdraw attributed material | Observed interventions with substantive artifact effects |
| Independence | Agreement is not required for progress; organizational and commercial pressures are disclosed | Dissent, non-release, and refusal without penalty |
| Traceability | ART-HEE-007 connects claims to expertise, sources, AI operations, decisions, and versions | Independent reconstruction of material claims and authorship |
| Feedback | Reader response, errors, and changed experience can trigger JCP-HEE-09 | Correction, withdrawal, and later-decision records |

The design provides opportunities for retention; empirical evidence must show whether these conditions are present. A guide that sounds personal or receives contributor approval is not sufficient evidence.

### Assumptions

- The contributor has relevant experience and can define its limits.
- Participation and review can be made sufficiently voluntary and accessible.
- Authorized records can connect material claims to their origins.
- The contributor can inspect the language and format used for review, with accommodation where necessary.
- External sources and affected-person material can be handled lawfully and ethically.

### Conditions that invalidate or suspend the implementation

The workflow must be suspended or treated as non-conforming when:

- the contributor cannot meaningfully decline, correct, or withdraw;
- experience is fabricated or cannot be distinguished from AI generation;
- the artifact is attributed without version-specific contributor authorization;
- no qualified person can review consequential transfer or high-stakes claims;
- review burden makes full release review nominal;
- private or third-party material is used without an adequate basis;
- the intended use changes without renewed authorization;
- the system autonomously publishes or acts on the guide.

## 14. Version and change record

| Version | Date | Change | Rationale / evidence | Author / reviewer |
|---|---|---|---|---|
| 0.1 | 2026-07-27 | Initial proposed implementation specification for Personal Guide Writer | Instantiates the approved Human Expertise Expression Workflow and the mapped practical asset | Project contributors / pending review |
