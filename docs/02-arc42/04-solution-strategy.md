# 4. Solution strategy

This section gives the main technology choices and how each quality goal is reached.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| O(1) lookup and O(1) recency update | Hash map plus doubly linked list. A `dict` maps each key to a node. The nodes form a list from most to least recently used. | [ADR-0002](../04-adr/0002-hash-map-and-doubly-linked-list-for-lru-order.md) |
| Eviction without a search | Each node stores its own key. Evict `tail.prev` and delete its map entry directly. | [ADR-0002](../04-adr/0002-hash-map-and-doubly-linked-list-for-lru-order.md) |
| Simple pointer code | Two sentinel nodes. `head` and `tail` hold no data. Unlink and insert need no edge-case branches. | [ADR-0002](../04-adr/0002-hash-map-and-doubly-linked-list-for-lru-order.md) |
| Optional expiry without a timer | Lazy expiry with absolute deadlines. Each node stores `expires_at`. Dead entries are dropped when touched or when an insert needs room. | [ADR-0004](../04-adr/0004-lazy-expiry-with-monotonic-injectable-clock.md) |
| Deterministic time in tests | Injectable clock. `time_fn` defaults to `time.monotonic`. Tests and the TTL demo use `FakeClock`. | [ADR-0004](../04-adr/0004-lazy-expiry-with-monotonic-injectable-clock.md) |
| Confidence in pointer code | Differential testing. Random operations are compared with an `OrderedDict` model after every step. | [ADR-0005](../04-adr/0005-differential-testing-against-ordereddict-oracle.md) |
| No install step | Standard library only. | [ADR-0003](../04-adr/0003-standard-library-only-python-3-9-plus.md) |
| Output that can be trusted | Verbatim logs and hashes. The text logs in `photo/` hold the exact program output. `photo/MANIFEST.json` records hashes. `scripts/verify_photos.py` checks them against live runs. | [§6 scenario 3](06-runtime-view.md#scenario-3-generating-the-screenshots) |
| Strict input checks | Reject bad types and values early. `bool` and `float` capacities are refused, and so are non-positive TTLs. Unhashable keys raise before the cache changes. | [§8](08-crosscutting-concepts.md#input-validation) |
| Thread safety left to the caller | The class has no lock. | [ADR-0006](../04-adr/0006-no-lock-callers-own-mutual-exclusion.md) |

## Structure

The library is a single module, `lru_cache.py`. It has no package layout, no plugins and no subclasses. The public classes are `LRUCache`, `CacheStats` and `FakeClock`, plus the `MISS` constant. The parts are shown in [C4 Level 3](../03-c4-model/03-component.md) and detailed in [section 5](05-building-block-view.md).

**Evidence:** `lru_cache.py`, `ARCHITECTURE.md`, `scripts/verify_photos.py`, `photo/MANIFEST.json`
