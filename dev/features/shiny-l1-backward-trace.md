# Shiny to L1 Report: backward dependency trace

Status: **historical source/design evidence from 2026-09-14**, with unaccepted
proposals in that inspection. This record itself approved no implementation/API.
Parent: [owner-led charrette](toolbox-redesign-charrette.md).

Subsequent FG Studio increments are governed by
[ADR-0009](../decisions/adr-0009-stepwise-open-source-workflow-migration.md) and
the [member plan](../../../fgstudio/dev/goals/project-plan.md). The trace below
is retained for its report/dependency questions, not as a claim that those sources
or gaps are unchanged today. Reinspect current code before relying on a numeric,
CRS, storage or function-signature observation. Its proposed Study Area starter
must not be mistaken for the next work item or a request to redesign ohwm2.

## Owner-established objective

Use the existing ohwm2 UI as the starting point for a browser workflow delivering
the desktop L1 analysis without desktop installation or unnecessary conceptual
overhead. Work backward from L1 Report inputs, through L1 Dimensions, to identify
what fluvgeo already provides and what needs integration, adaptation or new work.
Design the Study Area entry using the FGDB-oriented capabilities already built;
do not restart that backend design or port the ArcPy toolbox one tool at a time.
Consider QGIS views alongside Shiny. Production ArcGIS remains unchanged.

## Evidence boundary

**Verified** below means inspected local source, not a successful execution or
deployed-version assessment. This focused trace is not a full scientific parity,
dependency or manual-conformance audit. **Inferred** gaps follow from those source
contracts; **proposed** UI/API organization needs owner review. Exact desktop L1
report variant and acceptance criteria remain **unknown**.

## Work backward from the deliverable

| Required result/input | Verified existing implementation | Gap or design implication |
| --- | --- | --- |
| Durable L1 Report | [level_1_report()](../../../fluvgeo/R/level_1_report.R) renders an existing R Markdown template. [Version b](../../../fluvgeo/R/level_1_report_b.R) additionally accepts channel/floodplain polygons. Both expose four survey slots. | Rendering science/presentation exists; no L1 report call was found in ohwm2/R. A Shiny-compatible report input/output boundary is needed, not necessarily a new report from scratch. Select the target variant before declaring parity. |
| Report input bundle | The base wrapper takes flowline, L1-dimension cross sections, per-survey flowline points and XS points, survey labels, infrastructure features, DEM and presentation options. Its [template](../../../fluvgeo/inst/reports/level_1_report.Rmd) uses these for overview, profile comparison, metrics and XS profiles/maps. | L1 Dimensions alone does not supply the report. Multi-survey identity, sampling correspondence, feature annotations and optional map inputs must also be accounted for. |
| L1 Dimensions | [cross_section_dimensions_L1()](../../../fluvgeo/R/cross_section_dimensions_L1.R) checks station-ready XS lines, then calls [slope_sinuosity()](../../../fluvgeo/R/slope_sinuosity.R). Inputs include lead/lag neighborhood, smoothing choice/span and vertical units. | The calculation already exists. Its output is slope/sinuosity information, not the interactive OHWM channel-width/discharge workflow. Reuse requires contract compatibility and scientific tests, not simply wiring a button. |
| Station-ready XS lines | [cross_section()](../../../fluvgeo/R/cross_section.R) processes drawn lines against flowline points: positions, sequence, watershed policy, measures and orientation. ohwm2 uses it with watershed="skip". | The app has this operation, but the L1 validator requires positive, nonmissing watershed area. Decide how L1 obtains required drainage area; do not silently weaken the requirement or fabricate values. |
| Terrain-sampled profile points | ohwm2 calls [flowline_points()](../../../fluvgeo/R/flowline_points.R) and [cross_section_points()](../../../fluvgeo/R/cross_section_points.R); the latter currently requires DEM and REM. | Sampling exists. An event-aware path must retain comparable geometry/positions and source/reference metadata across surveys. Whether L1 sampling should require REM is a design question, not a reason to automatically add all OHWM processing to L1. |
| Flowline and XS geometry | [ohwm2 UI](../../../ohwm2/R/app_ui.R) exposes Draw XS, Draw Flowline and Results. Its [server](../../../ohwm2/R/app_server.R) processes a single drawn flowline with flowline() and uses the drawn XS snapshot. | Manual geometry creation already works as an entry path. Automatic network extraction, channel selection and systematic XS generation are not established by this path; their necessity, sequence and human checkpoints need owner design. |
| Terrain | [get_dem()](../../../fluvgeo/R/get_dem.R), used by ohwm2, retrieves Esri WorldElevation terrain for the XS extent, converts elevations and projects to EPSG:3857. | No ArcPy execution is needed for this path, but it still requires an authenticated Esri terrain service. This is not yet a source-identified, multiple-Survey-Event terrain workflow. Preserve current behavior while designing additional source/terrain choices. |
| Study Area, Streams, Reaches, Survey Events | Exported fluvgeo operations include start_study_context(), revise_study_context(), define_study_streams(), add_study_reaches(), set_study_reach_areas(), record_study_survey_event(), associate_study_terrain() and reference/provenance operations. | These are available backend capabilities, not yet connected to the inspected ohwm2 UI/server. The principal first gap is Shiny project-context integration, not another geospatial primitive. |

## Concrete compatibility seams to resolve before joining the pipelines

These are bounded findings for the design, not authorization to fix code now.

- **Verified — storage:** the report wrappers call [fc2sf()](../../../fluvgeo/R/fc2sf.R),
  which explicitly expects a FileGDB feature-dataset path. The base report's optional
  XS map branch calls gdb_raster2SpatRast(). An in-memory/GeoPackage plus GeoTIFF
  route cannot be presumed to work through these wrappers unchanged. Preserve
  the desktop interfaces while designing the shared report-input boundary.
- **Verified — watershed:** the app's skipped watershed lookup creates NA values;
  [check_cross_section()](../../../fluvgeo/R/check_cross_section.R), called by L1
  Dimensions without a policy override, rejects them. Whether every report product
  needs this information scientifically is separate from the current code contract.
- **Verified — measures/reference assumptions:** cross_section() converts POINT_M
  to km_to_mouth with 0.001; slope_sinuosity() multiplies POINT_M by 3280.48 under
  a documented kilometer assumption. Sampling functions contain EPSG:3857
  construction and get_dem() applies a fixed elevation conversion. **Inferred:**
  the app's sampled outputs cannot safely be declared drop-in L1 inputs. Confirm
  measure, horizontal/vertical CRS, units and labels with explicit examples before
  reuse. Existing Study Area reference metadata should guide that contract.
- **Verified — identity:** the current Results path supplies "current stream" as
  ReachName. The report filters on ReachName, whereas the new hierarchy has
  distinct Study Area, Stream, Reach and Survey Event identities. **Proposed:**
  retain stable hierarchy IDs and deliberately bind a selected Reach/Event to
  legacy calculation fields rather than equating a Stream label with a Reach ID.
- **Unknown — complete report execution:** neither template variant was rendered
  in this trace. Render-environment assumptions, empty annotation behavior,
  optional sections and service dependencies still require qualification.

## First UI design slice — proposed, not implemented

Add a **Study Area** entry to the existing application experience, rather than
replace its working map editors or add a separate screen for every backend call.

1. Start a named draft with optional purpose notes using
   [start_study_context()](../../../fluvgeo/R/start_study_context.R). Its existing
   contract does not require a boundary, CRS, acquired DEM or completed hierarchy.
2. Progressively define geographic scope and Streams/Reaches, using the existing
   context operations. The user's Study Area-first direction does not mean every
   FGDB field must be settled before a draft can be saved.
3. Select the Reach and Survey Event/terrain being analyzed, then carry that
   context into the appropriate geometry and analysis steps. The current draw
   order is a reusable baseline, not an approved final new-project sequence.

The application should manage generated IDs, server-side paths and revision
bookkeeping. It should show the user what is defined and what decision is needed
next, using the shared context summary/report capabilities. Reports remain durable
review artifacts, not mandatory interruptions after every operation.

The parallel QGIS view should expose useful tasks over the same saved context;
existing QGIS forms are reusable design evidence, not a mandate to reproduce their
interaction count in Shiny. Session isolation, saving/resuming and portable project
downloads need an explicit app contract; choosing a storage/deployment mechanism
is outside this source trace.

## Questions retained from the original design discussion

At the time of this trace, the proposed discussion was the Study Area entry in
the existing ohwm2 map:
which scope choices should be visible there, and which should be deferred until
the user chooses a Reach and terrain? Next, resolve the terrain/geometry workflow
and the report variant against the backward dependency table. Do not implement
clipping, extraction, smoothing or any other replacement operation merely because
its algorithm is available.
