# 11. Risks and technical debt

Each item was found in the code or the README. The mitigation is a suggestion unless the repo already applies it.

| ID | Risk or debt | Where seen | Suggested mitigation |
|----|--------------|------------|----------------------|
| R-01 | The class is not thread-safe. `get` changes the list, so readers also need exclusive access. | `lru_cache.py` module docstring, `README.md` (Known limitations) | Wrap the cache in a single lock in the caller, and hold it for every call, including `get`. The class leaves this to the caller by design. |
| R-02 | `-1` is both the miss value and a possible stored value. | `README.md`, `lru_cache.py` (`MISS`) | Use `key in cache`, or pass a unique object as `default`. The spec fixes `-1` as the default. |
| R-03 | No scan resistance. A sequential scan longer than the cache evicts the whole hot set. | `README.md`, `TASK3.md` | Use an algorithm such as LRU-K, ARC or an admission filter. Plain LRU cannot fix this. |
| R-04 | An expired entry that was touched recently keeps its slot. A live entry can be evicted instead. | `README.md`, [ADR-0004](../adr/0004-lazy-expiry-with-monotonic-injectable-clock.md), `test_lru_cache.py` (test_dead_entry_near_mru_still_holds_its_slot) | Call `purge_expired()` on a timer when keys with short TTLs are written and not read again. |
| R-05 | `len()` counts expired entries that have not been reclaimed. | `README.md`, `lru_cache.py` (`__len__`) | Call `purge_expired()` before reading `len()` if an exact live count is needed. |
| R-06 | Entries are counted, not weighed. One large value costs the same as a small one. | `README.md` (Known limitations) | Not planned. Would need a size argument and a size-aware eviction loop. |
| R-07 | The screenshot pipeline works only on macOS, and it has fixed paths for Chrome and the Menlo font. | `scripts/capture_screenshots.py` (`CHROME`, `MENLO`) | Read these paths from an argument, or fall back to Pillow's default font when the file is missing. |
| R-08 | The `lru_cache.py` module docstring says the invariants are asserted by a "tests" folder. There is no such folder. The tests are in `test_lru_cache.py`. | `lru_cache.py` module docstring | Correct the docstring to name `test_lru_cache.py`. |
| R-09 | The README's sample output says "Ran 75 tests", but the README's text and the captured log say 92. | `README.md` (Testing section), `photo/04_unit_tests.txt` | Update the sample text to the current count, or make it generic. |
| R-10 | The README's claim of green runs on Python 3.9, 3.13 and 3.14 was not checked for this document. | `README.md` (Testing section) | Re-run `make test-all` and record the result with its date. |
| R-11 | The screenshot PNG files depend on the renderer, so their hashes change if the environment changes. | `photo/MANIFEST.json` | Keep the `.txt` logs as the source of truth, and treat PNG hashes as a record of one run. |
