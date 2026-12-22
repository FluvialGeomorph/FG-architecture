# ADR-0008: Shiny-led new-project design and staged toolbox convergence

- **Date:** 2026-09-14
- **Status:** Accepted, user-directed design approach; not implementation approval.
- **Later refinement:** [ADR-0009](adr-0009-stepwise-open-source-workflow-migration.md)
  governs the subsequent stepwise strategy; member plans own implementation status.

## Context

Shiny cannot use the existing ArcPy workflow. It needs open-source early-stage
capabilities, including the Study Area configuration required by FGDB. The owner
has selected this unmet need as the starting point for the ADR-0007 charrette.

## Decision

Start with Shiny's "start a new project" experience and design forward stepwise
until it joins suitable existing FG capabilities. Minimize user input while
preserving meaningful scientific decisions. Integrate FGDB-required early-stage
configuration into this workflow rather than treating it solely as legacy import.

Design the QGIS toolbox view alongside each Shiny workflow step, using shared new
fluvgeo capabilities. Client interactions need not be identical or map one-to-one
to backend functions. Leave the production FluvialGeomorph-toolbox intact during
this phase; additions must preserve existing fluvgeo consumers.

The longer-term target is for ArcGIS and QGIS toolboxes to use the same new
fluvgeo capabilities and for the User Manual to describe a common process, with
client-specific instructions where needed. This does not authorize immediate
ArcGIS migration or rewriting production instructions to describe prototypes.
Keep Technical Manual methods aligned as approved capabilities are delivered.

## Rationale

Shiny's need for a complete non-ArcPy path guides shared capability development;
parallel QGIS design preserves useful desktop control without dictating Shiny's
interaction count. Staging convergence protects ongoing customer delivery.

## Alternatives considered

An ArcPy-tool-by-tool port would inherit historical boundaries. Immediate
alignment of both toolboxes would expand the migration and production risk before
the new workflow is designed. Neither is the selected approach.

## Consequences

The first workflow is now selected, but its inputs, steps, function boundaries
and exact join to existing tools remain undecided. Legacy recovery remains a
supported, separate entry case rather than the driver of this first design pass.

## Verification

**Verified authority:** the owner's 2026-09-14 clarification establishes this
approach. Before implementing a slice, identify its Shiny outcome, QGIS view,
shared backend contract, existing-consumer compatibility and manual impacts.
Do not equate additive function names alone with proven backward compatibility.

## Follow-up

Continue the [charrette](../features/toolbox-redesign-charrette.md) by eliciting
what the Shiny user brings to a new project and the first useful result. ADR-0007's
owner approval boundary remains in force.
