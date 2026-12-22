# Architecture

Maintained organization structure, dependency relationships, capability ownership
and authority belong here. Accepted ADRs explain the choices; member repositories
own detailed implementation and release state.

- [System overview](system-overview.md): current ecosystem, migration boundaries
  and links to member plans.
- [Dependency map](dependency-map.md): runtime/test dependencies versus contract
  and implementation-evidence relationships.
- [Capability ownership](capability-ownership.md): scientific backend, clients,
  data governance and manual responsibilities.
- [Authority model](authority-model.md): scope, precedence and cross-repository changes.
- [Agentic-context model](agentic-context-model.md): how maintained requirements,
  routes, verification and optional human-readable presentation fit together.

Update the owning map when a shared relationship changes. Do not copy member
backlogs, exact schemas or current release inventories into this directory.

For the project boundary, start with [FG participation and local role](fg-project-role.md). For the human specification reader and native build/check commands, see `spec-book/README.md`.
