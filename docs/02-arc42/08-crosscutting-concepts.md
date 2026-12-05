# 8. Crosscutting concepts

This section covers the concepts that run across the library: validation, errors, time, state, testing and security.

## Input validation

- `capacity` must be an `int` and not a `bool`, and it must be greater than 0. Wrong types raise `TypeError`. Wrong values raise `ValueError`.
- `default_ttl` and `ttl` must be a positive number and not a `bool`. `None` is allowed and means no expiry. Strings raise `TypeError`.
- `time_fn` must be callable.

Source: `lru_cache.py` (`__init__`, `_validate_ttl`), tested in `test_lru_cache.py` (`TestConstruction`, `TestTTL`).

## Error handling

- Errors are raised as Python exceptions. The library does not catch them.
- An unhashable key raises `TypeError` before the cache is changed (`TestBasicOperations`).
- `_evict_lru` raises `RuntimeError` if it is asked to evict from an empty list. The callers check first, and the source marks this line `pragma: no cover`.

## Miss values and sentinels

- A miss returns `MISS`, which is `-1`, as the assignment requires. A caller can pass its own `default`.
- `_UNSET` is a private marker that separates "no `ttl` given" from `ttl=None`.
- `-1` is ambiguous when `-1` is stored as a value. The README explains the workaround: pass a sentinel object as `default`, or use `in`.

## Time

- Expiry uses an absolute deadline on a monotonic clock. See [ADR-0004](../04-adr/0004-lazy-expiry-with-monotonic-injectable-clock.md).
- The boundary is `>=`, so an entry with TTL `t` is valid for `[written, written + t)`.

## Persistence and state

- All state is in memory, in one process.
- `clear()` keeps the lifetime counters. It unlinks every node, so values are freed at once rather than by the cycle collector.

## Logging and output

- The library does not log.
- `demo.py` prints its tables. Its output is deterministic: no wall-clock values, addresses or random values.

## Concurrency

- The class is not thread-safe. Even `get` changes the list, so a read lock is not enough. The README leaves locking to the caller. See [ADR-0006](../04-adr/0006-no-lock-callers-own-mutual-exclusion.md).

## Testing

- Tests use `unittest` only.
- `FakeClock` replaces the clock, so TTL tests need no `sleep`.
- `ReferenceLRU` and `ReferenceTTLCache` are independent models. They are compared with the cache after each operation. See [ADR-0005](../04-adr/0005-differential-testing-against-ordereddict-oracle.md).
- `assert_invariants()` checks the six structural invariants listed in `ARCHITECTURE.md`.

## Security

Not applicable to the library: it has no network, file or authentication code. The screenshot script starts subprocesses (`osascript`, `screencapture`, Chrome). It writes only to `photo/` and to temporary folders it creates. No secret, key or credential is in the repo.

## Internationalisation

Not applicable: all output is English text in the code.

**Evidence:** `lru_cache.py`, `test_lru_cache.py`, `demo.py`, `ARCHITECTURE.md`, `scripts/capture_screenshots.py`
