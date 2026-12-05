---
status: accepted
date: 2026-09-23
decision-makers: project maintainers
---

# Verify the cache with differential tests against an OrderedDict oracle

## Context and Problem Statement

Pointer bugs in a linked list are silent. A wrong pointer can still return the right value for a while. Example tests check only the cases the author thought of. How should the pointer code be verified so that bugs nobody wrote a test for are still found?

## Decision Drivers

* Pointer bugs must be found, including cases nobody wrote down
* Failures can be reproduced
* No new dependency (see [ADR-0003](0003-standard-library-only-python-3-9-plus.md))

## Considered Options

* Differential tests against an independent `OrderedDict` oracle, with invariant checks
* Example-based unit tests only
* A property-based testing library
* Real `time.sleep` in the TTL tests

## Decision Outcome

Chosen option: "Differential tests against an independent `OrderedDict` oracle, with invariant checks", because random operations find the cases that example tests miss, and the oracle needs only the standard library.

The reference model `ReferenceLRU` is built on `collections.OrderedDict`, and `ReferenceTTLCache` is a TTL-aware model. Seeded random operations run against both. After every operation the tests compare the returned value and the full MRU-to-LRU order. `assert_invariants()` checks the chain structure every 500 steps and at the end. The oracle is checked against the spec example first.

### Consequences

* Good, because failures print the seed, so they can be reproduced.
* Good, because each differential run checks both values and ordering.
* Bad, because the suite takes seconds to run. The captured log shows about 4 seconds for 92 tests (`photo/04_unit_tests.txt`).
* Bad, because the oracle and the implementation can share a wrong reading of the spec. The spec example is checked against the oracle to reduce this risk.

### Confirmation

`TestDifferentialAgainstReferenceModel` and `TestDifferentialWithTTL` in `test_lru_cache.py` are the check. `CLAUDE.md` requires that any change to pointer code keeps the first one green.

## Pros and Cons of the Options

### Example-based unit tests only

* Good, because they are easy to read and to debug.
* Bad, because they miss cases that nobody wrote down (`README.md`, "Testing").

### A property-based testing library

* Good, because it generates and shrinks failing cases.
* Bad, because it adds a dependency, which the repo avoids ([ADR-0003](0003-standard-library-only-python-3-9-plus.md)).

### Real `time.sleep` in the TTL tests

* Good, because it tests the real clock.
* Bad, because it is slow and flaky. `FakeClock` gives deterministic time (`lru_cache.py`, `FakeClock`).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `test_lru_cache.py` (`ReferenceLRU`, `TestDifferentialAgainstReferenceModel`, `ReferenceTTLCache`, `TestDifferentialWithTTL`), `CLAUDE.md`, `ARCHITECTURE.md`. The earliest git evidence is commit `f40fee6` (2026-09-23), which adds `test_lru_cache.py`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
