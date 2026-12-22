# ADR-0006: Deterministic user tooling, distinct from AI-assisted development

- Date: 2026-09-12
- Status: Accepted, user-directed capability boundary.
- Scope: FG user-facing desktop, Shiny, reporting, discovery and enterprise workflows.

## Context

AI-assisted development does not imply that FG users have access to AI services.
Broad adoption requires usable tools without agent accounts, model subscriptions
or agent-mediated analysis. Survey discovery is a concrete example: the research
used to design a tool must not become an undeclared runtime dependency.

## Decision

User-facing FG capabilities must use deterministic methods implemented in the
tools and/or data retrieved through traditional web services. They must not
require agentic or generative-AI service calls, including hidden backend calls,
to query, classify, interpret, report or complete the supported workflow.
Developer use of AI for research, implementation, tests and review remains allowed;
developers are responsible for checking the resulting code and evidence.

Analyst judgment remains an explicit input where deterministic rules cannot
resolve the evidence. Unknowns must remain unknown, not be completed by a model.
Human-supplied notes and dispositions are attributed inputs, not proof that a
tool can automatically recover those conclusions. Deterministic does not mean
unchanging remote data: retain query parameters, retrieval time, source identity,
snapshot/version and failure/completeness information needed to explain results.

Future AI experiments may be proposed when they offer USACE-specific analysis
unattainable otherwise, substantial time/labor savings, or new methods beyond
traditional deterministic approaches. These are reasons to evaluate an exception,
not authorization to develop or deploy one now. A separately approved, bounded
proposal must identify the benefit, alternatives, data/access and security limits,
cost, scientific validation, human-review responsibility and affected users.
Exploration and production deployment require distinct explicit decisions.

## Rationale and alternatives

A default AI-dependent runtime would narrow access and introduce unqualified
service, cost and scientific dependencies. A permanent ban on all AI research
would unnecessarily exclude potentially valuable future methods. The chosen
boundary preserves today's accessible tools and a deliberate future review path.

## Consequences and verification

Verified decision: the owner established this boundary in the development session.
It is a requirement, not a completed audit of every FG repository. Member repos
retain implementation authority and must link this requirement in their relevant
architecture/features. Check new runtime dependencies and call paths; test
classification and reports from fixed local inputs without AI services. Live
service tests are separate from deterministic fixture tests. No-results, failed
requests and incomplete searches must remain distinguishable.

For Survey Opportunities, ordinary catalog adapters, explicit spatial/temporal
rules and attributed analyst decisions supply the workflow. Developer research
notes are not a production catalog adapter or an automatic provenance resolver.

## Follow-up

Apply this boundary to subsequent shared-backend and client development. No AI
exception or AI service integration is approved by this record.
