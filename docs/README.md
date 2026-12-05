# LRU cache: documentation

The LRU cache is a fixed-size Least Recently Used cache for Python with optional per-entry expiry (TTL). It uses a hash map and a doubly linked list so that `get` and `put` run in O(1) amortised time. It uses only the Python standard library.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Checking how it runs | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files are outside `docs/`. The pillars above describe them; they were not changed by this documentation work.

- [README.md](../README.md): the project overview, the usage examples, the design decisions and the known limitations.
- [ARCHITECTURE.md](../ARCHITECTURE.md): the six invariants and the pointer surgery, step by step.
- [CLAUDE.md](../CLAUDE.md): the rules for changing the code.
- [TASK3.md](../TASK3.md): the short answers for the assignment's Task 3.
- [photo/](../photo/): the screenshots, their verbatim text logs, and `MANIFEST.json`.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `3839e85` | Whole repository. Migrated from the 2026-12-05 layout: five pillars, six ADRs (one new), C4 model added. |
