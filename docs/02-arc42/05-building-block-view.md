# 5. Building block view

This section shows the repo's blocks, and the parts inside the library. The diagrams are in the C4 pages; this section gives the responsibilities and source paths.

## Level 1: whitebox of the repo

See [C4 Level 2: Container](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Cache Library | The LRU cache, its TTL, its counters and its clock helper | `lru_cache.py` |
| Demo Program | Runs the assignment example, the eviction walkthrough and the TTL demo, and prints tables from real cache state | `demo.py` |
| Unit Test Suite | 92 `unittest` test methods: examples, differential tests, TTL, purity, scale, and the demo contract | `test_lru_cache.py` |
| Screenshot Pipeline | Runs the demo, validates rendered pixels, and writes the PNG, the log and the manifest | `scripts/capture_screenshots.py` |
| Photo Verifier | Re-runs each shot, and checks the log and the PNG against the manifest hashes | `scripts/verify_photos.py` |
| Evidence Store | Verbatim text logs, PNG images and the manifest file | `photo/` |
| Make Targets | `demo`, `test`, `test-all`, `shots`, `verify` and `clean` targets | `Makefile` |

The test count (92) was counted at `HEAD` (`def test_` in `test_lru_cache.py`), and the captured log in `photo/04_unit_tests.txt` also says 92.

## Level 2: inside `lru_cache.py`

See [C4 Level 3: Component](../03-c4-model/03-component.md).

| Building block | Responsibility | Key names |
|----------------|----------------|-----------|
| `LRUCache` | Public API and argument checks | `get`, `put`, `peek`, `keys`, `items`, `purge_expired`, `clear`, `stats` |
| `_Node` | One entry, with `key`, `value`, `prev`, `next` and `expires_at`. Uses `__slots__`. | `_Node` |
| Linked list | MRU to LRU order, closed by two sentinels | `_head`, `_tail`, `_reset_chain` |
| Map | Key lookup | `_map` |
| Pointer helpers | The only writes to pointers of real nodes | `_unlink`, `_push_front`, `_move_to_front`, `_remove_node`, `_evict_lru` |
| TTL helpers | Three-state `ttl` argument and the expiry check | `_UNSET`, `_resolve_expiry`, `_is_expired` |
| `CacheStats` | Immutable snapshot of the counters, with `hit_rate` | `CacheStats` |
| `FakeClock` | Deterministic clock for tests and the TTL demo | `FakeClock` |
| `MISS` | Spec value returned on a miss | `MISS` (`-1`) |

All of these are in `lru_cache.py`.

**Evidence:** `lru_cache.py`, `demo.py`, `test_lru_cache.py`, `scripts/capture_screenshots.py`, `Makefile`, `photo/04_unit_tests.txt`
