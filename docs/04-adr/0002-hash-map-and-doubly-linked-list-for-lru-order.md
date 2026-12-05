---
status: accepted
date: 2026-09-23
decision-makers: project maintainers
---

# Use a hash map and a doubly linked list for LRU order

## Context and Problem Statement

`get` and `put` must both run in O(1) amortised time. A `dict` gives O(1) lookup but cannot say which entry was used least recently. A linked list can move a node to the front in O(1), but finding a key in it takes O(n). The implementation needs both pieces, and each must reach the other's data without a search.

## Decision Drivers

* `get` and `put` run in O(1) amortised time
* Eviction needs no search
* The pointer mechanics are visible in the code, as the assignment asks

## Considered Options

* A `dict` from key to node, plus a doubly linked list with two sentinel nodes
* `collections.OrderedDict` with `move_to_end`
* A singly linked list with a `dict`
* A plain `dict` with a last-used counter and a scan for eviction

## Decision Outcome

Chosen option: "A `dict` from key to node, plus a doubly linked list with two sentinel nodes", because it keeps `get`, `put` and eviction at O(1) amortised time and keeps the pointer code visible (`TASK3.md`, point 4).

The `dict` (`_map`) finds a key. The list runs from most recently used to least recently used, bracketed by `head` and `tail`, which hold no data. Each node stores its own key, so eviction takes `tail.prev` and removes its map entry without a search.

### Consequences

* Good, because lookup, promotion, insert and eviction each take a fixed number of pointer writes plus one dict operation.
* Good, because the sentinels remove the empty-list and edge-node branches (`ARCHITECTURE.md`).
* Bad, because pointer code is easy to get wrong. The six invariants in `ARCHITECTURE.md` must hold after every call.
* Bad, because the code is longer than an `OrderedDict` version would be.

### Confirmation

`assert_invariants()` in `test_lru_cache.py` checks the six invariants. `TestDifferentialAgainstReferenceModel` compares the cache with an `OrderedDict` model after every operation. A change to the pointer code must keep both green (`CLAUDE.md`).

## Pros and Cons of the Options

### `OrderedDict` with `move_to_end`

* Good, because it is correct and shorter.
* Bad, because it hides the pointer mechanics that the assignment asks the author to show (`TASK3.md`, point 4).
* Neutral, because it is used in this repo as the test oracle instead (see [ADR-0005](0005-differential-testing-against-ordereddict-oracle.md)).

### A singly linked list with a `dict`

* Good, because each node needs less memory.
* Bad, because removing a node needs its predecessor, which means a walk from the head. That makes removal O(n) (`README.md`, "Data structures used").

### A plain `dict` with a last-used counter and a scan for eviction

* Good, because the code is very simple.
* Bad, because eviction needs a scan of all entries, so it is O(n) (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `lru_cache.py` (module docstring, `LRUCache`, `_unlink`, `_push_front`, `_evict_lru`), `README.md` ("Data structures used"), `ARCHITECTURE.md`, `TASK3.md`. The earliest git evidence is commit `f40fee6` (2026-09-23), which adds `lru_cache.py`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
