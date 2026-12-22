# ADR-0005: Analyst-staged FileGDB migration to the GPKG desktop standard

- Date: 2026-09-10
- Status: accepted user-directed migration architecture; exact folder/schema
  contracts, conversion tooling and enterprise qualification remain unfinished.
- Scope: legacy archive preparation, the new desktop filesystem standard and
  FGDB desktop/archive intake. Toolbox expansion is paused to clarify this design.
- Complements [ADR-0004](adr-0004-folder-based-spatial-deliverables.md) and
  [FGDB ADR-0024](../../../FGDB/dev/decisions/adr-0024-geopackage-local-standard-and-archive-reconstruction.md).

## Context and verified evidence

The user distinguishes the untouched USACE legacy archive from a deliberately
reconstructed migration workspace. The migrating analyst need not be the original
maker. Copying selected artifacts into an explicit hierarchy is part of recovering
their meaning, not merely an intermediate file-format conversion.

**Verified locally:** `FG-filedata` is a workspace data folder, not a repository
with its own Git metadata. It has `FileGDB` and `GPKG` branches, each containing
`Collections/FluvialGeomorph`. The FileGDB branch contains `MVR_Copperas_Creek`,
one Stream folder with a populated Stream `.gdb`, and `Reaches/R01` through `R15`
with fifteen populated `.gdb` directories. `NWO_Papillion` is presently an empty
Study Area folder. The GPKG branch has no project deliveries yet.

This inspection verifies physical organization and file presence, **not** clean
scientific content, complete hierarchy, Survey Event dates or migration readiness.
No Study Area `.gdb` or explicit Survey Event directory level is present in the
inspected prototype. The existing layout is design evidence, not a final schema.
No agency archive was accessed or altered for this review.

## Decision

```text
USACE legacy archive (untouched)
  -> analyst selection, copying and hierarchy reconstruction
FileGDB branch (migration staging only)
  -> validated, explicit format/schema conversion
GPKG branch (new desktop home)
  -> FGDB validation, reconciliation and governed loading
USACE-wide ArcGIS Enterprise / PostgreSQL SDE
```

1. **Preserve the legacy archive.** Analysts review projects and manually copy
   only selected clean Reach–Survey–Event FileGDB artifacts into staging. No
   archive-wide rewrite, in-place repair, move or deletion is implied.
2. **Configure FileGDB staging.** The standardized Collection / Study Area /
   Stream / Reach / Survey Event organization makes intended parentage explicit.
   Analysts manually reconstruct Study Area and Stream FileGDBs under a contract
   still to be defined. Record source provenance and interpretations; names and
   folder placement alone do not create governed identities or establish quality.
3. **Convert a configured project into GPKG delivery.** Tooling reads the completed
   staging representation and writes separately validated target artifacts.
   Conversion must preserve the explicitly supplied hierarchy, not guess missing
   intent. Unresolved inputs are not silently promoted to conversion-ready status.
4. **Use GPKG as the continuing desktop home and FGDB file-intake boundary.**
   Desktop tools produce and maintain the new representation there. FileGDB is a
   transitional migration input, not a parallel long-term output standard or a
   direct route into the new FGDB desktop/archive loader. New open-source projects
   need not manufacture a FileGDB intermediate. FGDB loads only the qualified
   GPKG representation through its governed enterprise interfaces.

**GPKG means the folder delivery profile:** GeoPackage vectors/related tables,
external GeoTIFF analytical terrain, explicit metadata and ordinary reports.
It does not mean every artifact is placed inside a `.gpkg`. The accepted raster
boundary and enterprise mosaic/storage decisions are unchanged. Successful
conversion does not imply scientific approval or enterprise load acceptance;
not every retained desktop intermediate necessarily belongs in enterprise storage.

There is no ongoing FileGDB/GPKG dual-write or reverse synchronization requirement.
Retention or cleanup of migration staging after successful conversion needs a
separate policy; no automatic deletion is authorized. Existing ArcGIS production
use continues until an explicit cutover. This does not redesign Shiny's service
integration or authorize direct SQL writes to SDE system structures.

## Rationale and alternatives

Analyst reconstruction uses familiar legacy artifacts while forcing missing
parent-level context into the open. A single qualified desktop representation
keeps the FGDB loader from maintaining independent legacy and new-format ingestion
semantics. Local standardization aligns with the FGDB data model but remains useful
without an enterprise load.

In-place archive conversion, bypassing GPKG with a direct legacy FileGDB load, and
maintaining both branches as permanent desktop standards are not the selected
migration path. The workflow does not require all legacy projects to be migrated.

## Ownership, verification and next design work

FGDB owns governed identity, enterprise crosswalk and loading contracts; fluvgeo
owns shared conversion, spatial fidelity checks and report assessment. Desktop
clients expose these shared capabilities. This assigns target responsibilities,
not implemented converter or loader capabilities.

**Next:** define the smallest versioned staging/delivery contract, grounded in
the new folder and the Cole Creek interpretation. It must specify:

- what makes a selected artifact "clean" and a staged project ready to convert;
- Study Area and Stream FileGDB layers/tables, identities, parentage and the
  analyst's naming/boundary rationale (HUC12 is optional, not universal);
- Reach–Survey–Event placement and date precision, including multiple events
  per Reach and events that cannot be distinguished by year alone;
- source-to-staging provenance and the explicit FileGDB-to-GPKG type, geometry,
  CRS, unit, raster, metadata and relationship mappings;
- target folder/GeoPackage names, shared terrain links and failure/retry rules;
- distinct staging, conversion-fidelity and FGDB-load review outcomes in the
  evolving Study Area report, followed by one complete representative trial.

**Unknown:** these detailed contracts, the prototype datasets' compliance, full
conversion coverage and the final staging retention policy. No conversion, data
movement, package deployment or enterprise operation was performed by this decision.
