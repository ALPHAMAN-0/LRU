# 5. Building block view

## Level 1: repo blocks

```mermaid
flowchart TB
    subgraph Library
        LRU["lru_cache.py"]
    end
    subgraph Checks
        Demo["demo.py"]
        Tests["test_lru_cache.py"]
    end
    subgraph Evidence
        Shots["scripts/capture_screenshots.py"]
        Verify["scripts/verify_photos.py"]
        Photo["photo/"]
    end
    Make["Makefile"]
    Demo --> LRU
    Tests --> LRU
    Tests --> Demo
    Shots --> Demo
    Shots --> Photo
    Verify --> Demo
    Verify --> Photo
    Make --> Demo
    Make --> Tests
    Make --> Shots
    Make --> Verify
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Cache library | The LRU cache, its TTL, its counters and its clock helper | `lru_cache.py` |
| Demo | Runs the assignment example, the eviction walkthrough and the TTL demo, and prints tables from real cache state | `demo.py` |
| Test suite | 92 `unittest` tests: examples, differential tests, TTL, purity, scale, and the demo contract | `test_lru_cache.py` |
| Screenshot generator | Runs the demo, validates rendered pixels, and writes the PNG, the log and the manifest | `scripts/capture_screenshots.py` |
| Photo checker | Re-runs each shot, and checks the log and the PNG against the manifest hashes | `scripts/verify_photos.py` |
| Evidence folder | Verbatim text logs, PNG images and the manifest file | `photo/` |
| Make wrappers | `demo`, `test`, `test-all`, `shots`, `verify` and `clean` targets | `Makefile` |

The test count (92) is taken from `README.md` and `CLAUDE.md`. It was not counted again for this document.

## Level 2: inside `lru_cache.py`

```mermaid
flowchart TB
    API["LRUCache public API: get put peek keys items purge_expired clear"]
    Map["_map: dict from key to node"]
    Chain["Linked list: head, nodes ordered MRU to LRU, tail"]
    Pointers["Pointer helpers: _unlink, _push_front, _move_to_front, _remove_node, _evict_lru"]
    TTL["TTL helpers: _validate_ttl, _resolve_expiry, _is_expired"]
    Stats["CacheStats counters: hits, misses, evictions, expirations"]
    Clock["time_fn: time.monotonic or FakeClock"]
    API --> Map
    API --> Chain
    API --> TTL
    API --> Stats
    Chain --> Pointers
    Map --> Pointers
    TTL --> Clock
```

| Block | Responsibility | Key names |
|-------|----------------|-----------|
| `LRUCache` | Public API and argument checks | `get`, `put`, `peek`, `keys`, `items`, `purge_expired`, `clear`, `stats` |
| `_Node` | One entry, with `key`, `value`, `prev`, `next` and `expires_at`. Uses `__slots__`. | `_Node` |
| Linked list | MRU to LRU order, closed by two sentinels | `_head`, `_tail`, `_reset_chain` |
| Map | Key lookup | `_map` |
| Pointer helpers | The only writes to pointers of real nodes | `_unlink`, `_push_front`, `_move_to_front`, `_remove_node`, `_evict_lru` |
| TTL helpers | Three-state `ttl` argument and the expiry check | `_UNSET`, `_resolve_expiry`, `_is_expired` |
| `CacheStats` | Immutable snapshot of the counters, with `hit_rate` | `CacheStats` |
| `FakeClock` | Deterministic clock for tests and the TTL demo | `FakeClock` |
| `MISS` | Spec value returned on a miss | `MISS` (`-1`) |

Source paths: all of these are in `lru_cache.py`.
