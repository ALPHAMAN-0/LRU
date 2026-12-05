---
status: accepted
date: 2026-09-23
decision-makers: project maintainers
---

# Use lazy expiration with absolute deadlines on an injectable monotonic clock

## Context and Problem Statement

TTL is an optional feature. Turning it on must not change the O(1) bound of `get` and `put`. The repo has no background threads and no timers. A wall clock can jump backwards after an NTP correction or a manual change, which would bring back expired entries or drop live ones (`README.md`, "TTL / expiration"). The tests must be deterministic, with no `sleep`. How should entries expire?

## Decision Drivers

* `get` and `put` stay O(1) with TTL on
* Expiry is not affected by wall-clock changes
* Tests are deterministic and need no `sleep`

## Considered Options

* Lazy expiry with absolute deadlines on an injectable monotonic clock
* A background sweeper thread
* A min-heap of deadlines
* `time.time` as the wall clock

## Decision Outcome

Chosen option: "Lazy expiry with absolute deadlines on an injectable monotonic clock", because the read path stays one float comparison, no thread or timer is needed, and the clock can be replaced in tests.

Each node stores `expires_at`, an absolute deadline computed once at write time as clock time plus the TTL. Expired entries are removed in three cases: when a `get` touches them, when an insert needs room and they sit at the LRU end, and when `purge_expired()` is called. The clock defaults to `time.monotonic` and can be replaced through the `time_fn` argument, so tests use `FakeClock`.

### Consequences

* Good, because the read path is one float comparison.
* Good, because the clock can be replaced, so TTL behaviour is tested with `FakeClock` and no sleeps.
* Bad, because expired entries keep their capacity slot until something touches them. `len()` counts them, and `in` does not.
* Bad, because a dead entry that was touched recently sits near the MRU end and is not reclaimed, so a live entry can be evicted in its place. The test `test_dead_entry_near_mru_still_holds_its_slot` pins this behaviour. Callers with short-TTL keys are told to call `purge_expired()` regularly.

### Confirmation

`TestTTL` and `TestDifferentialWithTTL` in `test_lru_cache.py` check the expiry boundary (`>=`), lazy reclamation and `purge_expired()`. `FakeClock` in `lru_cache.py` supplies the clock.

## Pros and Cons of the Options

### A background sweeper thread

* Good, because expired entries go without being touched.
* Bad, because it adds threads to a class that is not thread-safe (see [ADR-0006](0006-no-lock-callers-own-mutual-exclusion.md)).

### A min-heap of deadlines

* Good, because entries expire in deadline order without a scan.
* Bad, because it makes `put` O(log n), and a refreshed TTL needs lazy deletion, so a second structure must stay consistent with the list (`README.md`, "Why not a min-heap of deadlines?").

### `time.time` as the wall clock

* Good, because it is easy to read as a real date.
* Bad, because it can jump backwards (`README.md`, "The clock is `time.monotonic`, not `time.time`").

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `lru_cache.py` (`_resolve_expiry`, `_is_expired`, `FakeClock`, `purge_expired`), `README.md` ("TTL / expiration"), `test_lru_cache.py` (`TestTTL`). The earliest git evidence is commit `f40fee6` (2026-09-23), which adds `lru_cache.py`. The original reasoning was not recorded; points marked (inferred) are reconstructed. Revisit if the O(1) bound stops being the primary goal.
