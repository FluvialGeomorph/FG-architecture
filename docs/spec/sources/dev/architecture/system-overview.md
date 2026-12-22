# System overview

Reviewed against member metadata and maintained documentation on 2026-12-22.
Here, **verified** means inspected source/documentation unless a bounded execution
record is explicitly cited. It does not mean every member release or platform has
been tested. Member plans own current task order and implementation evidence.

## Current replacement-tool design boundary

[ADR-0007](../decisions/adr-0007-owner-led-toolbox-redesign.md) established owner-led
workflow/API design instead of opportunistic ArcPy ports.
[ADR-0008](../decisions/adr-0008-shiny-led-new-project-design.md) selected the Shiny
new-project entry and parallel QGIS design.
[ADR-0009](../decisions/adr-0009-stepwise-open-source-workflow-migration.md) refines
that direction into accepted stepwise implementation through FG Studio. The
earlier pause is not a blanket prohibition on subsequently approved increments.

FG Studio has progressed beyond its initial Study Area starter through terrain,
Hydro, Flowline, Flowline Points and cross-section development. Its
[project plan](../../../fgstudio/dev/goals/project-plan.md) and
[application architecture](../../../fgstudio/dev/architecture/design.md) own the
actual implemented, accepted, parked and unqualified boundaries. Do not restart
the September starter discussion or select an unapproved next scientific slice
from this overview. The [charrette](../features/toolbox-redesign-charrette.md)
retains design principles and the context of that initial selection.

Production ArcGIS remains supported. ohwm2 is the canonical shared Shiny
application for its downstream customer applications; FG Studio is independent
and does not silently migrate those applications. Future thin desktop convergence
must preserve existing clients and legacy output contracts.

## User-tooling capability boundary

The accepted [deterministic tooling decision](../decisions/adr-0006-deterministic-user-tooling.md)
requires supported analyst workflows to use implemented methods and traditional
data services without generative-AI service access. AI-assisted development is
separate. This is a requirement, not a completed audit of every runtime.

## Ecosystem

| Repository | Role and boundary |
| --- | --- |
| RegionalCurve | Regional hydraulic geometry data and calculations. |
| fluvgeo | Shared scientific methods, validation, geospatial contracts, plots and reports. |
| fluvgeodata | Reusable test fixtures and retained source evidence; not a normal analyst prerequisite. |
| FluvialGeomorph-toolbox | Production Windows ArcGIS Pro orchestration and remaining legacy derivations. |
| fg-qgis-toolbox (`fgqgis`) | Developing open-source desktop tools using the QGIS R Provider and shared backend. |
| ohwm2 | Canonical shared OHWM Shiny app and existing customer-app foundation. |
| fgstudio | Independent, local-first Shiny implementation/review loop for the developing workflow. |
| FGDB | Governed identities, enterprise/roll-up model, delivery and compatibility contracts. |
| FG-User-Manual | Production analyst procedures and report review. |
| FG-Tech-Manual | Scientific methods and technical reference. |
| FG-architecture | Cross-repository map, shared agreements and context governance. |

The [catalog](../../repositories.yml) gives source evidence and uncertainties;
the [dependency map](dependency-map.md) distinguishes runtime, test and contract
relationships. Generic `reproducibleai` tooling is a development aid, not an FG
scientific runtime. Customer deployments remain locally governed downstream
applications, not additional canonical backends.

## Runtime and publication view

```text
RegionalCurve -> fluvgeo <- fluvgeodata (optional tests)
                    |
                    +-> FluvialGeomorph-toolbox (production ArcGIS Pro)
                    +-> fg-qgis-toolbox (developing QGIS client)
                    +-> ohwm2 (existing shared/customer Shiny workflow)
                    +-> fgstudio (independent implementation-first client)

FGDB contracts <-> qualified fluvgeo/FG Studio implementation evidence
Manuals <-> production procedures, methods and accepted migration documentation
FG-architecture -> shared ownership/contract map; member repositories own releases
```

Arrows show consumption or evidence exchange, not ownership transfer, package
import cycles or proof of complete deployment. In particular, FG Studio's local
persistence is not an implemented enterprise connection.

## Local deliverables during open-source migration

[ADR-0004](../decisions/adr-0004-folder-based-spatial-deliverables.md) selects
Reach-Survey-Event folders with GeoPackage vectors/tables, external GeoTIFF
analytical terrain and linked metadata. The numerical raster experiment is
bounded evidence; it does not establish universal GeoPackage support/non-support
or qualification of the complete folder workflow.

[ADR-0005](../decisions/adr-0005-analyst-staged-archive-migration.md) distinguishes
untouched legacy archives, analyst-configured FileGDB staging, separately
qualified GPKG-folder delivery and governed FGDB loading. New projects do not
manufacture a FileGDB migration intermediate. Production archives are not
automatically converted, rewritten or retired.

FGDB's [legacy producer compatibility contract](../../../FGDB/dev/schemas/legacy-derived-feature-compatibility.md)
preserves established layer/field names, types, units and meanings for replacement
outputs. Accepted invariants constrain implementation, while FG Studio/fluvgeo
evidence can expose missing physical bindings for FGDB review. Neither an
unresolved enterprise schema nor an application convenience settles that contract
alone. FGDB owns its [current initiative](../../../FGDB/dev/goals/initiative-brief.md)
and detailed schemas.

## Study definition: two entry workflows, one shared configuration

New projects progressively define intended scope; legacy projects reconstruct
scope from surviving evidence. Planned observations are distinct from actual
acquisitions, and open design choices are not missing historical facts.
Define Study Area, Staging Report, neutral Study Area Report and Terrain
Development are intended shared-context views, not four mandatory documents or
separate client schemas. See [reporting intent](../../../fluvgeo/dev/goals/reporting-intent.md)
for their governing meaning and member features for implemented coverage.

## Open-source migration: why the pieces fit together

The outcome is an accessible, scientifically accountable path from Study Area
definition and terrain preparation to L1/L2/L3 analysis. The production manual
sequence is workflow evidence, not a demand for one-for-one ArcPy tool ports.
Reuse shared fluvgeo methods, reduce avoidable interactions, and preserve
consequential analyst decisions. FGDB preparation is one use of this work, not
its only purpose.

Storage qualification and QGIS execution qualification answer different questions.
[FGDB's storage findings](../../../FGDB/dev/experiments/geopackage-raster/FINAL-FINDINGS.md)
explain the external-GeoTIFF direction;
[QGIS Provider qualification](../../../fg-qgis-toolbox/dev/features/qgis-provider-qualification.md)
establishes bounded invocation/report agreement, not production parity.
The [QGIS plan](../../../fg-qgis-toolbox/dev/goals/project-plan.md), FG Studio plan
and backend contracts own later results and remaining limits. Neither these
earlier experiments nor this map authorizes new scientific implementation,
customer deployment or ArcGIS cutover.

## Analyst workstation package distribution

The accepted [distribution agreement](../features/r-package-distribution.md)
targets Windows analyst setup: manual backend binaries, compatible binaries first,
conditional source compilation with working Rtools, and clear failure otherwise.
ArcGIS Pro is the current licensed Windows client; the future QGIS install tool
must use the same backend policy. FG-produced binaries are Windows-only; QGIS
source builds on other platforms and Linux Shiny source-build policy remain
separate. Agreement acceptance is not member adoption or release readiness.
The [active rollout checkpoint](../checkpoints/current/r-package-distribution-rollout.md)
records the deferred toolbox fallback and backend preparation.

## Scientific quality boundary

Assumptions, units, reference systems, valid domains, literature and validation
evidence belong near the implementing capability. Clients must call the owner or
document an explicitly authorized divergence. Tests establish defined software
behavior; scientific acceptance and required engineering approval remain human
responsibilities. This repository maps authority and evidence without claiming
to validate every scientific result.
