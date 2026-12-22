# Capability ownership

| Capability | Owning repository | Evidence | Confidence |
|---|---|---|---|
| Organization architecture and context standard | `FG-architecture` | ADR 0001 and repository purpose | verified |
| Regional hydraulic geometry data and calculations | `RegionalCurve` | package DESCRIPTION, functions, and vignettes | verified |
| Shared R fluvial-geomorphology calculations | `fluvgeo` | package DESCRIPTION, exports, and consumers | verified |
| Test fixtures for `fluvgeo` | `fluvgeodata` | both package DESCRIPTION files | verified |
| ArcGIS geoprocessing orchestration | `FluvialGeomorph-toolbox` | toolbox source and README | verified |
| OHWM Shiny UI and reactive orchestration | `ohwm2` | DESCRIPTION, app source, and design docs | verified |
| Implementation-first local Shiny workflow and application persistence | `fgstudio` | DESCRIPTION, project plan and application architecture | verified |
| QGIS client and Processing R Provider integration | `fg-qgis-toolbox` (`fgqgis`) | DESCRIPTION and developer qualification record | verified |
| Governed roll-up identity, delivery and enterprise contracts | `FGDB` | Initiative brief and compatibility schemas | verified |
| User procedures | `FG-User-Manual` | Quarto configuration and chapter set | verified |
| Technical methods and reference | `FG-Tech-Manual` | README, Quarto configuration, and chapters | verified |

Ownership means authority to define and verify the capability in that repository. Consumers may integrate it but should not silently duplicate or reinterpret it.

fluvgeo owns reusable scientific calculations, domain validation and shared
persistence contracts; FG Studio owns its application store/session integration.
FGDB's accepted invariants constrain producers, while grounded member evidence
informs unfinished physical bindings. See [ADR-0009](../decisions/adr-0009-stepwise-open-source-workflow-migration.md).
Neither application-local convenience nor an unresolved enterprise schema settles
the other's contract unilaterally.

Backend packages own their manual source/Windows releases; each client owns its
installer and verification. The [distribution agreement](../features/r-package-distribution.md)
does not turn FG-architecture into a package manager or release registry. Existing
ohwm2/customer deployments remain separate from FG Studio development.

## Scientific records

For each scientific algorithm, the owning repository should maintain:

- assumptions and valid domain;
- input/output units;
- coordinate systems and datums where spatial behavior depends on them;
- references and derivation;
- validation evidence and known limitations; and
- named human review or approval responsibility where required.

The organization catalog currently establishes repository-level ownership only. Function-level scientific ownership is `unknown` and requires human confirmation before automated enforcement.
