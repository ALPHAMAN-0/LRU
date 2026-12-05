# Architecture (arc42)

This folder holds the architecture of the LRU cache in the [arc42](https://arc42.org) template, one file per section. The repo is one Python module, `lru_cache.py`, with a demo, tests and screenshot scripts around it. The cache uses a hash map and a doubly linked list so that `get` and `put` run in O(1) amortised time, and it has optional per-entry expiry (TTL).

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | A fixed-size LRU cache with optional TTL, for Python 3.9+ with no install step |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Standard library only, Python 3.9, in-memory, no lock, and the pointer-code rules |
| 3 | [Context and scope](03-context-and-scope.md) | A library called in process; no network, files or users |
| 4 | [Solution strategy](04-solution-strategy.md) | Hash map plus doubly linked list with sentinels, lazy expiry, differential tests |
| 5 | [Building block view](05-building-block-view.md) | `lru_cache.py` plus the demo, the tests, the screenshot scripts and `photo/` |
| 6 | [Runtime view](06-runtime-view.md) | Eviction on a full put, expiry on get, and the screenshot pipeline |
| 7 | [Deployment view](07-deployment-view.md) | No deployment target; runs on a developer machine with `make` or `python3` |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Validation, `-1` as the miss value, monotonic time, determinism, testing |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Index of the six ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Five quality scenarios: correctness, TTL boundary, performance, determinism, portability |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Not thread-safe, `-1` ambiguity, no scan resistance, expired entries holding slots |
| 12 | [Glossary](12-glossary.md) | LRU, MRU, sentinel, TTL, deadline, oracle and other terms |

## Quick tour

For a 10-minute overview, read §1, §3, §4 and §5. Then look at the [C4 Level 2 container diagram](../03-c4-model/02-container.md).

The decisions behind the design are in the [ADR folder](../04-adr/README.md). The requirements are in the [traceability matrix](../05-rtm/README.md).
