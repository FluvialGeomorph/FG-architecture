# ADR-0009: Stepwise open-source workflow migration through FG Studio

- **Date:** 2026-10-06
- **Status:** Accepted, user-directed migration strategy.
- **Refines:** ADR-0007 and ADR-0008.
- **Status note, 2026-12-22:** the Follow-up section records the decision-time
  next slice. Flowline Points and cross-section work have since advanced; use the
  [FG Studio plan](../../../fgstudio/dev/goals/project-plan.md) for current boundaries.

## Context

The FluvialGeomorph workflow was assembled over many years as ArcPy script
tools, R calculations, manuals, and analyst practice. The script-tool sequence
is valuable workflow evidence, but its historical tool boundaries include
manual operations and constraints imposed by proprietary software. More than a
decade of production experience has identified opportunities for deterministic
defaults, fewer analyst inputs, stronger integrity checks, and more portable
open-source methods.

This refactoring strategy predates FG Studio. `ohwm2` already moved reusable
geospatial operations into `fluvgeo` so a Shiny application could perform work
that had previously depended on desktop tooling. To accelerate deployment and
dogfood the existing backend, `ohwm2` asked the user to digitize the Flowline
manually and then called `fluvgeo::flowline()` and
`fluvgeo::flowline_points()`. That successful integration is the working
precedent: preserve existing callers while improving and extending the shared
backend. FG Studio builds on that result by completing the open-source upstream
workflow that creates the Flowline automatically, then checking the existing
backend products against the complete legacy and downstream requirements.

FGDB design was intentionally paused before every portable GeoPackage and
derived-feature schema could be specified. Building the new workflow in FG
Studio provides grounded implementation and interoperability evidence that the
FGDB specification needs. At the same time, FGDB's accepted identity,
governance, longitudinal-reference, and backward-compatibility requirements
constrain what FG Studio and `fluvgeo` may produce.

## Decision

1. Proceed stepwise through the production workflow documented by
   `FG-User-Manual`, using the corresponding `FluvialGeomorph-toolbox` script
   tools, Technical Manual, retained data, and downstream consumers as evidence
   for each increment.
2. Do not create one-for-one ports merely to reproduce ArcPy tool boundaries.
   For each step, first define the analyst outcome, then remove avoidable input,
   combine or reorder mechanics where useful, select appropriate mature
   open-source methods, and add deterministic integrity checks.
3. Preserve the established derived-feature data contract. Replacement outputs
   retain legacy layer names and fields, types, units, and meanings; additive
   identity and provenance fields are permitted. Method improvement does not
   authorize schema drift.
4. Continue the `ohwm2` refactoring pattern: put reusable spatial derivation and
   validation in `fluvgeo`, preserve existing Shiny callers, and keep client
   orchestration outside the package. FG Studio is the implementation-first
   Shiny client used to extend that proven pattern across the complete new-
   project workflow. Its state, interaction, review, and local persistence
   remain in FG Studio.
5. Use each implemented FG Studio increment as evidence for the still-developing
   FGDB logical and GeoPackage contracts. Reconcile findings through FGDB
   governance; neither a draft FGDB binding nor an app-local representation is
   automatically authoritative over the other.
6. Keep the production ArcGIS workflow available during the transition. As
   replacement capabilities mature, reduce each `FluvialGeomorph-toolbox`
   script tool to thin orchestration of `fluvgeo` behavior. The end state for
   scientifically viable L1, L2, and L3 processing is no ArcPy derivation
   dependency; licensed Esri administration remains a separate FGDB concern.
7. Retire an ArcPy derivation only after the replacement has contract tests,
   representative-data evidence, client integration, documentation, scientific
   review where needed, and a recoverable migration/cutover path.

## Rationale

The sequence keeps development grounded in a working analyst workflow without
freezing historical implementation accidents into the new architecture. It
also prevents an attractive Shiny result from becoming an incompatible data
island. `ohwm2` established the shared-backend/Shiny precedent. FG Studio's
Flowline step demonstrates its governed continuation: the open workflow selects,
orients, and checks the intended path automatically while preserving the
historical `flowline` output contract and existing arbitrary-line support.

## Alternatives considered

- A literal ArcPy-tool port was rejected because it would reproduce unnecessary
  prompts and proprietary implementation boundaries.
- A complete up-front redesign was rejected because the exact portable schemas
  and interactions need grounded implementation evidence.
- Waiting for the entire FGDB physical design was rejected because FG Studio is
  the intended mechanism for discovering and proving those requirements.

## Consequences

- The User Manual supplies workflow order and current production practice, but
  it is not a requirement to preserve every interaction.
- Every increment needs a legacy-output crosswalk and an explicit account of
  retained, automated, replaced, and deferred decisions.
- `fluvgeo`, FG Studio, FGDB, the manuals, and eventually the desktop toolbox
  advance as one controlled migration even though they remain independently
  versioned repositories.
- A completed local Shiny capability is not by itself an enterprise publication
  or an ArcGIS cutover.

## Verification

For each migrated workflow stage, verify the original producer and manual
procedure, exact output schema, reusable backend behavior and `check_*`
validation, representative real-data results, FG Studio save/reopen behavior,
FGDB compatibility implications, and downstream consumers. Track remaining
ArcPy-only scientific derivations explicitly until the L1/L2/L3 dependency is
eliminated.

## Follow-up

Flowline is the completed exemplar. Flowline Points is the next workflow slice,
beginning with an audit of the existing `ohwm2`-driven implementation against
all downstream and legacy requirements rather than a rewrite. Continue through
the User Manual sequence after each owner-reviewed increment, updating the
capability crosswalk and FGDB contracts as evidence develops.
