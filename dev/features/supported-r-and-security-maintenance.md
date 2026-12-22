# Supported R versions and proactive security maintenance

Status: owner-directed requirements accepted 2026-12-22. Implementation and
qualification gaps remain explicit in the [initial qualification checkpoint](../checkpoints/current/supported-r-qualification.md).

## Problem and rationale

Increasingly automated offensive tooling makes slow updates and unknown software
exposure harder to tolerate. The project must maintain supported software,
identify what it actually tests and operates, and evaluate additional hardening.
Passing an old test run, retaining a reproducible environment or building a
Windows binary does not establish that the underlying software still receives
security fixes. These requirements cover all eleven core repositories and their
applicable build/test/runtime dependencies, without authorizing customer changes.

## R maintenance baseline

Project support follows **publicly documented R-community security maintenance**
and published adoption/deprecation information, not which patch someone requested
from IT. Record supported release series, for example `R 4.4.x`, `R 4.5.x` or
`R 4.6.x`, in one maintained policy record here when the supporting public evidence
is established. Repositories link here; they do not copy patch-specific lists.
Update the series record as community support changes. Administrative installation
approval is an operational constraint, not evidence of security maintenance.

Let R enforce package version constraints through `DESCRIPTION`; use standard
R/pak for dependencies and existing test/build commands. Operators select a usable
supported installation. Exact patches belong in test/release evidence, not broad
project requirements. Test representative available patches per supported series,
not every historical patch. No custom version selector, resolver, runtime registry,
compatibility service or replacement package manager is needed.

The newest upstream release is not automatically required. Plan adoption and
retirement around the community's published support information while accounting
for rollout lag. Consult [R release/maintenance information](https://developer.r-project.org/),
the [R development guide](https://contributor.r-project.org/rdevguide/chapters/getting_started.html)
and [R Core security statements](https://blog.r-project.org/posts/cve-2024-27322/).
A release archive, available binary or institutional approval does not establish
security maintenance. The reviewed primary sources describe release/patched
branches and advisories but do not establish a guaranteed older-series security
LTS calendar; where dates/status are not published, record that uncertainty rather
than invent support windows or deprecation dates. The owner's earlier examples
identify versions in use, not independent proof of community security support.

Review applicable advisories, missing fixes and any documented maintenance/backport
coverage through normal maintenance/risk processes. Keep security maintenance,
operational availability and tested compatibility distinct. This is a concise
maintenance policy, not an automatic upgrade or new release-gating engine.

## Development-triggered agentic review

Initial public evidence reviewed 2026-12-22:

| R series | Published evidence and limit |
| --- | --- |
| R 4.6.x | [R Core's release page](https://developer.r-project.org/) identifies the current release series; the development guide describes its patched branch. No fixed security end date is asserted here. |
| R 4.5.x | The release page records its wrap-up release. That is not evidence of an ongoing older-series security-update commitment. |
| R 4.4.x | [CRAN retains historical releases](https://cran.r-project.org/bin/windows/base/old/); archive availability does not establish a security-maintenance window. |

The reviewed primary sources do not establish a multi-series security LTS matrix.
Keep unconfirmed older-series maintenance explicit rather than inventing approval
or retirement dates. Existing compatibility targets and test results retain their
own scope; this table is sourced guidance, not an executable version allowlist.

During normal development, check this guidance when updating packages, changing
the R environment or preparing a meaningful local build/release. Refresh public
support matrices, R release/maintenance sources and security notices when their
status may have changed. Reuse the session's current evidence rather than
rechecking after every edit, test or chat turn. Update clear, sourced series-level
facts here and identify affected testing/adoption/retirement work. Conflicting or
unpublished status stays explicit; an archive is not security-maintenance evidence.

The check preserves local edits and uses existing documentation/build procedures.
It does not install software, change `DESCRIPTION`, invent a resolver or checker,
commit/push, publish or deploy. Record exact tested patches only in normal
execution evidence. This is part of the existing agent workflow: no scheduled
automation, background watcher, custom build hook or new R/package-management
machinery is required.

## Testing and release requirements

- Each repository must retain evidence for the supported R series on its applicable
  platforms: exact R used, OS/architecture, dependency/library environment, source
  revision, commands/workflow, results and unexecuted scope. Verify changes on those
  series and qualify a new baseline before promotion. Reuse still-applicable
  evidence rather than rerunning unaffected checks; an old-version result does
  not qualify a new runtime. Newer upstream releases may be separate readiness
  lanes and must not block a supported-series release just for being newer.
- Use existing standard R package, testthat, pkgdown/Quarto and local GIS/app
  workflows. Exercise producer/consumer interfaces, compiled dependencies,
  fixtures, reporting and saved-data compatibility where applicable. Separate
  offline tests from licensed/live-service/hosted integrations; a skip or blocked
  lane is not a pass. Documentation-only repositories test their applicable
  R-dependent tooling/rendering rather than inventing analytical package tests.
- Qualify Windows analyst installations separately from Linux Shiny source builds.
  Windows binary availability/compatibility does not establish Linux support or
  current security maintenance. Retain the existing Linux deployment method.
- Record platform/hosting constraints before promotion. New runtime installation,
  agency approvals, customer deployment, automatic upgrades and new CI services
  are not implied. Prefer existing approved automation; the toolbox's local-only
  testing policy remains in force. No bespoke matrix runner is required.
- Keep reusable requirements here and execution evidence in the owning repo's
  existing change/release/check records. The initial checkpoint tracks the current
  gap; it is not another runtime registry or a permanent compatibility database.

## Broader hardening evaluation

Use a proportionate threat/dependency review, informed by
[NIST's Secure Software Development Framework](https://csrc.nist.gov/Projects/SSDF).
Evaluate the following; specific product, infrastructure or workflow changes
still need scoped design and approval rather than automatic implementation.

| Area | First evaluation |
| --- | --- |
| Dependency and platform exposure | Inventory direct/transitive R packages, native libraries, OS/GIS/Bridge/provider, Quarto and hosting dependencies from existing metadata; identify maintenance owners and advisory sources. |
| Trusted acquisition and releases | Review approved sources, immutable release identity, standard integrity/authenticity verification and maintainer/build access; retain rollback/recovery provenance. |
| Untrusted inputs and execution | Review uploads, paths/archive extraction, shell/process arguments, R startup hooks, package installation and serialized R inputs. Treat code-bearing/deserialized or retrieved content as untrusted until its trust boundary is established. |
| Credentials, access and agent operation | Review secret handling, least privilege, repository/deployment permissions, external-content instruction handling and explicit production approval boundaries. |
| Detection and response | Establish advisory triage, affected-component assessment, remediation/exception ownership, safe reporting and operator communication through existing issue/release processes. |
| Recovery and resilience | Review backup/restore tests, preservation of scientific source data and fixtures, reproducible recovery and containment of a compromised component. |

Security maintenance is ongoing engineering, not a claim that this documentation
audit has performed penetration testing, qualified all runtimes or eliminated
vulnerabilities. Scientific acceptance and operational security authority retain
their existing owners.
