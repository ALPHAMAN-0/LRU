# Requirements traceability matrix

**Last updated:** 2026-12-05

## Sources and legend

The repo has no requirements document and no issue tracker data. The requirements below come from `README.md` (the feature list and usage notes), `CLAUDE.md` (rules for changes), `ARCHITECTURE.md` and `TASK3.md`. Each row names its source. Where a requirement is only implied by the code, the row says so in its Source column.

**Status legend**

- `Implemented`: the code does what the requirement says, and a test or a direct code reading shows it.
- `Partial`: the code exists, but part of the requirement is not covered by tests or cannot be run in every environment.
- `Not implemented`: described in the docs but missing from the code. No row has this status.
- `Unverified`: cannot be checked by reading the code alone, for example a timing claim.

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Create a cache with `Cache(capacity)`. Reject a capacity that is not a positive `int`, including `bool` and `float`. | `README.md` ("Design decisions and trade-offs") | [§5](../architecture/05-building-block-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `lru_cache.py` | `test_lru_cache.py` (TestConstruction) | Implemented |
| FR-02 | `put(key, value)` inserts a new key or updates an existing one. | `README.md` (Architecture / How it Works) | [§6](../architecture/06-runtime-view.md) | `lru_cache.py` | `test_lru_cache.py` (TestBasicOperations) | Implemented |
| FR-03 | `get(key)` returns the stored value, or `-1` on a miss. A custom `default` may be passed. | `README.md`, `TASK3.md` | [§8](../architecture/08-crosscutting-concepts.md) | `lru_cache.py` | `test_lru_cache.py` (TestSpecExample, TestBasicOperations) | Implemented |
| FR-04 | `peek`, `in`, `len`, `keys()`, `items()` and `stats` do not change the order or the counters. | `README.md` ("How LRU ordering is maintained", "TTL / expiration") | [§6](../architecture/06-runtime-view.md), [ADR-0002](../adr/0002-hash-map-and-doubly-linked-list-for-lru-order.md) | `lru_cache.py` | `test_lru_cache.py` (TestPurity, TestEvictionAndRecency) | Implemented |
| FR-05 | When the cache is full and a new key is inserted, the least recently used entry is evicted. | `README.md`, `TASK3.md` | [§6](../architecture/06-runtime-view.md), [ADR-0002](../adr/0002-hash-map-and-doubly-linked-list-for-lru-order.md) | `lru_cache.py` | `test_lru_cache.py` (TestEvictionAndRecency, TestSpecExample) | Implemented |
| FR-06 | A successful `get` and a `put` on an existing key make that entry the most recently used. A failed `get` does not reorder anything. | `README.md` ("How LRU ordering is maintained") | [§6](../architecture/06-runtime-view.md) | `lru_cache.py` | `test_lru_cache.py` (TestEvictionAndRecency) | Implemented |
| FR-07 | Updating an existing key never evicts another entry. | `README.md`, `ARCHITECTURE.md` | [§6](../architecture/06-runtime-view.md) | `lru_cache.py` | `test_lru_cache.py` (TestBasicOperations, TestEvictionAndRecency) | Implemented |
| FR-08 | Optional TTL: a cache-wide `default_ttl`, a per-`put` `ttl`, and `ttl=None` for an entry that never expires. | `README.md`, "TTL / expiration" | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-lazy-expiry-with-monotonic-injectable-clock.md) | `lru_cache.py` | `test_lru_cache.py` (TestTTL) | Implemented |
| FR-09 | An entry is dead at its deadline (`>=`). Dead entries are reclaimed lazily and by `purge_expired()`, which returns the count removed. | `README.md`, `lru_cache.py` docstrings | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-lazy-expiry-with-monotonic-injectable-clock.md) | `lru_cache.py` | `test_lru_cache.py` (TestTTL) | Implemented |
| FR-10 | Lifetime counters: hits, misses, evictions and expirations. `hit_rate` is 0.0 when there are no lookups. | `README.md`, `lru_cache.py` | [§8](../architecture/08-crosscutting-concepts.md) | `lru_cache.py` | `test_lru_cache.py` (TestStats) | Implemented |
| FR-11 | `keys()`, `items()` and iteration return live entries, most recently used first. | `README.md`, `lru_cache.py` | [§5](../architecture/05-building-block-view.md) | `lru_cache.py` | `test_lru_cache.py` (TestBasicOperations, TestPublicSurface) | Implemented |
| FR-12 | `clear()` removes every entry and keeps the lifetime counters. | `lru_cache.py` docstring | [§6](../architecture/06-runtime-view.md) | `lru_cache.py` | `test_lru_cache.py` (TestBasicOperations, TestStats) | Implemented |
| FR-13 | `demo.py` runs the assignment example and prints a `[PASS]` line only when the returned values match. | `README.md`, Quick start | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `demo.py` | `test_lru_cache.py` (TestDemoContract) | Implemented |
| FR-14 | The screenshots in `photo/` are made from real runs. The text logs in `photo/` hold the verbatim output, and `photo/MANIFEST.json` records the hashes. | `README.md`, "Output screenshots" | [§7](../architecture/07-deployment-view.md) | `scripts/capture_screenshots.py`, `scripts/verify_photos.py` | `test_lru_cache.py` (TestDemoContract, text golden files only); the PNG hashes are checked by `scripts/verify_photos.py`, which is not a unit test | Partial |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | `get` and `put` run in O(1) amortised time. Eviction is O(1). | `README.md`, `lru_cache.py` docstring | [§10](../architecture/10-quality-requirements.md), [ADR-0002](../adr/0002-hash-map-and-doubly-linked-list-for-lru-order.md) | `lru_cache.py` | None (no automated test). `demo.py --section perf` prints timings by hand and is not part of `all`. | Unverified |
| NFR-02 | The library, demo and tests use only the Python standard library. | `README.md`, `CLAUDE.md` | [ADR-0003](../adr/0003-standard-library-only-python-3-9-plus.md) | `lru_cache.py`, `demo.py`, `test_lru_cache.py` | None (no automated test). The rule is held by review. | Implemented |
| NFR-03 | The code stays compatible with Python 3.9 and later. | `CLAUDE.md`, `README.md` | [ADR-0003](../adr/0003-standard-library-only-python-3-9-plus.md) | `lru_cache.py` | None in the test file. `Makefile` target `test-all` runs the suite on each interpreter it finds. The README's claim of green runs on 3.9, 3.13 and 3.14 was not re-run for this document. | Implemented |
| NFR-04 | The clock is `time.monotonic` by default and can be replaced through `time_fn`, so TTL tests need no sleep. | `lru_cache.py`, `README.md` | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-lazy-expiry-with-monotonic-injectable-clock.md) | `lru_cache.py` | `test_lru_cache.py` (TestTTL, TestConstruction) | Implemented |
| NFR-05 | Demo output is byte-identical across runs and at most 80 columns wide. | `CLAUDE.md`, `demo.py` | [§7](../architecture/07-deployment-view.md) | `demo.py` | `test_lru_cache.py` (TestDemoContract) | Implemented |
| NFR-06 | The six structural invariants hold after every public call. | `ARCHITECTURE.md`, `lru_cache.py` docstring | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0005](../adr/0005-differential-testing-against-ordereddict-oracle.md) | `lru_cache.py` | `test_lru_cache.py` (assert_invariants, TestDifferentialAgainstReferenceModel, TestDifferentialWithTTL) | Implemented |
| NFR-07 | Memory use is O(capacity): one dict entry and one node per resident entry. | `README.md` (Space) | [§10](../architecture/10-quality-requirements.md) | `lru_cache.py` | None (no automated test) | Unverified |

## Coverage summary

- Requirements: 21 in total, 14 functional (FR-01 to FR-14) and 7 non-functional (NFR-01 to NFR-07).
- With automated tests: 17. That is all 14 FR rows, of which FR-14 is only partly covered, and 3 NFR rows (NFR-04, NFR-05, NFR-06).
- Implemented: 18. Partial: 1 (FR-14). Unverified: 2 (NFR-01, NFR-07). Not implemented: 0.
- Requirements with no automated test: NFR-01, NFR-02, NFR-03, NFR-07.

## Gaps

**Requirements without automated tests**

- NFR-01 (O(1) amortised time). The test suite checks correctness at scale (`TestScale`) but not the complexity bound. The timing check in `demo.py --section perf` is manual.
- NFR-02 (standard library only). Enforced by review only.
- NFR-03 (Python 3.9 and later). Checked by `make test-all` when run by hand, not by a test file.
- NFR-07 (memory bound). No test measures it.
- FR-14 (screenshots). The PNG files are checked by `scripts/verify_photos.py`, which is not in the unit test suite. The PNG renderer needs macOS and Pillow.

**Documented features missing from the code**

- None found.

**Documented behaviour that is not tested**

- The README's example output (`Ran 75 tests`) does not match the 92-test count in the README's own text and in the captured log. The example is only illustrative. The number of tests in the file was not counted for this document.
