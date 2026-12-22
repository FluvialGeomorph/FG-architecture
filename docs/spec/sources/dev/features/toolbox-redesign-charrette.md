# Early-workflow toolbox design charrette

Status: **accepted design principles; initial discussion advanced by approved
FG Studio implementation**. Future unapproved slices still need owner direction.
Authority: [ADR-0007](../decisions/adr-0007-owner-led-toolbox-redesign.md) and
[ADR-0008](../decisions/adr-0008-shiny-led-new-project-design.md).
This preserves the shared design rationale, not a live tool implementation backlog.
Later [ADR-0009](../decisions/adr-0009-stepwise-open-source-workflow-migration.md)
and the [FG Studio plan](../../../fgstudio/dev/goals/project-plan.md) govern
stepwise implementation. Verified member documentation now covers terrain,
Flowline, Flowline Points and cross-section development beyond the starter.
Do not infer that all member functionality remains paused or awaits the initial
Study Area discussion. Existing customer apps and production ArcGIS stay separate.

## Historical starter approval — FG Studio, 2026-09-14

The owner selected **fgstudio / FluvialGeomorph Studio** as an entirely separate
application. ohwm2 remains an interaction/backend reference and continues serving
existing apps; its novice-era structure is not the new architecture template.
The owner authorized scaffolding and the first concrete create/display Study Area
increment, with local persistence and reopening. See
[fgstudio's feature record](../../../fgstudio/dev/features/study-area-draft.md).

Use a fresh modular Shiny package and the existing fluvgeo context functions.
Local means the R host, not the browser's filesystem. The eventual goal is FGDB
read/write through approved USACE ArcGIS Enterprise access; its connection and
authorization design remains open. No Enterprise deployment or new geospatial
operation is authorized by this initial app increment. Owner review of the working
app drives selection of the next slice.

The owner subsequently accepted the starter, required draw/import/watershed
boundary entry, and approved **drawing first**. Geospatial tool selection must
prioritize open source, well-supported tools, trusted teams, high throughput and
tidyverse compatibility where possible (Leaflet is the user's example). See
[FG Studio's decision](../../../fgstudio/dev/decisions/adr-0002-geospatial-tools-and-boundary-inputs.md).
This does not authorize terrain processing or migration of existing applications.

## What the owner has established

- Keep the existing toolbox, User Manual and Technical Manual aligned, and
  continue servicing customers through the legacy production workflow.
- Use this transition to reconsider tool order and the fluvgeo API, not merely
  translate ArcPy functions into R.
- Eliminate unnecessary analyst interactions through smarter operations and
  defensible defaults while retaining consequential human judgment.
- Design desktop and Shiny experiences together. The owner's unrecorded ideas
  for reduced-interaction workflows are essential input, not gaps for the agent
  to fill by assumption.
- Technical success of the clipping prototype does not approve its placement in
  the workflow or justify implementing its QGIS wrapper next.

## Accepted starting point — owner clarification, 2026-09-14

Begin with **Shiny: start a new project**, then design forward until the new
open-source path can join existing FG tools. The exact joining point needs to be
identified against actual input and runtime requirements; it is not yet chosen.
Integrate the early Study Area/FGDB capabilities into the new-project experience.

For each step, capture the Shiny outcome and minimum required user decisions,
the corresponding QGIS toolbox view, and the shared fluvgeo responsibilities.
These are complementary views, not a requirement for identical forms or one
function per screen. Existing prototypes are candidates for reuse, not a fixed
sequence the new design must follow.

**Now:** design and add shared open-source capabilities while leaving the legacy
ArcGIS toolbox intact and protecting its existing fluvgeo interfaces.
**Later:** deliberately align both toolboxes on the new backend and a common
documented process. This is an accepted migration direction, not a completed
compatibility assessment or authorization to change production now.

## Verified starting evidence — a focused baseline, not a complete audit

| Existing evidence | Design question it raises; not a decision |
| --- | --- |
| [User Manual, Level 1](../../../FG-User-Manual/Level-1.qmd) includes boundary/LAS/raster preparation, manual cutlines, Hydro DEM, native Esri stream derivation and smoothing, editing and FG flowline tools. | Which complete user tasks should the new workflow expose, and which mechanics should disappear behind them? |
| [Technical Manual, Level 1](../../../FG-Tech-Manual/Level-1.qmd) distinguishes a contributing-watershed DEM from the detailed stream terrain model and discusses multiple survey periods. | Which terrain extents and products must be preserved for which downstream uses? A single generic clipping step cannot establish that choice. |
| [Technical Manual toolbox reference](../../../FG-Tech-Manual/Toolbox.qmd) describes purposes, parameters and links to implementations and user procedures. | How will changed grouping/defaults/methods remain traceable across code and both manuals without rewriting the supported legacy instructions? |
| [_02_HydroDEM.py](../../../FluvialGeomorph-toolbox/tools/_02_HydroDEM.py), [_03_ContributingArea.py](../../../FluvialGeomorph-toolbox/tools/_03_ContributingArea.py) and [_04_StreamNetwork.py](../../../FluvialGeomorph-toolbox/tools/_04_StreamNetwork.py) contain ArcPy and, for the latter two, TauDEM orchestration. | Which existing methods should be retained, replaced or combined? The manual and repository expose variants, not proof of one universal operating sequence. |
| [Current clipping prototype](../../../fluvgeo/dev/features/terrain-clipping.md) executes a bounded crop/mask and records its run. | Is this a public tool, an internal reusable operation, part of a larger workflow, or unnecessary in the first slice? **Undecided.** |

The manual's current Level 1 includes terrain development; the new design has
discussed a pre-Level-1 stage. Naming and the transition between these stages need
an explicit crosswalk, not an assumption that either manual is wrong. No full
manual/code conformance or current analyst-practice audit is claimed here.

## Proposed charrette sequence — for the owner to steer

1. **Describe the desired experience.** Sketch the selected Shiny new-project workflow. Capture
   starting information, required result, repeated work across surveys and the
   places where the user should decide or review. Hear the owner's ideas before
   generating a candidate tool list.
2. **Compare with current practice.** Include native ArcGIS operations and manual
   work as well as FG scripts. Mark work to retain, combine, automate, eliminate
   or investigate. Separate a proposed improvement from an accepted method.
3. **Shape the shared API and client experiences.** Distinguish reusable spatial
   operations, workflow-level calls and QGIS/Shiny interaction. Decide what a user
   sees, what is automatic, what can be revised, and what requires intervention.
   Do not assume one public function, one form or one report per historical step.
4. **Approve one implementation slice.** Agree on outputs, defaults/overrides,
   human checkpoints, compatibility and failure behavior; identify corresponding
   User Manual instructions, Technical Manual methods and verification evidence.
   Then implement that slice without reopening every minor engineering choice.

Use one evolving capability crosswalk as decisions emerge: **current practice
and manual references -> desired outcome -> automatic work / human decisions ->
proposed API and client interaction -> documentation/compatibility impact ->
owner disposition**. Do not prepopulate the future design with invented methods.

## Historical design inputs and remaining boundaries

**Accepted refinement:** use the existing ohwm2 UI as the concrete starting point,
with browser delivery of the desktop L1 Report as the outcome. Work backward from
the report through L1 Dimensions to eliminate capabilities already present and
identify missing integration or functions. First consider how existing FGDB-capable
Study Area tooling enters that UI. See the
[source-grounded backward trace and proposed first UI slice](shiny-l1-backward-trace.md).
This selects the design objective, not implementation or a final screen sequence.

The original Study Area interaction discussion has advanced into FG Studio;
do not reopen completed starter choices from this historical list. Current
interaction/API choices, parked work and qualification limits belong to the
member plan and feature contracts. Complete desktop report parity, subsequent
client convergence and enterprise bindings must still be demonstrated rather
than inferred from this charrette. Legacy recovery and new-project creation
remain distinct entry cases.

For a new slice, recover its accepted member requirements and remaining expert
choices first. The dated backward trace can identify questions to recheck, but
does not override later code/contracts or authorize a production cutover.
Deterministic-runtime, storage and archive-preservation decisions remain in force.
