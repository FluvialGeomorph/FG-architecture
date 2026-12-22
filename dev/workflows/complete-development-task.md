# Complete a development task

## Trigger

A scoped organization documentation, contract or maintenance task is ready.

## Procedure

1. Read `AGENTS.md`, the organization goals and the applicable accepted contract,
   then the route's workflow. Distinguish the current human direction, evidence,
   proposals and historical design. Recover established scope before eliciting it again.
2. Inspect Git state and preserve unrelated changes. Name every affected member
   and its authority; organization write access is not permission to change siblings.
   For package updates, R environment changes or meaningful local builds/releases,
   review [R-series support and security maintenance](../features/supported-r-and-security-maintenance.md).
   Reuse current session evidence; refresh public support guidance when needed,
   without a scheduled job or custom build hook.
3. Use standard R/ecosystem/native maintenance facilities and the smallest coherent
   change. A custom layer needs a demonstrated required capability gap. A short
   manual release procedure is preferable when it meets the need.
4. Implement only authorized changes. After an accepted requirement or discovered
   contradiction, use [specification consistency](maintain-specification-consistency.md)
   during the loop rather than appending a later competing instruction.
5. Review meaning and permitted actions for humans and agents. Verify structure,
   catalog/relationship consistency, links, applicable schema examples and member
   evidence proportionately. Source inspection is not runtime or scientific qualification.
6. Update the destinations required by the
   [promotion matrix](../governance/artifact-standard.md). Preserve decision-time
   ADR history; consolidate current facts in maintained owners. Keep unimplemented
   or unverified consequences explicit.
7. Review the final diff and changed repository set. Refresh affected generated
   documentation through its normal workflow; a fresh render is not acceptance.
   Remove resolved questions and duplicate requirements.
8. Update one current checkpoint only when useful work remains; otherwise archive
   or remove it. Report the outcome, actual checks and remaining gaps without
   creating a routine completion narrative.

## Completion boundaries

Do not declare implementation compliant while required code/data/tests or local
adoption remain outstanding. A scaffold update or book build certifies only its
documented technical checks. Do not commit, publish, release or deploy unless
explicitly authorized.

## Cross-repository completion and human review

Use the [local project role](../architecture/fg-project-role.md) before shared-boundary work. Select standard R/ecosystem facilities first and justify any custom layer against a demonstrated required gap. Follow [specification consistency](maintain-specification-consistency.md) during the loop: reconcile owners, affected consumers and remaining implementation/evidence gaps. Keep historical approval separate from current verification.

Refresh affected specification-book output with the native build/check commands in `spec-book/README.md`, using the local package-site/developer-only policy. Retain existing package, licensed GIS, manual and deployment verification gates; a scaffold or book check does not replace them. Preserve unrelated edits. No commit, push or publication is implied.
