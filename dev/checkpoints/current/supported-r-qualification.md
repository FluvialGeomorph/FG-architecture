# Checkpoint: Community-supported R series qualification

- **Date:** 2026-12-22
- **Status:** active
- **Owning repository or work stream:** Project-wide supported software and security maintenance

## Objective

Verify the [community-supported R series](../../features/supported-r-and-security-maintenance.md)
through existing member test/build workflows and begin the scoped hardening review.

## Completed work

The owner accepted proactive maintenance/testing and clarified that approval lag
is normal, community security maintenance determines support, support is stated by R series, and standard R/package tooling must own
version/dependency handling. All eleven repositories route to the shared policy.

## Current state

The available workstation installations are R 4.6.0 and 4.6.1; the selected runtime
is 4.6.0. The earlier-series environments mentioned by the owner are not present here. This round's
structural/documentation checks retain their actual local-runtime scope and do
not establish supported-series application qualification. No workstation default,
GIS/hosted runtime or customer application has been changed.

## Verification performed

Official R release sources and workstation routing were inspected. Native scaffold,
link, dependency-declaration and book checks are reported separately. Existing
member tests retain their recorded versions, source revisions and limits.

## Remaining work

1. Use available supported-series environments through normal organization setup;
   keep the support policy only in the shared policy and exact patches in test logs.
2. Reuse applicable member evidence and run missing standard package, fixture,
   report, Shiny, GIS and R-dependent documentation checks. Keep licensed/hosted
   lanes and skips explicit; do not invent analytics tests for documentation repos.
3. Reconcile producer/consumer failures before promotion. Use existing test/release
   records and normal risk/approval processes, without a custom matrix runner.
4. Agree review/advisory/remediation ownership and perform the initial hardening
   evaluation described in the policy before selecting additional mechanisms.

## Next action

Confirm publicly evidenced support coverage, provide any missing series environments, assess reusable backend/data evidence,
then verify affected consumers and their applicable licensed/hosted lanes. Never
require the newest upstream R solely to finish this audit.

## Risks and unknowns

Approved-environment availability, actual maintenance/backport coverage, native
and hosting constraints, operational ownership and response cadence remain open.

## Durable records updated

- [Supported R and security maintenance](../../features/supported-r-and-security-maintenance.md)
- [Project participation](../../features/project-context-participation.md)
- Member root instructions and local project-role routes
