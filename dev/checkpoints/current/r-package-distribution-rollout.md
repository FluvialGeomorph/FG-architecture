# Checkpoint: Analyst workstation R package distribution

- **Date:** 2026-12-22
- **Status:** active
- **Owning repository or work stream:** Cross-repository analyst workstation deployment

## Objective

Adopt the accepted [distribution agreement](../../features/r-package-distribution.md)
through manual backend Windows releases, then minimal consumer installation
changes. The policy is compatible binaries first, conditional source compilation
with working Rtools, and a clear failure when required build tools are unavailable.

## Completed work

- The owner accepted the shared agreement and rollout direction on 2026-12-22.
- The agreement records the USACE Windows analyst problem, ArcGIS Pro and future
  QGIS clients, Windows-only FG binaries, and unchanged Linux Shiny source policy.
- Toolbox requirements now record the conditional fallback and the implemented
  binary-only path as a deferred gap. No fallback code was changed in this pass.
- Responsibility remains with backend release owners and client installers;
  no catalog, build service or package-management framework is introduced.

## Current state

Normal toolbox installation still selects the existing FG source refs. The
inactive binary path is stricter than the accepted policy. Real backend assets,
approved target combinations and member adoption are pending. R 4.5.x and 4.6.x
x86_64 are candidate targets, not tested support promises.

The optimization concerns analyst desktops, starting with licensed Windows
ArcGIS Pro, then a future Windows QGIS install tool. It does not implement that
QGIS installer, produce FG macOS/Linux binaries, or alter Shiny deployment.

## Verification performed

The agreement and member metadata establish the RegionalCurve -> fluvgeo
dependency and existing package-development workflows. Earlier package-manager
component probes and source-metadata dependency projections are recorded in the
[toolbox requirements](../../../../FluvialGeomorph-toolbox/dev/features/windows-binary-installation.md).
They do not qualify actual release ZIPs or no-Rtools Pro installation.
No backend build/check, publication or Linux deployment was performed for this plan.

## Remaining work

1. Select approved R/architecture targets and reviewed backend release candidates.
   Add a link and local release checklist to each backend's existing workflow;
   verify its AGENTS route reaches the agreement. Do not duplicate the contract.
2. Prepare RegionalCurve first under its package/data/consumer release checks,
   then fluvgeo against that release under its full package/reporting requirements.
   Preserve held edits and distinguish pre-existing failures from packaging gaps.
3. Manually build/test source tarballs and standard Windows ZIPs. Reuse suitable
   existing assets where verified; never overwrite published bytes or move tags.
   Publish only under each backend's normal release authorization.
4. Return to the toolbox after backend preparation. Use standard pak/R source
   selection, pair fallback sources with the selected release, and populate the
   small URL/ref configuration. A missing direct ZIP URL does not itself provide
   automatic fallback; inspect supported facilities before adding minimal glue.
5. Verify full binary installation without Rtools, source compilation with working
   Rtools, corresponding failure without it, and source installation needing no
   native compiler/external build commands. Include retry/reinstall, an existing
   user's upgrade, approved repository override and a representative licensed report.
6. Adopt the shared policy in a separately scoped future QGIS client increment.
   Its macOS/Linux users install FG source packages with required platform tools;
   QGIS's platform range does not expand FG binary-production scope.
7. Update local release evidence and the reviewed agreement commit, retain prior
   releases for recovery, and remove this checkpoint when adoption is complete.

## Next action

Select the actual RegionalCurve/fluvgeo release candidates and approved Windows/R
targets, then scope backend workflow adoption before building. Refresh each
repository's instructions and Git state; the earlier inspection is not a clean
release baseline.

## Risks and unknowns

- No actual target matrix, binary/source pair or consumer fallback is qualified.
- Native dependencies and future R versions can change availability; source builds
  alone do not freeze dependencies or guarantee platform compatibility.
- Backend test/scientific or reporting failures remain independent release gates.
- No toolbox runtime, held backend fix, customer deployment or publication is
  authorized by this checkpoint. Use the existing cross-repository procedure.

## Durable records updated

- [Shared agreement](../../features/r-package-distribution.md)
- [Toolbox requirements](../../../../FluvialGeomorph-toolbox/dev/features/windows-binary-installation.md)
- [Toolbox adoption plan](../../../../FluvialGeomorph-toolbox/dev/workflows/windows-binary-release-plan.md)
