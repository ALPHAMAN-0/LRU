# 1. Introduction and goals

## Purpose

The repo provides a fixed-capacity Least Recently Used (LRU) cache for Python. A caller creates `Cache(capacity)` and uses `put(key, value)` and `get(key)`. When the cache is full, the entry that was used least recently is evicted. An optional TTL makes entries expire. The package uses only the Python standard library (`README.md`).

## Key features

- `put`, `get`, `peek`, `keys`, `items`, `clear` and `purge_expired` on `LRUCache`. `Cache` is an alias of the same class.
- Eviction in exact least-recently-used order (FR-05, FR-06).
- Optional TTL per cache, per `put`, or opt-out with `ttl=None` (FR-08, FR-09).
- Counters for hits, misses, evictions, expirations and size (FR-10).
- A runnable demo, a unit test suite, and screenshots made from real runs (FR-13, FR-14).

The full list is in the [traceability matrix](../requirements/traceability-matrix.md).

## Quality goals

| Priority | Goal | Why it matters here |
|----------|------|---------------------|
| 1 | Correct LRU order and return values | The assignment is judged on these exact results (`README.md`, `TASK3.md`). |
| 2 | `get` and `put` in O(1) amortised time | The whole reason for using a hash map plus a linked list (`README.md`). |
| 3 | Results that can be checked by anyone | Demo output is byte-identical, and screenshots are checked against live runs (`CLAUDE.md`). |
| 4 | Runs with no install step on Python 3.9 and later | Standard library only (`README.md`, `CLAUDE.md`). |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Repository maintainers | Keep the pointer code correct and the rules in `CLAUDE.md` followed. |
| Readers of the README and `TASK3.md` | Understand the design and check the results (inferred: both documents are written against an assignment brief). |
| Callers of the library | Get exact cache semantics with no setup. |
