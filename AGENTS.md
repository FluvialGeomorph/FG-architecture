# Agent instructions

## Identity and scope

`FG-architecture` is the organization-level map, shared-contract and context
repository for independently versioned FluvialGeomorph repositories. It is not
a monorepo, implementation repository, release registry or transcript archive.
Member repositories own their code, tests, local architecture, releases and
deployments; do not modify a member unless explicitly in scope.

Experts own intent. Read `dev/goals/README.md` and `dev/goals/project-goals.md`,
then the owning contract before choosing a workflow. Help experts review missing
requirements; preserve accepted scope and expose implementation/documentation
drift. A feature, scaffold update or rendered book does not silently expand authority.

## Always-applicable rules

- Inspect repository and Git evidence before consequential changes.
- Preserve unrelated work and keep changes within the authorized repositories.
- Keep instructions concise; maintain detailed knowledge in its existing owner.
- Distinguish verified evidence, accepted requirements, proposals and unknowns.
- Use standard ecosystem capabilities and small manual procedures before custom
  build, installation, validation or synchronization machinery. Demonstrate a
  concrete required capability gap before proposing another framework.
- Treat requirements, routes and workflows as behavior-defining inputs: review
  permitted actions and failure cases, not just file structure.
- Reuse accepted requirements and routine implementation authority; ask only
  about unresolved consequential choices, not every engineering detail.
- Before new feature implementation, establish/review the governing requirements
  with the owner. Ordinary scope approval does not accept unstated design choices.
- Read the workflow named by the applicable route before implementing.
- During the loop and before completion, use
  `dev/workflows/maintain-specification-consistency.md` to reconcile owners,
  references and remaining code/verification gaps.

## Conditional context routes

- Organization purpose/goals: `dev/goals/README.md`, then `dev/goals/project-goals.md`.
- Current ecosystem and member plan links: `dev/architecture/system-overview.md`.
- Dependencies, capability ownership and authority: `dev/architecture/`.
- Consequential accepted decisions and their historical boundaries: `dev/decisions/`.
- Governance and artifact lifecycle: `dev/governance/`.
- Cross-repository changes: `dev/workflows/cross-repository-change.md`.
- Full documentation/evidence reviews: `dev/workflows/review-context-health.md`.
- Requirements elicitation or missing intent: `dev/workflows/conversational-onboarding.md`.
- Existing scaffold updates: `dev/workflows/update-agentic-context.md`; preserve local owners.
- Shared capability requirements: `dev/features/`; exact maintained schemas: `dev/schemas/`.
- Human-readable specification book: `spec-book/README.md`; source files remain authoritative.
- Resumable work only: `dev/checkpoints/current/`.
- Completion: `dev/workflows/complete-development-task.md`.

## Evidence and authority

Accepted ADRs govern their decisions and schemas govern their exact contracts;
member code/tests evidence implemented behavior. Do not treat historical follow-up
lists as current approval or application convenience as a scientific/data contract.
Scientific acceptance and required engineering approval remain human responsibilities.
Complete chat transcripts are not normal context sources.

## Completion and information governance

Update the owning durable artifact before completion. Keep accepted, implemented
and verified states distinct. Check routing, catalog consistency, links, applicable
schema examples and authorized change boundaries. Use a checkpoint only for
meaningful unfinished work, not a routine completion report. Structural validation
or a fresh book does not prove semantic correctness or agent compliance.

Never record credentials, tokens, secrets, restricted data, personal identities,
private deployment details or unnecessarily large logs. Do not commit, release,
publish a site or deploy without authorization.

## Project participation and shared context

For FG-architecture roles, cross-repository interfaces, migration or shared installation requirements, read `dev/architecture/fg-project-role.md` and the linked governing contracts before choosing a mechanism. Read the local purpose through `dev/goals/README.md`; preserve expert authority, accepted requirements and explicit gaps.

Prefer standard R/ecosystem facilities and short manual procedures over custom build, installation, validation or synchronization machinery. Demonstrate a concrete required capability gap before introducing a new layer. After accepted decisions or discovered drift, use `dev/workflows/maintain-specification-consistency.md` during the work and before completion. For existing scaffold upgrades use `dev/workflows/update-agentic-context.md`; retain local customizations.

For human specification review, follow `spec-book/README.md`. Respect the package-site versus developer-only boundary in the local role document. Source Markdown governs; rendering does not accept a requirement, prove conformance or authorize publication. Do not commit, push, publish, release or deploy without authorization.

For supported software versions, security maintenance and test/release eligibility, read the security route in `dev/architecture/fg-project-role.md`. Follow publicly documented R-community security-supported series and published adoption/deprecation information, accounting for rollout lag; do not require the latest R solely because it is newest. Keep approval, maintenance and tested compatibility distinct.
