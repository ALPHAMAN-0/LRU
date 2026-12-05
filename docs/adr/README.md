# Architecture Decision Records

Each ADR records one decision that shapes this repo. The format follows Michael Nygard's style, as described at adr.github.io. To add one, copy [template.md](template.md) and take the next number. Never rewrite an accepted ADR. Supersede it with a new one and update the status of the old one.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-hash-map-and-doubly-linked-list-for-lru-order.md) | Use a hash map and a doubly linked list for LRU order | accepted | unknown |
| [0003](0003-standard-library-only-python-3-9-plus.md) | Use only the standard library, targeting Python 3.9 and later | accepted | unknown |
| [0004](0004-lazy-expiry-with-monotonic-injectable-clock.md) | Use lazy expiration with absolute deadlines on an injectable monotonic clock | accepted | unknown |
| [0005](0005-differential-testing-against-ordereddict-oracle.md) | Verify the cache with differential tests against an OrderedDict oracle | accepted | unknown |

The dates of ADR-0002 to ADR-0005 are `unknown` because the repo has no dated decision record. ADR-0001 is dated with the day this record was written.
