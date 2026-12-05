# Architecture Decision Records

This folder records the significant technical decisions of the LRU cache in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-hash-map-and-doubly-linked-list-for-lru-order.md) | Use a hash map and a doubly linked list for LRU order | accepted | 2026-09-23 |
| [0003](0003-standard-library-only-python-3-9-plus.md) | Use only the standard library, targeting Python 3.9 and later | accepted | 2026-09-23 |
| [0004](0004-lazy-expiry-with-monotonic-injectable-clock.md) | Use lazy expiration with absolute deadlines on an injectable monotonic clock | accepted | 2026-09-23 |
| [0005](0005-differential-testing-against-ordereddict-oracle.md) | Verify the cache with differential tests against an OrderedDict oracle | accepted | 2026-09-23 |
| [0006](0006-no-lock-callers-own-mutual-exclusion.md) | Leave the cache without a lock: callers own mutual exclusion | accepted | 2026-09-23 |

Dates are the earliest git evidence for each decision. ADR-0002 to ADR-0006 were backfilled from the code, so their dates are the commit that first shows the decision, not the day it was made. ADR-0001 is dated with the commit that adds this folder.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and put it in the same commit (or pull request) as the code change.
3. Set `status: accepted` once the change is in `main`, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
