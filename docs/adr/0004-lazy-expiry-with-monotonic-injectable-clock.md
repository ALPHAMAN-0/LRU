# ADR-0004: Use lazy expiration with absolute deadlines on an injectable monotonic clock

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

TTL is an optional feature. Turning it on must not change the O(1) bound of `get` and `put`. The repo has no background threads and no timers. A wall clock can jump backwards after an NTP correction or a manual change, which would bring back expired entries or drop live ones (`README.md`, "TTL / expiration"). The tests must be deterministic, with no `sleep`.

## Decision

Each node stores `expires_at`, an absolute deadline computed once at write time as clock time plus the TTL. Expired entries are removed in three cases: when a `get` touches them, when an insert needs room and they sit at the LRU end, and when `purge_expired()` is called. The clock defaults to `time.monotonic` and can be replaced through the `time_fn` argument, so tests use `FakeClock`.

## Alternatives Considered

### Alternative 1: Background sweeper thread
- **Pros**: Expired entries are removed without being touched.
- **Cons**: Adds threads to a class that is not thread-safe.
- **Why not**: The repo states that nothing scans in the background and there is no timer thread (`README.md`, `lru_cache.py` docstring for `purge_expired`).

### Alternative 2: Min-heap of deadlines
- **Pros**: Expires entries in deadline order without a scan.
- **Cons**: Makes `put` O(log n), and a refreshed TTL needs lazy deletion, so a second structure must stay consistent with the list.
- **Why not**: The README says this is the wrong trade for an O(1) cache.

### Alternative 3: `time.time` wall clock
- **Pros**: Easy to read as a real date.
- **Cons**: Can jump backwards.
- **Why not**: The README and the module docstring explain the risk.

## Consequences

### Positive
- The read path is one float comparison.
- The clock can be replaced, so TTL behaviour is tested with `FakeClock` and no sleeps.

### Negative
- Expired entries keep their capacity slot until something touches them. `len()` counts them, and `in` does not.

### Risks
- A dead entry that was touched recently sits near the MRU end and is not reclaimed. A live entry can be evicted in its place. The test `test_dead_entry_near_mru_still_holds_its_slot` pins this behaviour. Users with short-TTL keys are told to call `purge_expired()` regularly.
