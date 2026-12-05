# C4 Level 3: Component, Cache Library

This diagram zooms into the Cache Library container. It shows the parts inside `lru_cache.py`. It is for developers who change the pointer code.

## Cache Library

```mermaid
flowchart TB
    caller["<b>Calling Python program</b><br/>[External System]"]
    clk["<b>Operating system clock</b><br/>[External System]"]
    subgraph libBoundary ["Cache Library [Container: Python module]"]
        api["<b>Public API</b><br/>[Component: LRUCache class]<br/>get, put, peek, keys, items, purge_expired, clear"]
        map[("<b>Node Map</b><br/>[Component: dict]<br/>Key to node, for O(1) lookup")]
        list["<b>Linked List</b><br/>[Component: _Node chain]<br/>Entries from MRU to LRU, between two sentinels"]
        ptr["<b>Pointer Helpers</b><br/>[Component: methods]<br/>_unlink, _push_front, _move_to_front, _evict_lru"]
        ttl["<b>TTL Helpers</b><br/>[Component: methods]<br/>Turns ttl into a deadline and checks expiry"]
        stats["<b>Stats Counters</b><br/>[Component: CacheStats]<br/>Hits, misses, evictions, expirations"]
        fake["<b>FakeClock</b><br/>[Component: test clock]<br/>Sets time by hand, so TTL tests need no sleep"]
    end

    caller -->|"Calls put, get and peek<br/>[Python method call]"| api
    api -->|"Finds node by key<br/>[dict lookup]"| map
    api -->|"Reorders and inserts<br/>[pointer writes]"| list
    api -->|"Delegates pointer writes to<br/>[method call]"| ptr
    ptr -->|"Links and unlinks nodes in<br/>[pointer writes]"| list
    ptr -->|"Removes map entries from<br/>[del]"| map
    api -->|"Resolves and checks deadlines through<br/>[method call]"| ttl
    ttl -->|"Reads the clock using<br/>[time_fn]"| clk
    api -->|"Counts lookups and evictions in<br/>[integer fields]"| stats
    fake -.->|"Replaces the clock in tests and the TTL demo<br/>[time_fn]"| ttl

    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4datastore fill:#85bbf0,stroke:#5d82a8,color:#000000
    class caller,clk c4external
    class api,list,ptr,ttl,stats,fake c4component
    class map c4datastore
    style libBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Source path | Responsibility |
|---------|------|-------------|----------------|
| Public API | Component | `lru_cache.py` (`LRUCache`) | Argument checks, the public methods, and the `Cache` alias |
| Node Map | Component | `lru_cache.py` (`LRUCache._map`) | Finds a node from its key in O(1) |
| Linked List | Component | `lru_cache.py` (`_Node`, `_head`, `_tail`, `_reset_chain`) | Holds the entries in recency order, between sentinels that hold no data |
| Pointer Helpers | Component | `lru_cache.py` (`_unlink`, `_push_front`, `_move_to_front`, `_remove_node`, `_evict_lru`) | The only writes to the pointers of a real entry |
| TTL Helpers | Component | `lru_cache.py` (`_UNSET`, `_validate_ttl`, `_resolve_expiry`, `_is_expired`) | Three-state `ttl` argument and the expiry check (`>=`) |
| Stats Counters | Component | `lru_cache.py` (`CacheStats`) | An immutable snapshot of the counters, with `hit_rate` |
| FakeClock | Component | `lru_cache.py` (`FakeClock`) | A deterministic clock for the tests and the TTL demo |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Calling Python program | Public API | Calls `put`, `get`, `peek` and the other methods | Python method call |
| Public API | Node Map | Finds the node for a key | `dict` lookup |
| Public API | Linked List | Reorders the list and inserts new nodes | Pointer writes |
| Public API | Pointer Helpers | Hands off every pointer write | Method call |
| Pointer Helpers | Linked List | Links and unlinks nodes | Pointer writes |
| Pointer Helpers | Node Map | Deletes an evicted or expired key | `del` |
| Public API | TTL Helpers | Turns `ttl` into a deadline and checks it | Method call |
| TTL Helpers | Operating system clock | Reads the current time | `time_fn`, default `time.monotonic` |
| Public API | Stats Counters | Increments hits, misses, evictions and expirations | Integer fields |
| FakeClock | TTL Helpers | Replaces the clock in tests and the TTL demo | `time_fn` (dashed, tests only) |

**Evidence:** `lru_cache.py`, `ARCHITECTURE.md` ("The shape", "Pointer surgery"), `test_lru_cache.py` (`FakeClock` use in `TestTTL`)

## Other containers

- No component diagram for the Demo Program: it is one script with four sections that print tables from `LRUCache` calls.
- No component diagram for the Unit Test Suite: it is one file of `unittest` classes (`TestSpecExample`, `TestDifferentialAgainstReferenceModel` and others, see the table in [arc42 §8](../02-arc42/08-crosscutting-concepts.md)).
- No component diagram for the Screenshot Pipeline: one script with three render paths, described in [arc42 §6](../02-arc42/06-runtime-view.md#scenario-3-generating-the-screenshots).
