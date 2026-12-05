# ADR-0002: Use a hash map and a doubly linked list for LRU order

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest dated evidence is the screenshot manifest (2026-09-23), which postdates this decision.

## Context

`get` and `put` must both run in O(1) amortised time. A `dict` gives O(1) lookup but cannot say which entry was used least recently. A linked list can move a node to the front in O(1), but finding a key in it takes O(n). The implementation needs both pieces, and each must reach the other's data without a search (`lru_cache.py` module docstring, `README.md` "Data structures used").

## Decision

We keep a `dict` from key to node, and a doubly linked list ordered from most recently used to least recently used. Two sentinel nodes, `head` and `tail`, bracket the list and never hold data. Each node stores its own key, so eviction takes `tail.prev` and removes its map entry without a search.

## Alternatives Considered

### Alternative 1: `collections.OrderedDict` with `move_to_end`
- **Pros**: Shorter and correct. Its lookup and reorder are already O(1).
- **Cons**: Hides the pointer mechanics that the assignment asks the author to show (`TASK3.md`, point 4).
- **Why not**: The author chose to write the list by hand. `OrderedDict` is used as the test oracle instead (see [ADR-0005](0005-differential-testing-against-ordereddict-oracle.md)).

### Alternative 2: Singly linked list
- **Pros**: Less memory per node.
- **Cons**: Removing a node needs its predecessor, which means a walk from the head.
- **Why not**: The walk makes removal O(n), which breaks the goal (`README.md`, "Three details that matter").

### Alternative 3: Plain `dict` with a last-used counter and a scan for eviction
- **Pros**: Very simple code.
- **Cons**: Eviction needs a scan of all entries, so it is O(n).
- **Why not**: Not compatible with the O(1) goal (inferred).

## Consequences

### Positive
- Lookup, promotion, insert and eviction each take a fixed number of pointer writes plus one dict operation.
- Sentinels remove the empty-list and edge-node branches (`ARCHITECTURE.md`).

### Negative
- Pointer code is easy to get wrong. The invariants in `ARCHITECTURE.md` must hold after every call.
- More code than `OrderedDict` would need.

### Risks
- `get` mutates the list, so the class is not thread-safe (see [§11](../architecture/11-risks-and-technical-debt.md)).
- Only `_unlink` and `_push_front` may write the pointers of a real node (`CLAUDE.md`). A change that breaks this rule can corrupt the chain silently.
