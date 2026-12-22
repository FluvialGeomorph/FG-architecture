# Project goals

## Goals

1. Provide a concise, evidence-classified map of the FluvialGeomorph software ecosystem.
2. Catalog repository roles, responsibilities, dependencies, consumers, publication targets, and authoritative capabilities.
3. Make organization-level capability ownership and authority boundaries explicit.
4. Define a standard agentic-context architecture that member repositories can adopt incrementally.
5. Govern durable context, ADRs, workflows, schemas, feature design, checkpoints, and cross-repository work.
6. Provide FG-specific adoption evidence for reusable `MVR-GIS/reproducibleai` tooling while keeping its generic implementation in that package.
7. Support authoritative, reproducible scientific and engineering software without claiming that architecture documentation itself establishes scientific validity.

## Non-goals

`FG-architecture` is not a monorepo, implementation repository, replacement for repo-local documentation, project-management system, release registry, or archive of full AI conversations. It does not centralize member-repository source code, tests, release state, or deployment configuration.

Use standard ecosystem tools and small procedures before adding custom build,
installation, verification or synchronization machinery. A new layer needs a
concrete required capability gap, not hypothetical future failure cases. Shared
agreements record common expectations once; local workflows link them and retain
local evidence. A rendered spec-book presents those owners without becoming a
second specification or proof of conformance.

## Success conditions for version 0.1

- Every core FluvialGeomorph repository in the declared catalog scope has an entry grounded in repository evidence. Customer applications and generic development tooling retain separate authority; the catalog is not an exhaustive directory listing.
- Durable artifacts have distinct roles, documented precedence, lifecycle rules, and routing.
- Cross-repository work has an approval-aware workflow.
- Member adoption can proceed incrementally without changing application behavior or overwriting local customizations.
- Scientific assumptions and validation evidence remain near the implementing capability and under human acceptance authority.
