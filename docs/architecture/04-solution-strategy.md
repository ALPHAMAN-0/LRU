# 4. Solution strategy

| Problem | Strategy | Detail |
|---------|----------|--------|
| O(1) lookup and O(1) recency update | Hash map plus doubly linked list | A `dict` maps each key to a node. The nodes form a list from most to least recently used. See [ADR-0002](../adr/0002-hash-map-and-doubly-linked-list-for-lru-order.md). |
| Eviction without a search | Each node stores its own key | Evict `tail.prev` and delete its map entry directly. |
| Simple pointer code | Two sentinel nodes | `head` and `tail` hold no data. Unlink and insert need no edge-case branches. |
| Optional expiry without a timer | Lazy expiry with absolute deadlines | Each node stores `expires_at`. Dead entries are dropped when touched or when an insert needs room. See [ADR-0004](../adr/0004-lazy-expiry-with-monotonic-injectable-clock.md). |
| Deterministic time in tests | Injectable clock | `time_fn` defaults to `time.monotonic`. Tests and the TTL demo use `FakeClock`. |
| Confidence in pointer code | Differential testing | Random operations are compared with an `OrderedDict` model after every step. See [ADR-0005](../adr/0005-differential-testing-against-ordereddict-oracle.md). |
| No install step | Standard library only | See [ADR-0003](../adr/0003-standard-library-only-python-3-9-plus.md). |
| Output that can be trusted | Verbatim logs and hashes | The text logs in photo/ hold the exact program output. `photo/MANIFEST.json` records hashes. `scripts/verify_photos.py` checks them against live runs. |
| Strict input checks | Reject bad types and values early | `bool` and `float` capacities are refused, and so are non-positive TTLs. Unhashable keys raise before the cache changes. |

## Structure

The library is a single module, `lru_cache.py`. It has no package layout, no plugins and no subclasses. The public classes are `LRUCache`, `CacheStats` and `FakeClock`, plus the `MISS` constant. Details are in [section 5](05-building-block-view.md).
