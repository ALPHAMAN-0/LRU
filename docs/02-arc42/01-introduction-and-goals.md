# 1. Introduction and goals

This section says what the LRU cache does, which qualities matter most, and who uses it.

## Requirements overview

The repo provides a fixed-capacity Least Recently Used (LRU) cache for Python. A caller creates `Cache(capacity)` and uses `put(key, value)` and `get(key)`. When the cache is full, the entry that was used least recently is evicted. An optional TTL makes entries expire. The package uses only the Python standard library (`README.md`).

Key features (the full list is in the [RTM](../05-rtm/README.md#functional-requirements)):

- `put`, `get`, `peek`, `keys`, `items`, `clear` and `purge_expired` on `LRUCache`. `Cache` is an alias of the same class (FR-02, FR-03, FR-04, FR-11, FR-12).
- Eviction in exact least-recently-used order (FR-05, FR-06).
- Optional TTL per cache, per `put`, or opt-out with `ttl=None` (FR-08, FR-09).
- Counters for hits, misses, evictions, expirations and size (FR-10).
- A runnable demo, a unit test suite, and screenshots made from real runs (FR-13, FR-14).

## Quality goals

| Priority | Goal (ISO 25010) | Motivation |
|----------|------------------|------------|
| 1 | Functional correctness: exact LRU order and return values | The assignment is judged on these exact results (`README.md`, `TASK3.md`). Cited in [NFR-06](../05-rtm/README.md#non-functional-requirements). |
| 2 | Performance efficiency: `get` and `put` in O(1) amortised time | The reason for the hash map plus linked list (`README.md`). See [NFR-01](../05-rtm/README.md#non-functional-requirements). |
| 3 | Maintainability: results that anyone can check | Demo output is byte-identical, and screenshots are checked against live runs (`CLAUDE.md`). See [NFR-05](../05-rtm/README.md#non-functional-requirements). |
| 4 | Portability: no install step on Python 3.9 and later | Standard library only (`README.md`, `CLAUDE.md`). See [NFR-02](../05-rtm/README.md#non-functional-requirements) and [NFR-03](../05-rtm/README.md#non-functional-requirements). |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Repository maintainer | Keeps the pointer code correct and the rules in `CLAUDE.md` followed. |
| Reviewer | Reads the README and `TASK3.md` and checks the results (inferred: both documents are written against an assignment brief). |
| Calling developer | Gets exact cache semantics with no setup. |

**Evidence:** `README.md`, `TASK3.md`, `CLAUDE.md`, `lru_cache.py`, `demo.py`
