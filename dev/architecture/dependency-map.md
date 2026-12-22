# Dependency map

## Verified software dependencies

| Consumer | Upstream | Evidence | Classification |
|---|---|---|---|
| `fluvgeo` | `RegionalCurve` | `DESCRIPTION` Imports/Remotes and `R/stream_power.R` calls | verified |
| `fluvgeo` | `fluvgeodata` | `DESCRIPTION` Suggests/Remotes; described as test data | verified |
| `FluvialGeomorph-toolbox` | `fluvgeo` | install script plus direct calls throughout R tools and reports | verified |
| `FluvialGeomorph-toolbox` | `RegionalCurve` | install and region-update scripts | verified |
| `ohwm2` | `fluvgeo` | `DESCRIPTION` Imports/Remotes and app design docs | verified |
| `fgstudio` | `fluvgeo` | `DESCRIPTION` Imports and application architecture | verified |
| `fg-qgis-toolbox` (`fgqgis`) | `fluvgeo` | `DESCRIPTION` Suggests/Remotes and QGIS tool calls | verified |
| `fg-qgis-toolbox` (`fgqgis`) | `fluvgeodata` | `DESCRIPTION` Suggests/Remotes for developer fixtures | verified |
| `FGDB` | `fluvgeodata` | `DESCRIPTION` Suggests/Remotes for optional tests | verified |

`fluvgeodata` is an optional package dependency in R metadata but a test-data dependency by declared role. That distinction should remain visible.
The toolbox installs it only for opt-in developer tests. These edges do not mean
that normal analyst installation requires every backend's test dependencies.

## Contract and implementation-evidence relationships

FGDB owns governed identity, delivery and legacy compatibility requirements used
by fluvgeo and FG Studio. Qualified implementation evidence flows back from those
repositories into the still-developing FGDB specification. This is iterative
contract alignment, not a cyclic R package import or an implemented enterprise
connection. See [ADR-0009](../decisions/adr-0009-stepwise-open-source-workflow-migration.md)
and [FGDB compatibility](../../../FGDB/dev/schemas/legacy-derived-feature-compatibility.md).

FG Studio and the QGIS client develop shared workflows while production ArcGIS
and the canonical ohwm2/customer applications retain their own runtime and release
boundaries. Client convergence is a target, not a claim of completed parity.

## Verified documentation relationships

- `FG-User-Manual` documents toolbox installation, workflows, and report review.
- `FG-Tech-Manual` documents toolbox methods, features, dependencies, `fluvgeo`, `RegionalCurve`, and rapid-assessment tools.
- Technical manual content links to user procedures for operational steps.

Documentation relationships are not runtime dependencies and do not transfer implementation authority.

## External dependencies

The production ArcGIS toolbox requires licensed Windows ArcGIS Pro, R and Esri's
Bridge. QGIS tools use QGIS, R and its Processing R Provider; observed developer
qualification does not establish a production analyst installer. FG Studio is a
local-first Shiny application on the R host; browser execution does not grant
direct access to the browser machine's filesystem. `ohwm2` is a golem/Shiny package.
Exact deployment accounts, private URLs and credentials stay outside this repo.

The [analyst distribution agreement](../features/r-package-distribution.md) covers
manual Windows backend binaries and binary-first conditional source installation
for ArcGIS Pro and the future Windows QGIS installer. Backend release identity
must be retained across binary/source selection. Linux Shiny source-build policy
and macOS/Linux QGIS source requirements remain distinct from Windows packaging.

## Unknowns to resolve

- The exact supported production target and URL for `ohwm2`.
- Whether all toolbox-to-`RegionalCurve` use should remain direct or flow exclusively through `fluvgeo`.
- Further physical delivery bindings and enterprise adoption remain in the FGDB
  and member contracts; this map must not invent a second schema or validator.
