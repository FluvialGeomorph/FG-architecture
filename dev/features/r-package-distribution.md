# FG R package distribution for analyst workstations

## Status and authority

Accepted by the owner on 2026-12-22, with the analyst-workstation problem,
rationale and future QGIS scope clarified below. Acceptance defines the intended
agreement; it does not establish member adoption, implemented behavior or verified
platform support. Backend binary preparation precedes further ArcGIS toolbox
fallback implementation. No builds, publication, deployment or held fixes are
authorized merely by acceptance of this document.

This feature owns the agreement between producers and consumers, under
the existing [authority model](../architecture/authority-model.md) and
[cross-repository procedure](../workflows/cross-repository-change.md).
Each member remains authoritative for its code, tests, release procedure and
release evidence. The [first rollout plan](../checkpoints/current/r-package-distribution-rollout.md)
tracks unfinished adoption work; it does not define the contract.

## Problem statement

This capability streamlines deployment of backend R packages to analysts'
workstations, especially USACE-managed Windows computers. It does not prescribe
server deployment, developer workstation setup or a project-wide ban on source
installation. Analysts should be able to install and update the backend needed
by their GIS tools without routinely becoming package-build administrators.

The two desktop client options are FluvialGeomorph-toolbox in ArcGIS Pro, which
requires an Esri license, and the developing fg-qgis-toolbox in QGIS, which is
free and open source. ArcGIS Pro is Windows-only and is the current production
client deployment option. That makes Windows R package binaries the first
distribution priority. QGIS is available on Windows, macOS and Linux; the same
Windows deployment problem will apply when fg-qgis-toolbox and its future install
tool are deployed to analysts' USACE Windows QGIS workstations. This agreement
does not claim that the future QGIS installer or platform combinations are tested.

Source installation of R packages containing C, C++ or Fortran code can require
a compatible Rtools toolchain on Windows. Organization-managed software approval
and installation can delay that prerequisite, particularly after an approved R
upgrade. Analysts can consequently be unable to install the backend or use their
toolbox while waiting for another software installation, creating avoidable
interruptions and support work. The primary reason to produce Windows binaries
is to reduce analysts' need to install Rtools on Windows.

## Rationale and platform policy

**Compile once for normal Windows analyst installation.** Backend maintainers
build standard Windows package ZIPs for supported R environments. ArcGIS Pro
analysts and future Windows QGIS analysts can install those packages without
compiling them locally, reducing setup time and toolchain approval delays.
The future QGIS install tool must efficiently install the same backend packages
through established R dependency and installation facilities, using the policy
below. Backend distribution should support both desktop clients without moving
package-management responsibility into either toolbox.

**Retain source fallback where it is needed.** Binary availability can vary by
package, required version and R environment. Prefer a suitable binary; build only
packages lacking one when the required toolchain is available. Retain the selected
release identity and packages already satisfied by compatible installations.
Otherwise stop with the cause and actionable guidance. This reduces the Windows
Rtools prerequisite without making a missing binary an absolute blocker on a
workstation that can legitimately build the required package.

**Distinguish source archives from native-code compilation.** Installing an R
source archive (.tar.gz) does not necessarily invoke a C/C++/Fortran compiler.
For example, a package containing only R functions and data can be installed
from source without Rtools when its dependencies are already satisfied and its
installation has no external build steps. A missing dependency containing native
code can still require Rtools. The relevant test is whether the planned source
installations require compilation/build commands, not simply whether their
filenames end in .tar.gz. Rtools is not needed to run compiled code already
supplied inside a compatible Windows binary package.

**Limit FG-produced binaries to Windows.** Although QGIS itself supports macOS
and Linux, the project is choosing to produce only Windows R package binaries.
For fg-qgis-toolbox on macOS/Linux, FG backend packages must therefore be installed
from their source releases; third-party dependencies may use whatever compatible
distribution their own approved platform process supports. Users/administrators
must provide native compilers, build utilities and system libraries when needed.
Those facilities are available through macOS/Linux tooling, but are not guaranteed
to be preinstalled: macOS may need Xcode Command Line Tools/additional compilers,
and Linux may need compiler and development-library packages. They use their
platform's tools rather than Rtools. No macOS/Linux binary production or QGIS
deployment implementation is introduced by this agreement.

**Keep Linux Shiny deployment independent.** The project's existing policy of
installing backend R packages and required dependencies from source in the Linux
application environment remains unchanged. It permits builds against the chosen
Linux environment and its system libraries. This refers to backend/add-on R
packages, not a requirement to rebuild R or its bundled base packages. Reliable deployment still
requires controlled R/package versions, compatible system dependencies and
application verification; compiling from source alone does not guarantee them.
Source builds are the project's policy here, not a claim of universal industry
preference: established deployment tooling also supports Linux binaries. This
workstation optimization does not change Shiny dependency files or deployment
recipes, or introduce Windows ZIPs into server deployment.

**Keep the implementation maintainable.** Use ordinary package releases and
standard R/pak dependency management. Keep each toolbox a thin GIS client; avoid
custom artifact catalogs, package provenance formats, build services and recovery
frameworks. Supported Windows release coverage can evolve with approved R
environments while these responsibilities and platform boundaries stay stable.

## Participants and boundaries

| Owner | Owns locally | Agreement with other repositories |
| --- | --- | --- |
| FG-architecture | Shared distribution expectations and ownership | Maintain this agreement and its links; do not become a release registry or implementation repository. |
| [RegionalCurve](../../../RegionalCurve/dev/workflows/r-package-development.md) | Package metadata, source, Windows builds, tests and releases | Supply standard source/Windows packages that fluvgeo and the toolbox can consume. |
| [fluvgeo](../../../fluvgeo/dev/workflows/r-package-development.md) | Package metadata, source, Windows builds, tests and releases | Declare compatible RegionalCurve dependencies; supply standard source/Windows packages for desktop and Linux consumers. |
| FluvialGeomorph-toolbox | ArcGIS Pro installation, release selection, fallback and user messages | Consume selected backend releases through standard R/pak facilities; keep the client thin. |
| fg-qgis-toolbox (future deployment) | QGIS client installation and its future install tool | Apply the same backend installation policy on Windows; consume FG source releases on macOS/Linux. Planned requirement, not a delivered installer. |
| Linux Shiny applications (outside this deployment change) | Their existing Linux source/dependency/build/deployment processes | Retain the existing source-build policy and local dependency controls. Windows ZIPs are not Linux deployment inputs. |

fluvgeodata remains an optional developer fixture package, outside the initial
two-backend release scope. Assess its existing test needs without turning it into
a normal analyst prerequisite. No application deployment or scientific/data/API
change is part of this packaging agreement.

## Producer deliverables

Choose maintained targets under the [supported-R/security requirement](supported-r-and-security-maintenance.md).
Earlier 4.5.x/4.6.x candidate coverage below is historical planning, not a permanent
support promise. Binary compatibility or an available asset does not establish
that the runtime still receives security maintenance.

- Manually build ordinary Windows R package ZIPs with standard R tooling and the
  appropriate maintainer toolchain. Publish them on the owning backend's versioned
  GitHub release alongside its portable source tarball, under its normal release
  approval. Preserve standard package metadata; do not add custom provenance,
  artifact catalogs, archive validators, build frameworks or installed libraries.
- Windows and source artifacts must represent the same reviewed package release
  and package version. A consumer falling back to source must retain the selected
  release identity, rather than switching to a moving development branch.
- Document which R series/architecture were tested in normal release notes or
  the existing release checklist. R 4.5.x and 4.6.x x86_64 are initial candidate
  targets, not verified support. Distinguish assets by R series where needed;
  normally reuse within a patch series. Do not assume cross-series compatibility.
- Declare dependencies through DESCRIPTION and use existing compatibility tests,
  including RegionalCurve -> fluvgeo checks. Keep source packages usable by the
  existing Linux workflow. Retain preceding releases for recovery; do not replace
  published artifacts or move released tags in place.

## Windows consumer policy confirmed by the owner

1. Use a compatible binary whenever it satisfies the selected release/dependency
   requirements, even when a newer source package exists.
2. If no suitable binary exists, install only the packages needing source from
   their selected sources. If compilation is required, first verify compatible,
   working Rtools using established R tooling. Do not rebuild packages already
   satisfied by suitable installed packages/binaries or broadly upgrade others.
3. If required compilation cannot be supported, fail with the package/cause and
   actionable setup guidance. Installing source containing only R code/data does
   not itself require Rtools when its dependencies and installation steps need
   no compiler/external build tools, as explained above. Missing sources,
   dependencies, network access and
   other native installation failures remain failures, not reasons to change the
   selected release or bypass organizational controls.

The target is no Rtools prerequisite for normal, fully covered Windows binary
installations, with conditional source fallback when needed. This is not an
unconditional binary-only installation policy. Keep solving, downloads, caching,
installation and recovery with standard R/pak; no custom retry/fallback framework.

## Keeping the agreement aligned

Maintain this shared behavior once. Member release/installation workflows link
here and contain only their local procedure, acceptance evidence and known gaps.
At adoption, record the reviewed FG-architecture commit/section in the normal
member change or release record; a live link alone must not silently change an
already-qualified release. Repositories keep their independent version numbers.

For each clarification: edit the owning shared section, identify affected members,
update their local references/procedures within the scoped change, and distinguish
accepted intent, implementation and verified behavior. If consumer code is
deferred, record that gap explicitly rather than leaving contradictory requirements.
Verify producer artifacts first, then consumer integration. Reuse ordinary Git
reviews and existing release checklists; no synchronization service, duplicated
specification, custom contract-version API or new tracking framework is needed.

## Current evidence and gaps

**Verified:** existing organization records assign these roles; RegionalCurve and
fluvgeo have package-development/release procedures; the toolbox has a standard
pak installer and local binary requirements. The toolbox currently selects FG
GitHub sources. Its inactive binary path is binary-only and does not implement
the newly confirmed conditional fallback. See its
[local requirements](../../../FluvialGeomorph-toolbox/dev/features/windows-binary-installation.md).

**Unknown/pending:** actual backend release refs and Windows assets to adopt,
approved target combinations, producer adoption of this shared agreement and
clean-machine/Pro acceptance. Backend working-tree edits are not release inputs
merely because they exist. No Linux app configuration is changed by this plan.
The future Windows QGIS installer is owner-directed scope, not verified behavior;
its implementation and platform qualification remain separate work.

## Technical references

- [Esri system requirements](https://doc.esri.com/en/arcgis-pro/latest/get-started/arcgis-pro-system-requirements.html)
  and [licensing](https://doc.esri.com/en/arcgis-pro/latest/get-started/about-licensing.html):
  Windows platform and valid-license requirements for ArcGIS Pro.
- [QGIS project](https://github.com/qgis/QGIS) and [downloads](https://qgis.org/download/):
  free/open-source licensing and Windows/macOS/Linux distributions.
- [R installation manual](https://cran.r-project.org/doc/manuals/r-release/R-admin.html#Installing-packages):
  package source/binary installation and platform build prerequisites.
- [Posit Linux binary support](https://docs.posit.co/rspm/admin/serving-binaries.html):
  source compilation is not the only supported Linux deployment approach.
