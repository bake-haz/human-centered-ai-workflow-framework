# Existing AI Skill and Agent Workflow Analysis

## Document status

- **Purpose:** preliminary mapping of existing practical AI workflow assets into the Human-Centered AI Workflow Framework
- **Mode:** understanding and classification only
- **Corpus reviewed:** six locally authored AI skills
- **Review date:** 2026-07-27
- **Evidence basis:** the prescriptive workflow contained in each `SKILL.md`
- **Not assessed:** execution logs, generated outputs, user interviews, outcome data, or empirical performance

This document does not introduce new constructs or revise the framework. It applies the existing [Human Judgment Retention Framework (HJRF)](../concepts/human-judgment-retention.md) and [Human Oversight Degradation Pathway (HODP)](../concepts/oversight-degradation.md) as analytical lenses.

## 1. Scope and interpretation rules

The reviewed assets are:

1. `youtube-parenting-research`
2. `youtube-curation`
3. `video-knowledge`
4. `personal-guide-writer`
5. `long-form-writer`
6. `guide-plus`

No separately authored agent workflow was found in the reviewed local asset set. System-provided skills and integration skills were excluded because they are infrastructure or third-party capabilities rather than part of the authored workflow corpus.

The analysis distinguishes three kinds of statements:

- **Specified:** directly required by the asset instructions.
- **Implied:** necessary for responsible use, but not established as an explicit workflow step.
- **Analytical risk:** a plausible HODP-related failure mechanism inferred from the workflow design. It is not evidence that degradation has occurred.

Because the source assets are instructions rather than records of practice, this document maps the **prescribed workflow**. Claims about actual judgment retention, oversight quality, or outcomes would require completed workflow specifications, observed cases, and evaluation evidence.

## 2. Portfolio-level workflow map

The six assets form a connected knowledge-transformation portfolio rather than a flat prompt collection.

| Workflow | Primary classification | Main transformation | Typical relationship to other assets |
|---|---|---|---|
| `youtube-parenting-research` | Domain research and corpus construction | Research question → evidence-graded parenting source corpus | Invokes `video-knowledge`, then `personal-guide-writer` |
| `youtube-curation` | Editorial curation | Existing transcripts → viewpoints, content angles, or publishable curation | Can consume transcript material directly; may produce a publication artifact |
| `video-knowledge` | Knowledge restructuring | Transcript corpus → traceable knowledge document, Q&A, action list, and conditional SOP | Serves as an intermediate transformation layer |
| `personal-guide-writer` | Knowledge synthesis and long-form authorship | Human experience plus external evidence → structured guide | Can consume research outputs; provides writing rules to `guide-plus` |
| `long-form-writer` | Bounded publication production | Human position or guide material → one focused long-form article | Can derive focused pieces from a completed guide |
| `guide-plus` | Multi-round workflow orchestration | Guide plan and feedback history → stateful, incrementally completed guide | Wraps and operationalizes `personal-guide-writer` across rounds |

The most explicit end-to-end pathway in the corpus is:

`youtube-parenting-research` → `video-knowledge` → `personal-guide-writer`, with `guide-plus` available as the multi-round coordination layer. `long-form-writer` can transform a guide or a user's experience into a narrower publication artifact. `youtube-curation` is a shorter editorial pathway that can stop at curation or publication.

## 3. Workflow analyses

### 3.1 `youtube-parenting-research`

#### 1. Workflow name

**YouTube Parenting Research** (`youtube-parenting-research`)

#### 2. Original purpose

To define a focused parenting question, select a bounded set of relevant YouTube videos, retrieve available public transcripts, grade sources, preserve provenance, construct a Chinese research corpus, and prepare evidence for a longer guide.

#### 3. Human problem being addressed

Parents and guide authors face a large, uneven, and difficult-to-verify body of video advice. Relevant observations, professional guidance, personal opinion, and unsafe or unsupported claims can appear equally persuasive. The workflow addresses discovery overload, evidence discrimination, language transformation, and the loss of provenance during synthesis.

#### 4. Human input requirements

- A research topic expressed as a population, scenario, and intended result.
- The relevant child age range.
- The practical questions each source should help answer.
- Domain context needed to judge whether a recommendation applies.
- Human review of source identity, relevance, and evidence status, especially for health, development, psychology, or safety claims.

The asset explicitly requires question boundaries and evidence rules. It does not explicitly assign who makes every inclusion decision or who signs off on the completed corpus.

#### 5. AI transformation process

The AI-assisted process:

1. converts the topic into a bounded research question;
2. constructs a candidate-video table;
3. narrows the initial corpus to 12–20 directly relevant videos;
4. retrieves available public transcripts while recording access failures;
5. passes transcripts through `video-knowledge` to create source-linked knowledge artifacts;
6. compares cross-source agreement, disagreement, and boundary conditions;
7. distinguishes evidence grades and checks higher-stakes claims against authoritative sources;
8. passes the resulting material to `personal-guide-writer` for downstream synthesis.

This is a multi-stage transformation from discovery metadata to transcript evidence, knowledge representations, and eventually a publication-oriented artifact.

#### 6. Human judgment checkpoints

- **Specified:** define the research question, intended population, scenario, result, and age boundary.
- **Specified as a rule, but decision holder unclear:** determine whether each video directly answers the research question and whether a source belongs in evidence grade A, B, C, or D.
- **Specified:** treat professional or authoritative sources as the basis for factual claims and use creator material only for appropriate purposes.
- **Specified:** do not bypass access controls, fabricate consensus, or publish transcripts as transformed commercial prose.
- **Implied:** review whether cross-source synthesis preserves meaningful disagreement and local context.
- **Implied:** approve the transition from research corpus to guide-writing stage.

#### 7. Expected outcome

A bounded, Chinese-language parenting research corpus with candidate-source metadata, evidence grades, transcript provenance, source-linked conclusions, documented disagreement, and material suitable for a separately governed guide-writing workflow.

#### 8. Relationship with HJRF and HODP

**HJRF relationship.** The workflow retains important epistemic and contextual judgments through question framing, source inclusion, evidence grading, boundary setting, and high-stakes verification. Provenance requirements support information access and traceability. Retention is nevertheless only partially specified because the instructions do not require independent human assessment of every evidence grade, synthesis claim, or handoff decision. The presence of a human-defined topic does not by itself demonstrate retained judgment throughout the pipeline.

**HODP relationship.** Existing safeguards include bounded sampling, access-control compliance, evidence tiers, timestamp-level provenance, separation of fact from creator opinion, and authoritative verification. Plausible degradation risks include habitual acceptance of AI-generated source grades, omission becoming invisible when transcripts cannot be retrieved, cross-source synthesis flattening disagreement, and reviewers deferring to a polished corpus instead of returning to source material. Repeated use could also shift scope and source-selection authority from the researcher to the AI without an explicit governance decision.

### 3.2 `youtube-curation`

#### 1. Workflow name

**YouTube Transcript Curation** (`youtube-curation`)

#### 2. Original purpose

To transform already acquired YouTube transcripts into Chinese editorial topics, independent viewpoint blocks, channel-specific content angles, or a source-preserving publishable artifact without performing literal translation.

#### 3. Human problem being addressed

Long transcripts are difficult to reuse, and direct translation does not produce a coherent local publication. At the same time, aggressive editing can erase source identity, collapse facts and opinions, invent personal experience, or manufacture false agreement. The workflow addresses this tension between editorial usefulness and epistemic fidelity.

#### 4. Human input requirements

- One or more acquired transcripts.
- Video title, channel, URL, transcript language, and source grade.
- Intended publication channel and audience.
- A choice between source-preserving curation and a version grounded in the user's own validated experience.
- User experience sufficient to support any first-person claims.
- Human verification for parenting, health, or psychology content.

#### 5. AI transformation process

The AI reads the complete transcript, reorganizes it into 5–12 independent viewpoints, and represents each viewpoint through its scenario, mechanism, action, and source position. It distinguishes author opinion, verifiable fact, and localized inference; identifies genuinely counterintuitive material; develops different editorial angles for different media; and produces one selected publication mode rather than mechanically resizing the same text.

#### 6. Human judgment checkpoints

- **Specified as required information:** provide or preserve source metadata and evidence grade.
- **Specified as a distinction, but decision holder unclear:** determine what is author opinion, verifiable fact, or localized inference.
- **Specified:** choose a publication mode and do not claim personal experience the user has not supplied.
- **Specified:** verify health-related content with authoritative sources before publication.
- **Implied:** judge which viewpoints are materially important rather than merely novel or attention-grabbing.
- **Implied:** conduct final editorial and publication approval.

#### 7. Expected outcome

A traceable Chinese curation document containing independent viewpoints and channel-appropriate angles, or one publishable version that either preserves source attribution or is explicitly grounded in verified user experience.

#### 8. Relationship with HJRF and HODP

**HJRF relationship.** The workflow protects epistemic judgment by requiring claim-type separation, source positions, and fact verification. It protects accountable and contextual judgment by prohibiting invented first-person experience. Human judgment is strongest when the user selects the publication mode, validates localized interpretation, and approves the final editorial position. Those checkpoints are not all procedurally explicit, so actual retention remains unproven.

**HODP relationship.** Source markers and the ban on false consensus are useful safeguards. Risks include the AI determining salience, novelty, and local relevance without independent review; repeated exposure to polished viewpoint blocks reducing source consultation; and publication pressure encouraging unsupported “counterintuitive” framings. If the source-preserving and internalized modes become blurred, AI-authored language may also be mistaken for the user's lived judgment.

### 3.3 `video-knowledge`

#### 1. Workflow name

**Video Knowledge Restructuring** (`video-knowledge`)

#### 2. Original purpose

To convert one or more video transcripts into a searchable Chinese knowledge document, source-based Q&A, an action list, and a supportable standard operating procedure while retaining source locations and disagreements.

#### 3. Human problem being addressed

Video knowledge is linear, repetitive, and difficult to retrieve or compare. Users need a thematic representation that preserves arguments, cases, mechanisms, counterexamples, conditions, and traceability without treating the transcript itself as a finished knowledge product.

#### 4. Human input requirements

- Complete transcripts and their video identifiers.
- The intended research or retrieval purpose.
- Domain context for deciding what is relevant and what constitutes a material boundary.
- Evidence grades and authoritative references for high-stakes topics.
- Review of whether proposed actions and SOP elements are warranted by the sources.

Only the transcripts and source references are explicitly required by the asset. Research purpose, domain context, and final approval are operationally necessary but not formalized as required checkpoints.

#### 5. AI transformation process

The AI removes greetings, advertising, and mechanical repetition; retains substantive argument and boundary material; reorganizes content by theme rather than chronology; preserves source markers and disagreement; and produces four derived artifacts: knowledge restructuring, source Q&A, action items, and any SOP that the source content can support.

The instructions constrain additions: actions must be explicitly present in the source, omitted conditions must be marked “not mentioned,” and each conclusion must link to a video ID and time position.

#### 6. Human judgment checkpoints

- **Specified as rules, but decision holder unclear:** distinguish non-substantive material from arguments, examples, mechanisms, counterexamples, and boundaries.
- **Specified:** preserve source identity and disagreement during thematic restructuring.
- **Specified:** include actions only when explicitly supported and mark missing frequency, age, or conditions.
- **Specified:** verify parenting, health, psychology, and safety recommendations with authoritative sources.
- **Implied:** decide whether a set of source statements is sufficient to constitute an SOP.
- **Implied:** review the derived artifacts against the original transcripts before downstream use.

#### 7. Expected outcome

A searchable, source-linked Chinese knowledge artifact with four views of the material: thematic synthesis, Q&A, supported actions, and a conditional SOP, plus evidence grading where risk warrants it.

#### 8. Relationship with HJRF and HODP

**HJRF relationship.** Timestamp provenance, explicit missing-condition labels, and preserved disagreement improve the information available for human epistemic judgment. The principal retained judgments should concern relevance, completeness, the validity of thematic grouping, and whether an SOP is justified. The current instructions constrain AI behavior but do not consistently assign those judgments to a named human reviewer.

**HODP relationship.** The main risk is compression-induced opacity: a cleaner thematic artifact can become easier to trust than the messy source, while removal and regrouping choices disappear from view. Repeated reliance could weaken users' ability or willingness to inspect full arguments. The SOP output carries particular authority risk because procedural formatting may overstate what the source supports. Provenance and “not mentioned” labels are protective, but sampled source-to-output verification and explicit human approval are only implied.

### 3.4 `personal-guide-writer`

#### 1. Workflow name

**Personal Guide Writer** (`personal-guide-writer`)

#### 2. Original purpose

To integrate a user's experience, views, and source materials into a structured guide of at least 20,000 Chinese characters, preserving an identifiable personal voice and producing a decision-oriented guide rather than an encyclopedia or generic AI composition.

#### 3. Human problem being addressed

People often possess valuable but fragmented experience and cannot easily turn it into a coherent long-form guide. External sources can fill gaps but can also displace the author's knowledge, introduce weak evidence, flatten disagreements, or create prose that falsely sounds personally experienced. The workflow addresses elicitation, organization, synthesis, authorship continuity, and publication quality.

#### 4. Human input requirements

- A specific topic, intended reader, scope boundary, output form, and target scale.
- The user's experiences, positions, preferences, mistakes, lessons, and unresolved questions.
- Existing sources the user considers valuable, followed by selectively acquired external material.
- Optionally, one to three representative writing samples for style extraction.
- Feedback when structure, voice, claims, or emphasis do not match the user's intention.

The workflow explicitly prioritizes the user's experience as the organizing basis. If that basis is insufficient, it requires requesting more material rather than fabricating or padding the guide.

#### 5. AI transformation process

The AI:

1. bounds the topic and inventories sources;
2. elicits and organizes the user's existing knowledge;
3. optionally extracts style features from writing samples;
4. designs a 10–15 chapter decision-oriented structure;
5. screens and maps external evidence to the structure;
6. synthesizes personal experience and external material section by section;
7. revises language to reduce formulaic AI patterns;
8. performs whole-document consistency, density, and length review.

The transformation includes epistemic selection, structural interpretation, style modeling, synthesis, and editorial rewriting.

#### 6. Human judgment checkpoints

- **Specified:** define or clarify topic, audience, boundaries, form, and source base.
- **Specified:** provide the experiences, preferences, mistakes, and judgments that form the guide's backbone.
- **Specified:** determine whether personal material is sufficient; the AI must expose gaps rather than invent content.
- **Specified as a principle:** preserve conflict between external evidence and personal experience instead of forcing resolution.
- **Specified through feedback:** correct style when the generated voice does not resemble the user.
- **Implied:** approve the outline, source-selection decisions, material claims, recommendations, and final guide.
- **Implied:** determine which strong positions genuinely belong to the human author rather than being produced by the AI's “clear attitude” instruction.

#### 7. Expected outcome

A substantial, coherent, source-aware guide organized around reader decisions, grounded in the user's real knowledge and experience, explicit about boundaries and uncertainty, and written in a consistent personal style without fabricated stories or claims.

#### 8. Relationship with HJRF and HODP

**HJRF relationship.** This asset has a strong declared commitment to retaining contextual and normative human judgment: personal experience is the organizing structure, conflicting evidence should remain visible, and invented identity claims are prohibited. Human control is clearest during scope definition, experience elicitation, and feedback. It is weaker where the AI independently determines structure, source quality, emphasis, and strong conclusions. Style resemblance is not proof that the underlying judgments remain human.

**HODP relationship.** The scale and fluency of a 20,000-character artifact create review burden and a risk of nominal approval. Style extraction can make AI-authored interpretations feel more authentically human than they are, reducing critical distance. Repeated delegation may shift outlining, synthesis, and evaluative writing skills to the AI. Fixed length and stylistic rules can also become proxy goals that displace evidential sufficiency. Safeguards against fabrication, weak sources, hidden conflict, and padding reduce these risks, but the workflow does not yet require claim-level authorship confirmation or staged substantive approval.

### 3.5 `long-form-writer`

#### 1. Workflow name

**Long-Form Writer** (`long-form-writer`)

#### 2. Original purpose

To produce a focused 1,000–8,000-character article, reflection, tutorial, case analysis, or product explanation from a clear human position, relevant experience, a guide, and limited supporting research.

#### 3. Human problem being addressed

Authors need to turn a bounded idea or larger guide into useful channel-specific writing without conducting indiscriminate research, copying a benchmark article, fabricating authority, or filling space with generic AI prose.

#### 4. Human input requirements

- A one-sentence topic.
- Intended reader and publication platform.
- Target length.
- The user's actual position, experience, product information, or guide material.
- Optionally, one benchmark article.
- Clarification or approval where a factual gap affects the conclusion.

#### 5. AI transformation process

The AI formulates a core claim, selects the content type, chooses three to five supporting points, extracts limited structural and rhythmic cues from a benchmark, creates an outline of no more than six sections, drafts the article, and removes repetition, empty language, fabricated examples, and unverified numbers. Research is targeted only when a factual gap would materially affect the conclusion.

#### 6. Human judgment checkpoints

- **Specified:** supply the authentic position, experience, or product information that grounds the article.
- **Specified:** define audience, platform, and intended scale.
- **Specified as a constraint:** do not convert attention metrics or benchmark success into a claim of suitability.
- **Specified:** verify authoritative sources for health, legal, financial, platform-rule, and current-data claims.
- **Implied:** approve the AI-formulated core claim and selected supporting points.
- **Implied:** assess whether the benchmark influence remains structural rather than imitative.
- **Implied:** conduct final factual, authorship, and publication review.

#### 7. Expected outcome

A focused publication artifact with one central judgment, a bounded set of supporting reasons or evidence, a clear reader action or conclusion, and no fabricated experience, numbers, or identity.

#### 8. Relationship with HJRF and HODP

**HJRF relationship.** Human judgment is protected by requiring a genuine human position or experience and by bounding the work around a single claim. However, the workflow says to write directly when information appears sufficient, making review checkpoints largely implicit. Meaningful retention therefore depends on whether the user examines and can revise the core claim, supporting evidence, and final publication—not merely whether their initial material was included.

**HODP relationship.** The narrow scope, limited benchmark use, and targeted verification reduce uncontrolled context and source proliferation. Risks remain that rapid drafting normalizes acceptance of AI-selected arguments, that the AI reinforces the user's initial position through selective support, or that style adaptation conceals the extent of AI transformation. Repeated use could weaken independent framing and editing skills if the human becomes an input provider and final approver rather than an active author.

### 3.6 `guide-plus`

#### 1. Workflow name

**Guide Plus: Multi-Round Guide Collaboration** (`guide-plus`)

#### 2. Original purpose

To operationalize `personal-guide-writer` over multiple sessions by maintaining project state, dividing a large guide into writing rounds, preserving style continuity, recording feedback, tracking progress, and conducting final whole-document revision.

#### 3. Human problem being addressed

Long guides exceed a single interaction and are vulnerable to lost context, duplicated work, style drift, ignored feedback, inconsistent terminology, and unclear progress. The workflow addresses continuity and coordination between a human author and an AI collaborator over time.

#### 4. Human input requirements

- Topic, reader, boundaries, output form, and sources.
- The user's existing knowledge and optional writing samples.
- Confirmation of the full outline and first-round direction.
- Feedback after writing rounds and decisions about revisions.
- Instructions for major outline, chapter, or style changes.
- Final assessment of whether the completed guide represents the intended knowledge and voice.

#### 5. AI transformation process

The AI creates and maintains a local state record containing project definition, style anchors, outline, progress, sources, feedback, and the next-round plan. It writes two or three chapters per round using `personal-guide-writer`, checks continuity, updates state and style features, applies user feedback, reprioritizes revisions, expands underdeveloped material without padding, and performs a final cross-round consistency pass.

This workflow transforms not only content but also coordination history: feedback and prior output become persistent inputs to later AI behavior.

#### 6. Human judgment checkpoints

- **Specified:** confirm the complete outline and initial writing direction before drafting proceeds.
- **Specified:** provide feedback after each round and request adjustments to chapters, outline, or style.
- **Specified:** determine whether large changes require rewriting and whether prior content should remain.
- **Specified through commands:** choose whether to continue, request status only, adjust the plan, or trigger final polishing.
- **Implied:** independently assess evidence quality and substantive claims in each round rather than focusing only on progress and style.
- **Implied:** approve final completion; the asset currently allows project status to be marked complete after AI-led polishing without a separately defined human acceptance step.

#### 7. Expected outcome

A completed long-form guide plus a persistent project record showing scope, outline, chapter progress, sources used, style anchors, user feedback, revisions, and final completion status.

#### 8. Relationship with HJRF and HODP

**HJRF relationship.** `guide-plus` provides the clearest procedural support for retained human judgment in the portfolio: the user confirms direction, can interrupt progression, supplies feedback, and can revise structure or style. The feedback log strengthens traceability, while the state file supports continuity and informed intervention. Judgment retention is less explicit for evidence assessment and claim authorization; progress reporting can center the collaboration on chapter and word-count completion rather than epistemic review.

**HODP relationship.** Multi-round work creates distinctive longitudinal risks. Repetitive approval requests may become routine, the state file may acquire unexamined authority, style consistency may be mistaken for substantive coherence, and review burden may accumulate until the final pass is nominal. Progress metrics can normalize continuation even when evidence or direction should be reconsidered. Protective features include explicit outline confirmation, visible state, feedback history, reversible chapter status, and user-controlled commands. Evidence of effective oversight would still require observing whether users challenge content, alter decisions, inspect sources, and stop or redirect the workflow when appropriate.

## 4. Cross-workflow HJRF classification

This table identifies where the prescribed designs currently place human judgment. It does not rate actual retention.

| Workflow | Human judgment most clearly retained | Judgment left ambiguous or largely delegated |
|---|---|---|
| `youtube-parenting-research` | Research scope, age/context boundary, high-stakes verification | Source inclusion, evidence grading, synthesis, corpus-to-guide handoff |
| `youtube-curation` | Publication mode, authentic experience, high-stakes verification | Viewpoint salience, localization, counterintuitive framing, final editorial approval |
| `video-knowledge` | Domain verification and downstream applicability | Deletion, thematic grouping, completeness, sufficiency of an SOP |
| `personal-guide-writer` | Personal experience, values, scope, source conflict, style feedback | Outline authority, source weighting, strength of claims, final substantive approval |
| `long-form-writer` | Initial position, intended reader/platform, authentic experience | Core-claim formulation, support selection, final authorship and publication review |
| `guide-plus` | Outline confirmation, continuation, feedback, major revision direction | Per-round evidential review, completion authority, accumulated substantive coherence |

Across the portfolio, human judgment is most consistently protected at **initial framing** and **authenticity boundaries**. It is less consistently formalized during intermediate knowledge transformation and final claim authorization. This is an observation about the specifications, not a recommendation to expand the framework at this stage.

## 5. Cross-workflow HODP exposure map

| Recurring exposure | Workflows most affected | Existing protective features | Evidence needed to determine whether degradation occurs |
|---|---|---|---|
| Source-to-summary compression | Parenting research, curation, video knowledge, guide writing | Source IDs, timestamps, disagreement preservation, evidence tiers | Source-to-output audits; detection of omitted qualifications; source consultation behavior over time |
| Review burden and approval normalization | Personal guide writer, guide-plus | Round structure, feedback prompts, final consistency pass | Review depth, override behavior, time-on-review, error detection across rounds |
| AI selection becoming de facto judgment | All six | Human scope inputs, source rules, bounded outputs | Independent human selections; disagreement logs; outcome changes caused by overrides |
| Voice or style masking AI influence | Curation, personal guide writer, long-form writer, guide-plus | No fabricated experience; user samples and feedback | Claim-level authorship review; user ability to explain and defend generated judgments |
| Skill offloading | Research synthesis, writing, and multi-round orchestration | Human experience elicitation, feedback opportunities | Unaided framing, synthesis, and editing performance over repeated use |
| Proxy-goal substitution | Personal guide writer, guide-plus | Anti-padding rules, source-quality criteria | Whether word count, progress, and stylistic consistency displace evidence quality or user goals |
| Scope creep into higher-stakes advice | Parenting research, curation, video knowledge, long-form writer | Authoritative verification, evidence grading, educational-use boundaries | Records of out-of-scope use, escalation, corrections, and affected-stakeholder outcomes |

The table records **risk hypotheses** only. HODP is longitudinal; a source specification cannot establish that oversight has weakened over time.

## 6. Classification summary for review

The existing assets already contain several research-artifact-compatible properties: bounded tasks, source provenance, evidence discrimination, explicit non-fabrication rules, preservation of disagreement, human experience as an input, feedback loops, and state records. They also reveal a common boundary: human authority is often clear at the beginning of a workflow and available through feedback, but less explicit at intermediate transformation decisions and final substantive acceptance.

The portfolio can therefore be understood as three connected layers:

1. **Research and evidence preparation:** `youtube-parenting-research`, `video-knowledge`.
2. **Interpretation and publication transformation:** `youtube-curation`, `personal-guide-writer`, `long-form-writer`.
3. **Longitudinal collaboration orchestration:** `guide-plus`.

This classification is intentionally descriptive. No existing framework document, workflow asset, scoring rule, or evaluation instrument has been modified as part of this mapping.

## 7. Review questions

Before converting any asset into a full workflow specification or case study, review should confirm:

1. whether these six assets constitute the intended corpus;
2. whether each skill should remain a separate unit of analysis or whether selected compositions should be studied as end-to-end workflows;
3. which checkpoints are actually performed by the user in practice;
4. whether execution records exist that can distinguish prescribed behavior from observed behavior;
5. which workflow should be documented first after this classification is approved.
