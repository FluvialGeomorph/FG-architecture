# Architecture decision records

This directory preserves consequential organization choices, rationale, alternatives, and consequences. Add an ADR when a choice constrains future work; do not use ADRs for status, minor edits, or current-state summaries. Update an accepted ADR only for corrections or status/supersession metadata; normally supersede it with a new ADR. Maintainers accept decisions, and accepted records are permanent history. Architecture documents describe the resulting current state.

Use [template.md](template.md). Historical ADRs are not rewritten merely because the template later evolves.

## Decision index

| Record | Accepted scope / current interpretation |
| --- | --- |
| [ADR-0001: Organization context repository](adr-0001-organization-context-repository.md) | Organization map with independent member authority. |
| [ADR-0002: Agentic-context standard](adr-0002-agentic-context-standard.md) | Incremental local adoption; current tooling is described in governance/workflows. |
| [ADR-0003: Checkpoints over transcripts](adr-0003-checkpoints-over-session-transcripts.md) | One concise checkpoint per unfinished work stream. |
| [ADR-0004: Folder-based spatial deliverables](adr-0004-folder-based-spatial-deliverables.md) | External GeoTIFF terrain plus GeoPackage vectors/tables; qualification is bounded. |
| [ADR-0005: Analyst-staged archive migration](adr-0005-analyst-staged-archive-migration.md) | Preserve archives; configured FileGDB staging precedes qualified folder delivery. |
| [ADR-0006: Deterministic user tooling](adr-0006-deterministic-user-tooling.md) | No AI-service prerequisite in supported analyst workflows. |
| [ADR-0007: Owner-led redesign](adr-0007-owner-led-toolbox-redesign.md) | Owner-approved increments; its initial pause was refined by ADR-0008/0009. |
| [ADR-0008: Shiny-led new-project design](adr-0008-shiny-led-new-project-design.md) | Parallel client design, with subsequent stepwise implementation under ADR-0009. |
| [ADR-0009: Stepwise migration through FG Studio](adr-0009-stepwise-open-source-workflow-migration.md) | Current migration strategy; live task order belongs in member plans. |

Accepted status records an owner decision, not whether its file has been committed
or whether every implementation is verified. Dates and follow-up sections in
older ADRs describe their decision-time context. The
[system overview](../architecture/system-overview.md) and member plans are the
entry points for current state.
