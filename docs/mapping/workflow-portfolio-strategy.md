# HCAW Framework v1.0 Portfolio Strategy

> **Architecture amendment:** This document preserves the initial portfolio decision record, which considered `guide-plus` a core artifact. After refinement of the HCAW architecture, `guide-plus` is classified as a proposed implementation example of the supporting [Workflow Orchestration Layer](../architecture/workflow-orchestration-layer.md), not as an independent core workflow model. The authoritative architecture is defined by the [Framework Overview](../concepts/framework-overview.md) and [Research Artifact Index](../research-artifact-index.md). Statements below that classify `guide-plus` as core are retained only as historical decision context and are superseded by this amendment.

> **Version terminology:** References to v1.0 in this document record an internal planning milestone describing the intended architecture scope. The first public framework and repository release is **HCAW v0.1.0** because empirical validation and external evaluation remain future work.

## Document status

- **Purpose:** select the existing workflows to prioritize as core artifacts, supporting case studies, or future extensions
- **Decision scope:** the six workflows analyzed in [Existing AI Skill and Agent Workflow Analysis](existing-workflow-analysis.md)
- **Decision date:** 2026-07-27
- **Evidence basis:** documented workflow intent and structure; no empirical validation is claimed
- **Next gate:** portfolio review before any workflow specification is created

This document makes a portfolio architecture decision. It does not create workflow specifications, revise existing framework concepts, or designate any workflow as validated. “Core,” “case study,” and “future extension” describe the proposed role of an asset in HCAW Framework v1.0; they are not quality or maturity ratings.

## Decision summary

| Portfolio role | Selected workflows | v1.0 decision |
|---|---|---|
| Core artifacts | `video-knowledge`; `personal-guide-writer`; `guide-plus` | Prepare as the conceptual and methodological spine of the workflow portfolio after review |
| Supporting case studies | `youtube-parenting-research`; `youtube-curation` | Study as situated applications of core human-centered and knowledge-transformation concerns |
| Future extensions | `long-form-writer` | Postpone until the core artifacts and authorship evaluation approach have been tested |

The selection produces a deliberate progression:

1. transform source material into traceable knowledge;
2. integrate human experience and judgment with external evidence;
3. maintain human intervention and accountability across a long-running collaboration;
4. examine those mechanisms in bounded public-source cases.

## Core Artifacts

### 1. `video-knowledge`

**Portfolio role:** foundational AI-assisted knowledge-transformation workflow.

`video-knowledge` should become a v1.0 core artifact because it exposes the central research problem in a compact and inspectable form: AI removes, selects, reorganizes, summarizes, and proceduralizes source material while people remain responsible for relevance, completeness, boundary conditions, and downstream use.

Its core-artifact value comes from:

- claim-to-source traceability through video identifiers and timestamps;
- explicit preservation of disagreement and missing conditions;
- a clear transformation chain from transcript to thematic synthesis, Q&A, action items, and conditional SOP;
- observable epistemic risks such as context loss, unsupported proceduralization, and source-to-summary compression;
- suitability for controlled comparison because public transcripts can serve as inspectable inputs.

**HJRF relevance:** it provides a tractable setting for studying whether people retain epistemic judgment over removal, thematic grouping, completeness, and the authorization of action or SOP content.

**HODP relevance:** it enables investigation of whether repeated use of clean knowledge artifacts reduces source consultation, error detection, or willingness to challenge AI-selected structure.

**Boundary for v1.0:** the core artifact should concern knowledge restructuring and review, not publication styling or downstream guide production.

### 2. `personal-guide-writer`

**Portfolio role:** human experience and external evidence synthesis workflow.

`personal-guide-writer` should become a v1.0 core artifact because it places a recognizably human knowledge contribution—experience, preference, mistakes, values, and situated judgment—inside an AI-assisted synthesis process. It raises a research question that is broader than writing productivity: whether AI can help transform personal and public knowledge without displacing the human author's epistemic and normative position.

Its core-artifact value comes from:

- explicit priority for human experience over generic external material;
- preservation of conflict between personal experience and external sources;
- non-fabrication constraints for identity, stories, and evidence;
- visible transformation stages spanning elicitation, source selection, structure, synthesis, and revision;
- applicability to multiple domains, including travel, skills, product selection, and knowledge synthesis.

**HJRF relevance:** the workflow makes contextual, normative, and accountable judgment central. It also creates a useful test of whether a human-authored voice corresponds to retained human judgment or merely to stylistic resemblance.

**HODP relevance:** long, fluent outputs can produce review fatigue, authorship ambiguity, skill offloading, and normalization of AI-selected claims. Those risks are integral to the research contribution rather than incidental defects.

**Boundary for v1.0:** “human-like” prose and minimum length should be treated as properties of the original asset, not as evidence of human-centeredness. The research artifact should focus on provenance of experience, claim authority, conflict handling, and meaningful human revision.

### 3. `guide-plus`

**Portfolio role:** longitudinal human–AI collaboration and oversight workflow.

`guide-plus` should become a v1.0 core artifact because it adds time, state, feedback, and repeated decisions to the portfolio. These features are necessary for studying judgment retention and oversight degradation beyond a single interaction.

Its core-artifact value comes from:

- explicit human confirmation of the initial outline and direction;
- persistent records of scope, sources, progress, style anchors, and feedback;
- user-controlled continuation, interruption, revision, and final-polishing actions;
- reversible chapter states and documented responses to feedback;
- observable longitudinal phenomena such as approval normalization, review fatigue, style drift, state-file authority, and proxy-goal substitution.

**HJRF relevance:** the workflow gives human decisions procedural effect across multiple rounds and leaves a record of interventions. It is the strongest existing candidate for studying whether the ability to interrupt or revise is actually exercised.

**HODP relevance:** repeated review cycles create a direct setting for investigating how substantive oversight can weaken even while formal approval and feedback steps remain present.

**Boundary for v1.0:** `guide-plus` should be represented as an orchestration layer linked to `personal-guide-writer`, not as an independent theory of writing quality. State persistence must be treated as research evidence only when privacy, consent, and interpretation limits are addressed.

## Supporting Case Studies

### 1. `youtube-parenting-research`

**Case-study role:** domain-specific, higher-stakes application of evidence selection, knowledge restructuring, and guide synthesis.

This workflow should become the first supporting case study rather than a core artifact. It has unusually strong public-research potential: bounded source sets, public transcripts, evidence grades, authoritative verification, provenance records, and visible disagreements can support audit and replication. It also tests whether the core workflows remain human-centered when claims may affect child health, development, psychology, or safety.

It should not define the v1.0 core because its age boundaries, parenting evidence hierarchy, educational-use limits, and clinical escalation concerns are domain-specific. Treating it as a case preserves those important constraints without universalizing them.

The case can contribute evidence about:

- human versus AI decisions in source inclusion and evidence grading;
- preservation or loss of disagreement across a multi-workflow pipeline;
- whether authoritative verification changes generated claims;
- how reviewers respond to uncertainty and inaccessible transcripts;
- whether provenance remains usable after several knowledge transformations.

The case must not be presented as evidence of clinical validity or parenting effectiveness unless a separate study supports those claims.

### 2. `youtube-curation`

**Case-study role:** comparative editorial transformation case focused on provenance, localization, and authorship boundaries.

`youtube-curation` should become a supporting case study because it offers a bounded comparison between two output modes: source-preserving curation and a version grounded in verified user experience. This contrast can make human judgment, source attribution, and authorship ambiguity observable without requiring the workflow to anchor the entire framework.

It should not be a core artifact because its current purpose is strongly tied to publication channels and editorial attention. Its key research questions—who selects salient viewpoints, when localization becomes unsupported inference, and whether first-person voice reflects lived experience—can be studied more cleanly as a case built on the core knowledge-transformation concerns.

The case can contribute evidence about:

- human ability to distinguish source opinion, verifiable fact, and localized inference;
- whether source-preserving and experience-grounded outputs remain recognizably different;
- changes in source consultation after AI curation;
- selection pressure toward novelty or “counterintuitive” framing;
- final editorial overrides and their effect on provenance and meaning.

## Future Extensions

### `long-form-writer`

**Decision:** postpone beyond the initial v1.0 portfolio.

`long-form-writer` has useful human-centered constraints: it requires an authentic human position, limits benchmark imitation, prohibits fabricated experience, and calls for verification in higher-stakes domains. It is also broadly applicable across publication settings.

It is postponed for four reasons:

1. **Portfolio overlap:** its main transformations—claim framing, source-supported synthesis, style adaptation, and publication revision—are already represented more fully in `personal-guide-writer` and `youtube-curation`.
2. **Weaker explicit judgment checkpoints:** after initial inputs, the AI can formulate the core claim, choose support, and draft directly; substantive human approval is largely implied.
3. **Limited distinct research contribution at this stage:** the present asset is closer to bounded content production than to a uniquely specified human-centered collaboration protocol.
4. **Evaluation dependency:** assessing whether the output retains human authorship requires a clearer evidence approach for claim ownership, explanation, revision, and publication responsibility. That approach should first be developed and tested with the selected core and case-study assets.

Postponement does not imply rejection. The workflow could later serve as a transfer study: whether findings from long-form guide synthesis and transcript curation generalize to shorter, faster publication cycles.

## Selection Rationale

### Evaluation method

Each workflow was assessed qualitatively against the five requested criteria. Ratings are comparative portfolio judgments, not validated scores:

- **High:** the criterion is central and explicitly represented in the current workflow.
- **Moderate:** the criterion is present but incomplete, implicit, overlapping, or context-dependent.
- **Low:** the criterion is weakly represented in the current specification.

No numerical total is used. Aggregation would imply precision and tradeoffs that the available evidence does not support.

### Criterion matrix

| Workflow | Human-Centered AI alignment | HJRF connection | Knowledge-transformation contribution | Cross-domain generalizability | Public evidence potential | Portfolio decision |
|---|---|---|---|---|---|---|
| `video-knowledge` | High | High | High | High across domains; transcript-specific modality | High | Core artifact |
| `personal-guide-writer` | High | High | High | High across experiential knowledge domains | Moderate | Core artifact |
| `guide-plus` | High | High | Moderate–High | High for long-running collaborative work | Moderate–High | Core artifact |
| `youtube-parenting-research` | High | High | High | Low–Moderate because domain-specific | High | Supporting case study |
| `youtube-curation` | Moderate–High | Moderate–High | High | Moderate across editorial domains | High | Supporting case study |
| `long-form-writer` | Moderate | Moderate | Moderate | High | Moderate | Future extension |

### Criterion-specific rationale

#### Alignment with Human-Centered AI principles

The core set covers three distinct human-centered requirements: inspectable source transformation, preservation of situated human knowledge, and meaningful intervention across time. The parenting workflow is strongly aligned but context-specific. Curation retains provenance and authenticity constraints but is partly driven by publication objectives. The long-form workflow retains authentic inputs while offering fewer explicit intermediate decision points.

#### Connection with HJRF

`personal-guide-writer` and `guide-plus` directly surface contextual, normative, procedural, and accountable human judgment. `video-knowledge` provides a bounded setting for epistemic judgment. The case studies test these judgment types under evidence grading, localization, and publication pressure. `long-form-writer` begins with a human position but leaves the authorization of the resulting core claim largely implicit.

#### Potential contribution to AI knowledge-transformation research

`video-knowledge` contributes a direct source-to-derived-artifact chain. `personal-guide-writer` adds synthesis between experiential and public knowledge. `guide-plus` adds transformation of project state and feedback over time. The two cases introduce domain risk and editorial localization. `long-form-writer` contributes less distinctively because its main transformations overlap with those assets.

#### Generalizability across domains

The three core artifacts can be examined across subject domains while retaining stable questions about provenance, human authority, feedback, and review. `youtube-parenting-research` is intentionally situated and therefore better suited to a case study. `youtube-curation` can transfer across editorial domains but remains tied to transcript-to-publication use. `long-form-writer` is broadly applicable, but generalizability alone is insufficient for core selection when its research contribution overlaps with stronger candidates.

#### Evidence potential for a public research artifact

Public transcripts, timestamped sources, intermediate artifacts, disagreement records, workflow state, and feedback histories can support reproducible or auditable studies. `video-knowledge` and the two YouTube cases have the clearest public-source evidence potential. `guide-plus` can produce strong process evidence, although state and feedback records may contain private material. `personal-guide-writer` may likewise depend on personal experiences and writing samples that cannot be published; public release will require consent, de-identification, synthetic cases, or controlled-access evidence. `long-form-writer` produces inspectable outputs but currently generates less distinctive process evidence.

### Portfolio balance

The proposed v1.0 portfolio avoids three distortions:

- treating all six assets as equally mature research objects;
- allowing domain-specific parenting requirements to become universal framework rules;
- centering the portfolio on content production rather than human judgment and knowledge transformation.

It also avoids selecting only workflows with easy public data. Human-centered AI research requires studying private, experiential, and longitudinal knowledge work, even when responsible evidence publication is more difficult.

## Review gate

No workflow specification or case-study document should be created until this portfolio allocation is reviewed. Review should decide:

1. whether the three core artifacts form the intended v1.0 spine;
2. whether `guide-plus` should remain a separately specified orchestration layer or be documented only as a companion to `personal-guide-writer`;
3. whether `youtube-curation` is sufficiently distinct to justify its own case study;
4. whether the parenting case can use public evidence without creating privacy, copyright, or high-stakes interpretation problems;
5. whether `long-form-writer` should remain postponed or be retained as a later transfer study.
