# Architecture (arc42)

This folder holds the architecture of the LRU cache in the arc42 template (https://arc42.org), one file per section. The repo is one Python module, `lru_cache.py`, with a demo, tests and screenshot scripts around it. The cache uses a hash map and a doubly linked list so that `get` and `put` run in O(1) amortised time, and it has optional per-entry expiry (TTL).

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

The decisions behind the design are in the [ADR folder](../adr/README.md). The requirements are in the [traceability matrix](../requirements/traceability-matrix.md).
