# ADR-0005: Verify the cache with differential tests against an OrderedDict oracle

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

Pointer bugs in a linked list are silent. A wrong pointer can still return the right value for a while. Example tests check only the cases the author thought of. `CLAUDE.md` requires that any change to pointer code keeps `TestDifferentialAgainstReferenceModel` green. The invariants are listed in `ARCHITECTURE.md`.

## Decision

We keep an independent reference model built on `collections.OrderedDict` (`ReferenceLRU`), and a TTL-aware model (`ReferenceTTLCache`). Seeded random operations run against both. After every operation the tests compare the returned value and the full MRU-to-LRU order. `assert_invariants()` checks the chain structure every 500 steps and at the end. The oracle is checked against the spec example first.

## Alternatives Considered

### Alternative 1: Example-based unit tests only
- **Pros**: Easy to read and to debug.
- **Cons**: Misses cases that nobody wrote down.
- **Why not**: The README makes this argument for the differential test.

### Alternative 2: Property-based testing library
- **Pros**: Generates and shrinks failing cases.
- **Cons**: Adds a dependency, which the repo avoids ([ADR-0003](0003-standard-library-only-python-3-9-plus.md)).
- **Why not**: Not used in this repo (inferred from the standard-library-only rule).

### Alternative 3: Real `time.sleep` in TTL tests
- **Pros**: Tests the real clock.
- **Cons**: Slow and flaky.
- **Why not**: `FakeClock` gives deterministic time (`lru_cache.py`, `FakeClock` docstring).

## Consequences

### Positive
- Failures print the seed, so they can be reproduced.
- Each differential run checks both values and ordering.

### Negative
- The suite takes seconds to run. The captured log shows about 4 seconds for 92 tests.

### Risks
- The oracle and the implementation can share a wrong reading of the spec. The spec example is checked against the oracle to reduce this risk.
