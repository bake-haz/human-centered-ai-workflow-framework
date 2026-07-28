# Artifact Governance

## Maturity labels

Every construct, instrument, and template should carry one of these labels when it moves beyond the initial scaffold:

- **Proposed:** conceptually specified but not empirically tested.
- **Piloted:** used in at least one documented pilot; revisions expected.
- **Evaluated:** measurement properties or practical utility examined in defined contexts.
- **Replicated:** evaluated independently in more than one context.
- **Deprecated:** retained for traceability but no longer recommended.

Maturity is not universal validity. Each label should link to the supporting evidence and scope.

## Change control

Material changes include altered construct definitions, scoring rules, required fields, interpretation thresholds, or claimed scope. A change proposal should state the rationale, evidence, compatibility impact, migration guidance, reviewers, and unresolved objections.

Editorial changes may be merged without changing artifact version semantics. Material changes should increment a documented release version and preserve prior releases.

## Decision records

Maintainers should record consequential governance decisions with a stable ID, date, question, alternatives, decision, rationale, evidence, dissent, conflicts of interest, and review date.

## Roles

- **Maintainers** steward scope, releases, and transparent review.
- **Construct stewards** monitor definitions and evidence for a named construct.
- **Method reviewers** assess study and measurement claims.
- **Community reviewers** contribute domain and affected-stakeholder perspectives.

One person may hold multiple roles, but conflicts and concentration of authority should be visible.

## Conflicts, corrections, and withdrawal

Contributors and reviewers should disclose relevant financial, professional, and institutional interests. Substantive errors should receive a dated correction linked to affected artifacts. Materials should be withdrawn or access-restricted when continued publication creates an overriding ethical, legal, privacy, or safety risk; the public record should explain the action to the extent possible.

## Release checklist

- Construct and instrument maturity labels are current.
- Claims link to evidence and specify scope.
- Breaking template or scoring changes have migration notes.
- Ethical, privacy, accessibility, and affected-stakeholder review is documented.
- Known limitations and unresolved disagreements are visible.
- Citation metadata, version, and release notes are updated.
