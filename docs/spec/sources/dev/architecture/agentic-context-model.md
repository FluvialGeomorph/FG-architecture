# Agentic context model

```text
task prompt
    -> applicable AGENTS.md
        -> conditional context routes
            -> current repository and Git evidence
                -> governing requirements and owner review
                    -> scoped implementation with consistency review
                        -> verification
                            -> documentation promotion
                                -> checkpoint only when resumable state remains
```

`AGENTS.md` contains concise standing rules and conditional routes. `/dev` contains durable knowledge, governance, and operational state. The conversation contains temporary task reasoning. Important outcomes must move from the conversation into the correct durable artifact before completion.

New tasks do not automatically inherit prior conversation reasoning. A checkpoint retains only useful resumable state: objective, completed and remaining work, verification, risks, and the next action. It is not a transcript.

`FG-architecture/AGENTS.md` does not automatically govern sibling repositories because Git repositories and instruction scopes remain independent. A cross-repository task must explicitly begin with organization context, then load the applicable instructions and evidence from every repository in scope. Participating repositories should gradually adopt their own root `AGENTS.md` files that route to their local durable context and reference this standard where appropriate.

Installing a newer `reproducibleai` package alone does not update these routes.
Use the [native scaffold update workflow](../workflows/update-agentic-context.md)
to reconcile shared guidance with local rules. During work, follow
[specification consistency](../workflows/maintain-specification-consistency.md)
to update the owning requirement and affected references together. Prefer
standard ecosystem facilities and small manual procedures; a custom framework
requires a demonstrated capability gap.

The specification book (build procedure: `spec-book/README.md`) is a generated human reading
interface. Its navigation helps readers find owners and inspect source material;
it does not replace Markdown authority, accept requirements or establish that
member implementations comply. Rebuild after source changes and check freshness.
