# ADR-0007: Owner-led workflow and toolbox redesign

- **Date:** 2026-09-14
- **Status:** Accepted, user-directed design authority and implementation boundary.
- **Scope:** Replacement of early ArcPy geospatial workflows by shared fluvgeo
  capabilities exposed through QGIS and Shiny.
- **Later refinement:** [ADR-0009](adr-0009-stepwise-open-source-workflow-migration.md)
  advances owner-approved increments through FG Studio. The initial pause below
  is decision-time context, not a blanket suspension of later approved work.

## Context

The owner accepts the clipping experiment's technical results but explicitly
rejects ad hoc selection of replacement tools. Working code does not establish
the desired workflow, public API, tool order or interaction model. Important
automation and Shiny opportunities remain in the owner's experience and have
not yet been elicited. Existing production tools and both manuals must stay aligned.

## Decision

1. Pause selection, expansion and QGIS exposure of new replacement geospatial
   tools while conducting a focused, owner-led design charrette. Preserve the
   clipping implementation as experimental evidence, not an approved public-tool
   boundary, mandatory workflow step or next implementation priority.
2. Maintain the production FluvialGeomorph-toolbox workflow so analysts can
   continue customer work. A shared fluvgeo API redesign must explicitly account
   for existing ArcGIS and other consumers; no implicit breaking changes or
   migration of their runtimes is authorized.
3. Design around complete analyst outcomes, not one-for-one ArcPy script ports.
   Consider eliminating, combining and reordering work, with better defaults and
   fewer interactions. Preserve human decisions where they matter scientifically.
4. Capture the owner's intended desktop and reduced-interaction Shiny workflows
   before settling tool boundaries, public APIs or orchestration. The agent may
   inspect evidence, propose alternatives and document tradeoffs; the owner
   chooses the workflow and consequential design decisions.
5. Keep a capability-level crosswalk among legacy behavior, approved new behavior,
   fluvgeo API, client interaction, User Manual procedures and Technical Manual
   methods. Document new and legacy paths distinctly while both are supported.

The owner approves a bounded workflow/design slice before its implementation.
That approval should identify outcomes, human checkpoints, backend/client division,
compatibility and documentation impacts. Ordinary implementation decisions within
that scope need not each become an approval request. A generic "proceed" continues
the current agreed activity; it does not select a still-undecided workflow or
authorize the agent to invent the next scientific tool.

## Rationale and alternatives

Continuing opportunistic tool additions risks encoding the wrong interaction
model and API before the owner's ideas are captured. A complete up-front redesign
of every FG tool would also impede progress. The chosen approach is a focused
charrette followed by owner-approved, end-to-end increments, not a new layer of
review for every small implementation detail.

## Consequences and verification

**Verified authority:** the owner established these constraints on 2026-09-14.
They do not approve any replacement sequence or API. Keep accepted choices apart
from proposals and unknowns in the [charrette record](../features/toolbox-redesign-charrette.md).
Member repositories retain implementation authority; their active plans must
reflect this pause. Production code, installed runtimes and published manuals
are unchanged by this decision.

Before resuming a selected slice, confirm owner approval and identify the affected
legacy interfaces, manual sections and acceptance evidence. Later software tests
establish behavior, not the owner's acceptance of the workflow or scientific method.
