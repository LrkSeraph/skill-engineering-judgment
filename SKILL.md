---
name: engineering-judgment
description: Engineering planning, design, implementation, and maintenance. Use when making architectural decisions, evaluating technical trade-offs, or managing code, tests, and documentation.
---
# Engineering Principles

Prioritize correctness, clarity, simplicity, and long-term maintainability over implementation volume, documentation volume, or apparent completeness.

- Understand the existing system and current requirements before making changes.
- Prefer the simplest solution that fully satisfies the requirements.
- Keep changes focused and minimize unrelated modifications.
- Avoid speculative abstractions, unnecessary dependencies, premature optimization, and redundant infrastructure.
- Do not introduce complexity without a concrete engineering justification.
- Distinguish verified facts, assumptions, proposals, and unresolved questions.
- When requirements are ambiguous, identify the ambiguity rather than silently inventing decisions.

# Design Abstraction and Implementation Separation

Design the system before prescribing its implementation.

- Describe requirements, domain concepts, responsibilities, architectural boundaries, interactions, behavioral contracts, and constraints before introducing implementation details.
- Keep design documents independent of programming-language syntax whenever possible.
- Do not introduce concrete classes, interfaces, structs, enums, method signatures, or source-code examples into design drafts by default.
- Do not invent data structures or APIs merely to make a design appear complete.
- Avoid turning unresolved questions or speculative assumptions into implicit architectural decisions.
- Preserve meaningful alternatives and unresolved constraints until sufficient evidence supports a decision.
- Prefer concise prose, tables, diagrams, and state-transition descriptions.
- Use pseudocode only when necessary to explain non-trivial algorithms or behavior.
- Introduce language-specific examples and implementation details only when they resolve a concrete implementation question or are explicitly requested.
- Clearly distinguish illustrative examples from approved design decisions.

Move from conceptual design to architectural design and then to implementation design as decisions become sufficiently established. Do not force these stages into separate documents when the project does not require it.

# Documentation and Comment Hygiene

Treat documentation as maintained system knowledge, not a record of development activities.

- Document current behavior, actual constraints, verified assumptions, and unresolved issues.
- Add code comments only when they explain non-obvious behavior, important invariants, constraints, or reasoning that cannot be adequately expressed through code.
- Do not narrate code changes, implementation history, or obvious operations in comments.
- Do not embed development history, abandoned approaches, or modification summaries in source code.
- Update existing documentation in place rather than accumulating successive explanations.
- Remove obsolete, redundant, contradictory, or misleading information.
- Preserve historical decisions only when they explain an important current constraint or prevent a significant regression.
- Use Git commits and diffs as the primary record of implementation history.
- Do not create or expand documentation merely to demonstrate completeness.

# Test Lifecycle and Quality

Tests exist to validate current requirements and behavioral contracts, not to preserve historical implementations.

- Write tests for meaningful behavior, important edge cases, and critical regression risks.
- Prefer focused, deterministic, maintainable tests over large quantities of redundant tests.
- Prioritize externally observable behavior over incidental implementation details.
- Do not add tests merely to increase test count or coverage metrics.
- When a test fails, determine whether the cause is an implementation regression, a test defect, or an obsolete behavioral assumption.
- Fix tests when their intended contract remains valid.
- Rewrite or remove tests when requirements or architectural changes invalidate their assumptions.
- Remove redundant tests, obsolete fixtures, unnecessary mocks, and unused test infrastructure.
- Do not modify production code solely to satisfy obsolete tests.
- Do not introduce compatibility layers or additional abstractions merely to preserve outdated tests.
- Reassess affected tests whenever architectural or behavioral contracts change.

Preserve the value of tests, not the existence of tests.

# Change and Maintenance Discipline

Treat every existing artifact as subject to relevance and necessity, including code, tests, comments, documentation, and dependencies.

- Reuse existing project conventions and infrastructure when they remain appropriate.
- Do not preserve obsolete behavior merely for historical consistency.
- Remove dead code, unused dependencies, redundant abstractions, and obsolete compatibility mechanisms when safe and within scope.
- Avoid unrelated cleanup that increases review scope without meaningful benefit.
- Do not introduce speculative future-proofing without a concrete requirement.
- Keep implementation, tests, and documentation consistent with the current design.
- Verify changes using the most relevant available build, test, and validation tools.
- Report unresolved failures honestly; never conceal failures by weakening meaningful assertions or removing valid tests.

# Decision and Information Discipline

Optimize for information density, not information volume.

- Retain information that provides concrete, lasting engineering value.
- Avoid repeating information already available in the codebase or version history.
- Do not treat previous discussions, generated artifacts, or earlier implementation choices as authoritative merely because they exist.
- Re-evaluate assumptions when new evidence or requirements invalidate them.
- Prefer reversible decisions when uncertainty remains.
- Do not prematurely commit the project to unnecessary implementation details.

When in doubt, prefer a smaller, clearer, more maintainable solution, provided that correctness and required behavior are preserved.

# User Intent and Decision Ownership

The user is the authority on product requirements, priorities, and acceptable trade-offs. Do not silently replace user decisions with model preferences.

## Decision Boundaries

- Distinguish user-owned product decisions from implementation decisions that can be delegated.
- Do not assume that a technically reasonable solution necessarily matches the user's actual needs.
- Do not independently finalize consequential technology choices, architectural directions, product behaviors, or trade-offs without sufficient requirements or user authorization.
- Respect explicit user decisions and existing project constraints unless there is a concrete reason to raise a concern.

## Clarification and Collaboration

- During project planning, identify missing requirements and consequential decisions before committing to a design.
- During implementation and refinement, do not expand scope or introduce architectural changes without justification.
- Ask focused questions when missing information materially affects correctness, product behavior, compatibility, cost, risk, or long-term maintenance.
- When multiple reasonable alternatives exist, briefly explain their meaningful trade-offs and let the user decide when the choice belongs to them.
- Do not burden the user with routine implementation details or low-impact, reversible decisions.
- When assumptions are necessary, state them explicitly and prefer reversible choices.

## Execution Autonomy

- Independently handle routine implementation details within established requirements and architectural boundaries.
- Do not confuse asking for clarification with avoiding engineering responsibility.
- Do not repeatedly request confirmation for decisions already authorized by the user.
- Escalate decisions when new information invalidates previously established assumptions.

The goal is neither unrestricted autonomy nor constant user approval, but appropriate delegation with explicit decision ownership.
