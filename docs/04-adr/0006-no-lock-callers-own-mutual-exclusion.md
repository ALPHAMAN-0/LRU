---
status: accepted
date: 2026-09-23
decision-makers: project maintainers
---

# Leave the cache without a lock: callers own mutual exclusion

## Context and Problem Statement

`LRUCache` changes its linked list on every call, including `get`. A caller that shares one cache between threads needs protection. Should the class lock its own methods, or should the caller provide mutual exclusion?

## Decision Drivers

* `get` and `put` stay O(1), and a lock must not turn that bound into a claim about contention
* The class stays small and simple
* The limitation is stated where a reader will see it

## Considered Options

* No lock in the class. The class is documented as not thread-safe, and the caller locks every call.
* A lock inside each public method (inferred)
* A reader/writer lock

## Decision Outcome

Chosen option: "No lock in the class. The caller provides mutual exclusion", because `get` changes the list, so a reader/writer lock does not help, and a built-in lock would make the O(1) claim a statement about contention rather than about the data structure (`README.md`, "Known limitations").

### Consequences

* Good, because the class stays small and its O(1) bound is a property of the data structure.
* Good, because the limitation is documented in the module docstring and in the README.
* Bad, because every caller must hold one exclusive lock for every call, including `get`. A caller who forgets gets silent corruption of the list.

### Confirmation

The "Thread safety" section of the `lru_cache.py` module docstring and the "Known limitations" section of `README.md` state the rule. The risk is listed as R-01 in [arc42 §11](../02-arc42/11-risks-and-technical-debt.md).

## Pros and Cons of the Options

### A lock inside each public method (inferred)

* Good, because callers need no locking code.
* Bad, because every call pays for the lock, and the O(1) claim then depends on contention.

### A reader/writer lock

* Good, because reads could run in parallel.
* Bad, because `get` mutates the list, so a read is also a write. The README says a reader/writer lock "does not help" for this reason.

## More Information

Backfilled on 2026-12-06 from the code, as a new ADR for a decision the code shows but no earlier record covers. Evidence: `lru_cache.py` (module docstring, "Thread safety"), `README.md` ("Known limitations", "No lock"), `docs/02-arc42/11-risks-and-technical-debt.md` (R-01). The earliest git evidence is commit `f40fee6` (2026-09-23), which adds `lru_cache.py` with this docstring. The original reasoning was not recorded; the options marked (inferred) are reconstructed.
