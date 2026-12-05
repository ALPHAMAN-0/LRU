# 9. Architecture decisions

The decisions are kept as MADR records in the [ADR folder](../04-adr/README.md). An accepted ADR is never rewritten. A new decision supersedes it with a new ADR.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-hash-map-and-doubly-linked-list-for-lru-order.md) | Use a hash map and a doubly linked list for LRU order | accepted | 2026-09-23 |
| [0003](../04-adr/0003-standard-library-only-python-3-9-plus.md) | Use only the standard library, targeting Python 3.9 and later | accepted | 2026-09-23 |
| [0004](../04-adr/0004-lazy-expiry-with-monotonic-injectable-clock.md) | Use lazy expiration with absolute deadlines on an injectable monotonic clock | accepted | 2026-09-23 |
| [0005](../04-adr/0005-differential-testing-against-ordereddict-oracle.md) | Verify the cache with differential tests against an OrderedDict oracle | accepted | 2026-09-23 |
| [0006](../04-adr/0006-no-lock-callers-own-mutual-exclusion.md) | Leave the cache without a lock: callers own mutual exclusion | accepted | 2026-09-23 |

ADR-0002 to ADR-0006 were backfilled from the code. Their dates are the earliest git evidence, not the day the decision was made.
