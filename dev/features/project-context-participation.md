# Project-wide context participation and specification books

Status: owner-accepted requirements, 2026-12-22. Local adoption and verification
are separate from acceptance. This agreement covers the eleven repositories in
the [system overview](../architecture/system-overview.md#ecosystem).

## Problem and rationale

Shared implementation has advanced faster than some repository entry points.
Updating organization documentation alone does not update independently scoped
member instructions. An agent can follow an old pause, miss a newer contract or
invent custom infrastructure despite accurate guidance elsewhere. Humans also
need a navigable way to review the maintained specification without recovering
intent from chats or implementation history.

Use the existing reproducibleai scaffold, updater and specification-book tools
to make ownership and current requirements discoverable. Keep substantive
requirements with their owner and link affected consumers. Standard tooling and
small manual procedures remain the default; no synchronization service, custom
package manager, drift engine or duplicate requirements registry is introduced.

## Participation requirements

1. Each repository's root `AGENTS.md` routes ecosystem, shared-interface and
   migration work to a local `dev/architecture/fg-project-role.md`, then the
   applicable FG-architecture maps, agreements and member contracts.
2. Local instructions retain their repository's scientific, production, data,
   release and deployment boundaries. Organization routing is conditional; it
   does not require reading every repository for an isolated local change.
3. Review governing purpose and accepted requirements before choosing mechanisms.
   Prefer standard R/ecosystem facilities; demonstrate a concrete capability gap
   before adding custom infrastructure. Use the native consistency workflow
   during changes and before completion, not just during occasional audits.
4. Review adoption/update plans independently per repository, preserve local
   customizations and unrelated edits, and use native APIs. Missing historical
   baselines are not invented. Installing a package alone does not update routes.
5. The reviewed common tooling baseline for this round is reproducibleai
   2026.12.11.9000, source `abeb5fd`, Standard 0.1. Local manifests retain native
   provenance; local adoption records explain retained guidance and gaps.
6. Framework adoption supports participation; it is not an analyst/runtime
   prerequisite, scientific acceptance, production cutover or release approval.
   A clear local entry point and contract links remain useful without rendering.
7. Follow the [supported-R and security-maintenance requirement](supported-r-and-security-maintenance.md)
   for community-supported runtime series, applicable test evidence and
   hardening evaluation. Rollout lag is expected; the latest R is not a mandatory
   target. Older API minimums and historical tests alone do not establish security support.

## Reading and publication boundaries

| Repository | Specification-book placement |
| --- | --- |
| RegionalCurve | Include `docs/spec/` in its existing pkgdown site. |
| fluvgeo | Include `docs/spec/` in its existing pkgdown site. |
| fluvgeodata | Add a standard pkgdown site and include `docs/spec/`; this is an R data package. |
| fgstudio | Include `docs/spec/` in its existing pkgdown site. |
| FG-architecture | Developer-only local `dev-spec/`; no public site integration. |
| FluvialGeomorph-toolbox | Developer-only local `dev-spec/`; no analyst runtime dependency. |
| fg-qgis-toolbox | Developer-only local `dev-spec/` while no pkgdown site is configured. |
| ohwm2 | Developer-only local `dev-spec/` while no pkgdown site is configured. |
| FGDB | Developer-only local `dev-spec/` while no pkgdown site is configured. |
| FG-User-Manual | Developer-only local `dev-spec/`, separate from the analyst Quarto book. |
| FG-Tech-Manual | Developer-only local `dev-spec/`, separate from the scientific Quarto book. |

Existing package sites use normal pkgdown navigation and the native book's
package-site return link. A later pkgdown site for another R package must include
its spec-book too; this round does not create additional application/package
sites beyond the explicitly requested fluvgeodata site. Developer-only output is
ignored and stays outside the manuals' `docs/` publication trees. Keep their
Quarto chapter order and scientific/user content intact.

Presentation sources under `spec-book/` are maintained development assets. Use
the native renderer with source execution disabled. Navigation groups are
reading aids, not claims of origin, acceptance or implementation. Preserve the
authoritative Markdown, explicit historical boundaries and unresolved contracts.
Building a book or package site locally does not authorize remote publication.
Working-tree snapshots can contain unfinished edits and must be reviewed before
any separately authorized publication.

## Alignment and verification

Audit all eleven repositories after this broad adoption, reusing the earlier
four-repository findings. Follow producers, fixtures, clients, governing FGDB
contracts and both manuals together. Separate accepted intent, implemented
behavior and actual verification. Never reinterpret a draft FGDB binding as a
complete physical schema or resume parked scientific work merely to align docs.

Verify native scaffold validity, root-to-owner routing, local links, supported
backend API/dependency declarations and book freshness. Package-site books need
both navigation directions; manual developer books must not enter Quarto chapter
lists or publication output. Preserve unrelated changes byte-for-byte where no
agreed correction intersects them. Runtime, licensed GIS, scientific and customer
deployment qualification remain their owners' separate acceptance responsibilities.
