# 9. Architecture decisions

The decisions are kept as ADRs in the [ADR folder](../adr/README.md). An accepted ADR is never rewritten. A new decision supersedes it with a new ADR.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](../adr/0002-hash-map-and-doubly-linked-list-for-lru-order.md) | Use a hash map and a doubly linked list for LRU order | accepted | unknown |
| [0003](../adr/0003-standard-library-only-python-3-9-plus.md) | Use only the standard library, targeting Python 3.9 and later | accepted | unknown |
| [0004](../adr/0004-lazy-expiry-with-monotonic-injectable-clock.md) | Use lazy expiration with absolute deadlines on an injectable monotonic clock | accepted | unknown |
| [0005](../adr/0005-differential-testing-against-ordereddict-oracle.md) | Verify the cache with differential tests against an OrderedDict oracle | accepted | unknown |

The ADRs are backfilled. They were reconstructed from the code on 2026-12-05, so their dates are `unknown` unless the repo shows them.
