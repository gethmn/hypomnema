# Tooling (Tier 2: Recommended)

This install targets Tier 2 tooling. Add tools as the project needs them.

| Tool | Purpose | Status |
|------|---------|--------|
| **markdownlint** | Format consistency (Tier 1 baseline) | Recommended; not yet configured |
| **Git + PRs** | Version control, review (Tier 1 baseline) | In use |
| **Vale** | Terminology consistency and style-guide enforcement | Recommended; not yet configured — consider adding a `.vale.ini` pointing at the [vision glossary](../product/vision.md#glossary) |
| **Log4brains** | ADR static-site generation | Recommended; defer until there are 15+ ADRs |
| **Structurizr** | C4 diagram generation from DSL | Recommended; start with ASCII diagrams (see [`architecture/overview.md`](../architecture/overview.md)); upgrade to Structurizr when diagrams become hard to keep in sync |

Tier 3 tools (Cucumber, link checker, custom generators) are deferred; revisit if the docs outgrow manual review.
